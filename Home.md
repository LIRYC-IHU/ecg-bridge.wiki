# ECG Conversion Wiki

Reference documentation for the ECG format conversions implemented in
`converter-fda`. Each page describes **one source format**: its binary/XML
structure, how the parser/decoder interprets it, and how it is mapped to the
targets (FDA HL7 v3 aECG, DICOM, PDF).

> Goal: let someone else **understand, fix, or extend** a conversion without
> reverse-engineering the code from scratch. Passages derived from
> reverse-engineering (binary offsets, compression tables) are flagged
> explicitly because they are the most fragile parts.

## Conventions

- Code references use the `file.go:line` form (clickable).
- `[RE]` marks a value/structure obtained by **reverse-engineering** (no public
  spec) — recheck these first when a file fails to decode.
- All internal amplitudes are in **µV** unless stated otherwise.

## General architecture

Most vendor formats converge to **FDA aECG** first, then a single shared engine
produces the DICOM or PDF:

```
Vendor format ──► FDA HL7 v3 aECG ──► DICOM
                                  └──► PDF (ecgpdf + fdapdf)
```

Nihon Kohden is the exception: it keeps a **direct path** to DICOM and PDF to
preserve fields the FDA format does not carry (RV5/SV1 amplitudes, medications,
clinical history, …).

## Documented formats

| Source format | Page | Targets | Status |
| ------------- | ---- | ------- | ------ |
| Nihon Kohden `.DAT` (PEC) | [Nihon Kohden](nihon-kohden) | FDA, DICOM, PDF | ✅ Written |
| Philips SierraECG XML | [Philips SierraECG XML](philips-sierraECG-xml) | FDA, DICOM, PDF | ✅ Written |
| Mindray BeneHeart `.PAT` | [Mindray](mindray) | FDA, DICOM, PDF | ✅ Written |
| GE MUSE XML | [Muse](muse) | FDA, DICOM, PDF | ✅ Written|
| Fukuda `.ECG` | [Fukuda](fukuda) | FDA, DICOM, PDF | ✅ Written |

## Template for a new page

When documenting a new format, follow this outline:

1. **Format identity** — vendor, extension, encoding, where it is found.
2. **Container structure** — sections/blocks and how they are located.
3. **Metadata** — field → offset → type → destination table.
4. **Signal (waveforms)** — encoding, compression, lead derivation.
5. **Mapping to targets** — FDA / DICOM / PDF.
6. **Known limits & pitfalls** — unsupported cases, fragile offsets.
7. **How to verify / debug** — sample files, commands.
