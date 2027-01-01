# `orc_columnar` — Pure Blood Zero-Alloc Apache ORC v0/v1 Columnar File Format Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/orc-columnar/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/orc-columnar/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/orc-columnar@v0.1.0 --name orc_columnar`
> **Docs & Benchmarks:** [blood-libs.github.io/orc-columnar/](https://blood-libs.github.io/orc-columnar/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.729 ms | 1.065 ms | **Blood 1.46× faster** |
| WASM32 `Oz` gz | 13.5 KiB | 762.6 KiB | -98% |
| Native ELF / RSS | 182.0 KiB / 2148 KiB | 7636.5 KiB / 6576 KiB | -98% ELF |
| LLVM Tests | 31/31 passed (1.02s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency columnar reader, zero-allocation streaming decoder, and canonical writer for the **Apache ORC v0/v1** binary file format in pure **Blood `v0.0.26`**, inspired by `datafusion-contrib/orc-rust` (`orc-rust 0.9.0`) and the official [Apache ORC v1 specification](https://orc.apache.org/specification/ORCv1/).

Supported Apache ORC features:

- **Full File Tail & Protobuf Wire Layer (`proto.blood`, `tail.blood`):**
  - Header `"ORC"` + trailing `postscript_length` (last byte) validation, complete `PostScript` (`footerLength`, `compression`, `compressionBlockSize`, `version`, `metadataLength`, `writerVersion`, `magic`), `Footer` (`headerLength`, `contentLength`, `stripes`, `types`, `metadata`, `numberOfRows`, `statistics`, `rowIndexStride`, `writer`, `calendar`), `Metadata` (`stripeStats`), `StripeFooter` (`streams`, `columns`, `writerTimezone`), `RowIndex` / `RowIndexEntry`, and `BloomFilter` / `BloomFilterIndex`.
  - Complete support for all 19 ORC schema `TypeKind` values: `BOOLEAN`, `BYTE`, `SHORT`, `INT`, `LONG`, `FLOAT`, `DOUBLE`, `STRING`, `BINARY`, `TIMESTAMP`, `TIMESTAMP_INSTANT`, `DATE`, `VARCHAR`, `CHAR`, `DECIMAL`, `STRUCT`, `LIST`, `MAP`, `UNION`.
  - Iterative DFS schema validation (rejects cyclic schemas, invalid subtype indices, and nesting beyond `max_schema_depth`) plus anti-zip-bomb / DoS bounds (`OrcLimits`: `max_decompressed_bytes`, `max_stripes`, `max_columns`, `max_rows_per_stripe`, `max_schema_depth`).
- **Pure-Blood Compression Framing Layer (`compress.blood`):**
  - ORC 3-byte little-endian chunk headers (`bit0 = is_original`, `bits[1..24] = length`) with strict `max_decompressed_bytes` enforcement.
  - **`NONE`:** zero-copy slice access directly over the input buffer.
  - **`ZLIB`:** pure-Blood RFC 1951 raw DEFLATE inflate (stored `BTYPE=00`, fixed `BTYPE=01`, dynamic Huffman `BTYPE=10`) and LZ77 + fixed-Huffman deflate — zero C/zlib dependencies.
  - **`SNAPPY`:** pure-Blood raw Snappy block decompressor & compressor.
  - **`LZ4`:** pure-Blood raw LZ4 block decompressor & compressor.
- **Core Column Encodings & Zero-Alloc Streaming Decoders (`rle.blood`, `columns.blood`, `reader.blood`):**
  - **Byte RLE** (repeat `[0..127]`, literal `[-128..-1]`) & **Boolean RLE** (MSB-first bit-packed over Byte RLE with fast `0xFF`/`0x00` run paths).
  - **Integer RLE v1** (runs + delta + zigzag/varint, `i64`/`i32`) and **Integer RLE v2** covering all 4 sub-encodings (`SHORT_REPEAT`, `DIRECT`, `PATCHED_BASE` with 255-gap jump patches, and fixed/varying `DELTA`), full 32-entry ORC v2 bit-width table, and signed/unsigned `i64`/`i32`/`i16` decoders + adaptive encoder.
  - **Float / Double:** zero-alloc little-endian `f32`/`f64` decoders (`decode_f32_le_into`, `decode_f64_le_into`, `decode_f32_column_into`, `decode_f64_column_into`).
  - **String / Binary / Varchar / Char:** both `DIRECT` / `DIRECT_V2` (`DATA` + `LENGTH`) and `DICTIONARY` / `DICTIONARY_V2` (`DICTIONARY_DATA` + `LENGTH` + RLE `DATA` indices) with zero-copy slice views into the underlying payload buffer.
  - **Timestamp / TimestampInstant / Date / Decimal:** ORC 2015-01-01 epoch seconds + decimal-scaled nanoseconds (`10^(zeros+1)`, including ORC-763 negative sub-second normalization), 32-bit epoch `DATE`, and 128-bit `(hi: i64, lo: u64, scale: i32)` `DECIMAL` varint + scale repair.
  - **Compound Types:** `STRUCT` (`merge_parent_present_into`), `LIST` & `MAP` (`decode_collection_lengths_into`), `UNION` (`decode_union_tags_into`).
  - **Zero-Alloc Hot Path:** `@derive(Copy)` `OrcFileView`, `StripeInfoIter`, `StripeView`, and `ColumnStreams` paired with `decode_*_into(..., mut out)` scan `CompressionKind::None` stripes with **0 heap allocations** — proven via `@budget(max_heap_allocs: 0)` tests.
- **Canonical Apache ORC v1 Writer (`writer.blood`):**
  - `OrcWriter` emits canonical ORC v1 files (`version = [0, 12]`, `"ORC"` header & PostScript magic, multiple stripes, `CompressionKind::None`/`Zlib`/`Snappy`/`Lz4`, RLE v2 + Byte/Boolean RLE, DirectV2 and lexicographically sorted DictionaryV2 strings, per-stripe and merged `ColumnStatistics`, `StripeFooter`, `Metadata`, `Footer`, `PostScript` + 1-byte `psLen`) — interoperable with Apache ORC and `orc-rust`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation fast path:** `OrcFileView.parse`, `StripeInfoIter`, `open_stripe`, `column_streams`, and all `decode_*_column_into` decoders perform **0 heap allocations** on `CompressionKind::None` files.
- **Fuzz-hardened:** checked arithmetic, explicit bounds checks, and `OrcLimits` prevent panics, integer traps, and memory bombs on truncated or malicious inputs.

## Installation

Add `orc_columnar` to your `package.blood`:

```blood
Package {
    name: "my_analytics_engine"
    src: "."
    deps: [
        Dep { name: "orc_columnar", git: "https://github.com/Blood-Libs/orc-columnar", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Stripe Scanning (`CompressionKind::None`, `@budget(max_heap_allocs: 0)`)

```blood
let view: orc_columnar.OrcFileView = orc_columnar.OrcFileView.parse(
    orc_bytes,
    orc_columnar.OrcLimits.default(),
)?
let stripes: orc_columnar.StripeInfoIter = view.stripes()

let ids: [i64; 4096] = [0i64; 4096]
let present: [bool; 4096] = [false; 4096]

loop {
    let .Some(si) = stripes.next()? else { break }
    let sv: orc_columnar.StripeView = view.open_stripe(si)?
    let col1: orc_columnar.ColumnStreams = sv.column_streams(1u32)?
    let _ = orc_columnar.decode_i64_column_into(col1, si.number_of_rows, mut present, mut ids)?
}
```

### Reading Compressed ORC Files (`NONE`, `ZLIB`, `SNAPPY`, `LZ4`)

```blood
let reader: orc_columnar.OrcReader = orc_columnar.OrcReader.open(orc_bytes)?
let stripe_count: u64 = reader.num_stripes()
let s: u64 = 0u64
while s < stripe_count {
    let values: Vec<Option<i64>> = reader.read_i64_column(s, 1u32)?
    let strs: Vec<Option<str>> = reader.read_string_column(s, 2u32)?
    let _ = (values.len(), strs.len())
    s += 1u64
}
```

### Writing Canonical Apache ORC v1 Files

```blood
let fields: Vec<orc_columnar.OrcFieldSpec> = Vec.new()
fields.push(orc_columnar.OrcFieldSpec.simple("id", .Long))
fields.push(orc_columnar.OrcFieldSpec.simple("region", .String))

let writer: orc_columnar.OrcWriter = orc_columnar.OrcWriter.new(
    move fields,
    orc_columnar.OrcWriterConfig.zlib(65536u64),
)?

let ids: Vec<Option<i64>> = Vec.new()
ids.push(.Some(100i64))
ids.push(.Some(101i64))
let regions: Vec<Option<str>> = Vec.new()
regions.push(.Some("us-east-1"))
regions.push(.Some("eu-west-1"))

let cols: Vec<orc_columnar.ColumnInput> = Vec.new()
cols.push(.Long { values: move ids })
cols.push(.StringDictionary { values: move regions })
writer.write_stripe(move cols)?

let orc_file: Vec<u8> = writer.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `OrcError`, `OrcLimits`, checked arithmetic, zigzag 16/32/64, signed-MSB helpers, canonical float bits |
| `proto.blood` | Zero-alloc `ProtoReader` / `ProtoWriter`, all ORC wire enums, `PostScriptView`, `StripeInfo`, `StreamDesc`, `ColumnEncoding`, `ColumnStatistics`, `OrcType`, `Footer`, `OrcMetadata`, `StripeFooter`, `RowIndex`, `BloomFilterIndex` |
| `compress.blood` | 3-byte LE ORC chunk framing plus pure-Blood `NONE`, `ZLIB` (raw RFC 1951 inflate/deflate), `SNAPPY`, and `LZ4` block codecs |
| `rle.blood` | Zero-alloc Byte RLE, Boolean RLE, Integer RLE v1, full Integer RLE v2 (ShortRepeat, Direct, PatchedBase, Delta) decoders + adaptive encoder, LE `f32`/`f64`, `OrcTimestamp`, 128-bit `OrcDecimal` |
| `tail.blood` | Zero-alloc `OrcFileView` / `StripeInfoIter` / `StripeView` / `ColumnStreams`, owned `OrcFileTail`, iterative DFS `validate_orc_schema` |
| `columns.blood` | Zero-alloc `decode_*_column_into` decoders for primitives, Direct/Dictionary strings, timestamps, decimals, `STRUCT`/`LIST`/`MAP`/`UNION` |
| `reader.blood` | Owned `OrcReader` supporting all 4 compression codecs, typed column readers, `RowIndex`, and `BloomFilterIndex` |
| `writer.blood` | Canonical Apache ORC v1 `OrcWriter` with multi-stripe support, statistics aggregation, DirectV2/DictionaryV2 strings, and user metadata |
| `proto_compress_tests.blood` | Protobuf wire tests, `orc-rust` test vectors, `ZLIB`/`SNAPPY`/`LZ4` round-trips, dynamic Huffman Node.js zlib vector, zip-bomb & corruption checks |
| `rle_columns_tests.blood` | Byte/Boolean RLE, RLE v1, all 4 RLE v2 modes (including Apache ORC Java 226-element PatchedBase vector & all 32 bit widths), float/double, Direct/Dictionary strings, timestamps, decimals, compound types |
| `writer_reader_tests.blood` | Multi-stripe writer/reader round-trips across `NONE`/`ZLIB`/`SNAPPY`/`LZ4`, `@budget(max_heap_allocs: 0)` proofs, truncation sweep, cyclic/deep schema & DoS limit tests |

## Feature Parity vs Upstream (`datafusion-contrib/orc-rust` `0.9.0`)

| Feature | Status | Notes |
|---|---|---|
| ORC v0/v1 File Tail (`PostScript`, `Footer`, `Metadata`, `StripeFooter`) | Full | Both zero-alloc views (`OrcFileView`) and owned `OrcFileTail` |
| All 19 ORC Schema Types & Recursive Validation | Full | Iterative DFS validation with `max_schema_depth` and cycle detection |
| Compression Framing: `NONE`, `ZLIB`, `SNAPPY`, `LZ4` | Full | 100% pure Blood, 0 C dependencies, freestanding `wasm32-unknown-unknown` |
| Compression Framing: `ZSTD`, `LZO` | Explicit Phase 2 | Parsed in `CompressionKind`; return `OrcError.UnsupportedCompression` (`orc-rust` uses C `zstd-sys` and `lzokay-native`) |
| Byte RLE & Boolean RLE | Full | Zero-alloc streaming decoders + encoders |
| Integer RLE v1 & RLE v2 (`ShortRepeat`, `Direct`, `PatchedBase`, `Delta`) | Full | All 4 sub-encodings, 32-entry bit-width table, `i16`/`i32`/`i64` signed & unsigned |
| Strings (`DIRECT`/`DIRECT_V2` + `DICTIONARY`/`DICTIONARY_V2`) & Binary | Full | Zero-copy payload slices into `DATA` / `DICTIONARY_DATA` |
| `FLOAT`, `DOUBLE`, `DATE`, `TIMESTAMP`, `TIMESTAMP_INSTANT`, `DECIMAL` | Full | 2015-01-01 epoch, ORC-763 sub-second normalization, 128-bit `(hi, lo, scale)` decimal |
| Compound Types (`STRUCT`, `LIST`, `MAP`, `UNION`) | Full | `merge_parent_present_into`, `decode_collection_lengths_into`, `decode_union_tags_into` |
| `RowIndex` & `BloomFilterIndex` Wire Decoders | Full | Decoded via `OrcReader.read_row_index` / `read_bloom_filter_index` |
| Canonical ORC v1 Writer (`OrcWriter`) | Full | Multi-stripe, RLE v2, DirectV2 + sorted DictionaryV2, `ColumnStatistics` |
| Zero-Allocation Hot Path (`@budget(max_heap_allocs: 0)`) | Beyond upstream | `orc-rust` allocates Arrow `RecordBatch`es & casts dictionaries back to `StringArray`; `orc_columnar` scans `NONE` stripes in stack scratch buffers with 0 heap allocations |
| Async I/O / Arrow RecordBatch / Predicate Pushdown | Out of scope | Pure `[u8]` codec (`caps: []`); host I/O and query engine integration live outside the codec |

## Known Limitations

- **`ZSTD` and `LZO` compression:** recognized in `PostScript` metadata, currently return `OrcError.UnsupportedCompression` (adding pure-Blood Zstd/LZO decoders is deferred to a future release to keep the core compact and C-free).
- **Column encryption (ORC v1.6+):** encrypted stripe/file metadata fields are skipped/preserved in wire framing; decryption is not implemented.
- **Writer compound columns:** `OrcWriter` writes top-level `STRUCT` tables with primitive, string (`DirectV2`/`DictionaryV2`), binary, date, timestamp, and decimal columns; nested `LIST`/`MAP`/`UNION` writing is deferred to a future release (reading is supported).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `orc-rust` 0.9.0 + `arrow` 59.0 + `bytes` 1.10.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`1183890650117867156`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 193-orc-columnar Benchmark Workload (Apache ORC v1 Columnar File Format Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.729 ms/call | 1.065 ms/call | **Blood 1.46× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2148 KiB | 6576 KiB | -67% |
| **Native ELF binary** (stripped release) | 182.0 KiB | 7636.5 KiB | -98% |
| **Release build time** (cold) | 2.0s | 63.7s | 31.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.867 ms/call | 1.657 ms/call | **Blood 1.91× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 44.9 KiB / **16.6 KiB** | 6291.8 KiB / 1140.0 KiB | -99% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 34.1 KiB / **13.5 KiB** | 3437.0 KiB / 762.6 KiB | -98% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.02s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.46× faster natively** (`0.729 ms` vs `1.065 ms`) and **Blood is 1.91× faster in WASM32** (-98% `Oz` gz), with `0 unsafe`, `caps: []`, -98% native ELF, and -67% Peak RSS.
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

Licensed under the Apache License, Version 2.0 (`LICENSE`). See `NOTICE.md` for upstream attributions (`datafusion-contrib/orc-rust` and the Apache ORC specification).
