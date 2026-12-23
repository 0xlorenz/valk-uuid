# valk-uuid

UUIDs and ULIDs for [Valk](https://valk-lang.dev): random (version 4), time-ordered (version 7),
name-based (version 5 and 3), custom (version 8) UUIDs, monotonic Crockford Base32 ULIDs, native
`valk.json` serialization, and zero-copy/streaming high-performance APIs. Purely written in Valk,
with zero `@unsafe` code and no OS-package dependencies.

Requires Valk 0.9.1 or newer.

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

let parsed = uuid.parse(text) ! panic("%{E.message}")
if uuid.is_valid(text) : println("that is an id")

let ulid = uuid.ulid()                   // 26-char Crockford Base32, time ordered
println(ulid.to_string())                // 01ARZ3NDEKTSV4RRFFQ69G5FAV
println(ulid.unix_ms())
```

`uuid.v4_string()`, `uuid.v7_string()`, and `uuid.ulid_string()` are there for the many places that only want the text.

## High-performance & zero-copy API

`v4()`, `v7()`, and `ulid()` perform zero heap allocations. For hot paths, network servers, and
bulk workloads, `valk-uuid` also provides a safe, bounds-checked zero-copy and streaming API tier:

```rust
use uuid

// Stack/reusable-buffer formatting (bounds-checked, throws .length if buffer is too small)
let buf: [u8 x uuid.UUID_STRING_LENGTH] = @undefined
let n = id.to_string_in(&buf) ! panic("%{E.message}")   // also to_hex_in, to_urn_in, to_bytes_in

let ubuf: [u8 x uuid.ULID_STRING_LENGTH] = @undefined
let un = ulid.to_string_in(&ubuf) ! panic("%{E.message}") // also to_bytes_in

// Zero-allocation streaming directly to any io.Writer (ByteBuffer, files, sockets)
id.to_string_into(writer) ! panic("write failed")         // also to_hex_into, to_urn_into, to_bytes_into
ulid.to_string_into(writer) ! panic("write failed")       // also to_bytes_into

// Zero-copy byte-slice parsing, allocation-free validation, and binary name hashing
let parsed = uuid.parse_bytes(slice) ! panic("%{E.message}")
let ok = uuid.is_valid_bytes(slice)
let parsed_ulid = uuid.parse_ulid_bytes(uslice) ! panic("%{E.message}")
let uok = uuid.is_valid_ulid_bytes(uslice)
let derived = uuid.v5_bytes(uuid.NAMESPACE_DNS, raw_bytes) // also v3_bytes

// Batch generation with chunked OS entropy reads
let batch: [uuid.Uuid x 256] = { uuid.nil()... }
uuid.v4_fill(&batch)     // 32 UUIDs per OS random read
uuid.v7_fill(&batch)     // strictly monotonic, 64 UUIDs per OS random read

let ulids: [uuid.Ulid x 256] = { uuid.Ulid.nil()... }
uuid.ulid_fill(&ulids)   // strictly monotonic, 1 entropy seed per millisecond
```

Length constants are exported for sizing stack buffers: `UUID_BYTES_LENGTH` (16),
`UUID_STRING_LENGTH` (36), `UUID_HEX_LENGTH` (32), `UUID_URN_LENGTH` (45), `ULID_BYTES_LENGTH`
(16), `ULID_STRING_LENGTH` (26), and `MAX_UNIX_MS` (`0xffffffffffff`).

## Which version to use

**Version 7** is the one to reach for in a database. The first 48 bits are the millisecond it
was made, so ids sort by age and new rows land next to each other in the index, where version 4
ids scatter across it and make the index slower to write and larger. On each new millisecond the
12-bit counter is seeded with 11 random bits (MSB cleared per RFC 9562 §6.2), giving 73 bits of
distributed collision resistance while keeping at least 2048 monotonic steps before borrowing. Ids
made on one thread always come out in order, even within one millisecond or when the clock steps
back.

**Version 4** is 122 random bits, for ids that must say nothing at all — not even roughly when
they were made.

**Version 5** is the SHA-1 of a namespace and a name, so the same name always gives the same id,
on every machine and every run. `NAMESPACE_DNS`, `NAMESPACE_URL`, `NAMESPACE_OID` and
`NAMESPACE_X500` are the namespaces the standard defines, and any id can be a namespace of your
own. **Version 3** is the same with MD5, for ids that were made that way before.

**Version 8** (`uuid.v8(bytes)`) builds an RFC 9562 custom/vendor-defined UUID from 16 raw bytes,
preserving all 122 custom bits while setting version 8 and the RFC variant bits.

## Explicit timestamps & time-range bounds

For deterministic tests, historical backfills, and indexed database time-range queries:

```rust
let ts: uint = 1700000000000
let at = uuid.v7_at(ts) ! panic("%{E.message}")
let lo = uuid.v7_min(ts) ! panic("%{E.message}")       // WHERE id >= lo AND id <= hi
let hi = uuid.v7_max(ts) ! panic("%{E.message}")

let u_at = uuid.ulid_at(ts) ! panic("%{E.message}")
let u_lo = uuid.ulid_min(ts) ! panic("%{E.message}")
let u_hi = uuid.ulid_max(ts) ! panic("%{E.message}")
```

All explicit-timestamp functions reject values above `MAX_UNIX_MS` (`0xffffffffffff`) with a
`.length` error rather than silently truncating.

## The id itself

`Uuid` is a struct of 16 bytes, passed and stored by value. `uuid.nil()` and `uuid.max()` are
the all-zero and all-one ids, and `uuid.from_bytes(bytes)` / `Uuid.from_bytes(bytes)` read 16
bytes, throwing `.length` for any other count.

```rust
id.to_string()     // 36 characters, lowercase, with dashes
id.to_hex()        // 32 digits, no dashes
id.to_urn()        // urn:uuid:...
id.bytes           // the 16 bytes
id.version()       // 4, 7, 5, 3, 8, or 0 for the nil and max ids
id.variant()       // Variant.ncs, Variant.rfc, Variant.microsoft, or Variant.future
id.is_nil()        // whether every byte is zero
id.is_max()        // whether every byte is 0xff
id.unix_ms()       // when a version 7 id was made; 0 for the others
id.to_ulid()       // reinterpret the 16 bytes as a Ulid
```

Ids compare with `==`, order with `<` and `>` by their bytes — which for version 7 is the order
they were made in — and hash, so they work as `HashMap` keys and `Array.sort` puts them in
order.

## ULIDs

`Ulid` is a 16-byte struct (48-bit Unix millisecond timestamp + 80 bits of randomness) encoded as
26 uppercase Crockford Base32 characters. `uuid.ulid()` is monotonic on the same thread within a
millisecond, `uuid.ulid_from_bytes(bytes)` / `Ulid.from_bytes(bytes)` read 16 binary bytes, and
`Ulid` converts losslessly to and from `Uuid` via `to_uuid()` and `Uuid.to_ulid()`.

```rust
let u = uuid.ulid()
let s = u.to_string()                    // 26-char Crockford Base32
let parsed = uuid.parse_ulid(s) ! panic("%{E.message}")
let valid = uuid.is_valid_ulid(s)
let from_bin = uuid.Ulid.from_bytes(&u.bytes) ! panic("%{E.message}")
let as_uuid = u.to_uuid()
```

## JSON

Both `Uuid` and `Ulid` implement `to_json_string()` and `from_json_value_auto`, so fields of type
`uuid.Uuid`, `?uuid.Uuid`, `uuid.Ulid`, and `?uuid.Ulid` serialize as strings and decode back
directly with `valk.json`:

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

`parse` and `parse_bytes` accept the 36-character canonical form (dashes only at their usual
places), 32 hex digits without dashes, a canonical `urn:uuid:` prefix (36 hyphenated characters),
or `{...}` braces around a 36- or 32-character UUID, in any ASCII case. Hybrid forms such as
`urn:uuid:{...}` are rejected. Invalid inputs throw `.syntax` with an error message whose echoed
snippet is capped at 64 bytes; `is_valid` and `is_valid_bytes` validate directly with zero
allocations.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
