
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Maximum 48-bit Unix millisecond timestamp representable in UUIDv7 and ULID (`0xffffffffffff`).
+ value MAX_UNIX_MS (0xffffffffffff)
// Byte length of a binary ULID (16).
+ value ULID_BYTES_LENGTH (16)
// Character length of a Crockford Base32 ULID string (26).
+ value ULID_STRING_LENGTH (26)
// Byte length of a binary UUID (16).
+ value UUID_BYTES_LENGTH (16)
// Character length of a 32-digit hex UUID string without dashes (32).
+ value UUID_HEX_LENGTH (32)
// Character length of a canonical hyphenated UUID string (36).
+ value UUID_STRING_LENGTH (36)
// Character length of a `urn:uuid:...` UUID string (45).
+ value UUID_URN_LENGTH (45)
```

## Enums for 'main'

```js
// The layout variant bits of a UUID, per RFC 9562 section 4.1.
+ enum Variant { ncs, rfc, microsoft, future }
```

## Functions for 'main'

```js
// Reads 16 bytes as a UUID, such as a binary column from a database.
+ fn from_bytes(bytes: local &[u8]) Uuid !Error
// Returns whether text reads as a UUID, without allocating.
+ fn is_valid(text: String) bool
// Returns whether `bytes` read as a valid UUID, without allocating.
+ fn is_valid_bytes(bytes: local &[u8]) bool
// Returns whether text parses as a valid ULID, without allocating.
+ fn is_valid_ulid(text: String) bool
// Returns whether `bytes` parse as a valid ULID, without allocating.
+ fn is_valid_ulid_bytes(bytes: local &[u8]) bool
// The id that is all ones.
+ fn max() Uuid
// The id that is all zeroes.
+ fn nil() Uuid
// Reads text as a UUID.
+ fn parse(text: String) Uuid !Error
// Reads raw ASCII bytes as a UUID without allocating a `String`.
+ fn parse_bytes(bytes: local &[u8]) Uuid !Error
// Parses a 26-character Crockford Base32 string as a ULID (case-insensitive).
+ fn parse_ulid(text: String) Ulid !Error
// Parses 26 raw ASCII Crockford Base32 bytes as a ULID (case-insensitive) without allocating a `String`.
+ fn parse_ulid_bytes(bytes: local &[u8]) Ulid !Error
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
// Returns the id a name has inside a namespace, using MD5: version 3.
+ fn v3(namespace: Uuid, name: String) Uuid
// Returns a version 3 (MD5) UUID derived from `namespace` and raw `name` bytes without requiring a `String` allocation.
+ fn v3_bytes(namespace: Uuid, name: local &[u8]) Uuid
// Returns a random id: version 4, 122 bits from the system's random source.
+ fn v4() Uuid
// Fills `out` with random version 4 UUIDs using chunked OS entropy reads and returns `out.length`.
+ fn v4_fill(out: local mut &[Uuid]) uint
// Returns a random id as text, for the many places that only want the string.
+ fn v4_string() String
// Returns the id a name has inside a namespace: version 5, the SHA-1 of the two.
+ fn v5(namespace: Uuid, name: String) Uuid
// Returns a version 5 (SHA-1) UUID derived from `namespace` and raw `name` bytes without requiring a `String` allocation.
+ fn v5_bytes(namespace: Uuid, name: local &[u8]) Uuid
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
// Thrown when text, bytes, buffers, or timestamps are invalid for a UUID or ULID operation.
+ union Error {
    syntax(String)
    length(String)

    + get message: String
    + fn to_string() String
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
    // Reinterprets the 16 bytes as a UUID.
    + fn to_uuid() Uuid
    // Returns the timestamp embedded in the ULID, in milliseconds since the Unix epoch.
    + fn unix_ms() uint
}
```

```js
// The 16 bytes of a UUID.
+ struct Uuid {
    // The bytes, in the order they are written.
    + bytes: [u8 x 16]

    // Returns -1, 0 or 1, comparing the bytes in order.
    + fn compare(other: Uuid) int
    // Returns whether two ids are the same. Backs `==`.
    + fn equals(other: Uuid) bool
    // Reads 16 bytes as a UUID, such as a binary column from a database.
    + static fn from_bytes(bytes: local &[u8]) Uuid !Error
    // Reads a `Uuid` from a JSON string, for `valk.json`'s `to_type` and `decode_to`.
    + static fn from_json_value_auto[X](value: X) Uuid !LookupError
    // Orders ids by their bytes.
    + fn gt(other: Uuid) bool
    // Hashes the bytes, so an id can be a `HashMap` key.
    + fn hash() uint
    // Returns whether every byte is 0xff.
    + fn is_max() bool
    // Returns whether every byte is zero.
    + fn is_nil() bool
    // Orders ids by their bytes, which for version 7 is also the order they were made in.
    + fn lt(other: Uuid) bool
    // Returns the UUID that is all ones, which the standard reserves as the largest id.
    + static fn max() Uuid
    // Returns the UUID that is all zeroes, which stands for "no id".
    + static fn nil() Uuid
    // Copies the 16 raw bytes of the UUID into `out` and returns 16.
    + fn to_bytes_in(out: local mut &[u8]) uint !Error
    // Streams the 16 raw bytes of the UUID into `out` without heap allocation.
    + fn to_bytes_into(out: Writer) uint !io:IoError
    // Returns the id as 32 hex digits, without the dashes.
    + fn to_hex() String
    // Writes the 32 lowercase hex digits (without dashes) into `out` and returns 32.
    + fn to_hex_in(out: local mut &[u8]) uint !Error
    // Streams the 32 lowercase hex digits into `out` without heap allocation.
    + fn to_hex_into(out: Writer) uint !io:IoError
    // Returns `to_string()`: `valk.json` writes a `Uuid` as a canonical JSON string.
    + fn to_json_string() String
    // Returns the id as text: 36 characters, lowercase, with the usual dashes.
    + fn to_string() String
    // Writes the canonical 36-character hyphenated UUID into `out` and returns 36.
    + fn to_string_in(out: local mut &[u8]) uint !Error
    // Streams the canonical 36-character hyphenated UUID into `out` without heap allocation.
    + fn to_string_into(out: Writer) uint !io:IoError
    // Reinterprets the 16 bytes as a ULID.
    + fn to_ulid() Ulid
    // Returns the id as `urn:uuid:...`.
    + fn to_urn() String
    // Writes the 45-character `urn:uuid:...` representation into `out` and returns 45.
    + fn to_urn_in(out: local mut &[u8]) uint !Error
    // Streams the 45-character `urn:uuid:...` form into `out` without heap allocation.
    + fn to_urn_into(out: Writer) uint !io:IoError
    // Returns the time a version 7 id was made, in milliseconds since the Unix epoch, or 0 for an id of another version.
    + fn unix_ms() uint
    // Returns the RFC 9562 layout variant encoded in byte 8.
    + fn variant() Variant
    // Returns the version digit: 4 for a random id, 7 for a time-ordered one, 5 or 3 for a name-based one, 8 for a custom id, and 0 for the nil and max ids.
    + fn version() uint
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
