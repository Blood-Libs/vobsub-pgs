# NOTICE

`vobsub_pgs` (`Blood-Libs/vobsub-pgs`) is an independent, clean-room pure Blood
implementation of DVD VobSub (`.idx` + `.sub` MPEG-2 Program Stream / DVD SPU) and
Blu-ray Presentation Graphic Stream (PGS / `.sup`) bitmap subtitle codecs, featuring
zero-allocation streaming demuxers, zero-allocation RLE decoders (indexed and RGBA32),
BT.601 / BT.709 color conversions, and canonical `.idx` / `.sub` / `.sup` writers.

## Upstream Reference Studied

- **Project:** `emk/subtitles-rs` (crate `vobsub` `0.2.3`)
  - **Repository:** <https://github.com/emk/subtitles-rs>
  - **Commit SHA studied:** `5d02b526f1a7f49cdd4190e32c024247da107d42` (2024-05-29) and published crates.io archive `vobsub 0.2.3`
  - **Original Author:** Eric Kidd (`<git@randomhacks.net>`)
  - **Original License:** `CC0-1.0` (published crate `vobsub 0.2.3` on crates.io; upstream repository later relicensed under `Apache-2.0`, preserving the `CC0-1.0` notice for earlier versions)

## Specifications Implemented

- **ISO/IEC 13818-1 (MPEG-2 Systems):**
  - Program Stream Pack Header (`0x00 0x00 0x01 0xBA`, 33-bit SCR + 9-bit extension, mux rate, stuffing)
  - System Header (`0x00 0x00 0x01 0xBB`) & Padding Stream (`0x00 0x00 0x01 0xBE`)
  - Private Stream 1 PES (`0x00 0x00 0x01 0xBD`, 33-bit PTS/DTS, DVD SPU sub-stream ID `0x20..=0x3F`)
- **DVD-Video Sub-Picture Unit (SPU) & VobSub v7 `.idx` Format:**
  - `.idx` text index directives (`size`, `org`, `scale`, `alpha`, `smooth`/`smoothing`, `fadein/out`,
    `align`, `time offset`, `forced subs`, `palette`, `custom colors`, `langidx`, `id`/`index`, `alt`,
    `delay`, `timestamp`/`filepos`)
  - SPU Display Control Sequence Table (`DCSQ`): `FSTA_DSP` (`0x00`), `STA_DSP` (`0x01`), `STP_DSP` (`0x02`),
    `SET_COLOR` (`0x03`), `SET_CONTR` (`0x04`), `SET_DAREA` (`0x05`), `SET_DSPXA` (`0x06`),
    `CHG_COLCON` (`0x07`), `CMD_END` (`0xFF`)
  - Interlaced 2-bit nibble-stream RLE (1/2/3/4-nibble runs, run-to-end-of-line `0x000x`, byte alignment)
- **Blu-ray Disc (BD-ROM Part 3-1, Section 9.14) HDMV Presentation Graphic Stream (PGS / `.sup`):**
  - `"PG"` segment framing (32-bit 90 kHz PTS/DTS), `PDS` (`0x14`), `ODS` (`0x15`, single & multi-fragment),
    `PCS` (`0x16`, Normal/AcquisitionPoint/EpochStart, cropped & forced objects), `WDS` (`0x17`), `END` (`0x80`)
  - PGS 8-bit RLE compression/decompression and ITU-R BT.709 / BT.601 YCrCbA <-> RGBA color conversion

This repository contains no code or binary fixtures copied from any upstream repository; all
Blood source files are original clean-room implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
