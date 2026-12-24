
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

## Enums for 'main'

```js
// Policy when a monotonic generator exhausts its sub-millisecond counter or entropy space.
+ enum OverflowMode { borrow, error }
// The layout variant bits of a UUID, per RFC 9562 section 4.1.
+ enum Variant { ncs, rfc, microsoft, future }
```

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
