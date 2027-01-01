# `vobsub_pgs` — Pure Blood Zero-Alloc DVD VobSub (`.idx`/`.sub`) & Blu-ray PGS (`.sup`) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/vobsub-pgs/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/vobsub-pgs/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/vobsub-pgs@v0.1.0 --name vobsub_pgs`
> **Docs & Benchmarks:** [blood-libs.github.io/vobsub-pgs/](https://blood-libs.github.io/vobsub-pgs/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 2.240 ms | 3.055 ms | **Blood 1.36× faster** |
| WASM32 `Oz` gz | 5.9 KiB | 31.3 KiB | -81% |
| Native ELF / RSS | 161.3 KiB / 1880 KiB | 526.0 KiB / 2408 KiB | -69% ELF |
| LLVM Tests | 32/32 passed (1.17s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for **DVD VobSub (`.idx` + `.sub`)** and **Blu-ray
Presentation Graphic Stream (PGS / `.sup`)** bitmap subtitle streams in pure **Blood `v0.0.26`**,
inspired by `emk/subtitles-rs` (`vobsub 0.2.3`) and the BD-ROM Part 3-1 HDMV PGS specification.

Supported features:

- **DVD VobSub `.idx` Text Index (`idx.blood`):**
  - Full directive support: `size`, `org`, `scale`, `alpha`, `smooth`/`smoothing`, `fadein/out`,
    `align`, `time offset`, `forced subs`, `palette` (16 × 24-bit RGB hex + BT.601 YCbCr <-> RGB),
    `custom colors`, `langidx`, `id: <lang>, index: <n>`, `alt:`, cumulative `delay:`, and
    `timestamp: [+-]HH:MM:SS:mmm, filepos: XXXXXXXXX`.
  - Zero-allocation `@derive(Copy)` `parse_idx_header` and `IdxEntryIter` (`@budget(max_heap_allocs: 0)`),
    owned `IdxIndex` (`parse_idx` / `parse_idx_str`), and canonical v7 `IdxWriter`.
- **MPEG-2 Program Stream & PES Private Stream 1 Demuxer (`mpeg_ps.blood`):**
  - Zero-allocation `@derive(Copy)` `PsPesIter` decoding `0x00 0x00 0x01 0xBA` Pack Headers
    (33-bit SCR + 9-bit extension, mux rate, stuffing) and `0x00 0x00 0x01 0xBD` Private Stream 1
    PES packets (33-bit PTS/DTS, `substream_id`), with O(1) skipping of `0xBE` DVD padding streams
    and `0xBB` system headers.
- **DVD SPU Packet Reassembler & Full `DCSQ` Control Parser (`spu.blood`):**
  - Zero-copy single-PES fast path and zero-heap-allocation multi-PES reassembly into caller scratch
    (`SpuStreamIter.next_into`).
  - Complete `DCSQ` command coverage: `FSTA_DSP` (`0x00`), `STA_DSP` (`0x01`), `STP_DSP` (`0x02`),
    `SET_COLOR` (`0x03`), `SET_CONTR` (`0x04`), `SET_DAREA` (`0x05`), `SET_DSPXA` (`0x06`),
    `CHG_COLCON` (`0x07`), and `CMD_END` (`0xFF`), with strict loop/backward-offset cycle rejection.
- **DVD SPU 2-bit Interlaced RLE Codec & `VobSubWriter` (`rle.blood`, `vobsub_writer.blood`):**
  - 16-bit big-endian prefix fast-path nibble decoder handling all 5 RLE token widths (`1..3`,
    `4..15`, `16..63`, `1..255`, run-to-EOL `0x000x`), interlaced top/bottom fields, and EOL byte
    alignment directly into caller `[u8]` (`decode_spu_into`) or RGBA32 `[u8]` (`decode_spu_rgba_into`)
    with **0 heap allocations**.
  - Canonical `VobSubWriter` emitting synchronized `.idx` + `.sub` pairs (including multi-PES
    fragmentation and optional 2048-byte DVD sector padding) 100% readable by `vobsub 0.2.3`.
- **Blu-ray PGS (`.sup`) Binary Codec & `PgsWriter` (`pgs.blood`):**
  - Zero-allocation `@derive(Copy)` `PgsSegmentIter` and `DisplaySetIter` over `"PG"` segments:
    `PDS` (`0x14`, YCrCbA -> RGBA BT.709/BT.601), `ODS` (`0x15`, single & multi-fragment
    `First`/`Intermediate`/`Last`/`FirstAndLast`), `PCS` (`0x16`, `Normal`/`AcquisitionPoint`/
    `EpochStart`, cropped & forced `CompositionObject`s), `WDS` (`0x17`), and `END` (`0x80`).
  - Streaming zero-allocation `PgsRleDecoder` state machine handling all 6 PGS 8-bit RLE opcodes
    even when escape codes split across ODS fragment boundaries (`decode_pgs_rle_into`,
    `decode_pgs_rle_rgba_into`, `PgsDisplaySet.decode_object_into`).
  - Canonical `PgsWriter` with 8-bit PGS RLE encoder and automatic multi-fragment ODS emission.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation reads & decodes:** `IdxEntryIter`, `PsPesIter`, `SpuStreamIter`,
  `decode_spu_into`, `decode_spu_rgba_into`, `PgsSegmentIter`, `DisplaySetIter`, `decode_pgs_rle_into`,
  and `decode_pgs_rle_rgba_into` all execute with **0 heap allocations** — proven by
  `@budget(max_heap_allocs: 0)` unit tests and across the full 192.00 KiB / 48-subtitle / 1.74M-pixel
  benchmark fixture in the Blood BIR VM.
- **Overflow-safe & fuzz-hardened:** Checked `u64` arithmetic, strict `DCSQ` cycle guards, and
  fuzz-tested parsers guarantee zero traps on arbitrary or corrupted bytes.

## Installation

Add `vobsub_pgs` to your `package.blood`:

```blood
Package {
    name: "my_media_pipeline"
    src: "."
    deps: [
        Dep { name: "vobsub_pgs", git: "https://github.com/Blood-Libs/vobsub-pgs", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc DVD VobSub `.sub` Streaming & Decoding

```blood
let reassembly: [u8; 16384] = [0u8; 16384]
let pixels: [u8; 65536] = [0u8; 65536]
let it: vobsub_pgs.SpuStreamIter = vobsub_pgs.SpuStreamIter.new(sub_bytes)
loop {
    let .Some(pkt) = it.next_into(mut reassembly)? else { break }
    let npix: u64 = vobsub_pgs.decode_spu_stream_into(pkt, sub_bytes, reassembly, mut pixels)?
    let start_ms: u64 = pkt.start_time_vobsub_ms()
    let _ = (start_ms, npix, pkt.coords.width(), pkt.coords.height())
}
```

### Zero-Alloc Blu-ray PGS `.sup` Display Set Decoding

```blood
let pal: [vobsub_pgs.Rgba; 256] = [vobsub_pgs.Rgba.transparent(); 256]
let out_rgba: [u8; 262144] = [0u8; 262144]
let dsi: vobsub_pgs.DisplaySetIter = vobsub_pgs.DisplaySetIter.new(sup_bytes)
loop {
    let .Some(ds) = dsi.next()? else { break }
    let pcs: vobsub_pgs.PgsPcs = ds.pcs(sup_bytes)?
    let mat: vobsub_pgs.ColorMatrix = vobsub_pgs.ColorMatrix.for_video_height(pcs.video_height)
    let _ = ds.apply_palette(sup_bytes, pcs.palette_id, mat, mut pal)?
    let oit: vobsub_pgs.PgsCompObjectIter = pcs.objects(sup_bytes)
    loop {
        let .Some(obj) = oit.next()? else { break }
        let (w, h) = ds.decode_object_rgba_into(sup_bytes, obj.object_id, pal, mut out_rgba)?
        let _ = (w, h, obj.x, obj.y, obj.forced)
    }
}
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `SubtitleError`, `Rgb`/`Rgba`/`YCbCr`/`YCrCbA` BT.601 & BT.709 color math, `Coordinates`, checked `u64` math, magic probes |
| `idx.blood` | Zero-alloc `parse_idx_header` & `IdxEntryIter`, owned `IdxIndex`/`IdxTrack`, and canonical v7 `IdxWriter` |
| `mpeg_ps.blood` | Zero-alloc MPEG-2 PS (`0xBA`) & Private Stream 1 PES (`0xBD`) demuxer (`PsPesIter`), 33-bit clock codecs, and PS/PES writers |
| `spu.blood` | Zero-alloc DVD SPU `DCSQ` parser (`0x00`..`0x07`, `0xFF`), multi-PES `SpuStreamIter`, timing helpers, and `demux_vobsub` |
| `rle.blood` | Zero-alloc 16-bit prefix fast-path DVD SPU 2-bit interlaced RLE decoder (`decode_spu_into`, `decode_spu_rgba_into`) and encoder |
| `vobsub_writer.blood` | Canonical `VobSubWriter` emitting paired `.idx` + `.sub` streams (single- and multi-PES, optional 2048-byte DVD sectors) |
| `pgs.blood` | Zero-alloc Blu-ray PGS `.sup` parser (`PgsSegmentIter`, `DisplaySetIter`, `PDS`/`ODS`/`PCS`/`WDS`/`END`), streaming 8-bit RLE (`PgsRleDecoder`), and `PgsWriter` |
| `vobsub_tests.blood` | Unit tests covering `.idx`, MPEG-2 PS/PES, `DCSQ`, 2-bit RLE, color conversions, and `VobSubWriter` round-trips (including upstream vectors) |
| `pgs_tests.blood` | Unit tests covering all 5 PGS segments, BT.601/BT.709 matrices, 8-bit RLE, single-byte ODS fragmentation, and error validation |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs across VobSub & PGS, `std.Tape` property round-trips, and zero-trap fuzzing |

## Feature Parity vs Upstream (`emk/subtitles-rs` `vobsub 0.2.3`)

| Feature | Status | Notes |
|---|---|---|
| `.idx` Global Directives (`size`, `org`, `scale`, `alpha`, `smooth`, `fadein/out`, `align`, `time offset`, `forced subs`, `palette`, `custom colors`, `langidx`) | Beyond upstream | `vobsub 0.2.3` parses only `palette:` and reads from disk; `vobsub_pgs` parses all directives in memory with zero allocations |
| `.idx` Multi-Track `id:`, `alt:`, Cumulative `delay:`, `timestamp`/`filepos` | Beyond upstream | Zero-alloc `IdxEntryIter` + owned `IdxIndex` + `IdxWriter` |
| MPEG-2 PS (`0xBA`) + PES Private Stream 1 (`0xBD`, 33-bit PTS/DTS) | Full | Zero-alloc `PsPesIter` with O(1) `0xBE` padding & `0xBB` system header skipping |
| DVD SPU `DCSQ` (`0x00`..`0x06`, `0xFF`) + `CHG_COLCON` (`0x07`) | Beyond upstream | Full cycle/bounds validation; skips `CHG_COLCON` by declared length instead of stopping at `0xFF` |
| DVD SPU 2-bit Interlaced RLE (Indexed & Direct RGBA32) | Full | 16-bit prefix fast-path decoder with 0 heap allocations + canonical encoder |
| VobSub `.idx` + `.sub` Writer (`VobSubWriter`) | Beyond upstream | Not present in `vobsub 0.2.3`; emits streams 100% readable by `vobsub 0.2.3` |
| Blu-ray PGS (`.sup`) Codec + `DisplaySetIter` + `PgsWriter` | Beyond upstream | Complete BD-ROM HDMV PGS support (`PDS`/`ODS`/`PCS`/`WDS`/`END`, 8-bit RLE, multi-fragment ODS, BT.709/BT.601) |

## Known Limitations
- `CHG_COLCON` (`0x07`) per-region mid-frame palette/contrast overrides are validated and skipped cleanly during `DCSQ` parsing rather than applied per-scanline during RGBA rendering.
- Text subtitle formats (WebVTT / SRT / ASS) are out of scope (bitmap subtitle codecs only).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `vobsub` 0.2.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`1973270204901603303`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 196-vobsub-pgs Benchmark Workload (DVD VobSub `.sub` MPEG-2 PS / DVD SPU 2-bit RLE Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 2.240 ms/call | 3.055 ms/call | **Blood 1.36× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2408 KiB | -22% |
| **Native ELF binary** (stripped release) | 161.3 KiB | 526.0 KiB | -69% |
| **Release build time** (cold) | 2.3s | 10.7s | 4.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 2.481 ms/call | 3.311 ms/call | **Blood 1.33× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 25.6 KiB / **10.6 KiB** | 81.5 KiB / 32.3 KiB | -67% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 11.6 KiB / **5.9 KiB** | 73.7 KiB / 31.3 KiB | -81% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (1.17s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.36× faster natively** (`2.240 ms` vs `3.055 ms`) and **Blood is 1.33× faster in WASM32** (-81% `Oz` gz), with `0 unsafe`, `caps: []`, -69% native ELF, and -22% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions and specifications.
