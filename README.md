# Agate

Binary-to-text encodings and byte-order helpers for Cave: Base64, Base32 and
hex (RFC 4648), percent-encoding (RFC 3986), fixed-width big- and
little-endian integers, and LEB128 varints. Every function reads a byte
slice and appends to a buffer you own; decoders are strict by default and
report the kind and byte offset of the first problem.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:agate=../agate/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`agate::base64_encode`). Import
the enums whose variants you write: `use agate::Base64`, `use agate::Base32`,
`use agate::PercentSet`, `use agate::DecodeError`. `match` arms on an error
need no import.

Agate uses only `std`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Base64

```cave
use agate::Base64

fn main() -> i32 {
    let data = std::bytes_from_str("hello, world")

    var text: bytes = seq_new()
    agate::base64_encode(Base64::Standard, &data, &mut text)
    print(&text)                                // aGVsbG8sIHdvcmxk

    var back: bytes = seq_new()
    match agate::base64_decode(Base64::Standard, &text, &mut back) {
        Ok(n) => { print(n) }                   // 12
        Err(e) => { return 1 }
    }
    print(&back)                                // hello, world

    var token: bytes = seq_new()
    agate::base64_encode(Base64::UrlSafeNoPad, text[0:5], &mut token)
    print(&token)                               // YUdWc2I
    return 0
}
```

The variant chooses the alphabet and the padding: `Standard`,
`StandardNoPad`, `UrlSafe`, `UrlSafeNoPad`. Encoders only append, so several
pieces can be written into one buffer. The input is any `&[u8]`: `&buf` or
a slice `buf[i:j]`.

### Errors

`base64_decode` accepts exactly what `base64_encode` writes for the same
variant, and nothing else. A failed decode leaves `out` as it was.

```cave
use agate::Base64

fn main() -> i32 {
    let input = std::bytes_from_str("aGVsbG8sIHdvcmxk!")
    var out: bytes = seq_new()
    match agate::base64_decode(Base64::Standard, &input, &mut out) {
        Ok(n) => { print(&out) }
        Err(e) => {
            match e {
                InvalidByte(at) => { print(at) }            // 16
                _ => { }
            }
            var msg: bytes = seq_new()
            agate::append_decode_error(&mut msg, e)
            print(&msg)                                     // invalid byte at offset 16
            print(len(out))                                 // 0
        }
    }
    return 0
}
```

| Error | Meaning of the offset | Example (standard, padded) |
|---|---|---|
| `InvalidByte(at)` | the byte that is not in the alphabet (white space included) | `Zm9v\n` is `InvalidByte(4)` |
| `InvalidLength(at)` | where the symbols stop, when their count cannot encode whole bytes | `Q` is `InvalidLength(1)` |
| `InvalidPadding(at)` | a `=` that should not be there, or where padding is missing | `QQ` is `InvalidPadding(2)`, `QQ===` is `InvalidPadding(4)` |
| `NonCanonical(at)` | the last symbol, whose unused low bits are not zero | `QR==` is `NonCanonical(1)` (`QQ==` is the encoding of `A`) |
| `TrailingData(at)` | the first byte after the padding | `QQ==QQ==` is `TrailingData(4)` |
| `InvalidEscape(at)` | the `%` not followed by two hex digits (`percent_decode` only) | `a%zz` is `InvalidEscape(1)` |

When an input has several problems, the one at the lowest offset is
reported. `decode_error_offset(e)` gives the offset of any error, and
`append_decode_error(&mut msg, e)` a one-line description.

### MIME and PEM

`base64_encode_lines` breaks the output into lines; every line is ended,
the last one too. `base64_decode_lenient` skips ASCII white space and does
not insist on padding, which is what MIME and PEM bodies need. It is still
strict about the alphabet and the unused bits, and its offsets count every
input byte.

```cave
use agate::Base64

fn main() -> i32 {
    let key = std::bytes_from_str("0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ")
    var pem: bytes = seq_new()
    std::append_str(&mut pem, "-----BEGIN DEMO-----\n")
    agate::base64_encode_lines(Base64::Standard, &key, 64, false, &mut pem)
    std::append_str(&mut pem, "-----END DEMO-----\n")
    let w = fs::write_all(1, &pem)

    // The body is lines 2 and 3: decode it, line breaks and all.
    let start = std::bytes_find_str(&pem, "\n", 0) + 1
    let end = std::bytes_find_str(&pem, "-----END", start)
    var back: bytes = seq_new()
    match agate::base64_decode_lenient(Base64::Standard, pem[start:end], &mut back) {
        Ok(n) => { print(std::bytes_eq(&back, &key)) }      // true
        Err(e) => { return 1 }
    }
    return 0
}
```

For MIME (RFC 2045) use `width` 76 and `crlf` true.

### Base32, hex and percent-encoding

```cave
use agate::Base32
use agate::PercentSet

fn main() -> i32 {
    let data = std::bytes_from_str("foobar")
    var out: bytes = seq_new()

    agate::base32_encode(Base32::Standard, &data, &mut out)
    push(out, '\n')
    agate::hex_encode(&data, &mut out)
    push(out, '\n')

    let query = std::bytes_from_str("caf\xc3\xa9 & cr\xc3\xa8me/br\xc3\xbbl\xc3\xa9e")
    agate::percent_encode(PercentSet::Component, &query, &mut out)
    push(out, '\n')
    agate::percent_encode(PercentSet::Path, &query, &mut out)
    push(out, '\n')
    agate::percent_encode(PercentSet::Form, &query, &mut out)
    push(out, '\n')
    let w = fs::write_all(1, &out)

    // A secret typed by a person: lower case, spaced, unpadded.
    let typed = std::bytes_from_str("mzxw 6ytb oi")
    var secret: bytes = seq_new()
    match agate::base32_decode_lenient(Base32::Standard, &typed, &mut secret) {
        Ok(n) => { print(&secret) }                         // foobar
        Err(e) => { return 1 }
    }
    return 0
}
```

`base32_decode` accepts upper case only, as RFC 4648 writes it.
`base32_decode_ignore_case` differs only in accepting lower case;
`base32_decode_lenient` also skips white space and makes padding optional.

`hex_decode` accepts either case, mixed freely, and nothing but hex digits.

The three percent-encoding sets:

| Set | Left as they are | Use |
|---|---|---|
| `Component` | `A-Z a-z 0-9 - . _ ~` | one path segment, query key or value |
| `Path` | those, and `/ : @ ! $ & ' ( ) * + , ; =` | a whole path, keeping its `/` |
| `Form` | `A-Z a-z 0-9 * - . _`; a space becomes `+` | `application/x-www-form-urlencoded` |

`percent_decode` turns every `%XX` into a byte and copies everything else;
with `Form` it also turns `+` into a space. Its result can be any bytes,
including NUL and invalid UTF-8, so check it (`is_utf8`, `std::try_to_str`)
before using it as text.

### Integers and varints

Cave has `i32`, `i64` and `u8` only, so:

| Wire type | Cave type | Notes |
|---|---|---|
| unsigned 16-bit | `i32` | readers return 0..65535 |
| signed 16-bit | `i32` | `read_i16_*` return -32768..32767 |
| unsigned 32-bit | `i64` | readers return 0..4294967295 |
| signed 32-bit | `i32` | `read_i32_*` |
| 64-bit, signed or unsigned | `i64` | the same 64 bits; an unsigned value from 2^63 up reads as negative |

The writers take the low 16, 32 or 64 bits of their argument and ignore the
rest, so signed values are written with the same functions
(`append_u16_be(&mut out, -2)` writes `FF FE`; widen an `i32` with
`as i64` for `append_u32_*`). The readers take an offset and return `None`
when it is negative or too few bytes remain.

```cave
use std::Option

// A record: a big-endian u16 kind, a little-endian u32 id, a varint count
// and a zig-zag varint delta.
fn write_record(out: &mut bytes) {
    agate::append_u16_be(out, 513)
    agate::append_u32_le(out, 4000000000)
    agate::append_uvarint(out, 300)
    agate::append_svarint(out, -2)
}

// Returns the number of bytes read, or `None` if the record is cut short
// or malformed.
fn read_record(src: &[u8]) -> Option<i32> {
    let kind = agate::read_u16_be(src, 0)?
    let id = agate::read_u32_le(src, 2)?
    var at = 6
    match agate::read_uvarint(src, at) {
        Ok(v) => {
            print(v.value)                      // 300
            at += v.len
        }
        Err(e) => { return Option::None }
    }
    match agate::read_svarint(src, at) {
        Ok(v) => {
            print(v.value)                      // -2
            at += v.len
        }
        Err(e) => { return Option::None }
    }
    print(kind)                                 // 513
    print(id)                                   // 4000000000
    return Option::Some(at)
}

fn main() -> i32 {
    var buf: bytes = seq_new()
    write_record(&mut buf)
    var hex: bytes = seq_new()
    agate::hex_encode(&buf, &mut hex)
    print(&hex)                                 // 020100286beeac0203
    match read_record(&buf) {
        Some(n) => { print(n) }                 // 9
        None => { return 1 }
    }
    match read_record(buf[0:7]) {
        Some(n) => { return 1 }
        None => { print("cut short") }
    }
    return 0
}
```

Varints are LEB128: 7 bits per byte, low group first. `append_svarint`
zig-zags first (0, -1, 1, -2 become 0, 1, 2, 3), as protobuf's `sint64`
does. The readers return a `Varint { value, len }` and accept only the
shortest encoding of a value.

## API

Types:

| Type | Variants or fields |
|---|---|
| `enum Base64` | `Standard`, `StandardNoPad`, `UrlSafe`, `UrlSafeNoPad` |
| `enum Base32` | `Standard`, `StandardNoPad`, `Hex`, `HexNoPad` |
| `enum PercentSet` | `Component`, `Path`, `Form` |
| `enum DecodeError` | `InvalidByte(i32)`, `InvalidLength(i32)`, `InvalidPadding(i32)`, `NonCanonical(i32)`, `TrailingData(i32)`, `InvalidEscape(i32)` |
| `enum VarintError` | `Truncated`, `Overlong`, `Overflow` |
| `struct Varint` | `value: i64`, `len: i32` |

Functions:

| Function | What it does |
|---|---|
| `base64_encode(variant: Base64, src: &[u8], out: &mut bytes)` | Appends the encoding of `src` on one line. |
| `base64_encode_lines(variant: Base64, src: &[u8], width: i32, crlf: bool, out: &mut bytes)` | The same in lines of `width` characters ended by CR LF or LF; `width` below 1 means no breaks. |
| `base64_decode(variant: Base64, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Strict decode; returns the number of bytes appended. |
| `base64_decode_lenient(variant: Base64, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Decode skipping ASCII white space, padding optional. |
| `base64_encoded_len(variant: Base64, n: i32) -> i64` | Exact length of the encoding of `n` bytes, without line breaks. |
| `base64_decoded_len_max(n: i32) -> i32` | Upper bound on the bytes decoded from `n` input bytes. |
| `base32_encode(variant: Base32, src: &[u8], out: &mut bytes)` | Appends the encoding of `src` on one line, upper case. |
| `base32_encode_lines(variant: Base32, src: &[u8], width: i32, crlf: bool, out: &mut bytes)` | The same in lines. |
| `base32_decode(variant: Base32, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Strict decode, upper case only. |
| `base32_decode_ignore_case(variant: Base32, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Strict decode accepting either case. |
| `base32_decode_lenient(variant: Base32, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Either case, white space skipped, padding optional. |
| `base32_encoded_len(variant: Base32, n: i32) -> i64` | Exact length of the encoding of `n` bytes, without line breaks. |
| `base32_decoded_len_max(n: i32) -> i32` | Upper bound on the bytes decoded from `n` input bytes. |
| `hex_encode(src: &[u8], out: &mut bytes)` | Two lower-case hex digits per byte. |
| `hex_encode_upper(src: &[u8], out: &mut bytes)` | Two upper-case hex digits per byte. |
| `hex_decode(src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Decodes hex digits in either case. |
| `percent_encode(set: PercentSet, src: &[u8], out: &mut bytes)` | Escapes every byte `set` does not keep as `%XX`, upper-case hex. |
| `percent_decode(set: PercentSet, src: &[u8], out: &mut bytes) -> Result<i32, DecodeError>` | Unescapes `%XX`; with `Form`, `+` becomes a space. |
| `decode_error_offset(e: DecodeError) -> i32` | The offset an error carries. |
| `append_decode_error(out: &mut bytes, e: DecodeError)` | Appends a description such as `invalid byte at offset 12`. |
| `append_u16_be(out: &mut bytes, value: i32)`, `append_u16_le` | Appends the low 16 bits, big- or little-endian. |
| `append_u32_be(out: &mut bytes, value: i64)`, `append_u32_le` | Appends the low 32 bits. |
| `append_u64_be(out: &mut bytes, value: i64)`, `append_u64_le` | Appends all 64 bits. |
| `read_u16_be(src: &[u8], at: i32) -> Option<i32>`, `read_u16_le` | Reads 2 bytes at `at` as 0..65535. |
| `read_i16_be(src: &[u8], at: i32) -> Option<i32>`, `read_i16_le` | Reads 2 bytes at `at` as -32768..32767. |
| `read_u32_be(src: &[u8], at: i32) -> Option<i64>`, `read_u32_le` | Reads 4 bytes at `at` as 0..4294967295. |
| `read_i32_be(src: &[u8], at: i32) -> Option<i32>`, `read_i32_le` | Reads 4 bytes at `at` as a signed `i32`. |
| `read_u64_be(src: &[u8], at: i32) -> Option<i64>`, `read_u64_le` | Reads 8 bytes at `at` as the `i64` with those bits. |
| `append_uvarint(out: &mut bytes, value: i64)` | Appends an unsigned LEB128 varint (1 to 10 bytes). |
| `append_svarint(out: &mut bytes, value: i64)` | Appends a zig-zag signed varint. |
| `read_uvarint(src: &[u8], at: i32) -> Result<Varint, VarintError>` | Reads an unsigned varint at `at`. |
| `read_svarint(src: &[u8], at: i32) -> Result<Varint, VarintError>` | Reads a zig-zag signed varint at `at`. |

The codecs take the input first and `out` last; the `append_*` integer
writers take `out` first, as `std::append_*` do.

## Behaviour and limits

- No function traps on any input. Bad input is an `Err` or a `None`.
- Every function takes time linear in its input and allocates nothing but
  the growth of `out`. A failed decoder removes what it had appended, which
  is also linear.
- Empty input encodes to nothing and decodes to `Ok(0)`.
- A Cave buffer cannot be longer than 2147483647 bytes. Base64 of more than
  1610612733 bytes, or Base32 of more than 1342177275, would be longer than
  that; `base64_encoded_len` and `base32_encoded_len` return an `i64` so
  that you can check first. This limit was computed, not exercised: the
  largest input tested is 50 MB.
- The lenient decoders accept one alphabet, the variant's. They do not
  accept a mix of standard and URL-safe symbols.
- There is no streaming interface: each call handles a whole input. To
  decode in pieces, cut strict Base64 at multiples of 4 symbols (Base32: 8).
- The `Form` set follows the URL Standard's
  `application/x-www-form-urlencoded` serializer, so `~` is escaped and `*`
  is not; `Component` follows RFC 3986.
- There is no helper for printing or comparing an unsigned 64-bit value
  held in an `i64`.
- Speed: the `codec` example, built with `cave build --release`, encodes
  and decodes Base64 at roughly 40 MB/s on the development machine, file
  I/O included; the unoptimized binary that `quarry build` produced is about five
  times slower.

## The example

`examples/codec` is a command-line encoder and decoder:

```sh
quarry build --compiler /path/to/cave --manifest examples/codec/quarry.manifest
./examples/codec/quarry-out base64 FILE          # like `base64 FILE`
./examples/codec/quarry-out -d base64 FILE       # like `base64 -d FILE`
printf 'hello' | ./examples/codec/quarry-out hex # 68656c6c6f
```

The formats are `base64`, `base64url`, `base32`, `base32hex`, `hex` and
`url`. Without a file, or with `-`, it reads standard input. A decoding
error prints its offset on standard error and exits 1.

Its output was compared with GNU coreutils 9.12 `base64` and `base32`,
`xxd -p`, `od` and Python's `base64.b32hexencode` and `urllib.parse.quote`
on eleven inputs from 0 to 100001 bytes, in both directions.

## Tests

```sh
cave test tests/agate_test.cave --dep agate=src
```

111 tests. They use the RFC 4648 section 10 test vectors for Base64, Base32,
base32hex and base16, check every error kind with its offset, round-trip
all 256 byte values and every length from 0 to 70 in every variant, and
check the decoders exhaustively on short strings and on pseudo-random bytes.

## License

MIT or Apache-2.0, at your option.
