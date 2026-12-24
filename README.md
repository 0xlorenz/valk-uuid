# valk-uuid

RFC 9562 UUIDs (versions 1, 3, 4, 5, 6, 7, 8, nil, max) and monotonic Crockford Base32 ULIDs for
[Valk](https://valk-lang.dev), with native `valk.json` and `valk-sql` hooks, custom-clock monotonic
generators, and zero-copy/streaming high-performance APIs. Purely written in Valk, with zero
`@unsafe` code and no OS-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-uuid
```

## Quick start (simple API)

```rust
use uuid

let id = uuid.v7()                       // time ordered, good as a primary key
println(id.to_string())                  // 019283a1-9c4e-7c3e-8f12-6a0b1d2e3f40
println(id.version())                    // 7
println(id.variant() == uuid.Variant.rfc)
println(id.unix_ms())                    // when it was made

let random = uuid.v4()                   // random, when nothing should be readable from it
let derived = uuid.v5(uuid.NAMESPACE_URL, "https://valk-lang.dev")   // always the same id
let v6 = uuid.v6()                       // time-ordered Gregorian UUID (RFC 9562)
let v1 = v6.to_v1() ! panic("%{E.message}") // lossless v6 <-> v1 conversion

let parsed = uuid.parse(text) ! panic("%{E.message}")
if uuid.is_valid(text) : println("that is an id")

let ulid = uuid.ulid()                   // 26-char Crockford Base32, time ordered
println(ulid.to_string())                // 01ARZ3NDEKTSV4RRFFQ69G5FAV
println(ulid.unix_ms())
```

`uuid.v1_string()`, `uuid.v4_string()`, `uuid.v6_string()`, `uuid.v7_string()`, and
`uuid.ulid_string()` are there for the many places that only want the text.

## High-performance & zero-copy API

`v1()`, `v4()`, `v6()`, `v7()`, and `ulid()` perform zero heap allocations, and decoding uses
`@shared` lookup tables. For hot paths, network servers, and bulk workloads, `valk-uuid` provides
bounds-checked zero-copy (`*_in`), streaming (`*_into`), and batch (`*_fill`) APIs:

```rust
use uuid

// Stack/reusable-buffer formatting (bounds-checked, throws .length if buffer is too small)
let buf: [u8 x uuid.UUID_STRING_LENGTH] = @undefined
let n = id.to_string_in(&buf) ! panic("%{E.message}")
// Also: to_upper_in, to_hex_in, to_hex_upper_in, to_braced_in, to_urn_in,
//       to_base64_in, to_bytes_in, to_bytes_le_in

let ubuf: [u8 x uuid.ULID_STRING_LENGTH] = @undefined
let un = ulid.to_string_in(&ubuf) ! panic("%{E.message}") // also to_bytes_in

// Zero-allocation streaming directly to any io.Writer (ByteBuffer, files, sockets)
id.to_string_into(writer) ! panic("write failed")
// Also: to_upper_into, to_hex_into, to_hex_upper_into, to_braced_into, to_urn_into,
//       to_base64_into, to_bytes_into, to_bytes_le_into
ulid.to_string_into(writer) ! panic("write failed")       // also to_bytes_into

// Zero-copy byte-slice inputs (parse, is_valid, v3, v5, parse_ulid, is_valid_ulid all accept local &[u8])
let parsed = uuid.parse(slice) ! panic("%{E.message}")
let short = uuid.parse_base64(b64_slice) ! panic("%{E.message}")
let derived = uuid.v5(uuid.NAMESPACE_DNS, raw_bytes)

// Batch generation with chunked OS entropy reads
let batch: [uuid.Uuid x 256] = { uuid.nil()... }
uuid.v4_fill(&batch)     // 32 UUIDs per OS random read
uuid.v7_fill(&batch)     // strictly monotonic, 64 UUIDs per OS random read

let ulids: [uuid.Ulid x 256] = { uuid.Ulid.nil()... }
uuid.ulid_fill(&ulids)   // strictly monotonic, 1 entropy seed per millisecond
```

Length constants are exported for sizing stack buffers: `UUID_BYTES_LENGTH` (16),
`UUID_STRING_LENGTH` (36), `UUID_HEX_LENGTH` (32), `UUID_BRACED_LENGTH` (38), `UUID_URN_LENGTH`
(45), `UUID_BASE64_LENGTH` (22), `UUID_NODE_LENGTH` (6), `ULID_BYTES_LENGTH` (16),
`ULID_STRING_LENGTH` (26), `MAX_UNIX_MS` (`0xffffffffffff`), and `MAX_GREGORIAN_TICKS`
(`0x0fffffffffffffff`).

## Which version to use

**Version 7** is the one to reach for in a database. The first 48 bits are the millisecond it
was made, so ids sort by age and new rows land next to each other in the index. On each new
millisecond the 12-bit counter is seeded with 11 random bits (MSB cleared per RFC 9562 §6.2),
giving 73 bits of distributed collision resistance while keeping at least 2048 monotonic steps
before borrowing.

**Version 6** is the time-ordered Gregorian UUID (RFC 9562 §5.6), compatible with **Version 1**
via lossless `to_v6()` / `to_v1()` conversion. Both expose `unix_ms()`, `unix_ns()`,
`timestamp_ticks()`, `clock_seq()`, and `node()`, and accept explicit nodes (`v1_with_node`,
`v6_with_node`) or explicit timestamps (`v1_at`, `v6_at`, `v1_from_ticks`, `v6_from_ticks`).

**Version 4** is 122 random bits, for ids that must say nothing at all — not even roughly when
they were made.

**Version 5** is the SHA-1 of a namespace and a name, so the same name always gives the same id,
on every machine and every run. `NAMESPACE_DNS`, `NAMESPACE_URL`, `NAMESPACE_OID` and
`NAMESPACE_X500` are the namespaces the standard defines, and any id can be a namespace of your
own. **Version 3** is the same with MD5, for ids that were made that way before.

**Version 8** (`uuid.v8(bytes)`) builds an RFC 9562 custom/vendor-defined UUID from 16 raw bytes,
preserving all 122 custom bits while setting version 8 and the RFC variant bits.

## Monotonic generators & custom clocks

For isolated monotonic sequences, deterministic clocks, or strict overflow errors instead of
millisecond borrowing, use reusable `V7Generator` and `UlidGenerator` handles:

```rust
let gen = uuid.V7Generator.new(uuid.OverflowMode.error) // or OverflowMode.borrow (default)
let a = gen.next_at(1700000000000) ! panic("%{E.message}")
let b = gen.next_at(1700000000000) ! panic("%{E.message}") // strictly > a; throws .overflow past 4096
gen.reset()

let ugen = uuid.UlidGenerator.new()
let u = ugen.next_at(1700000000000) ! panic("%{E.message}")
```

## Explicit timestamps & time-range bounds

For deterministic tests, historical backfills, and indexed database time-range queries:

```rust
let ts: uint = 1700000000000
let at = uuid.v7_at(ts) ! panic("%{E.message}")
let lo = uuid.v7_min(ts) ! panic("%{E.message}")       // WHERE id >= lo AND id <= hi
let hi = uuid.v7_max(ts) ! panic("%{E.message}")

let v6_lo = uuid.v6_min(ts * 1_000_000)
let v6_hi = uuid.v6_max(ts * 1_000_000)

let u_at = uuid.ulid_at(ts) ! panic("%{E.message}")
let u_lo = uuid.ulid_min(ts) ! panic("%{E.message}")
let u_hi = uuid.ulid_max(ts) ! panic("%{E.message}")
```

All explicit-timestamp functions reject values above `MAX_UNIX_MS` (`0xffffffffffff`) or
`MAX_GREGORIAN_TICKS` (`0x0fffffffffffffff`) with a `.length` error rather than silently truncating.

## Formats & binary conversions

`Uuid` is a 16-byte value struct. `uuid.nil()` and `uuid.max()` are the all-zero and all-one ids.

```rust
id.to_string()        // 36 chars, lowercase, hyphenated
id.to_upper()         // 36 chars, uppercase, hyphenated
id.to_hex()           // 32 chars, lowercase, no dashes
id.to_hex_upper()     // 32 chars, uppercase, no dashes
id.to_braced()        // {xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}
id.to_urn()           // urn:uuid:...
id.to_base64()        // 22-char unpadded Base64URL (lossless; decode with uuid.parse_base64)
id.bytes              // 16 big-endian bytes (uuid.from_bytes / Uuid.from_bytes)
id.to_bytes_le()      // 16 Microsoft mixed-endian GUID bytes (uuid.from_bytes_le)
id.to_u64_pair()      // (high: u64, low: u64) big-endian pair (Uuid.from_u64_pair)
id.to_fields()        // Fields { d1, d2, d3, d4 } (Uuid.from_fields)
id.version()          // 1, 3, 4, 5, 6, 7, 8, or 0 for nil and max
id.variant()          // Variant.ncs, Variant.rfc, Variant.microsoft, or Variant.future
id.unix_ms()          // Unix ms for v1, v6, and v7; 0 for others
id.unix_ns()          // Unix ns for v1, v6, and v7; 0 for others
id.timestamp_ticks()  // 60-bit 100ns Gregorian timestamp for v1 and v6
id.clock_seq()        // 14-bit clock sequence for v1 and v6
id.node()             // 6-byte node id for v1 and v6
id.to_ulid()          // reinterpret the 16 bytes as a Ulid
```

Ids compare with `==`, order with `<` and `>` by their bytes — which for version 6 and 7 is the
order they were made in — and hash, so they work as `HashMap` keys and `Array.sort` puts them in
order.

## ULIDs

`Ulid` is a 16-byte struct (48-bit Unix millisecond timestamp + 80 bits of randomness) encoded as
26 uppercase Crockford Base32 characters. `uuid.ulid()` is monotonic on the same thread within a
millisecond, and `Ulid` converts losslessly to and from `Uuid` (`to_uuid()` / `Uuid.to_ulid()`)
and `(u64, u64)` (`to_u64_pair()` / `Ulid.from_u64_pair()`).

```rust
let u = uuid.ulid()
let s = u.to_string()                              // 26-char Crockford Base32
let parsed = uuid.parse_ulid(s) ! panic("%{E.message}")
let tolerant = uuid.parse_ulid(human_input, true) ! panic("%{E.message}") // maps I/L->1, O->0
let valid = uuid.is_valid_ulid(s)
let from_bin = uuid.Ulid.from_bytes(&u.bytes) ! panic("%{E.message}")
let as_uuid = u.to_uuid()
```

By default `parse_ulid` and `is_valid_ulid` are strict (rejecting `I`, `L`, `O`, `U`). Pass
`tolerant: true` to accept Crockford Base32 transcription aliases (`I`/`i`/`L`/`l` -> `1`,
`O`/`o` -> `0`; `U`/`u` remain invalid).

## JSON & SQL

Both `Uuid` and `Ulid` implement `to_json_string()`, `from_json_value_auto`, and `from_sql_value`,
so fields of type `uuid.Uuid`, `?uuid.Uuid`, `uuid.Ulid`, and `?uuid.Ulid` serialize directly with
`valk.json` and scan seamlessly from both text and 16-byte `BLOB`/`BINARY(16)` columns in
`valk-sql`:

```rust
use uuid
use valk.json

class Event {
    id: uuid.Uuid
    trace_id: uuid.Ulid
    parent_id: ?uuid.Uuid
}
```

## Reading text

`parse` / `Uuid.parse` / `parse_bytes` accept the 36-character canonical form (dashes only at their
usual places), 32 hex digits without dashes, a canonical `urn:uuid:` prefix (36 hyphenated
characters), or `{...}` braces around a 36- or 32-character UUID, in any ASCII case. Hybrid forms
such as `urn:uuid:{...}` are rejected. `parse_base64` / `Uuid.from_base64` decode 22-character
unpadded Base64URL UUIDs with strict trailing-bit validation. Invalid inputs throw `.syntax` with
an error snippet capped at 64 bytes; `is_valid` and `is_valid_bytes` validate with zero allocations.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
