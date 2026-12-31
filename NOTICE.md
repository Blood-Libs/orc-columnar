# NOTICE

`orc_columnar` (`Blood-Libs/orc-columnar`) is an independent, clean-room pure Blood
implementation of the Apache ORC v0/v1 columnar file format, featuring a zero-allocation
Protobuf wire parser and file tail/stripe viewer, pure-Blood block compression framing
(`NONE`, RFC 1951 raw `ZLIB`/DEFLATE, `SNAPPY`, `LZ4`), full Byte/Boolean/Integer RLE v1 & v2
decoders and encoders, typed columnar decoders for all 19 ORC data types, and a canonical
Apache ORC v1 writer.

## Upstream Reference Studied

- **Project:** `datafusion-contrib/orc-rust` (crate `orc-rust` `0.9.0`)
  - **Repository:** <https://github.com/datafusion-contrib/orc-rust>
  - **Commit SHA studied:** `d98342d8a6b5dc1eca6f721cd66b8dafa74fd02e`
  - **Original Authors:** Apache ORC / DataFusion Contrib contributors (`Apache ORC <dev@orc.apache.org>`)
  - **Original License:** Apache License, Version 2.0

## Specifications Implemented

- **Apache ORC File Format Specification (ORCv0 / ORCv1):** <https://orc.apache.org/specification/ORCv1/>
  - File layout (`"ORC"` header magic, stripes `[index | data | StripeFooter]`, `Metadata`, `Footer`, `PostScript`, 1-byte `postscript_length`)
  - `orc_proto.proto` wire format (`PostScript`, `Footer`, `StripeInformation`, `Type`, `UserMetadataItem`, `ColumnStatistics`, `Metadata`, `StripeStatistics`, `StripeFooter`, `Stream`, `ColumnEncoding`, `RowIndex`, `BloomFilter`, `BloomFilterIndex`)
  - Compression chunk framing (3-byte LE header `bit0 = is_original`, `bits[1..24] = length`) with `NONE`, `ZLIB` (RFC 1951 raw deflate), `SNAPPY` (raw block), and `LZ4` (raw block)
  - Byte RLE, Boolean RLE (MSB-first), Integer RLE v1 (Run + Literals), Integer RLE v2 (`SHORT_REPEAT`, `DIRECT`, `PATCHED_BASE`, `DELTA` with 32-entry ORC bit-width table and zigzag / signed-MSB codecs)
  - All 19 ORC column types: `BOOLEAN`, `BYTE`, `SHORT`, `INT`, `LONG`, `FLOAT`, `DOUBLE`, `STRING`, `BINARY`, `TIMESTAMP`, `TIMESTAMP_INSTANT`, `DATE`, `VARCHAR`, `CHAR`, `DECIMAL`, `STRUCT`, `LIST`, `MAP`, `UNION` (including `DIRECT`/`DIRECT_V2` and `DICTIONARY`/`DICTIONARY_V2` string encodings and ORC-763 timestamp adjustment)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
