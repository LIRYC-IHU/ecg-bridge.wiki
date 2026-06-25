# GE MUSE RestingECG XML

XML format of **GE Healthcare MUSE** electrocardiographs (`RestingECG`, DTD
`restecg.dtd`). The simplest of the four formats: plain XML with waveforms as
**Base64 int16 little-endian** — **no compression**, **no fixed binary offsets**.

- **Code**: `muse-to-fda/` (`parser.go`, `types.go`, `converter.go`) is the source
  of truth; `muse-to-dicom/` reuses `ParseMuse`.
- **Targets**: FDA aECG XML (`muse-to-fda`), DICOM (`muse-to-dicom`), PDF via
  wrapper MUSE → FDA → PDF (`muse-to-pdf`).
- **Samples**: `data_muse/031.xml`, `032.xml`, `033.xml`.

> ℹ️ Little reverse-engineering here — the structure is documented by GE's DTD and
> the encoding is standard Base64/int16. Exports are often **anonymized** (no
> patient block, no acquisition date), which the parser handles gracefully.

---

## 1. Pipeline overview

```
MUSE RestingECG XML
   │  ParseMuse()                  parser.go:43
   │   ├─ xml.Unmarshal → museXML  types.go:89
   │   ├─ root == "RestingECG" ?   parser.go:48
   │   ├─ parsePatient / parseStudyTime / parseMeasurements / parseDiagnosis
   │   └─ parseWaveforms()         parser.go:126   Base64 → int16 → 8 leads
   │        └─ deriveLimbLeads()   parser.go:199   III, aVR, aVL, aVF from I/II
   ▼
MuseData{ patient, study, signal, filters, measurements, diagnosis,
          RhythmLeads[12], MedianLeads[12] }
   │  buildAECG()  /  BuildDICOM()
   ▼
FDA aECG XML   or   DICOM ECG
```

`ParseMuse(data)` (`parser.go:43`) is the single entry point; both converters call
it then build their target.

---

## 2. Container structure (XML)

Standard XML parsed into `museXML` (`types.go:89`). The only guard is the **root
element name** (`parser.go:48`): it must be `RestingECG` (there is no namespace to
check, unlike Philips).

Top-level elements consumed:

| Element | Purpose |
| --- | --- |
| `MuseInfo/MuseVersion` | device software version |
| `PatientDemographics` | patient (often absent in anonymized exports) |
| `TestDemographics` | acquisition date/time |
| `RestingECGMeasurements` | global measurements |
| `Diagnosis/DiagnosisStatement[]` | interpretation statements |
| `Waveform[]` | **signal** — one `Rhythm` + one `Median` block |

---

## 3. Metadata (`parser.go`)

All numeric strings go through `atof` (`parser.go:222`, lenient: invalid → 0).
Patient/study fields default to `""` on anonymized exports.

### 3.1 Patient (`parsePatient` `parser.go:70`)

| XML path | Transform | Field |
| --- | --- | --- |
| `PatientID` | trim | `PatientID` |
| `PatientLastName` + `PatientFirstName` | `"LAST^FIRST"` (omitted if both empty) | `PatientName` |
| `Gender` | `MALE/M→M`, `FEMALE/F→F`, else `""` | `PatientSex` |
| `PatientAge` + `AgeUnits` | `age` + first letter of unit (default `Y`) → e.g. `"50Y"` | `PatientAge` |

> MUSE has **no birth date** → `BirthTime` is always nil in output
> (`converter.go:90`).

### 3.2 Study time (`parseStudyTime` `parser.go:92`)

| XML | Source format | Transform | Field |
| --- | --- | --- | --- |
| `TestDemographics/AcquisitionDate` | `MM-DD-YYYY` | → `YYYYMMDD` | `StudyDate` |
| `TestDemographics/AcquisitionTime` | `HH:MM:SS` | `:` stripped → `HHMMSS` | `StudyTime` |

`StudyUID` is a generated UUID v4 (`newUUID` `parser.go:230`) when none is present.

### 3.3 Measurements (`parseMeasurements` `parser.go:105`)

| Field | XML | Notes |
| --- | --- | --- |
| `HeartRate` | `VentricularRate` | |
| `AtrialRate` | `AtrialRate` | |
| `PRInterval` | `PRInterval` | |
| `QRSDuration` | `QRSDuration` | |
| `QTInterval` | `QTInterval` | |
| `QTcInterval` | `QTCorrected` | |
| `PFrontAxis` | `PAxis` | |
| `QRSFrontAxis` | **`RAxis`** | note: MUSE calls the QRS axis "RAxis" |
| `TFrontAxis` | `TAxis` | |

### 3.4 Diagnosis (`parseDiagnosis` `parser.go:117`)

Each non-empty `DiagnosisStatement/StmtText` is collected into
`DiagnosisStatements[]` → emitted as an interpretation block in the output.

---

## 4. Waveform decoding (`parseWaveforms` `parser.go:126`)

### 4.1 Two waveform blocks

A MUSE file carries up to two `Waveform` elements distinguished by `WaveformType`:

| `WaveformType` | Meaning | Stored in | FDA series |
| --- | --- | --- | --- |
| `Rhythm` | full 10 s recording (ORIGINAL) | `RhythmLeads[12]` | rhythm series + filters |
| `Median` | representative/median beat (DERIVED) | `MedianLeads[12]` | derived series (`MEDIAN_BEAT_CODE`) |

From the Rhythm block: `SampleBase` → `SamplingRate`, `HighPassFilter`/
`LowPassFilter`/`ACFilter` → filters. `Sensitivity` (`LeadAmplitudeUnitsPerBit`,
µV/LSB) and `Baseline` (`FirstSampleBaseline`) are taken from the **first lead of
the first waveform** seen (`parser.go:151-154`).

### 4.2 8 stored leads → 12 (`decodeWaveform` `parser.go:161`)

MUSE physically stores only **8 leads**: `I, II, V1, V2, V3, V4, V5, V6`
(`storedLeadIndex` `parser.go:31`). Any `LeadID` not in that set is skipped.

Each lead's `WaveFormData` is **Base64 → little-endian int16** (`decodeSamples`
`parser.go:178`); whitespace inside the Base64 is stripped first. No compression,
no delta coding — the samples are the raw signal.

### 4.3 Derived limb leads (`deriveLimbLeads` `parser.go:199`)

The 4 missing limb leads are **computed from I and II** (Einthoven/Goldberger),
applied to *both* the rhythm and median waveforms:

```
III = II − I
aVR = −(I + II) / 2
aVL = I − II/2
aVF = II − I/2
```

> ✅ Like **Nihon Kohden**, MUSE derives the limb leads *purely* from I/II. This is
> the opposite of **Philips**, where III/aVR/aVL/aVF are stored as correction
> residuals. (Integer division order in the code: `aVL = a − b/2` rounds `II/2`
> first — matches GE's reference output.)

### 4.4 Scale

Samples stay in **LSB**; the voltage scale (`Sensitivity`, µV/LSB) and `Baseline`
are passed to the target via `AddRhythmSeries`/`AddDerivedSeries`
(`converter.go:107`/`144`).

---

## 5. Mapping to targets

### 5.1 FDA aECG XML (`muse-to-fda/converter.go`)

`buildAECG` (`converter.go:59`):

- Document/series ID = `StudyUID`; subject/demographics (name, ID, sex, **age**),
  no birth date.
- **effectiveTime**: FDA *requires* one. Anonymized MUSE exports have no
  acquisition date → falls back to the synthetic placeholder
  **`19000101000000`** with a warning on stderr (`converter.go:49,70-73`).
- **Two series**:
  - rhythm series **ORIGINAL** (`AddRhythmSeries`) — 12 leads, sensitivity,
    baseline + device author (GE Healthcare / MUSE / `MuseVersion`) + LPF/HPF/notch;
  - median series **DERIVED** (`AddDerivedSeries`, `MEDIAN_BEAT_CODE`).
- **Annotations** (`addAnnotations` `converter.go:181`): HR, atrial rate, PR, QRS,
  QT, QTc, P/QRS/T axes, plus a nested **interpretation block** from the diagnosis
  statements.
- Strict `Validate` before marshalling.

### 5.2 DICOM (`muse-to-dicom/converter.go`)

`ParseMuse` → `BuildDICOM` (`builder.go`) → `dicomconf.Finalize`. Accepts
`anonymize` + `meta`.

### 5.3 PDF (`muse-to-pdf`)

Wrapper: MUSE → FDA → shared `ecgpdf`/`fdapdf` renderer (no direct path).

### 5.4 Cross-cutting options

- **Anonymization** (`Anonymize` `types.go:59`): blanks name + ID only (no birth
  date exists). Sex, age, dates, measurements kept.
- **Metadata injection** (`ApplyMetadata` `types.go:66`): overrides ID, name,
  gender, age, study datetime.

---

## 6. Known limits & pitfalls

| Topic | Status | Detail |
| --- | --- | --- |
| Anonymized exports | ✅ handled | empty patient + no date → placeholder effectiveTime (§5.1). |
| `RAxis` naming | ✅ handled | MUSE's `RAxis` is the QRS axis (§3.3) — easy to mismap. |
| Derived limb leads | ✅ computed | from I/II, *not* stored residuals (≠ Philips, §4.3). |
| Median + Rhythm both present | ✅ two series | rhythm = ORIGINAL, median = DERIVED. |
| Only 8 leads stored | by design | `storedLeadIndex` whitelist; unknown LeadIDs skipped (§4.2). |
| Sensitivity/baseline source | ⚠️ first lead only | taken from the first lead of the first waveform; assumed uniform across leads. |

---

## 7. Verify / debug

```bash
# Build
make            # or: go build ./...

# Convert a sample
go run ./cmd/muse-to-fda   -i data_muse/031.xml -o /tmp/out.xml
go run ./cmd/muse-to-dicom -i data_muse/031.xml -o /tmp/out.dcm
go run ./cmd/muse-to-pdf   -i data_muse/031.xml -o /tmp/out.pdf -l fr
```

### Symptoms → likely cause

| Symptom | Lead |
| --- | --- |
| `not a MUSE RestingECG file` | wrong root element / wrong vendor (§2) |
| effectiveTime is `1900-01-01` | anonymized file, no acquisition date (§5.1) — expected |
| Limb leads wrong | I or II missing/empty → derivation produces nothing (§4.3) |
| QRS axis missing but present in file | look for `RAxis`, not `QRSAxis` (§3.3) |
| Amplitudes off by a factor | `LeadAmplitudeUnitsPerBit` not applied (§4.4) |
| Median beat missing | no `WaveformType=Median` block in the file (§4.1) |
