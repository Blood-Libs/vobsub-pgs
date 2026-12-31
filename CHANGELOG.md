# Changelog

All notable changes to `vobsub_pgs` (`Blood-Libs/vobsub-pgs`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Geometry & Color Math (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `SubtitleError` covering `.idx`, MPEG-2 PS/PES,
    DVD SPU `DCSQ`, DVD/PGS RLE, Blu-ray PGS `.sup`, and writer errors.
  - Exact integer-scaled ITU-R BT.601 & BT.709 YCbCr / YCrCbA <-> RGB / RGBA conversions,
    DVD SPU `Coordinates`, checked `u64` math, and zero-alloc format probes (`is_idx_bytes`,
    `is_sub_bytes`, `is_pgs_bytes`).
- **DVD VobSub `.idx` Parser & Writer (`idx.blood`):**
  - Complete v7 `.idx` directive parser (`size`, `org`, `scale`, `alpha`, `smooth`/`smoothing`,
    `fadein/out`, `align`, `time offset`, `forced subs`, 16-color `palette`, `custom colors`,
    `langidx`, `id`/`index`, `alt`, cumulative `delay`, `timestamp`/`filepos`).
  - Zero-allocation `parse_idx_header` & `IdxEntryIter`, owned `IdxIndex`, and canonical `IdxWriter`.
- **MPEG-2 Program Stream & PES Private Stream 1 (`mpeg_ps.blood`):**
  - Zero-allocation `PsPesIter` with 33-bit SCR/PTS/DTS marker verification, O(1) `0xBE` padding
    and `0xBB` system header skipping, plus PS/PES wire emitters.
- **DVD SPU & 2-bit Interlaced RLE (`spu.blood`, `rle.blood`, `vobsub_writer.blood`):**
  - Full `DCSQ` parser (`0x00`..`0x07`, `0xFF`) with backward-offset/cycle protection.
  - Zero-copy single-PES / zero-alloc multi-PES `SpuStreamIter`, 16-bit prefix fast-path DVD RLE
    decoders (`decode_spu_into`, `decode_spu_rgba_into`), canonical interlaced RLE encoder, and
    `VobSubWriter` emitting `.idx` + `.sub` pairs compatible with upstream `vobsub 0.2.3`.
- **Blu-ray PGS `.sup` Codec & Writer (`pgs.blood`):**
  - Zero-allocation `PgsSegmentIter`, typed `PDS`/`ODS`/`PCS`/`WDS`/`END` parsers, `DisplaySetIter`,
    streaming multi-fragment `PgsRleDecoder` (`decode_pgs_rle_into`, `decode_pgs_rle_rgba_into`),
    and canonical `PgsWriter` with 8-bit RLE encoder and automatic ODS fragmentation.
- **Verification Suite (`vobsub_tests.blood`, `pgs_tests.blood`, `property_tests.blood`):**
  - 32 tests including upstream `emk/subtitles-rs` vectors, `@budget(max_heap_allocs: 0)` proofs
    across all zero-alloc iterators and RLE decoders, `std.Tape` property round-trips, and
    zero-trap fuzzing on arbitrary and mutated streams.
