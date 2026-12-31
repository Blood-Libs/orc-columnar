# Changelog

All notable changes to `orc_columnar` (`Blood-Libs/orc-columnar`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Limits & Binary Primitives (`error.blood`):**
  - Zero-alloc `@derive(Copy, Eq, Show)` `OrcError` and DoS-hardening `OrcLimits` (`default()` and `strict()`).
  - Checked `u64`/`i64` arithmetic, `abs_i64_to_u64`, zigzag 16/32/64, signed-MSB big-endian helpers, `bits_used_u64`, and canonical IEEE-754 `f32`/`f64` NaN bit normalization.
- **Protobuf Wire Layer (`proto.blood`):**
  - Zero-alloc `ProtoReader` / `ProtoWriter`, all Apache ORC v0/v1 enums (`CompressionKind`, all 19 `TypeKind`, `StreamKind`, `ColumnEncodingKind`, `CalendarKind`).
  - Zero-alloc `PostScriptView`, `StripeInfo`, `StreamDesc`, `ColumnEncoding`, plus full decode/encode for `ColumnStatistics`, `OrcType`, `UserMetadataItem`, `OrcMetadata`, `Footer`, `StripeFooter`, `RowIndex`, and `BloomFilterIndex`.
- **Pure-Blood Compression Layer (`compress.blood`):**
  - 3-byte LE ORC chunk header framing with strict `max_decompressed_bytes` anti-zip-bomb checks.
  - Pure-Blood `NONE`, `ZLIB` (RFC 1951 raw DEFLATE inflate for stored/fixed/dynamic Huffman + LZ77 fixed-Huffman deflate), `SNAPPY` raw block, and `LZ4` raw block codecs.
- **Column Encodings & Streaming Decoders (`rle.blood`, `columns.blood`):**
  - Zero-alloc Byte RLE, Boolean RLE (MSB-first), Integer RLE v1 (`i64`/`i32`), full Integer RLE v2 (`SHORT_REPEAT`, `DIRECT`, `PATCHED_BASE`, fixed/varying `DELTA`, 32-entry bit-width table, `i64`/`i32`/`i16`) decoders + adaptive encoder.
  - Zero-alloc little-endian `f32`/`f64`, Direct & Dictionary strings/binary (zero-copy payload views), `OrcTimestamp` (2015-01-01 epoch + ORC-763 normalization), 128-bit `OrcDecimal`, and compound column helpers (`STRUCT`, `LIST`, `MAP`, `UNION`).
- **File Tail Views, Owned Reader & Canonical Writer (`tail.blood`, `reader.blood`, `writer.blood`):**
  - Zero-alloc `@derive(Copy)` `OrcFileView`, `StripeInfoIter`, `StripeView`, and `ColumnStreams` for `CompressionKind::None` fast-path scanning.
  - Iterative DFS `validate_orc_schema`, owned `OrcReader` supporting `NONE`/`ZLIB`/`SNAPPY`/`LZ4`, and canonical Apache ORC v1 multi-stripe `OrcWriter` with statistics aggregation and sorted dictionary encoding.
- **Verification Suite (`proto_compress_tests.blood`, `rle_columns_tests.blood`, `writer_reader_tests.blood`):**
  - 31 Blood BIR VM tests covering `orc-rust` wire vectors, Node.js dynamic Huffman deflate vector, Apache ORC Java 226-element signed PatchedBase vector, all 32 RLE v2 bit widths, multi-stripe round-trips across all 4 compression codecs, `@budget(max_heap_allocs: 0)` proofs, truncation sweeps, and cyclic/deep schema & limit hardening.
