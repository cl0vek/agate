# Changelog

## 0.1.0

First version.

- Base64 (RFC 4648): standard and URL-safe alphabets, padded and unpadded;
  `base64_encode`, `base64_encode_lines` (MIME and PEM line wrapping),
  strict `base64_decode`, `base64_decode_lenient`, `base64_encoded_len`,
  `base64_decoded_len_max`.
- Base32 (RFC 4648): standard and base32hex alphabets, padded and unpadded;
  `base32_encode`, `base32_encode_lines`, strict `base32_decode`,
  `base32_decode_ignore_case`, `base32_decode_lenient`, `base32_encoded_len`,
  `base32_decoded_len_max`.
- Hex: `hex_encode`, `hex_encode_upper`, `hex_decode`.
- Percent-encoding (RFC 3986): `percent_encode` and `percent_decode` with the
  `Component`, `Path` and `Form` sets.
- Typed decoding errors with byte offsets: `DecodeError`,
  `decode_error_offset`, `append_decode_error`.
- Fixed-width integers: `append_u16/u32/u64_be/le`, `read_u16/u32/u64_be/le`,
  `read_i16/i32_be/le`.
- LEB128 varints: `append_uvarint`, `append_svarint`, `read_uvarint`,
  `read_svarint`, with `Varint` and `VarintError`.
- Example: `codec`, a command-line encoder and decoder.
