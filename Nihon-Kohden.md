# Nihon Kohden `.DAT` (PEC format)

Proprietary format of **Nihon Kohden** electrocardiographs (`dddd K` series,
e.g. `2350K`). A **big-endian** binary container called *PEC*, split into typed
sections, with a signal compressed via **Huffman type-16** and **median-beat
subtraction** over the QRS zones.

- **Code**: `nk-to-fda/` (parser + decoder, source of truth), `nk-to-dicom/`
  (reuses the `nk-to-fda` parser/decoder).
- **Targets**: FDA aECG XML (`nk-to-fda`), DICOM (`nk-to-dicom`), direct PDF (`nk-to-pdf`).
- **Samples**: `data_nk/00000001.DAT` … `00000005.DAT`, `data_nk/2.nehd.DAT`.

> ⚠️ Many offsets and the compression table come from **reverse-engineering**
> (no public PEC spec). They are marked `[RE]`. If a new file fails to decode,
> start with these points.

---

## 1. Pipeline overview

```
NK .DAT (PEC binary)
   │  parseSections()              parser.go:38
   ▼
sections map[type]→{offset,data}
   │  ParseFile()                  parser.go:75
   ▼
NKData{ Patient, Measurement, Record, Statements }   (no signal yet)
   │  DecodeLeads() / DecodeWaveforms()   decoder.go:99/118
   ▼
8 measured leads: I, II, V1..V6  ([]int32, in digits)
   │  Build12LeadMap() + DeriveLeads()    leads.go:42/10
   ▼
12 leads (4 computed: III, aVR, aVL, aVF)
   │  buildAECG() / BuildDICOM()
   ▼
FDA aECG XML   or   DICOM ECG
```

Two equivalent public entry points for the signal:

- `DecodeWaveforms(dat, nSamples)` — `decoder.go:99`: takes the whole file and
  locates the RECORD section itself.
- `DecodeLeads(recData, nSamples, avg)` — `decoder.go:118`: takes the RECORD data
  plus the median-beat templates directly.

---

## 2. PEC container structure

### 2.1 Section header

The file is a sequence of sections. Each section: a **14-byte header**
(`pecHeaderSize`, `parser.go:10`), then the data, then a **2-byte CRC16**.

| Offset (within header) | Size | Field | Notes |
| --- | --- | --- | --- |
| 0x00 | 10 | Preamble | not interpreted |
| 0x0A | 2 | `SIZE` | u16 BE = total size, **header included** |
| 0x0C | 2 | `TYPE` | u16 BE = section identifier |
| 0x0E | `SIZE-14` | data | |
| `SIZE` | 2 | CRC16 | skipped (`off = dataEnd + 2`) |

Parsing loop: `parseSections()` `parser.go:38-72`. It stops as soon as a size is
inconsistent (`size < 14`) or runs past the file — so a truncated file simply
yields fewer sections, not a panic.

### 2.2 Section types (`parser.go:13-29`)

| ID | Const | Content | Used? |
| --- | --- | --- | --- |
| 0x0000 | `secPointer` | pointer table | no |
| 0x0001 | `secSystem` | device model | ✅ `DeviceModel` |
| 0x0002 | `secPatient` | demographics + clinical context | ✅ |
| 0x0006 | `secCriteria` | analysis criteria | no |
| 0x0007 | `secMeasurement` | measurements + statement list | ✅ |
| 0x0008 | `secRecord` | **rhythm signal** (waveforms) | ✅ |
| 0x0100 | `sec12Lead` | 12-lead params (incl. `num_samples`) | ✅ |
| 0x0103 | `secSJISPatient` | patient name in SJIS | no |
| 0x0104 | `secAnaCondition` | analysis conditions | no |
| 0x0108 | `secRecExtend` | RECORD extension | no |
| 0x0110 | `secAnalysis` | analysis | no |
| 0x0113 | `secPatient2` | sex | ✅ `Gender` |
| 0x0115 | `secRecExtendAdd` | additional extension | no |
| 0x0120 | `secNehbRecord` | **Nehb**-lead signal | ❌ unsupported (see §7) |
| 0x0200 | `secExerciseLoad` | stress test | no |

The `secRecord` (0x0008) section is required; otherwise `parseSections` returns
an error (with a dedicated message if it is a Nehb 0x0120 recording).

---

## 3. Metadata (`parser.go`)

All binary values are **big-endian**. Strings are fixed-width ASCII, terminated
by `NUL` or `0xFF`.

### 3.1 Patient — section 0x0002 (`parsePatient` `parser.go:136`)  `[RE]` offsets

| Field | Offset (within section data) | Type / read | Destination |
| --- | --- | --- | --- |
| Family name | 0x00–0x20 | `readNullStr` | `Patient.FamilyName` |
| Given name | 0x20–0x3E | `readNullStr` | `Patient.GivenName` |
| Patient ID | 0x3E (+9) | `readSpaceStr` | `Patient.PatientID` |
| Birth date | 0x54 (year u16), 0x56 (month), 0x57 (day) | validated 1800<y<2200 | `BirthDate` (YYYYMMDD) |
| Age | 0x59–0x5E | `readFieldText` | `Age` (years) |
| Height | 0x5F–0x64 | `readFieldText` | `Height` (cm) |
| Weight | 0x64–0x68 | `readFieldText` | `Weight` (kg) |
| Blood pressure | 0x68–0x6D | `readFieldText` | `BloodPressure` ("sys dia") |
| Medication 1 | 0x6F–0x86 | `readFieldText` | `Medications[]` |
| Medication 2 | 0x87–0x9E | `readFieldText` | `Medications[]` |
| History | 0x9E–0xB5 | `readFieldText` | `History` |
| Symptoms | 0xB5–0xD0 | `readFieldText` | `Symptoms` |
| Referring physician | 0xE1–0xF6 | `readFieldText` | `Physician` |
| Operator (technician) | 0xF6–0x10B | `readFieldText` | `Operator` |
| Service / department | 0x10B–0x143 | `stripDeptCode` | `Department` (ward code stripped) |
| Exam location | 0x143–0x160 | `readNullStr` | `Location` |
| Recording datetime | 0x16C–0x173 | `parseDatetime` (7 bytes) | `RecordingAt` |

The section is only read when `len(data) >= 0x173`.

### 3.2 Device model — section 0x0001 (`extractDeviceModel` `parser.go:198`)

Searches for the `ddddK` pattern (4 digits + `K`) in the SYSTEM string.
E.g. raw string `01002350K` → model `2350K` (the `0100` series/manufacturer
prefix is ignored).

### 3.3 Sex — section 0x0113 (`parseGender` `parser.go:217`)

Scans for the pattern `0x02 0x01 <byte>`: `0x01→M`, `0x02→F`, `0x03→U`.

### 3.4 Measurements — section 0x0007 (`parseMeasurement` `parser.go:234`)

| Measurement | Offset | Unit | Notes |
| --- | --- | --- | --- |
| Heart rate | 0x08 | bpm | |
| PR | 0x0A | ms | |
| QRS duration | 0x0C | ms | |
| QT | 0x0E | ms | |
| QTc | 0x10 | ms | |
| P axis | 0x12 | deg (signed) | sentinel `0x8000` = unset |
| QRS axis | 0x14 | deg (signed) | idem |
| T axis | 0x16 | deg (signed) | idem |
| RV5 amplitude | 0x18 | nV → µV (÷1000) | `0` / `0xFFFF` = unset |
| SV1 amplitude | 0x1A | nV → µV (÷1000) | idem |

"Unset" sentinels handled by `readU16BE` (`0x8000`/`0xFFFF` → 0) and by `-32768`
for signed axes.

### 3.5 Interpretive statements — section 0x0007 (`parseStatements` `parser.go:100`)

The list starts at offset **0x5e** (`statementListOffset`, right after a 2-byte
algorithm-version field) `[RE]`. A run of **4-byte** records:

```
[kind:1] [code:2 BCD bytes] [0xFF]
   kind 0x01 = overall assessment banner (Overall=true)
   kind 0x02 = specific finding
```

The `code` is **BCD** (one decimal digit per nibble → 4 digits, `bcd2`
`parser.go:126`). The list ends at the first record whose `kind` is neither
`0x01` nor `0x02`, or whose 4th byte is not `0xFF`. Human text is resolved per
language via `langdata/EcgToMfrLang_{en,fr}.txt` (`lang.go`).

### 3.6 Recording parameters — sections 0x0008 + 0x0100 (`parseRecord` `parser.go:289`)

| Parameter | Source | Notes |
| --- | --- | --- |
| `SampleRate` | RECORD +0x00 | Hz, stable |
| `TotalSamples` | **12LEAD +0x4E** | reliable fixed offset |
| `TotalSamples` (fallback) | RECORD +0x1C4 | ⚠️ unreliable, see below |
| `Scale` | constant `1.25` | µV/digit for type 16 |

> 🐞 **Documented pitfall** (`parser.go:280-307`): RECORD's own `total_samples`
> field (+0x1C4) **moves between files** because it sits after a variable-length
> beat table (observed offsets 0x60, 0x64, 0x1C4). Reading it at a fixed offset
> yields garbage (e.g. 62157, 2032) that corrupts the whole decode.
> → Read `num_samples` from the 12LEAD section (fixed offset +0x4E).

---

## 4. Signal decoding (`decoder.go`) — the fragile core

This is the most complex and most reverse-engineered part. Overview:

```
RECORD data
  ├─ compType == 16 ?              decoder.go:122   (else: unsupported)
  ├─ deriveFrameLayout()          decoder.go:56     locate the 8 frames + modes
  └─ for each lead:               decoder.go:147
       parseCodeTable()           per-frame Huffman table
       decodeLeadFrame()          decoder.go:323
         1. Huffman-decode the sub-units
         2. global cumsum
         3. per-segment dispatch (mode 0/1/2/3)
       → interleaved buffer output[t*8 + leadIdx]
```

### 4.1 Frame location (`deriveFrameLayout` `decoder.go:56`)  `[RE]`

Instead of a fixed offset table (which was specific to one file and mistakenly
matched the R-peak table → all-zero leads), we rely on the **frame descriptor**
present in every recording:

```
descriptor+0x00  0xFF00                       ← searched signature
descriptor+0x02  total_samples                ← + the §3.6 value to disambiguate
descriptor+0x04  u16 → flags = (descr+4)+val  ← "gap flag" header
flags+0x00       u16 frame size → frame II = flags + val
flags+0x02       u16 bit_count ; n_segments = bit_count >> 2
flags+0x04..     packed mode/param bits (ceil(n_seg/2), padded to 16-bit word)
<after header>   code table of the Gap frame = lead I
```

The searched signature is `0xFF00` **followed by** `total_samples`
(`decoder.go:57`), which disambiguates among the file's several `0xFF00`.

Leads II..V6 form a **linked list**: each `frame_start` holds, at +0x00, the
**byte size** of that frame, so the next one begins at
`frame_start + u16(frame_start)` (`decoder.go:83-90`). 7 chained frames + the Gap
frame (I) = 8 leads.

### 4.2 Per-segment modes & params (`extractModesParams` `decoder.go:167`)

`n_segments = bit_count >> 2`. Each segment carries two 2-bit fields (`mode` and
`param`) packed into u16 words starting at `flags+4`. The number of words read
depends on `n_segments` (the code reads up to the word touched by the last
segment — an old fixed 7-word read truncated files with `n_segments > ~28`).

Modes:

| mode | Meaning | Handler |
| --- | --- | --- |
| 0 | direct write | `mode0Write` `decoder.go:419` |
| 1 | 2× upsampling (midpoint interp.) | `mode1Upsample` `decoder.go:435` |
| 2 | QRS zone, reconstruction from pre-QRS offset | `mode23QRSZone` `decoder.go:517` |
| 3 | QRS zone, reconstruction from zone midpoint | `mode23QRSZone` |

### 4.3 Huffman table (`parseCodeTable` `decoder.go:206`)

33 symbols. For each: 1 byte `bitLen` (0 = absent symbol), then the code over
`ceil(bitLen/8)` bytes, **MSB-aligned on 32 bits**. Preceded by a u16
`total_size`.

Sub-unit decoding (`decodeSubunit` `decoder.go:270`): u32 header = **total bit
count**, then MSB-first reading; for each matched symbol, `extraBitsCount[i]`
extra bits are read and combined with `deltaTable[i]`:

```go
deltaTable    = {0,-1,1,-2,2,…,-13,13, -29,29, -45,45, -301, 0}   // decoder.go:9
extraBitsCount= {0…0, 4,4,4,4, 8,8, 16}                            // decoder.go:14
```

The result (`raw = (extra + delta) & 0xFFFF`, signed on 16 bits) is a **delta**.

### 4.4 Signal reconstruction (`decodeLeadFrame` `decoder.go:323`)

1. **Huffman**: decode all sub-units (≤ 3000 samples each), remembering the
   sample count per chunk. Byte advance = `ceil(totalBits/8)`, rounded to the
   **even word**.
2. **Global cumsum**: `buf[i] += buf[i-1]` — deltas become a signal.
3. **Per-segment dispatch**: each value is `<<3` (internal scale) then passed to
   the handler per `mode`. Output is written to an **interleaved buffer**
   `output[t*8 + leadIdx]` (8 interleaved leads).
4. Lead extraction: `result[t] = output[t*8 + leadIdx]`.

`s16trunc` (`decoder.go:409`) clamps each value into int16 range.

### 4.5 Median beat & QRS zones (`avg.go`)  `[RE]`

In NK rhythm encoding, **QRS complexes are removed before compression**: only the
inter-beat residual is stored. The **median beat must be re-added** on mode 2/3
segments.

- Location: `findAvgBase` (`avg.go:36`) finds the median sub-header by its stable
  signature: **8 leads** at +6, **500 Hz** at +8, marker **2** (second-difference
  encoding) at +10.
- Header (relative to base, `avg.go:49-58`): +16 valid-region start, +22 number of
  averaged beats, +28 samples before QRS peak, +32 QRS zone midpoint, +34 zone
  end.
- Each lead's median is a Huffman stream of **second differences**; **double
  integration** → waveform (600 samples), with a ×2 amplitude and a one-sample
  offset baked into the template (`avg.go:100-106`).

Zone reconstruction (`mode23QRSZone` `decoder.go:517`) proceeds in 3 parts:
pre-zone (add median at stride 2 then 2× upsample), QRS core (residual + median
written directly), post-zone (add median at stride 2 then upsample). If the
median template is absent (`avg == nil`), mode ≥2 segments fall back to
`mode0Write` (`decoder.go:391`) — acceptable for recordings using only modes 0/1.

---

## 5. Leads & scale

- The decoder outputs **8 measured leads**: `I, II, V1, V2, V3, V4, V5, V6`.
- The **4 limb leads** are computed (`DeriveLeads` `leads.go:10`):

  ```
  III = II − I
  aVR = −(I + II) / 2
  aVL = (2·I − II) / 2
  aVF = (2·II − I) / 2
  ```

- **Scale**: `1.25 µV/digit` (`Scale`, type 16). Samples stay in **digits** on
  the decoder side; the voltage conversion is carried by the target (the `scale`
  parameter passed to `AddRhythmSeries`, `converter.go:134`).

See also `DERIVED_LEADS.md` (normative Einthoven/Goldberger formulas) at the root.

---

## 6. Mapping to targets

### 6.1 FDA aECG XML (`nk-to-fda/converter.go`)

`buildAECG` (`converter.go:84`) builds via the `hl7v3-aecg` library:

- Document/series ID = UUID v4 (`newUUID` `converter.go:76`).
- `effectiveTime` low/high from `RecordingAt` + duration (`recordingDuration`).
- Subject/demographics (name, ID, sex, birth), medications added to the subject.
- 12-lead rhythm series (`AddRhythmSeries`) + Nihon Kohden device author.
- **Annotations** (`addAnnotations` `converter.go:182`):
  - interpretive statements → text resolved per language;
  - numeric vitals (age, height, weight, blood pressure) → **LOINC PQ** annotations;
  - history/symptoms → **LOINC ED** annotations;
  - HR/PR/QRS/QT/QTc + P/QRS/T axes → MDC annotations.
- Strict validation before marshalling (`Validate`, fails on errors).

See the field-by-field coverage tracker: `FIELD_COVERAGE.md` (root).

### 6.2 DICOM (`nk-to-dicom/converter.go`)

Reuses the `nk-to-fda` parser/decoder **as is** (`converter.go:24-39`), then
`BuildDICOM` (`nk-to-dicom/builder.go`) + `dicomconf.Finalize`. SOP Class =
*12-lead ECG Waveform Storage* `1.2.840.10008.5.1.4.1.1.9.1.1`. Details in
`_docs/nk-to-dicom/PRD.md`.

### 6.3 PDF (`nk-to-pdf`)

**Direct** path (not via FDA) to keep NK-specific fields (RV5/SV1, medications,
history…). See the root `README.md`, *PDF Reports* section.

### 6.4 Cross-cutting options

- **Anonymization** (`NKData.Anonymize` `types.go:28`): blanks name, given name,
  ID, birth date; keeps sex, location, date, device, measurements.
- **Metadata injection** (`ApplyMetadata` `types.go:39`): overrides identity/date
  from a `metaject.Override` (nil fields keep the parsed value;
  `PatientName "LAST^First"` is split).

---

## 7. Known limits & pitfalls

| Topic | Status | Detail |
| --- | --- | --- |
| **Nehb** leads (section 0x0120) | ❌ unsupported | different layout, no RECORD/MEASUREMENT nor frame descriptor. Explicit error (`parser.go:62-69`). Sample: `data_nk/2.nehd.DAT`. |
| Compression ≠ type 16 | ❌ unsupported | explicitly rejected (`decoder.go:122`). |
| `total_samples` at fixed offset | ✅ worked around | always read via 12LEAD +0x4E, **never** RECORD +0x1C4 (§3.6). |
| Patient offsets `[RE]` | ⚠️ fragile | tuned on the sample files; a different firmware may shift them. Recheck §3.1. |
| Missing median beat | ✅ handled | falls back to mode0 (approximate QRS signal on mode 0/1-only recordings). |

---

## 8. Verify / debug

```bash
# Build the binaries
make            # or: go build ./...

# Convert a sample
go run ./cmd/nk-to-fda   -i data_nk/00000001.DAT -o /tmp/out.xml
go run ./cmd/nk-to-dicom -i data_nk/00000001.DAT -o /tmp/out.dcm
go run ./cmd/nk-to-pdf   -i data_nk/00000001.DAT -o /tmp/out.pdf

# Decoder tests
go test ./nk-to-fda/
```

Useful cross-references in the repo:

- `data_nk/250606392_*.MFER.xml` / `.FDA.xml` — reference outputs to compare against.
- `data_nk/nk_decoder_v6.py` — Python reverse-engineering decoder (origin of the tables).
- `DERIVED_LEADS.md`, `FIELD_COVERAGE.md` — derivation formulas and FDA coverage.

### Symptoms → likely cause

| Symptom | Lead |
| --- | --- |
| All leads zero | frame descriptor mislocated (§4.1) or wrong `total_samples` (§3.6) |
| Signal OK except flat/distorted QRS | median beat not located (`findAvgBase`, §4.5) |
| File rejected "RECORD not found" | Nehb recording (0x0120) or truncated file (§2.2) |
| Patient metadata shifted/empty | `[RE]` offsets §3.1 unfit for this firmware |
| `unsupported compression type` | type ≠ 16 (§7) |
