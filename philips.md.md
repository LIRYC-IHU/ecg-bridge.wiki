# Philips SierraECG XML

XML format of **Philips** electrocardiographs (SierraECG, versions **1.03 / 1.04**).
Unlike Nihon Kohden, the container is **XML** (namespace
`http://www3.medical.philips.com`, root `restingecgdata`) — but the rhythm
waveforms inside are **Base64-encoded and XLI/LZW-compressed**, so the signal path
is just as binary as a proprietary format.

- **Code**: `philips-to-dicom/` holds the parser **and** the XLI decoder
  (`parser.go`, `xli.go`, `xml_types.go`) — it is the shared source of truth.
  `philips-to-fda/converter.go` imports `philips-to-dicom` for parsing.
- **Targets**: FDA aECG XML (`philips-to-fda`), DICOM (`philips-to-dicom`),
  PDF via wrapper Philips → FDA → PDF (`philips-to-pdf`).
- **Samples**: `data_philips/BS1170.xml`, `data_philips/BS1170_notPatientID.xml`.

> ⚠️ The XLI waveform codec (`xli.go`) is **ported from reverse-engineering**
> (`gosierraecg`); offsets and the delta-reconstruction math are marked `[RE]`.
> If a file decodes to garbage waveforms, start there.

---

## 1. Pipeline overview

```
Philips SierraECG XML
   │  validatePhilipsXML()         parser.go:107   (namespace sanity check)
   │  xml.Unmarshal → PhilipsXML   xml_types.go:6
   │  version check 1.03 / 1.04    parser.go:137
   ▼
PhilipsData{ patient, study, device, signal, filters, measurements, interp }
   │  decodeRhythmLeads()          xli.go:22        Base64 → XLI/LZW → 12 leads
   │  parseRepBeats()              parser.go:292    plain-text representative beats
   ▼
12 rhythm leads × 5500 int16   +   representative beats
   │  buildAECG()  /  BuildDICOM()
   ▼
FDA aECG XML   or   DICOM ECG
```

`ParsePhilips(path)` (`parser.go:121`) is the single entry point; both the FDA and
DICOM converters call it, then build their target.

---

## 2. Container structure (XML)

Standard XML, parsed with `encoding/xml` into `PhilipsXML` (`xml_types.go:6`). Two
guards before trusting the content:

1. **Namespace check** (`validatePhilipsXML` `parser.go:107`): scans the first
   4 KB for `http://www3.medical.philips.com`; rejects otherwise.
2. **Version check** (`parser.go:137`): only `documentversion` starting with
   `1.03` or `1.04` is accepted.

Top-level elements consumed:

| Element | Purpose |
| --- | --- |
| `documentinfo/documentversion` | format version gate |
| `patient/generalpatientdata` | demographics |
| `dataacquisition` | date/time, device, signal characteristics |
| `reportinfo/reportbandwidth` | filter fallback |
| `measurements` | global + per-group measurements |
| `waveforms/parsedwaveforms` | **XLI-compressed rhythm signal** |
| `waveforms/repbeats` | representative beats (plain text) |
| `interpretations/interpretation` | severity, statements, HR |

---

## 3. Metadata (`ParsePhilips` `parser.go:121`)

XML path → `PhilipsData` field. All numeric strings go through `parseFloat`/
`parseInt` (lenient: empty/invalid → 0).

### 3.1 Patient

| XML path | Transform | Field |
| --- | --- | --- |
| `…/patientid` | trim | `PatientID` |
| `…/name/lastname` + `firstname` | `formatPatientName` → `"LAST^FIRST"` | `PatientName` |
| `…/sex` | `mapSex` (`male→M`, `female→F`, else `""`) | `PatientSex` |
| `…/age/@defaultage` | `formatAge` → `"050Y"` (zero-padded 3 + `Y`) | `PatientAge` |

> SierraECG carries **no birth date** — `BirthTime` is always nil in the FDA output
> (`philips-to-fda/converter.go:94`).

### 3.2 Study / device

| XML | Transform | Field |
| --- | --- | --- |
| `dataacquisition/@date` | `-` stripped | `StudyDate` (YYYYMMDD) |
| `dataacquisition/@time` | `:` stripped | `StudyTime` (HHMMSS) |
| — | `2.25.<unixnano>` generated | `StudyUID` |
| `machine/@detaildescription` | `parseMachineDetail` | `ModelName`, `SoftwareVer` |
| `acquirer/institutionname` | trim | `InstitutionName` |
| `acquirer/operatorid` | trim | `OperatorID` |
| `acquirer/room` | trim | `Room` |

`parseMachineDetail` (`parser.go:268`) splits `"Philips Medical Products:860306:A.07.07.07"`
on `:` → model `860306`, software `A.07.07.07`. `Manufacturer` is hard-coded to
`"Philips Medical Systems"`.

### 3.3 Signal characteristics (`signalcharacteristics`)

| XML | Field | Notes |
| --- | --- | --- |
| `samplingrate` | `SamplingRate` (Hz) | |
| `signalresolution` | `Sensitivity` (µV/LSB) | **default 5.0** if missing (`parser.go:170`) |
| `bitspersample` | `BitsPerSample` | |
| `numberchannelsvalid` | `NumChannels` | |
| `signaloffset` | `Baseline` | |

### 3.4 Filters

Explicit `hipass`/`lowpass` win; if both 0, fall back to `signalbandwidth`
(`"0.05-150"` → HPF 0.05 / LPF 150, `parseBandwidth` `parser.go:280`). Notch from
`acsetting`, else `reportinfo/reportbandwidth/notchfiltersetting` (`parser.go:181-185`).

### 3.5 Measurements & interpretation

| Field | XML source |
| --- | --- |
| `HeartRate` | `interpretations/…/interpretationmeasurements/heartrate` |
| `PRInterval` | `globalmeasurements/meanprint` |
| `QRSDuration` | `meanqrsdur` |
| `QTInterval` / `QTcInterval` | `meanqtint` / `meanqtc` |
| `AtrialRate` | `atrialrate` |
| `PFrontAxis`/`QRSFrontAxis`/`TFrontAxis`/`STFrontAxis` | `*frontaxis` |
| `QTDispersion` | `qtintdispersion` |
| `RRInterval` | first `groupmeasurement/meanrrint` |
| `InterpretationSummary` | `interpretation/severity` chardata |
| `InterpretationComment` | `mdsignatureline` |
| `InterpretationStatements[]` | `statement/leftstatement` + `rightstatement` (non-empty) |

---

## 4. Waveform decoding — XLI / LZW (`xli.go`)  `[RE]`

The fragile core. Constants (`xli.go:13`):

```go
sierraECGSamples = 5500      // fixed samples per lead
lzwBits          = 10        // 10-bit LZW codes
lzwTableSize     = 5021
```

### 4.1 Block layout (`decodeRhythmLeads` `xli.go:22`)

`parsedwaveforms` must have `dataencoding="Base64"` (else error). After Base64
decode, the byte stream is **12 consecutive XLI chunks** (one per lead, in DICOM
order I, II, III, aVR, aVL, aVF, V1–V6). Each chunk is decoded by
`xliDecodeChunk`, which returns how many bytes it consumed so the next chunk's
offset is known (`xli.go:44-50`).

### 4.2 Per-chunk decode (`xliDecodeChunk` `xli.go:71`)

```
chunk+0x00  u32 LE  size        ← length of the LZW payload
chunk+0x06  i16 LE  lastValue   ← seed for delta reconstruction
chunk+0x08  …size   LZW payload
```

Steps:

1. **LZW expand** (`lzwContext.expand` `xli.go:156`) → `count*2` delta bytes. The
   LZW is a textbook 10-bit variable code decompressor (prefix/append tables,
   `inputCode` reads 10 bits MSB-first `xli.go:126`).
2. **Planar → int16** (`xli.go:84-88`): the deltas are stored **planar**, all MSBs
   first then all LSBs:
   `samples[j] = deltas[j]<<8 | deltas[count+j]`.
3. **Second-difference reconstruction** (`xli.go:90-100`) `[RE]`:

   ```go
   x, y = samples[0], samples[1]
   for j := 2; j < count; j++ {
       z := (y + y) - x - lastValue   // 2·y − x − lastValue
       lastValue = samples[j] - 64    // note the −64 bias
       samples[j] = z
       x, y = y, z
   }
   ```

   This integrates a second-difference stream into the actual waveform; the `−64`
   bias on `lastValue` is part of the Philips encoding (do not "simplify" it away).

### 4.3 Derived-lead reconstruction (`xli.go:52-65`)  ⚠️ key difference vs NK

XLI stores **12 channels**, but channels III, aVR, aVL, aVF are **correction
residuals**, not final leads. After decoding, they are recombined with I/II:

```
III[j] = II − I − III_stored
aVR[j] = −((I + II) / 2) − aVR_stored
aVL[j] = ((I − III) / 2) − aVL_stored
aVF[j] = ((II + III) / 2) − aVF_stored
```

> In **Nihon Kohden** the 4 limb leads are *purely computed* from I and II
> (`leads.go`). In **Philips** they are *computed minus a stored residual* —
> dropping the residual gives a subtly wrong trace. (`III` on the right-hand side
> of `aVL`/`aVF` is the already-reconstructed value, since III is fixed first.)

### 4.4 Scale

Samples stay in **LSB** out of the decoder. The voltage scale (`Sensitivity`,
µV/LSB, default 5.0) and `Baseline` are passed to the target via `AddRhythmSeries`
(`philips-to-fda/converter.go:114`).

### 4.5 Representative beats (`parseRepBeats` `parser.go:292`)

`repbeats/repbeat` are **plain-text space-separated integers** (not XLI), keyed by
`leadname`. Parsed straight into `map[string][]int16`.

---

## 5. Mapping to targets

### 5.1 FDA aECG XML (`philips-to-fda/converter.go`)

`buildAECG` (`converter.go:68`):

- Document/series ID = `StudyUID` (`2.25.<unixnano>`); `effectiveTime` from
  `StudyDate+StudyTime`.
- Subject/demographics (name, ID, sex, **age**, room); no birth date.
- **Two series**:
  - rhythm series **ORIGINAL** (`AddRhythmSeries`) with the 12 decoded leads,
    sensitivity, baseline + device author (Philips) + LPF/HPF/notch filters;
  - representative-beat series **DERIVED** (`AddDerivedSeries`,
    `REPRESENTATIVE_BEAT_CODE`).
- **Annotations** (`addAnnotations` `converter.go:211`): HR, PR, RR, QRS, QT, QTc,
  atrial rate, P/QRS/T/ST axes, QT dispersion, plus a **nested interpretation
  block** (statements → summary → comment).
- Strict `Validate` before marshalling.

### 5.2 DICOM (`philips-to-dicom/converter.go`)

`ParsePhilips` → `BuildDICOM` (`builder.go`) → `dicomconf.Finalize`
(`converter.go:25-57`). `ConvertWithOptions` accepts `Anonymize` + `Meta`.

### 5.3 PDF (`philips-to-pdf`)

Wrapper: Philips → FDA → shared `ecgpdf`/`fdapdf` renderer (no direct path).

### 5.4 Cross-cutting options

- **Anonymization** (`Anonymize` `parser.go:76`): blanks name + ID only (no birth
  date exists). Sex, age, dates, measurements kept.
- **Metadata injection** (`ApplyMetadata` `parser.go:83`): overrides ID, name,
  gender, age, datetime (split into date/time).

---

## 6. Known limits & pitfalls

| Topic | Status | Detail |
| --- | --- | --- |
| SierraECG version | only **1.03 / 1.04** | other versions rejected (`parser.go:137`). |
| Data encoding | only **Base64** | other `dataencoding` rejected (`xli.go:23`). |
| Sample count | **fixed 5500** | `sierraECGSamples` constant; a file with a different length would mis-slice. |
| Derived-lead residuals | ✅ handled | must subtract stored III/aVR/aVL/aVF residuals (§4.3) — easy to get wrong. |
| `−64` bias in delta decode | ✅ required | part of the codec (§4.2); not an arbitrary constant. |
| Missing `signalresolution` | ✅ defaulted | falls back to 5.0 µV/LSB (`parser.go:170`). |
| LZW code width | fixed **10-bit** | `lzwBits` constant; no dynamic widening. |

---

## 7. Verify / debug

```bash
# Build
make            # or: go build ./...

# Convert a sample
go run ./cmd/philips-to-fda   -i data_philips/BS1170.xml -o /tmp/out.xml
go run ./cmd/philips-to-dicom -i data_philips/BS1170.xml -o /tmp/out.dcm
go run ./cmd/philips-to-pdf   -i data_philips/BS1170.xml -o /tmp/out.pdf -l fr

# Tests
go test ./philips-to-fda/
```

References in the repo:

- `data_philips/ecg_0.dcm` — a DICOM output for comparison.
- `FIELD_COVERAGE.md` — FDA field coverage.

### Symptoms → likely cause

| Symptom | Lead |
| --- | --- |
| `not a Philips SierraECG XML file` | namespace missing / wrong file (§2) |
| `unsupported SierraECG version` | version ≠ 1.03/1.04 (§2) |
| Limb leads (III/aVR/aVL/aVF) slightly off | residual recombination skipped/wrong (§4.3) |
| Whole waveform noisy / drifting | delta reconstruction or `−64` bias broken (§4.2) |
| Leads shifted / chunk misaligned | wrong chunk `size`/offset handling (§4.2) |
| Amplitudes off by a constant factor | `Sensitivity`/`Baseline` not applied (§4.4) |
