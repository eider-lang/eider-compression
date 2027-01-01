# Changelog

## 0.14.0

For Eider 0.14: the version and the `eider` series move to 0.14 with the toolchain, and the sources use `private` and `internal` in place of `pub`.
What you can use is the same as in 0.13.

## 0.13.0

For Eider 0.13: the version and the `eider` series move to 0.13 with the toolchain; no source changes.

## 0.12.0

- For Eider 0.12: goes with the typed errors of its standard library (`stream.Error` is `ioerror.Error` there).

## 0.11.1

- **New address: `https://github.com/eider-lang/eider-compression.git`** (it was under `klxdev`; eider-lang#314). A package is known by its address, so change
  every Eider library in your `eider.toml` together, each with `version = "0.11.1"` or later. A project that keeps the old addresses
  stays on 0.11.0, which still works. Nothing else changes.

## 0.11.0

For Eider 0.11: the version and the `eider` series move to 0.11 with the toolchain; no source changes.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

For Eider 0.9: the version and the `eider` series move to 0.9 with the toolchain; no source changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.1

For Eider 0.7.10. No library change. The tests skip their ThreadSanitizer runs when TSan cannot follow `longjmp` (glibc 2.4x), as they do for a missing runtime; the 0.7.0 section of this file is corrected.

## 0.7.0

First version (Eider 0.7.3, klxdev/eider-lang #37).

- deflate, zlib and gzip: decode and encode (levels 1..9), streaming and whole-buffer,
  CRC-32 and Adler-32, multi-member gzip, preset dictionaries on decode, sync flush.
- zstd: decode (all block types, Huffman and FSE, repeat offsets, skippable and multiple frames,
  XXH64 content checksum); encode at levels 0..3 (raw/RLE blocks, hash-chain matches with
  predefined FSE tables, raw literals). Not done: dictionaries, Huffman literal coding, levels
  above 3.
- `compression.Limits`: maximum output, maximum ratio, zstd window, gzip header size. Strict
  `Result` errors with a kind and an input offset; hostile input never traps.
- `compression.codec`: format by Content-Encoding name, auto-detection, `negotiate` for
  Accept-Encoding. `compression.streams`: `std.stream` Reader and Writer adapters.
- Tests: upstream-tool vectors, 2500 round trips, hostile and truncated inputs, a fuzzer, a
  concurrency test, TSan and ASan+UBSan runs, interop with gzip(1), Python zlib and libzstd.
