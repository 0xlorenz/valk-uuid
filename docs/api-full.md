
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Maximum 60-bit Gregorian 100-nanosecond timestamp for UUIDv1 and UUIDv6 (`0x0fffffffffffffff`).
+ value MAX_GREGORIAN_TICKS (0x0fffffffffffffff)
// Maximum 48-bit Unix millisecond timestamp representable in UUIDv7 and ULID (`0xffffffffffff`).
+ value MAX_UNIX_MS (0xffffffffffff)
// Byte length of a binary ULID (16).
+ value ULID_BYTES_LENGTH (16)
// Character length of a Crockford Base32 ULID string (26).
+ value ULID_STRING_LENGTH (26)
// Character length of an unpadded Base64URL-encoded UUID string (22).
+ value UUID_BASE64_LENGTH (22)
// Character length of a braced `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}` UUID string (38).
+ value UUID_BRACED_LENGTH (38)
// Byte length of a binary UUID (16).
+ value UUID_BYTES_LENGTH (16)
// Character length of a 32-digit hex UUID string without dashes (32).
+ value UUID_HEX_LENGTH (32)
// Byte length of a UUIDv1 / UUIDv6 node identifier (6).
+ value UUID_NODE_LENGTH (6)
// Character length of a canonical hyphenated UUID string (36).
+ value UUID_STRING_LENGTH (36)
// Character length of a `urn:uuid:...` UUID string (45).
+ value UUID_URN_LENGTH (45)
```

### MAX_GREGORIAN_TICKS

Maximum 60-bit Gregorian 100-nanosecond timestamp for UUIDv1 and UUIDv6 (`0x0fffffffffffffff`).

### MAX_UNIX_MS

Maximum 48-bit Unix millisecond timestamp representable in UUIDv7 and ULID (`0xffffffffffff`).

### ULID_BYTES_LENGTH

Byte length of a binary ULID (16).

### ULID_STRING_LENGTH

Character length of a Crockford Base32 ULID string (26).

### UUID_BASE64_LENGTH

Character length of an unpadded Base64URL-encoded UUID string (22).

### UUID_BRACED_LENGTH

Character length of a braced `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}` UUID string (38).

### UUID_BYTES_LENGTH

Byte length of a binary UUID (16).

### UUID_HEX_LENGTH

Character length of a 32-digit hex UUID string without dashes (32).

### UUID_NODE_LENGTH

Byte length of a UUIDv1 / UUIDv6 node identifier (6).

### UUID_STRING_LENGTH

Character length of a canonical hyphenated UUID string (36).

### UUID_URN_LENGTH

Character length of a `urn:uuid:...` UUID string (45).

## Enums for 'main'

```js
// Policy when a monotonic generator exhausts its sub-millisecond counter or entropy space.
+ enum OverflowMode { borrow, error }
// The layout variant bits of a UUID, per RFC 9562 section 4.1.
+ enum Variant { ncs, rfc, microsoft, future }
```

### OverflowMode

Policy when a monotonic generator exhausts its sub-millisecond counter or entropy space.

### Variant

The layout variant bits of a UUID, per RFC 9562 section 4.1.

## Functions for 'main'

```js
// Reads 16 bytes as a UUID, such as a binary column from a database.
+ fn from_bytes(bytes: local &[u8]) Uuid !Error
// Reads 16 bytes in Microsoft mixed-endian GUID layout as a UUID.
+ fn from_bytes_le(bytes: local &[u8]) Uuid !Error
// Builds a UUID from a big-endian `(high, low)` pair of 64-bit unsigned integers.
+ fn from_u64_pair(high: u64, low: u64) Uuid
// Returns whether text or raw ASCII bytes read as a UUID, without allocating.
+ fn is_valid(text: local &[u8]) bool
// Returns whether `bytes` read as a valid UUID, without allocating.
+ fn is_valid_bytes(bytes: local &[u8]) bool
// Returns whether text or raw ASCII bytes parse as a valid ULID, without allocating.
+ fn is_valid_ulid(text: local &[u8], tolerant: bool (false)) bool
// Returns whether `bytes` parse as a valid ULID, without allocating.
+ fn is_valid_ulid_bytes(bytes: local &[u8], tolerant: bool (false)) bool
// The id that is all ones.
+ fn max() Uuid
// The id that is all zeroes.
+ fn nil() Uuid
// Reads text or raw ASCII bytes as a UUID.
+ fn parse(text: local &[u8]) Uuid !Error
// Decodes a 22-character unpadded Base64URL UUID without allocating a `String`.
+ fn parse_base64(bytes: local &[u8]) Uuid !Error
// Reads raw ASCII bytes as a UUID without allocating a `String`.
+ fn parse_bytes(bytes: local &[u8]) Uuid !Error
// Parses a 26-character Crockford Base32 string or byte slice as a ULID (case-insensitive).
+ fn parse_ulid(text: local &[u8], tolerant: bool (false)) Ulid !Error
// Parses 26 raw ASCII Crockford Base32 bytes as a ULID (case-insensitive) without allocating a `String`.
+ fn parse_ulid_bytes(bytes: local &[u8], tolerant: bool (false)) Ulid !Error
// Returns a new time-ordered ULID.
+ fn ulid() Ulid
// Returns a ULID with the explicit Unix millisecond timestamp `unix_ms` and 80 fresh random bits. Does not alter the per-thread monotonic state used by `ulid()`.
+ fn ulid_at(unix_ms: uint) Ulid !Error
// Fills `out` with strictly monotonic ULIDs and returns `out.length`.
+ fn ulid_fill(out: local mut &[Ulid]) uint
// Reads 16 bytes as a ULID, such as a binary column from a database.
+ fn ulid_from_bytes(bytes: local &[u8]) Ulid !Error
// Returns the largest ULID for `unix_ms` (all 80 random bits set to 1).
+ fn ulid_max(unix_ms: uint) Ulid !Error
// Returns the smallest ULID for `unix_ms` (all 80 random bits zero).
+ fn ulid_min(unix_ms: uint) Ulid !Error
// Returns a new ULID as its 26-character Crockford Base32 string.
+ fn ulid_string() String
// Returns a Gregorian time-based UUID: version 1 (RFC 9562 section 5.1).
+ fn v1() Uuid
// Returns a version 1 UUID built from an explicit Unix nanosecond timestamp, 14-bit `clock_seq`, and 6-byte `node`.
+ fn v1_at(unix_ns: uint, clock_seq: u16, node: local &[u8]) Uuid !Error
// Returns a version 1 UUID built from raw 60-bit Gregorian 100-nanosecond `ticks` (since 1582-10-15T00:00:00Z), 14-bit `clock_seq`, and 6-byte `node`.
+ fn v1_from_ticks(ticks: uint, clock_seq: u16, node: local &[u8]) Uuid !Error
// Returns a new version 1 UUID as its canonical 36-character string.
+ fn v1_string() String
// Returns a version 1 UUID using the caller-supplied 6-byte `node` identifier.
+ fn v1_with_node(node: local &[u8]) Uuid !Error
// Returns the id a name has inside a namespace, using MD5: version 3.
+ fn v3(namespace: Uuid, name: local &[u8]) Uuid
// Returns a version 3 (MD5) UUID derived from `namespace` and raw `name` bytes without requiring a `String` allocation.
+ fn v3_bytes(namespace: Uuid, name: local &[u8]) Uuid
// Returns a random id: version 4, 122 bits from the system's random source.
+ fn v4() Uuid
// Fills `out` with random version 4 UUIDs using chunked OS entropy reads and returns `out.length`.
+ fn v4_fill(out: local mut &[Uuid]) uint
// Returns a random id as text, for the many places that only want the string.
+ fn v4_string() String
// Returns the id a name has inside a namespace: version 5, the SHA-1 of the two.
+ fn v5(namespace: Uuid, name: local &[u8]) Uuid
// Returns a version 5 (SHA-1) UUID derived from `namespace` and raw `name` bytes without requiring a `String` allocation.
+ fn v5_bytes(namespace: Uuid, name: local &[u8]) Uuid
// Returns a reordered Gregorian time-ordered UUID: version 6 (RFC 9562 section 5.6).
+ fn v6() Uuid
// Returns a version 6 UUID built from an explicit Unix nanosecond timestamp, 14-bit `clock_seq`, and 6-byte `node`.
+ fn v6_at(unix_ns: uint, clock_seq: u16, node: local &[u8]) Uuid !Error
// Returns a version 6 UUID built from raw 60-bit Gregorian 100-nanosecond `ticks`, 14-bit `clock_seq`, and 6-byte `node`.
+ fn v6_from_ticks(ticks: uint, clock_seq: u16, node: local &[u8]) Uuid !Error
// Returns the largest valid RFC 9562 version 6 UUID for `unix_ns` (clock_seq and node all ones).
+ fn v6_max(unix_ns: uint) Uuid
// Returns the smallest valid RFC 9562 version 6 UUID for `unix_ns` (clock_seq and node zero).
+ fn v6_min(unix_ns: uint) Uuid
// Returns a new version 6 UUID as its canonical 36-character string.
+ fn v6_string() String
// Returns a version 6 UUID using the caller-supplied 6-byte `node` identifier.
+ fn v6_with_node(node: local &[u8]) Uuid !Error
// Returns a time-ordered id: version 7, the millisecond it was made followed by a monotonic 12-bit counter and 62 random bits.
+ fn v7() Uuid
// Returns a version 7 UUID with the explicit Unix millisecond timestamp `unix_ms` and 74 fresh random bits. Does not alter the per-thread monotonic state used by `v7()`.
+ fn v7_at(unix_ms: uint) Uuid !Error
// Fills `out` with strictly monotonic version 7 UUIDs using chunked OS entropy reads and returns `out.length`.
+ fn v7_fill(out: local mut &[Uuid]) uint
// Returns the largest valid RFC 9562 version 7 UUID for `unix_ms` (all random bits set).
+ fn v7_max(unix_ms: uint) Uuid !Error
// Returns the smallest valid RFC 9562 version 7 UUID for `unix_ms` (all random bits zero).
+ fn v7_min(unix_ms: uint) Uuid !Error
// Returns a time-ordered id as text.
+ fn v7_string() String
// Returns a custom RFC 9562 version 8 UUID built from 16 caller-supplied bytes.
+ fn v8(bytes: local &[u8]) Uuid !Error
```

### from_bytes

Reads 16 bytes as a UUID, such as a binary column from a database.

Throws `length` when there are not exactly 16 bytes.

### from_bytes_le

Reads 16 bytes in Microsoft mixed-endian GUID layout as a UUID.

Throws `length` when there are not exactly 16 bytes.

### from_u64_pair

Builds a UUID from a big-endian `(high, low)` pair of 64-bit unsigned integers.

### is_valid

Returns whether text or raw ASCII bytes read as a UUID, without allocating.

### is_valid_bytes

Returns whether `bytes` read as a valid UUID, without allocating.

### is_valid_ulid

Returns whether text or raw ASCII bytes parse as a valid ULID, without allocating.

With `tolerant: true`, accepts Crockford Base32 aliases `I`/`i`/`L`/`l` as `1` and `O`/`o` as `0`.

### is_valid_ulid_bytes

Returns whether `bytes` parse as a valid ULID, without allocating.

With `tolerant: true`, accepts Crockford Base32 aliases `I`/`i`/`L`/`l` as `1` and `O`/`o` as `0`.

### max

The id that is all ones.

### nil

The id that is all zeroes.

### parse

Reads text or raw ASCII bytes as a UUID.

Accepts the canonical 36-character form, 32 hex digits without dashes, a `urn:uuid:` prefix
(canonical 36-character form), and `{...}` braces. Upper and lower case both work.

Throws `syntax` when the input is not one of those.

```valk
let id = uuid.parse("6ba7b810-9dad-11d1-80b4-00c04fd430c8") ! panic("%{E.message}")
```

### parse_base64

Decodes a 22-character unpadded Base64URL UUID without allocating a `String`.

Throws `syntax` when the length is not 22, any character is outside the Base64URL alphabet,
or the trailing unused 4 bits are non-zero.

### parse_bytes

Reads raw ASCII bytes as a UUID without allocating a `String`.

Accepts the same formats as `parse`: canonical 36-character hyphenated form, 32 hex
digits without dashes, `urn:uuid:` followed by the 36-character form, or `{...}` braces
around a 36- or 32-character UUID.

Throws `syntax` when the bytes do not represent a valid UUID.

### parse_ulid

Parses a 26-character Crockford Base32 string or byte slice as a ULID (case-insensitive).

With `tolerant: true`, accepts Crockford Base32 aliases `I`/`i`/`L`/`l` as `1` and `O`/`o` as `0`.
Throws `syntax` if the input is not 26 valid Crockford Base32 characters or overflows 128 bits.

### parse_ulid_bytes

Parses 26 raw ASCII Crockford Base32 bytes as a ULID (case-insensitive) without allocating
a `String`.

With `tolerant: true`, accepts Crockford Base32 aliases `I`/`i`/`L`/`l` as `1` and `O`/`o` as `0`.
Throws `syntax` if the bytes are not 26 valid Crockford Base32 characters or overflow 128 bits.

### ulid

Returns a new time-ordered ULID.

ULIDs made on the same thread within the same millisecond (or if the clock steps back) increment
the 80-bit random component so they remain strictly monotonic.

### ulid_at

Returns a ULID with the explicit Unix millisecond timestamp `unix_ms` and 80 fresh random bits.
Does not alter the per-thread monotonic state used by `ulid()`.

Throws `length` if `unix_ms` exceeds the 48-bit maximum (`MAX_UNIX_MS`).

### ulid_fill

Fills `out` with strictly monotonic ULIDs and returns `out.length`.

Refreshes the wall-clock timestamp per chunk of 64 and draws OS randomness only when the
millisecond advances, avoiding per-ID syscalls and heap allocations.

### ulid_from_bytes

Reads 16 bytes as a ULID, such as a binary column from a database.

Throws `length` when there are not exactly 16 bytes.

### ulid_max

Returns the largest ULID for `unix_ms` (all 80 random bits set to 1).

Useful as an inclusive upper bound in database range scans (`id <= ulid_max(end)`).
Throws `length` if `unix_ms` exceeds `MAX_UNIX_MS`.

### ulid_min

Returns the smallest ULID for `unix_ms` (all 80 random bits zero).

Useful as an inclusive lower bound in database range scans (`id >= ulid_min(start)`).
Throws `length` if `unix_ms` exceeds `MAX_UNIX_MS`.

### ulid_string

Returns a new ULID as its 26-character Crockford Base32 string.

### v1

Returns a Gregorian time-based UUID: version 1 (RFC 9562 section 5.1).

Uses a per-thread random 48-bit multicast node identifier (RFC 9562 section 6.10) and a
monotonic 60-bit 100-nanosecond Gregorian clock.

### v1_at

Returns a version 1 UUID built from an explicit Unix nanosecond timestamp, 14-bit `clock_seq`,
and 6-byte `node`.

Throws `length` if `clock_seq > 0x3fff` or `node.length != 6`.

### v1_from_ticks

Returns a version 1 UUID built from raw 60-bit Gregorian 100-nanosecond `ticks` (since
1582-10-15T00:00:00Z), 14-bit `clock_seq`, and 6-byte `node`.

Throws `length` if `ticks > MAX_GREGORIAN_TICKS`, `clock_seq > 0x3fff`, or `node.length != 6`.

### v1_string

Returns a new version 1 UUID as its canonical 36-character string.

### v1_with_node

Returns a version 1 UUID using the caller-supplied 6-byte `node` identifier.

Throws `length` when `node` is not exactly 6 bytes.

### v3

Returns the id a name has inside a namespace, using MD5: version 3.

Accepts `String` or any `local &[u8]` slice without copying.
`v5` is the one to use; this is here for ids that were made that way before.

### v3_bytes

Returns a version 3 (MD5) UUID derived from `namespace` and raw `name` bytes without
requiring a `String` allocation.

### v4

Returns a random id: version 4, 122 bits from the system's random source.

This is the id to use when nothing should be readable from it.

### v4_fill

Fills `out` with random version 4 UUIDs using chunked OS entropy reads and returns `out.length`.

### v4_string

Returns a random id as text, for the many places that only want the string.

### v5

Returns the id a name has inside a namespace: version 5, the SHA-1 of the two.

Accepts `String` or any `local &[u8]` slice without copying.

```valk
let id = uuid.v5(uuid.NAMESPACE_URL, "https://valk-lang.dev")
```

### v5_bytes

Returns a version 5 (SHA-1) UUID derived from `namespace` and raw `name` bytes without
requiring a `String` allocation.

### v6

Returns a reordered Gregorian time-ordered UUID: version 6 (RFC 9562 section 5.6).

Like version 1, but stores the 60-bit timestamp in big-endian chronological order so IDs sort
by creation time. Uses a per-thread random multicast node identifier.

### v6_at

Returns a version 6 UUID built from an explicit Unix nanosecond timestamp, 14-bit `clock_seq`,
and 6-byte `node`.

Throws `length` if `clock_seq > 0x3fff` or `node.length != 6`.

### v6_from_ticks

Returns a version 6 UUID built from raw 60-bit Gregorian 100-nanosecond `ticks`, 14-bit
`clock_seq`, and 6-byte `node`.

Throws `length` if `ticks > MAX_GREGORIAN_TICKS`, `clock_seq > 0x3fff`, or `node.length != 6`.

### v6_max

Returns the largest valid RFC 9562 version 6 UUID for `unix_ns` (clock_seq and node all ones).

### v6_min

Returns the smallest valid RFC 9562 version 6 UUID for `unix_ns` (clock_seq and node zero).

### v6_string

Returns a new version 6 UUID as its canonical 36-character string.

### v6_with_node

Returns a version 6 UUID using the caller-supplied 6-byte `node` identifier.

Throws `length` when `node` is not exactly 6 bytes.

### v7

Returns a time-ordered id: version 7, the millisecond it was made followed by a monotonic
12-bit counter and 62 random bits.

On each new millisecond the 12-bit counter is seeded with 11 random bits (MSB cleared,
per RFC 9562 section 6.2), preserving at least 2048 monotonic steps per millisecond while
maintaining 73 bits of distributed collision resistance. Two ids made in the same
millisecond on one thread always come out in order.

### v7_at

Returns a version 7 UUID with the explicit Unix millisecond timestamp `unix_ms` and 74 fresh
random bits. Does not alter the per-thread monotonic state used by `v7()`.

Throws `length` if `unix_ms` exceeds the 48-bit maximum (`MAX_UNIX_MS`).

### v7_fill

Fills `out` with strictly monotonic version 7 UUIDs using chunked OS entropy reads and
returns `out.length`.

### v7_max

Returns the largest valid RFC 9562 version 7 UUID for `unix_ms` (all random bits set).

Useful as an inclusive upper bound in database range scans (`id <= v7_max(end)`).
Throws `length` if `unix_ms` exceeds `MAX_UNIX_MS`.

### v7_min

Returns the smallest valid RFC 9562 version 7 UUID for `unix_ms` (all random bits zero).

Useful as an inclusive lower bound in database range scans (`id >= v7_min(start)`).
Throws `length` if `unix_ms` exceeds `MAX_UNIX_MS`.

### v7_string

Returns a time-ordered id as text.

### v8

Returns a custom RFC 9562 version 8 UUID built from 16 caller-supplied bytes.

All 122 custom bits are preserved; only the 4-bit version (8) and 2-bit RFC variant (`10`)
are set. Throws `length` when `bytes` is not exactly 16 bytes.

## Classes for 'main'

```js
// Thrown when text, bytes, buffers, timestamps, or monotonic counters are invalid.
+ union Error {
    syntax(String)
    length(String)
    overflow(String)

    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when text, bytes, buffers, timestamps, or monotonic counters are invalid.

- `syntax(message)`: invalid UUID, ULID, or Base64URL text, or incompatible version conversion.
- `length(message)`: wrong byte count, destination buffer too small, or out-of-range timestamp/field.
- `overflow(message)`: monotonic counter/entropy overflow in `OverflowMode.error` or at `MAX_UNIX_MS`.

```js
// RFC 9562 field decomposition of a UUID (`d1`-`d2`-`d3`-`d4`).
+ struct Fields {
    // First 32-bit field (`time_low` in v1, `time_high` in v6).
    + d1: u32
    // Second 16-bit field (`time_mid`).
    + d2: u16
    // Third 16-bit field (`time_hi_and_version` / `ver` + low bits).
    + d3: u16
    // Final 8 bytes (`clock_seq` + `node`, or random/custom payload).
    + d4: [u8 x 8]
}
```

### Fields

RFC 9562 field decomposition of a UUID (`d1`-`d2`-`d3`-`d4`).

#### d1

First 32-bit field (`time_low` in v1, `time_high` in v6).

#### d2

Second 16-bit field (`time_mid`).

#### d3

Third 16-bit field (`time_hi_and_version` / `ver` + low bits).

#### d4

Final 8 bytes (`clock_seq` + `node`, or random/custom payload).

```js
// The 16 bytes of a ULID (Universally Unique Lexicographically Sortable Identifier).
+ struct Ulid {
    // The 16 bytes, in big-endian order (6 bytes timestamp + 10 bytes randomness).
    + bytes: [u8 x 16]

    // Returns -1, 0 or 1, comparing the bytes in order.
    + fn compare(other: Ulid) int
    // Returns whether two ULIDs are equal. Backs `==`.
    + fn equals(other: Ulid) bool
    // Reads 16 bytes as a ULID, such as a binary column from a database.
    + static fn from_bytes(bytes: local &[u8]) Ulid !Error
    // Reads a `Ulid` from a JSON string, for `valk.json`'s `to_type` and `decode_to`.
    + static fn from_json_value_auto[X](value: X) Ulid !LookupError
    // Reads a `Ulid` from a SQL text or 16-byte binary blob cell, for `valk-sql` row scanning.
    + static fn from_sql_value(cell: $X) Ulid !Error
    // Builds a ULID from a big-endian `(high, low)` pair of 64-bit unsigned integers.
    + static fn from_u64_pair(high: u64, low: u64) Ulid
    // Orders ULIDs by their bytes.
    + fn gt(other: Ulid) bool
    // Hashes the bytes, so a ULID can be a `HashMap` key.
    + fn hash() uint
    // Returns whether every byte is 0xff.
    + fn is_max() bool
    // Returns whether every byte is zero.
    + fn is_nil() bool
    // Orders ULIDs by their bytes (matching chronological and string order).
    + fn lt(other: Ulid) bool
    // Returns the largest ULID (`7ZZZZZZZZZZZZZZZZZZZZZZZZZ`).
    + static fn max() Ulid
    // Returns the all-zero ULID (`00000000000000000000000000`).
    + static fn nil() Ulid
    // Parses a 26-character Crockford Base32 string or byte slice as a ULID.
    + static fn parse(text: local &[u8], tolerant: bool (false)) Ulid !Error
    // Copies the 16 raw bytes of the ULID into `out` and returns 16.
    + fn to_bytes_in(out: local mut &[u8]) uint !Error
    // Streams the 16 raw bytes of the ULID into `out` without heap allocation.
    + fn to_bytes_into(out: Writer) uint !io:IoError
    // Returns `to_string()`: `valk.json` writes a `Ulid` as a 26-character JSON string.
    + fn to_json_string() String
    // Encodes the ULID as 26 uppercase Crockford Base32 characters.
    + fn to_string() String
    // Writes the 26 uppercase Crockford Base32 characters into `out` and returns 26.
    + fn to_string_in(out: local mut &[u8]) uint !Error
    // Streams the 26 uppercase Crockford Base32 characters into `out` without heap allocation.
    + fn to_string_into(out: Writer) uint !io:IoError
    // Returns the 128-bit value as a big-endian `(high, low)` pair of 64-bit unsigned integers.
    + fn to_u64_pair() (u64, u64)
    // Reinterprets the 16 bytes as a UUID.
    + fn to_uuid() Uuid
    // Returns the timestamp embedded in the ULID, in milliseconds since the Unix epoch.
    + fn unix_ms() uint
}
```

### Ulid

The 16 bytes of a ULID (Universally Unique Lexicographically Sortable Identifier).

The first 48 bits are the Unix timestamp in milliseconds, followed by 80 bits of randomness.
Encodes as 26 uppercase Crockford Base32 characters that sort in the same order as the bytes.

#### bytes

The 16 bytes, in big-endian order (6 bytes timestamp + 10 bytes randomness).

#### compare

Returns -1, 0 or 1, comparing the bytes in order.

#### equals

Returns whether two ULIDs are equal. Backs `==`.

#### from_bytes

Reads 16 bytes as a ULID, such as a binary column from a database.

Throws `length` when `bytes` is not exactly 16 bytes.

#### from_json_value_auto

Reads a `Ulid` from a JSON string, for `valk.json`'s `to_type` and `decode_to`.

#### from_sql_value

Reads a `Ulid` from a SQL text or 16-byte binary blob cell, for `valk-sql` row scanning.

#### from_u64_pair

Builds a ULID from a big-endian `(high, low)` pair of 64-bit unsigned integers.

#### gt

Orders ULIDs by their bytes.

#### hash

Hashes the bytes, so a ULID can be a `HashMap` key.

#### is_max

Returns whether every byte is 0xff.

#### is_nil

Returns whether every byte is zero.

#### lt

Orders ULIDs by their bytes (matching chronological and string order).

#### max

Returns the largest ULID (`7ZZZZZZZZZZZZZZZZZZZZZZZZZ`).

#### nil

Returns the all-zero ULID (`00000000000000000000000000`).

#### parse

Parses a 26-character Crockford Base32 string or byte slice as a ULID.

With `tolerant: true`, Crockford aliases `I`/`i`/`L`/`l` map to `1` and `O`/`o` map to `0`.

#### to_bytes_in

Copies the 16 raw bytes of the ULID into `out` and returns 16.

Throws `length` when `out` has fewer than `ULID_BYTES_LENGTH` (16) bytes.

#### to_bytes_into

Streams the 16 raw bytes of the ULID into `out` without heap allocation.

#### to_json_string

Returns `to_string()`: `valk.json` writes a `Ulid` as a 26-character JSON string.

#### to_string

Encodes the ULID as 26 uppercase Crockford Base32 characters.

#### to_string_in

Writes the 26 uppercase Crockford Base32 characters into `out` and returns 26.

Throws `length` when `out` has fewer than `ULID_STRING_LENGTH` (26) bytes.

#### to_string_into

Streams the 26 uppercase Crockford Base32 characters into `out` without heap allocation.

#### to_u64_pair

Returns the 128-bit value as a big-endian `(high, low)` pair of 64-bit unsigned integers.

#### to_uuid

Reinterprets the 16 bytes as a UUID.

#### unix_ms

Returns the timestamp embedded in the ULID, in milliseconds since the Unix epoch.

```js
// Reusable monotonic ULID generator with configurable overflow handling and custom clock support.
+ class UlidGenerator {
    // Fills `out` with strictly monotonic ULIDs using the system wall clock.
    + fn fill(out: local mut &[Ulid]) uint !Error
    // Fills `out` with strictly monotonic ULIDs at an explicit `unix_ms` timestamp.
    + fn fill_at(out: local mut &[Ulid], unix_ms: uint) uint !Error
    // Creates a new monotonic ULID generator with the given `overflow` policy.
    + static fn new(overflow: OverflowMode (OverflowMode.borrow)) UlidGenerator
    // Returns the next monotonic ULID using the system wall clock.
    + fn next() Ulid !Error
    // Returns the next monotonic ULID for the caller-supplied `unix_ms` timestamp.
    + fn next_at(unix_ms: uint) Ulid !Error
    // Resets the generator's monotonic state so the next call seeds fresh from its timestamp.
    + fn reset() void
    // Seeds the generator's last timestamp and 10-byte random state directly (useful for testing overflow behavior or resuming persisted monotonic state).
    + fn seed(unix_ms: uint, rand10: local &[u8]) void !Error
}
```

### UlidGenerator

Reusable monotonic ULID generator with configurable overflow handling and custom clock support.

Keeps its own 48-bit timestamp and 80-bit random state, isolated from the per-thread state
used by `ulid()`. Allocate once and reuse across calls with zero per-ID heap allocations.

#### fill

Fills `out` with strictly monotonic ULIDs using the system wall clock.

#### fill_at

Fills `out` with strictly monotonic ULIDs at an explicit `unix_ms` timestamp.

#### new

Creates a new monotonic ULID generator with the given `overflow` policy.

#### next

Returns the next monotonic ULID using the system wall clock.

#### next_at

Returns the next monotonic ULID for the caller-supplied `unix_ms` timestamp.

Throws `length` if `unix_ms > MAX_UNIX_MS`, or `overflow` if the 80-bit random component
overflows in `OverflowMode.error` or borrowing would exceed `MAX_UNIX_MS`.

#### reset

Resets the generator's monotonic state so the next call seeds fresh from its timestamp.

#### seed

Seeds the generator's last timestamp and 10-byte random state directly (useful for testing
overflow behavior or resuming persisted monotonic state).

Throws `length` if `unix_ms > MAX_UNIX_MS` or `rand10.length != 10`.

```js
// The 16 bytes of a UUID.
+ struct Uuid {
    // The bytes, in the order they are written.
    + bytes: [u8 x 16]

    // Returns the 14-bit clock sequence for version 1 and 6 UUIDs, or 0 for others.
    + fn clock_seq() u16
    // Returns -1, 0 or 1, comparing the bytes in order.
    + fn compare(other: Uuid) int
    // Returns whether two ids are the same. Backs `==`.
    + fn equals(other: Uuid) bool
    // Decodes a 22-character unpadded Base64URL string as a UUID.
    + static fn from_base64(bytes: local &[u8]) Uuid !Error
    // Reads 16 bytes as a UUID, such as a binary column from a database.
    + static fn from_bytes(bytes: local &[u8]) Uuid !Error
    // Reads 16 bytes in Microsoft mixed-endian GUID layout (`time_low`, `time_mid`, and `time_hi_and_version` little-endian; remaining 8 bytes big-endian).
    + static fn from_bytes_le(bytes: local &[u8]) Uuid !Error
    // Builds a UUID from RFC 9562 fields `(d1, d2, d3, d4)` where `d4` is 8 bytes.
    + static fn from_fields(d1: u32, d2: u16, d3: u16, d4: local &[u8]) Uuid !Error
    // Reads a `Uuid` from a JSON string, for `valk.json`'s `to_type` and `decode_to`.
    + static fn from_json_value_auto[X](value: X) Uuid !LookupError
    // Reads a `Uuid` from a SQL text or 16-byte binary blob cell, for `valk-sql` row scanning.
    + static fn from_sql_value(cell: $X) Uuid !Error
    // Builds a UUID from a big-endian `(high, low)` pair of 64-bit unsigned integers.
    + static fn from_u64_pair(high: u64, low: u64) Uuid
    // Orders ids by their bytes.
    + fn gt(other: Uuid) bool
    // Hashes the bytes, so an id can be a `HashMap` key.
    + fn hash() uint
    // Returns whether every byte is 0xff.
    + fn is_max() bool
    // Returns whether every byte is zero.
    + fn is_nil() bool
    // Orders ids by their bytes, which for version 6 and 7 is also the order they were made in.
    + fn lt(other: Uuid) bool
    // Returns the UUID that is all ones, which the standard reserves as the largest id.
    + static fn max() Uuid
    // Returns the UUID that is all zeroes, which stands for "no id".
    + static fn nil() Uuid
    // Returns the 6-byte node identifier for version 1 and 6 UUIDs, or all zeroes for others.
    + fn node() [u8 x 6]
    // Parses text or raw ASCII bytes as a UUID.
    + static fn parse(text: local &[u8]) Uuid !Error
    // Returns the 60-bit 100-nanosecond Gregorian timestamp for version 1 and 6 UUIDs, or 0 for others.
    + fn timestamp_ticks() uint
    // Returns the id as 22 unpadded Base64URL characters.
    + fn to_base64() String
    // Writes the 22-character unpadded Base64URL representation into `out` and returns 22.
    + fn to_base64_in(out: local mut &[u8]) uint !Error
    // Streams the 22-character unpadded Base64URL form into `out` without heap allocation.
    + fn to_base64_into(out: Writer) uint !io:IoError
    // Returns the id as `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`.
    + fn to_braced() String
    // Writes the 38-character braced `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}` form into `out`.
    + fn to_braced_in(out: local mut &[u8]) uint !Error
    // Streams the 38-character braced UUID into `out` without heap allocation.
    + fn to_braced_into(out: Writer) uint !io:IoError
    // Copies the 16 raw bytes of the UUID into `out` and returns 16.
    + fn to_bytes_in(out: local mut &[u8]) uint !Error
    // Streams the 16 raw bytes of the UUID into `out` without heap allocation.
    + fn to_bytes_into(out: Writer) uint !io:IoError
    // Returns the 16 bytes in Microsoft mixed-endian GUID layout.
    + fn to_bytes_le() [u8 x 16]
    // Writes the 16 Microsoft mixed-endian GUID bytes into `out` and returns 16.
    + fn to_bytes_le_in(out: local mut &[u8]) uint !Error
    // Streams the 16 Microsoft mixed-endian GUID bytes into `out` without heap allocation.
    + fn to_bytes_le_into(out: Writer) uint !io:IoError
    // Splits the UUID into RFC 9562 fields (`d1`, `d2`, `d3`, `d4`).
    + fn to_fields() Fields
    // Returns the id as 32 lowercase hex digits, without the dashes.
    + fn to_hex() String
    // Writes the 32 lowercase hex digits (without dashes) into `out` and returns 32.
    + fn to_hex_in(out: local mut &[u8]) uint !Error
    // Streams the 32 lowercase hex digits into `out` without heap allocation.
    + fn to_hex_into(out: Writer) uint !io:IoError
    // Returns the id as 32 uppercase hex digits, without the dashes.
    + fn to_hex_upper() String
    // Writes the 32 uppercase hex digits (without dashes) into `out` and returns 32.
    + fn to_hex_upper_in(out: local mut &[u8]) uint !Error
    // Streams the 32 uppercase hex digits into `out` without heap allocation.
    + fn to_hex_upper_into(out: Writer) uint !io:IoError
    // Returns `to_string()`: `valk.json` writes a `Uuid` as a canonical JSON string.
    + fn to_json_string() String
    // Returns the id as text: 36 characters, lowercase, with the usual dashes.
    + fn to_string() String
    // Writes the canonical 36-character lowercase hyphenated UUID into `out` and returns 36.
    + fn to_string_in(out: local mut &[u8]) uint !Error
    // Streams the canonical 36-character hyphenated UUID into `out` without heap allocation.
    + fn to_string_into(out: Writer) uint !io:IoError
    // Returns the 128-bit value as a big-endian `(high, low)` pair of 64-bit unsigned integers.
    + fn to_u64_pair() (u64, u64)
    // Reinterprets the 16 bytes as a ULID.
    + fn to_ulid() Ulid
    // Returns the id as 36 uppercase hyphenated characters.
    + fn to_upper() String
    // Writes the 36-character uppercase hyphenated UUID into `out` and returns 36.
    + fn to_upper_in(out: local mut &[u8]) uint !Error
    // Streams the 36-character uppercase hyphenated UUID into `out` without heap allocation.
    + fn to_upper_into(out: Writer) uint !io:IoError
    // Returns the id as `urn:uuid:...`.
    + fn to_urn() String
    // Writes the 45-character `urn:uuid:...` representation into `out` and returns 45.
    + fn to_urn_in(out: local mut &[u8]) uint !Error
    // Streams the 45-character `urn:uuid:...` form into `out` without heap allocation.
    + fn to_urn_into(out: Writer) uint !io:IoError
    // Losslessly converts a version 6 UUID to version 1.
    + fn to_v1() Uuid !Error
    // Losslessly converts a version 1 UUID to version 6 (RFC 9562 section 5.6).
    + fn to_v6() Uuid !Error
    // Returns the time a version 1, 6, or 7 id was made, in milliseconds since the Unix epoch, or 0 for other versions or pre-1970 Gregorian timestamps.
    + fn unix_ms() uint
    // Returns the time a version 1, 6, or 7 id was made, in nanoseconds since the Unix epoch, or 0 for other versions, pre-1970 timestamps, or values that overflow `uint`.
    + fn unix_ns() uint
    // Returns the RFC 9562 layout variant encoded in byte 8.
    + fn variant() Variant
    // Returns the version digit: 1, 3, 4, 5, 6, 7, 8, or 0 for the nil and max ids.
    + fn version() uint
}
```

### Uuid

The 16 bytes of a UUID.

A struct, so an id costs no allocation: it is passed and stored by value, and compares and
hashes as its bytes, which is what makes it usable as a map key.

```valk
let id = uuid.v7()
println(id.to_string())     // 019283a1-9c4e-7c3e-8f12-6a0b1d2e3f40
println(id.version())       // 7
```

#### bytes

The bytes, in the order they are written.

#### clock_seq

Returns the 14-bit clock sequence for version 1 and 6 UUIDs, or 0 for others.

#### compare

Returns -1, 0 or 1, comparing the bytes in order.

#### equals

Returns whether two ids are the same. Backs `==`.

#### from_base64

Decodes a 22-character unpadded Base64URL string as a UUID.

Throws `syntax` for invalid length, characters, or non-zero trailing padding bits.

#### from_bytes

Reads 16 bytes as a UUID, such as a binary column from a database.

Throws `length` when `bytes` is not exactly 16 bytes.

#### from_bytes_le

Reads 16 bytes in Microsoft mixed-endian GUID layout (`time_low`, `time_mid`, and
`time_hi_and_version` little-endian; remaining 8 bytes big-endian).

Throws `length` when `bytes` is not exactly 16 bytes.

#### from_fields

Builds a UUID from RFC 9562 fields `(d1, d2, d3, d4)` where `d4` is 8 bytes.

Throws `length` when `d4` is not exactly 8 bytes.

#### from_json_value_auto

Reads a `Uuid` from a JSON string, for `valk.json`'s `to_type` and `decode_to`.

#### from_sql_value

Reads a `Uuid` from a SQL text or 16-byte binary blob cell, for `valk-sql` row scanning.

#### from_u64_pair

Builds a UUID from a big-endian `(high, low)` pair of 64-bit unsigned integers.

#### gt

Orders ids by their bytes.

#### hash

Hashes the bytes, so an id can be a `HashMap` key.

#### is_max

Returns whether every byte is 0xff.

#### is_nil

Returns whether every byte is zero.

#### lt

Orders ids by their bytes, which for version 6 and 7 is also the order they were made in.

#### max

Returns the UUID that is all ones, which the standard reserves as the largest id.

#### nil

Returns the UUID that is all zeroes, which stands for "no id".

#### node

Returns the 6-byte node identifier for version 1 and 6 UUIDs, or all zeroes for others.

#### parse

Parses text or raw ASCII bytes as a UUID.

#### timestamp_ticks

Returns the 60-bit 100-nanosecond Gregorian timestamp for version 1 and 6 UUIDs, or 0 for others.

#### to_base64

Returns the id as 22 unpadded Base64URL characters.

#### to_base64_in

Writes the 22-character unpadded Base64URL representation into `out` and returns 22.

Throws `length` when `out` has fewer than `UUID_BASE64_LENGTH` (22) bytes.

#### to_base64_into

Streams the 22-character unpadded Base64URL form into `out` without heap allocation.

#### to_braced

Returns the id as `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`.

#### to_braced_in

Writes the 38-character braced `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}` form into `out`.

Throws `length` when `out` has fewer than `UUID_BRACED_LENGTH` (38) bytes.

#### to_braced_into

Streams the 38-character braced UUID into `out` without heap allocation.

#### to_bytes_in

Copies the 16 raw bytes of the UUID into `out` and returns 16.

Throws `length` when `out` has fewer than `UUID_BYTES_LENGTH` (16) bytes.

#### to_bytes_into

Streams the 16 raw bytes of the UUID into `out` without heap allocation.

#### to_bytes_le

Returns the 16 bytes in Microsoft mixed-endian GUID layout.

#### to_bytes_le_in

Writes the 16 Microsoft mixed-endian GUID bytes into `out` and returns 16.

Throws `length` when `out` has fewer than `UUID_BYTES_LENGTH` (16) bytes.

#### to_bytes_le_into

Streams the 16 Microsoft mixed-endian GUID bytes into `out` without heap allocation.

#### to_fields

Splits the UUID into RFC 9562 fields (`d1`, `d2`, `d3`, `d4`).

#### to_hex

Returns the id as 32 lowercase hex digits, without the dashes.

#### to_hex_in

Writes the 32 lowercase hex digits (without dashes) into `out` and returns 32.

Throws `length` when `out` has fewer than `UUID_HEX_LENGTH` (32) bytes.

#### to_hex_into

Streams the 32 lowercase hex digits into `out` without heap allocation.

#### to_hex_upper

Returns the id as 32 uppercase hex digits, without the dashes.

#### to_hex_upper_in

Writes the 32 uppercase hex digits (without dashes) into `out` and returns 32.

Throws `length` when `out` has fewer than `UUID_HEX_LENGTH` (32) bytes.

#### to_hex_upper_into

Streams the 32 uppercase hex digits into `out` without heap allocation.

#### to_json_string

Returns `to_string()`: `valk.json` writes a `Uuid` as a canonical JSON string.

#### to_string

Returns the id as text: 36 characters, lowercase, with the usual dashes.

#### to_string_in

Writes the canonical 36-character lowercase hyphenated UUID into `out` and returns 36.

Throws `length` when `out` has fewer than `UUID_STRING_LENGTH` (36) bytes.

#### to_string_into

Streams the canonical 36-character hyphenated UUID into `out` without heap allocation.

#### to_u64_pair

Returns the 128-bit value as a big-endian `(high, low)` pair of 64-bit unsigned integers.

#### to_ulid

Reinterprets the 16 bytes as a ULID.

#### to_upper

Returns the id as 36 uppercase hyphenated characters.

#### to_upper_in

Writes the 36-character uppercase hyphenated UUID into `out` and returns 36.

Throws `length` when `out` has fewer than `UUID_STRING_LENGTH` (36) bytes.

#### to_upper_into

Streams the 36-character uppercase hyphenated UUID into `out` without heap allocation.

#### to_urn

Returns the id as `urn:uuid:...`.

#### to_urn_in

Writes the 45-character `urn:uuid:...` representation into `out` and returns 45.

Throws `length` when `out` has fewer than `UUID_URN_LENGTH` (45) bytes.

#### to_urn_into

Streams the 45-character `urn:uuid:...` form into `out` without heap allocation.

#### to_v1

Losslessly converts a version 6 UUID to version 1.

Throws `syntax` if this UUID is not version 6.

#### to_v6

Losslessly converts a version 1 UUID to version 6 (RFC 9562 section 5.6).

Throws `syntax` if this UUID is not version 1.

#### unix_ms

Returns the time a version 1, 6, or 7 id was made, in milliseconds since the Unix epoch,
or 0 for other versions or pre-1970 Gregorian timestamps.

#### unix_ns

Returns the time a version 1, 6, or 7 id was made, in nanoseconds since the Unix epoch,
or 0 for other versions, pre-1970 timestamps, or values that overflow `uint`.

#### variant

Returns the RFC 9562 layout variant encoded in byte 8.

#### version

Returns the version digit: 1, 3, 4, 5, 6, 7, 8, or 0 for the nil and max ids.

```js
// Reusable monotonic UUIDv7 generator with configurable overflow handling and custom clock support.
+ class V7Generator {
    // Fills `out` with strictly monotonic version 7 UUIDs using chunked OS entropy reads.
    + fn fill(out: local mut &[Uuid]) uint !Error
    // Fills `out` with strictly monotonic version 7 UUIDs at an explicit `unix_ms` timestamp.
    + fn fill_at(out: local mut &[Uuid], unix_ms: uint) uint !Error
    // Creates a new monotonic UUIDv7 generator with the given `overflow` policy.
    + static fn new(overflow: OverflowMode (OverflowMode.borrow)) V7Generator
    // Returns the next monotonic version 7 UUID using the system wall clock.
    + fn next() Uuid !Error
    // Returns the next monotonic version 7 UUID for the caller-supplied `unix_ms` timestamp.
    + fn next_at(unix_ms: uint) Uuid !Error
    // Resets the generator's monotonic state so the next call seeds fresh from its timestamp.
    + fn reset() void
    // Seeds the generator's last timestamp and 12-bit counter directly (useful for testing overflow behavior or resuming persisted monotonic state).
    + fn seed(unix_ms: uint, counter: uint) void !Error
}
```

### V7Generator

Reusable monotonic UUIDv7 generator with configurable overflow handling and custom clock support.

Keeps its own 48-bit timestamp and 12-bit counter state, isolated from the per-thread state
used by `v7()`. Allocate once and reuse across calls with zero per-ID heap allocations.

#### fill

Fills `out` with strictly monotonic version 7 UUIDs using chunked OS entropy reads.

#### fill_at

Fills `out` with strictly monotonic version 7 UUIDs at an explicit `unix_ms` timestamp.

#### new

Creates a new monotonic UUIDv7 generator with the given `overflow` policy.

#### next

Returns the next monotonic version 7 UUID using the system wall clock.

Throws `overflow` if the 12-bit counter overflows in `OverflowMode.error` or exceeds `MAX_UNIX_MS`.

#### next_at

Returns the next monotonic version 7 UUID for the caller-supplied `unix_ms` timestamp.

Throws `length` if `unix_ms > MAX_UNIX_MS`, or `overflow` if the 12-bit counter overflows
in `OverflowMode.error` or borrowing would exceed `MAX_UNIX_MS`.

#### reset

Resets the generator's monotonic state so the next call seeds fresh from its timestamp.

#### seed

Seeds the generator's last timestamp and 12-bit counter directly (useful for testing
overflow behavior or resuming persisted monotonic state).

Throws `length` if `unix_ms > MAX_UNIX_MS` or `counter > 0xfff`.

## Globals for 'main'

```js
// The namespaces the standard defines for `v5` and `v3`.
+ global NAMESPACE_DNS : Uuid
// The namespace for ISO OIDs.
+ global NAMESPACE_OID : Uuid
// The namespace for URLs.
+ global NAMESPACE_URL : Uuid
// The namespace for X.500 names.
+ global NAMESPACE_X500 : Uuid
```

### NAMESPACE_DNS

The namespaces the standard defines for `v5` and `v3`.

### NAMESPACE_OID

The namespace for ISO OIDs.

### NAMESPACE_URL

The namespace for URLs.

### NAMESPACE_X500

The namespace for X.500 names.
