# Fukuda `.ECG`

Proprietary format of **Fukuda Denshi** electrocardiographs (FX series, e.g.
`FX-8322`). A compressed **big-endian** binary: a small parameter header
followed by a single **Huffman bitstream** carrying second-difference deltas for
all leads.

- **Code**: `fukuda-to-fda/` (parser + decoder, source of truth), `fukuda-to-dicom/`
  and `cmd/fukuda-to-pdf/` (reuse the `fukuda-to-fda` parser/decoder).
- **Targets**: FDA aECG XML (`fukuda-to-fda`), DICOM (`fukuda-to-dicom`), direct PDF (`fukuda-to-pdf`).
- **Samples**: recorded ECGs are **patient data and are not shipped**. Place a
  `.ECG` under `fukuda-to-fda/testdata/` for local runs (the directory is
  gitignored); the file-based tests skip when it is absent.

> ⚠️ The whole format was obtained by **reverse-engineering from paired sample
> recordings** (a raw `.ECG` alongside its reference waveform export, MFER
> `.mwf`) — there is no public spec. Every offset and the Huffman tree are marked
> `[RE]`. If a new file fails to decode, start with these.

---

## 1. Pipeline overview

```
Fukuda .ECG (compressed binary)
   │  ParseFile()                     parser.go:18
   ▼
FukudaData{ Patient, Record, Measurement }   +   header params
   │  DecodeAll()                     decoder.go:57
   ▼
8 measured leads: I, II, V1..V6   ([]int32, in digits)
   │  Build12LeadMap() + DeriveLeads()   leads.go:42 / leads.go:10
   ▼
12 leads (4 computed: III, aVR, aVL, aVF)
   │  buildAECG() / BuildDICOM() / buildReport()
   ▼
FDA aECG XML  ·  DICOM  ·  PDF
```

Unlike most vendors, the signal is decompressed **natively in Go** — no external
dependency. `fukuda-to-fda` is the single source of truth; the DICOM and PDF
tools call its `ParseFile`.

## 2. Container structure

The parameter header is anchored on the **last** occurrence of the 3-byte marker
`00 09 02` `[RE]` (`bytes.LastIndex`, parser.go:18). All fields are big-endian.

| Offset (from marker `mk`) | Field | Type | Example (DATA000) |
| ------------------------- | ----- | ---- | ----------------- |
| `mk+4`  | data length | BE uint32 | 13346 |
| `mk+10` | sample interval (µs) | BE uint16 | 2000 → **500 Hz** |
| `mk+12` | AVM (amplitude, nV/digit) | BE uint16 | 4880 → **4.88 µV** |
| `mk+14` | samples per lead | BE uint32 | 5000 |
| `mk+20` | number of leads | BE uint16 | 8 |
| `(mk+44)·8` | **bitstream start (bit index)** `[RE]` | — | bit 42976 |

Leads stored = **8 measured** (I, II, V1–V6). III/aVR/aVL/aVF are derived, not
stored.

## 3. Metadata

| Field | Source | Destination |
| ----- | ------ | ----------- |
| Acquisition datetime | 6× BE uint16 (Y, M, D, h, m, s), scanned `[RE]` — `findDatetime` parser.go:57 | `effectiveTime` / StudyDate+Time |
| Device model | `"FX-…"` ASCII scan — `findDeviceModel` parser.go:119 | `ManufacturerModelName` |
| Patient name | null-terminated ASCII at `1650` `[RE]` — `readCString` parser.go | `<name>` demographics |
| Patient ID | leading token of the ASCII field at `688` `[RE]` | `PatientID` |
| Sex | BE uint16 at `1604` `[RE]` (1=Male; **2=Female assumed**, unverified) | `administrativeGenderCode` |
| Birth date | BE uint16 year/month/day at `1610`/`1612`/`1614` `[RE]` | `birthTime` (YYYYMMDD) |

All demographic reads (`fillDemographics` parser.go) are printable/range-checked; a mismatch yields an empty field, so a firmware whose layout differs simply omits the value rather than emitting garbage. Missing fields can still be supplied via `--metadata-json` injection.

### Measurement block `[RE]`

Located by a run of `0xFF` padding followed by a **physiologic plausibility gate**
(`findMeasurements` parser.go:87). Fields are BE uint16 from the block start `b`:

| Offset | Field | Unit |
| ------ | ----- | ---- |
| `b+0`  | heart rate | bpm |
| `b+4`  | PR interval | ms |
| `b+6`  | QRS duration | ms |
| `b+8`  | QT interval | ms |
| `b+10` | QTc interval | ms |
| `b+14` | QRS axis (signed) | deg |

The block sits at a fixed offset across the reference set; the `0xFF` + gate
locator survives small header variations. P/T axes and amplitude fields
(SV1/RV5) live elsewhere and are **not yet mapped**.

## 4. Signal (waveforms)

The rhythm data is **one continuous Huffman bitstream** for all leads:

- **Bit order**: big-endian 16-bit words, read **MSB-first** (`bitReader`, decoder.go).
- **Huffman tree** `[RE]`: a static 26-node tree, `huffTree` decoder.go:18, root =
  node 13 (`huffRoot` decoder.go:26). Nodes 0–12 are leaves, 13–25 internal, a
  negative child is the end marker.
- **Leaf → delta**: `node 0..10 → delta = node − 5`; `node 11 → 8-bit signed
  escape`; `node 12 → 16-bit signed escape`.
- **Reconstruction**: 2nd-order predictor `x[n] = 2·x[n-1] − x[n-2] + delta`,
  seeded `x[-1]=x[-2]=0`.
- **Lead layout**: the 8 leads are decoded back to back (5000 samples each) in one
  pass — the predictor state **carries from one lead into the next** and is *not*
  reset per lead. Decoding leads independently produces a wrong baseline.

> Note: `0xAA` bytes dominate the stream because delta-0 has the 2-bit code `10`;
> a baseline run is `10 10 10… = 0xAA`. It is Huffman padding, not RLE.

Derived leads (`DeriveLeads` leads.go:10): `III = II − I`, `aVR = −(I+II)/2`,
`aVL = (2I−II)/2`, `aVF = (2II−I)/2`.

## 5. Mapping to targets

| Target | Builder | Notes |
| ------ | ------- | ----- |
| **FDA aECG** | `buildAECG` converter.go:61 | rhythm series (12 leads), scale = AVM/1000 µV/digit; measurements + statements as annotations (`addAnnotations` converter.go:157) |
| **DICOM** | `BuildDICOM` (fukuda-to-dicom/builder.go) | 12-lead ECG Waveform Storage `1.2.840.10008.5.1.4.1.1.9.1.1`; measurements as a LOINC `WaveformAnnotationSequence` |
| **PDF** | `buildReport` (cmd/fukuda-to-pdf) | rendered through the shared `ecgpdf` package |

Interpretive statements resolve through the embedded **Fukuda INTER12L**
catalogue (147 codes, EN/FR) — `statementText` lang.go:46, data in
`fukuda-to-fda/langdata/`. Select language with `-l/--lang`.

## 6. Known limits & pitfalls

- Offsets and the Huffman tree are `[RE]`; a firmware/format variant can shift
  them. The `0xFF`-run + plausibility gate is the most robust locator.
- P-wave / T-wave axes and amplitude measurements (SV1, RV5, R+S) are present in
  the header but **not yet mapped**.
- Demographic offsets (name, ID, sex, birth date) are fixed and `[RE]`; they
  hold across the reference set but can shift on another firmware. Reads are
  validated, and any field can be overridden via `--metadata-json`.
- Sex code `2 = Female` is **assumed** by convention: every reference recording
  is Male (`1`), so only `1 = Male` is confirmed. Recheck if a female file exists.
- Interpretive statements are wired but untested on a file that actually carries
  a section-8 code (the reference set has none).

## 7. How to verify / debug

```bash
# metadata + measurements only (no waveform)
fukuda-to-fda -i recording.ECG --metadata-json

# FDA aECG XML
fukuda-to-fda -i recording.ECG -o out.xml

# DICOM (stdin must be closed/redirected: metadata injection reads stdin)
fukuda-to-dicom -i recording.ECG -o out.dcm < /dev/null

# PDF report
fukuda-to-pdf -i recording.ECG -o report.pdf
```

Decoding is validated **byte-exact** (all leads, every sample) against the paired
reference (MFER) export. To re-validate locally, decode a `.ECG` and compare its
per-lead samples to the matching `.mwf`.
