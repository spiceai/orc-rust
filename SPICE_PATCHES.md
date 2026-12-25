# Spice patches

The changes this fork carries over [datafusion-contrib/orc-rust](https://github.com/datafusion-contrib/orc-rust) on the line Spice builds from. Check every row when the fork moves to a new base.

A guard is a test in [spiceai/spiceai](https://github.com/spiceai/spiceai) that the merge gate runs and that fails when the patch is missing; a test in this fork does not count ([definition](https://github.com/spiceai/spiceai/blob/trunk/docs/dev/fork_patches.md#what-counts-as-a-guard)).

Upstream base: tag [`v0.9.0`](https://github.com/datafusion-contrib/orc-rust/releases/tag/v0.9.0) (`d21a6e4`).

**Loss** says how a missing patch would show: `silent` builds and behaves differently, `build` fails to compile in spiceai/spiceai.

| Patch | Commits | Loss | Guard in spiceai/spiceai | Upstream |
|---|---|---|---|---|
| Reading a metadata stream (file footer, file metadata, stripe footers, row indexes, bloom filters) fails once its decoded size passes both 64 MiB and 100 times the encoded size; this limit does not apply to column data | `5b35c6d` | silent (memory) | `infer_schema_rejects_high_ratio_compressed_footer` in `crates/dataformat-orc/src/file_format.rs` | not proposed |
| Each codec stops decoding at the remaining allowance, and LZO decodes into a bounded buffer | `5b35c6d` | silent (memory) | GAP: the bound above still rejects the stream after the chunk decodes, so only a memory measurement can tell the two apart | not proposed |
| A footer type tree more than 100 levels deep, or one that uses a type twice, is refused | `d9632e7` | silent (crash or memory) | `infer_schema_bounds_the_footer_type_tree` in `crates/dataformat-orc/src/file_format.rs` | not proposed |
