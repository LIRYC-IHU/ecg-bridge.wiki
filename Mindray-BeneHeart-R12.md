# Mindray BeneHeart R12 `.PAT`

Proprietary binary format of **Mindray BeneHeart R12** electrocardiographs.
A flat **big-endian** binary identified by a 5-byte magic — there are **no typed
sections** (unlike NK PEC) and **no compression** (unlike Philips XLI): every
field, and every one of the 12 lead blocks, sits at a **fixed absolute offset**.

- **Code**: `mindray-to-fda/` (`parser.go`, `types.go`, `converter.go`) is the
  source of truth; `mindray-to-dicom/` reuses `ParseFile`.
- **Targets**: FDA aECG XML (`mindray-to-fda`), DICOM (`mindray-to-dicom`),
  PDF via wrapper Mindray → FDA → PDF (`mindray-to-pdf`).
- **Samples**: ⚠️ **none in the repo** — no `.PAT` file is committed, so changes
  cannot be regression-tested locally without sourcing a real file.

> ⚠️ **This is the most fragile converter of the three.** *Every* offset is
> hard-coded `[RE]` from a handful of real files, **including the start of each
> lead block**. A different firmware/sample length will shift everything. When a
> file misbehaves, suspect the offsets first.

---

## 1. Pipeline overview

```
Mindray .PAT (flat binary)
   │  ParseFile()                  parser.go:12
   │   ├─ matchMagic()  EB EC 12 34 20      parser.go:10
   │   ├─ size guard   len ≥ 0xAF21         parser.go:13
   │   ├─ parsePatient / parseDevice / parseRecord / parseObservations
   │   └─ parseLeads()  12 fixed offsets    parser.go:163
   ▼
MindrayData{ Patient, Device, Record, Measurement, Leads }
   │  buildAECG()  /  BuildDICOM()
   ▼
FDA aECG XML   or   DICOM ECG
```

`ParseFile(dat)` (`parser.go:12`) is the single entry point; both converters call
it then build their target. Everything is read directly off `dat` by offset — no
intermediate section map.

---

## 2. Container structure

There is no header table. Two sanity checks gate parsing:

1. **Magic** (`matchMagic` `parser.go:29`): the file must start with
   `EB EC 12 34 20` (`magic` `parser.go:10`).
2. **Minimum size** (`parser.go:13`): `len(dat) ≥ 0xAF21` — i.e. at least up to
   the start of lead I. Smaller → error.

All integers are **big-endian**. Strings are NUL-terminated/padded ASCII read by
`readNullStr(dat, offset, maxLen)` (`parser.go:214`).

---

## 3. Metadata  `[RE]` (all offsets hard-coded)

### 3.1 Patient (`parsePatient` `parser.go:41`)

| Field | Offset | Size / read | Notes |
| --- | --- | --- | --- |
| `Name` | 0x277 | 48, `readNullStr` | |
| `PatientID` | 0x24d | 20, `readNullStr` | |
| `Gender` | 0x2A9 | 1 byte | `1→M`, `2→F`, else `UN` |
| `Paced` | 0x2A5 | bit 0 | `(byte & 0x01) != 0` |
| `Location` | 0x2bf | 40, `readNullStr` | |
| `StartTime` | 0x50 | u32 BE Unix epoch | UTC |
| `EndTime` | 0x1c | u32 BE Unix epoch | UTC |

> No **birth date** field exists in `.PAT` → `BirthTime` is always nil in output
> (`converter.go:77`).

### 3.2 Device (`parseDevice` `parser.go:77`)

| Field | Source |
| --- | --- |
| `ModelName` | hard-coded `"BeneHeart R12"` |
| `Manufacturer` | hard-coded Shenzhen Mindray copyright string |
| `SoftwareName` | 0x6c, 16 bytes |
| `SerialNumber` | 0x7c, 20 bytes |

### 3.3 Recording params (`parseRecord` `parser.go:128`)

| Field | Source | Notes |
| --- | --- | --- |
| `SampleRate` | u16 BE at **0xac58 + 26** | from the lead-info block; **default 1000** if 0 |
| `Scale` | constant `1.0` | data is **already in µV** — no scaling needed |

The lead-info block at 0xac58 is documented as 60-byte records:
`16(name) + 10(pad) + 2(sampling rate BE) + 4(scale) + 16 + 12` (`parser.go:132-135`).

### 3.4 Measurements (`parseObservations` `parser.go:89`)  `[RE]`

Observation table starts at **0x350** (`observationOffset`). Values are signed
`int32` BE. Layout is `[none(4)]` then repeating `[units(4)][value(4)]` pairs:

| Measurement | Offset (within 0x350) | Sentinel |
| --- | --- | --- |
| Heart rate | 8 | |
| PR interval | 16 | |
| QRS duration | 24 | |
| QT interval | 32 | |
| QTc interval | 40 | |
| P axis | 64 | `-100` = unset |
| QRS axis | 72 | `-100` = unset |
| T axis | 80 | `-100` = unset |

---

## 4. Waveform decoding (`parseLeads` / `decodeLead` `parser.go:163`)  `[RE]`

### 4.1 Lead blocks at fixed offsets

All **12 leads are stored explicitly** (no derivation), each at its own absolute
offset (`leadDefs` `parser.go:148`):

| Lead | Offset | | Lead | Offset |
| --- | --- | --- | --- | --- |
| I   | 0xaf21  | | aVF | 0x3bc61 |
| II  | 0x14b61 | | V1  | 0x458a1 |
| III | 0x1e7a1 | | V2  | 0x4f4e1 |
| aVR | 0x283e1 | | V3  | 0x59121 |
| aVL | 0x32021 | | V4  | 0x62d61 |
|     |         | | V5  | 0x6c9a1 |
|     |         | | V6  | 0x765e1 |

> The stride between consecutive leads is constant: `0x9C40 = 40000 bytes =
> 10000 samples × 4 bytes`. So each block is a fixed 10000-sample slot.

> ✅ **Difference vs NK/Philips**: Mindray stores **III, aVR, aVL, aVF directly**
> — no Einthoven/Goldberger derivation and no residual recombination. `buildLeadMap`
> (`converter.go:155`) just maps names to lead codes.

### 4.2 Per-sample encoding (`decodeLead` `parser.go:180`)

Each sample is **4 bytes**: `[s0, s1, value_raw, skip]`. Only `s1` and `value_raw`
are used; `s0` only matters for the terminator, `skip` is ignored.

```
s1 == 0x80  → value =  value_raw          (positive)
s1 == 0x7F  → value =  value_raw - 256     (negative)
s1 == 0x7E  → value =  value_raw - 512     (deeply negative)
default     → value =  value_raw           (treated as positive)

terminator: s0 == 0xFF  &&  s1 == 0xFF     → stop
```

Capped at `maxSamples = 10000` (`parser.go:181`). Values stay in **µV** (`Scale`
is 1.0), so they pass straight through to the target via `AddRhythmSeries`
(`converter.go:93`, baseline 0, scale 1.0).

> 🐞 **Known gap**: the decoder only handles `s1` down to `0x7E` (−512). A more
> negative sample (`s1 == 0x7D`, i.e. `value_raw − 768`) would fall into the
> `default` branch and be **mis-decoded as positive**. If a real file ever uses
> that range, this needs extending. The `s0` byte's role beyond the terminator is
> also undocumented `[RE]`.

---

## 5. Mapping to targets

### 5.1 FDA aECG XML (`mindray-to-fda/converter.go`)

`buildAECG` (`converter.go:48`):

- **Root ID** = `"755.<serial-digits>.<dt>"` (`buildRootID` `converter.go:167`);
  serial stripped to digits, falls back to a UUID if empty.
- `effectiveTime` from `StartTime`/`EndTime`.
- Subject/demographics (name, ID, sex); **no birth date**; `SetPaced(true)` when
  the paced flag is set.
- Single **rhythm series** (`AddRhythmSeries`, scale 1.0) with the 12 leads +
  device author (BeneHeart R12, serial, software).
- **Annotations** (`addAnnotations` `converter.go:191`): HR, PR, QRS, QT, QTc, and
  P/QRS/T axes (only when not the `-100` sentinel).
- No derived/representative-beat series.
- Strict `Validate` before marshalling.

### 5.2 DICOM (`mindray-to-dicom/converter.go`)

`ParseFile` → `BuildDICOM` (`builder.go`) → `dicomconf.Finalize`
(`converter.go:23-50`). Accepts `anonymize` + `meta`.

### 5.3 PDF (`mindray-to-pdf`)

Wrapper: Mindray → FDA → shared `ecgpdf`/`fdapdf` renderer (no direct path).

### 5.4 Cross-cutting options

- **Anonymization** (`Anonymize` `types.go:30`): blanks name + ID only (no birth
  date). Sex, location, dates, measurements kept.
- **Metadata injection** (`ApplyMetadata` `types.go:37`): overrides ID, name,
  gender, start datetime.

---

## 6. Known limits & pitfalls

| Topic | Status | Detail |
| --- | --- | --- |
| All offsets fixed | ⚠️ very fragile | every field + every lead block is a hard-coded offset `[RE]` (§3, §4.1); firmware/length changes break it. |
| No sample file | ⚠️ untestable locally | no `.PAT` committed — can't regression-test the decoder in-repo. |
| Sample value range | 🐞 partial | only −512 … +255 handled; `s1 == 0x7D` mis-decodes (§4.2). |
| Sample cap | fixed 10000 | `maxSamples` (`parser.go:181`). |
| Axis sentinel | ✅ handled | `-100` = unset (§3.4). |
| Birth date | n/a | not present in the format. |

---

## 7. Verify / debug

```bash
# Build
make            # or: go build ./...

# Convert (you must provide your own .PAT — none is committed)
go run ./cmd/mindray-to-fda   -i your.PAT -o /tmp/out.xml
go run ./cmd/mindray-to-dicom -i your.PAT -o /tmp/out.dcm
go run ./cmd/mindray-to-pdf   -i your.PAT -o /tmp/out.pdf
```

### Symptoms → likely cause

| Symptom | Lead |
| --- | --- |
| `invalid magic` | not a `.PAT` file / wrong vendor (§2) |
| `file too small` | truncated, or a variant shorter than 0xAF21 (§2) |
| All/some leads zero or garbage | lead offsets shifted for this firmware (§4.1) |
| Spikes / inverted samples | value in the unhandled `s1 == 0x7D` range (§4.2) |
| Wrong time scale | `SampleRate` offset 0xac58+26 wrong → fell back to 1000 (§3.3) |
| Patient fields shifted/empty | metadata offsets unfit for this firmware (§3) |
