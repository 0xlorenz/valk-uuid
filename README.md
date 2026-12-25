# valk-uuid

Generate, parse, and stream RFC 9562 UUIDs and monotonic ULIDs in pure Valk — zero allocations, zero `@unsafe`, and built-in JSON & SQL hooks.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-uuid
```

## Quick start

```rust
use uuid

let id = uuid.v7()                       // time-ordered, ideal for primary keys
println(id.to_string())                  // 019283a1-9c4e-7c3e-8f12-6a0b1d2e3f40
println(id.version())                    // 7
println(id.variant() == uuid.Variant.rfc)
println(id.unix_ms())                    // creation timestamp in Unix ms

let random = uuid.v4()                   // 122 random bits
let derived = uuid.v5(uuid.NAMESPACE_URL, "https://valk-lang.dev")
let v6 = uuid.v6()                       // time-ordered Gregorian UUID
let v1 = v6.to_v1() ! panic("%{E.message}")

let parsed = uuid.parse(text) ! panic("%{E.message}")
if uuid.is_valid(text) : println("valid uuid")

let ulid = uuid.ulid()                   // 26-char monotonic Crockford Base32
println(ulid.to_string())                // 01ARZ3NDEKTSV4RRFFQ69G5FAV
println(ulid.unix_ms())
```

Need text directly? Use `uuid.v1_string()`, `uuid.v4_string()`, `uuid.v6_string()`, `uuid.v7_string()`, or `uuid.ulid_string()`.

## Highlights

- **Complete RFC 9562 support** — Versions `v1`, `v3`, `v4`, `v5`, `v6` (with lossless `to_v1()`/`to_v6()`), monotonic `v7`, custom `v8`, `nil()`, and `max()`.
- **Monotonic ULIDs** — 26-character Crockford Base32 `Ulid` with strict or tolerant (`I`/`L`→`1`, `O`→`0`) parsing and lossless `Uuid` conversion (`to_uuid()` / `to_ulid()`).
- **Zero-allocation hot paths** — Stack-buffer formatting (`*_in`), `io.Writer` streaming (`*_into`), zero-copy `&[u8]` parsing, and chunked-entropy batch fills (`v4_fill`, `v7_fill`, `ulid_fill`).
- **Custom clocks & time-range bounds** — Isolated `V7Generator` / `UlidGenerator` handles (`OverflowMode.borrow` or `.error`) plus `*_at`, `*_min`, and `*_max` bounds for indexed database queries.
- **Native JSON & SQL integration** — `Uuid`, `?Uuid`, `Ulid`, and `?Ulid` serialize directly with `valk.json` and scan from text or 16-byte `BLOB`/`BINARY(16)` columns in `valk-sql`.
- **Value semantics & rich formats** — 16-byte structs supporting `==`, `<`/`>`, hashing, canonical/upper/hex/braced/URN/Base64URL text, and big-endian or Microsoft GUID bytes.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

`v1()`, `v4()`, `v6()`, `v7()`, and `ulid()` perform zero heap allocations, and decoding uses `@shared` lookup tables. For servers and bulk workloads:

| Task | Ergonomic API | Zero-Copy / Streaming / Batch API |
| :--- | :--- | :--- |
| Generate | `v4()`, `v7()`, `ulid()`, `v7_string()` | `v4_fill(&batch)`, `v7_fill(&batch)`, `ulid_fill(&batch)` |
| Format | `to_string()`, `to_upper()`, `to_hex()`, `to_braced()`, `to_urn()`, `to_base64()` | `to_*_in(&buf)` (stack slice), `to_*_into(writer)` (`io.Writer`) |
| Parse & validate | `parse(str)`, `is_valid(str)`, `parse_ulid(str)` | `parse(slice)`, `parse_base64(slice)`, `is_valid(slice)`, `v3`/`v5` (`local &[u8]`) |
| Custom clocks | `v7_at(ts)`, `v7_min(ts)`, `v7_max(ts)` | `V7Generator.new(OverflowMode.error)` / `UlidGenerator.new()` (`next_at`, `reset`) |

Exported sizing constants: `UUID_BYTES_LENGTH` (16), `UUID_STRING_LENGTH` (36), `UUID_HEX_LENGTH` (32), `UUID_BRACED_LENGTH` (38), `UUID_URN_LENGTH` (45), `UUID_BASE64_LENGTH` (22), `UUID_NODE_LENGTH` (6), `ULID_BYTES_LENGTH` (16), `ULID_STRING_LENGTH` (26), `MAX_UNIX_MS` (`0xffffffffffff`), and `MAX_GREGORIAN_TICKS` (`0x0fffffffffffffff`).

</details>

<details>
<summary><strong>UUID versions, formats & parsing reference</strong></summary>

| Version | Purpose | Key helpers |
| :--- | :--- | :--- |
| **v7** | Default choice for database keys (48-bit Unix ms + 12-bit monotonic counter + random) | `v7()`, `v7_at(ts)`, `v7_min(ts)`, `v7_max(ts)`, `unix_ms()`, `unix_ns()` |
| **v6 / v1** | Time-ordered (v6) or legacy (v1) 60-bit Gregorian timestamp UUIDs | `v6()`, `v1()`, `to_v1()`, `to_v6()`, `v6_with_node()`, `v6_at()`, `v6_min()`/`v6_max()`, `timestamp_ticks()`, `clock_seq()`, `node()` |
| **v4** | 122 random bits when nothing should leak from the ID | `v4()`, `v4_string()`, `v4_fill(&batch)` |
| **v5 / v3** | Deterministic SHA-1 (v5) or MD5 (v3) from a namespace + name | `v5(ns, name)`, `v3(ns, name)`, `NAMESPACE_DNS`/`URL`/`OID`/`X500` |
| **v8** | Custom / vendor-defined 122-bit payload with RFC version & variant bits | `v8(bytes)` |
| **ULID** | 48-bit Unix ms + 80 random bits, 26-char Crockford Base32 | `ulid()`, `ulid_at(ts)`, `ulid_min(ts)`/`ulid_max(ts)`, `parse_ulid(s, tolerant)` |

**Binary & struct conversions:** `id.bytes` (`Uuid.from_bytes`), `id.to_bytes_le()` (`from_bytes_le`), `id.to_u64_pair()` (`Uuid.from_u64_pair`), `id.to_fields()` (`Uuid.from_fields`).

**Text parsing:** `parse` / `parse_bytes` accept 36-char canonical, 32-char hex, `urn:uuid:...`, or `{...}` braced forms in any ASCII case (rejecting hybrids like `urn:uuid:{...}`). `parse_base64` decodes 22-char unpadded Base64URL with strict trailing-bit checks. Invalid inputs throw `.syntax`; `is_valid` validates with zero allocations. Pass `tolerant: true` to `parse_ulid` / `is_valid_ulid` to map `I`/`L`→`1` and `O`→`0` (`U` remains invalid).

**JSON & SQL:** Both `Uuid` and `Ulid` implement `to_json_string()`, `from_json_value_auto`, and `from_sql_value`:

```rust
class Event {
    id: uuid.Uuid
    trace_id: uuid.Ulid
    parent_id: ?uuid.Uuid
}
```

</details>

## Development

```sh
make test     # Run the test suite
make lint     # Lint with --deny-warnings
make example  # Run the included example
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
