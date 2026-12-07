# Final Identity Plan v1: Shell Certificate Encoding Specification

Website: [finalidentityplan.org](https://finalidentityplan.org)

The certificate input is defined by the core specification:

https://github.com/finalidentityplan/v1-core-spec

This document defines two transport encodings for certificate bytes:

1. Crockford Base32 text;
2. Data Matrix fragments.

## 1. Input

The input is a complete certificate byte string:

```
Certificate = FIP01CRT || H || Z
```

Its length, fields, and validation rules are defined by the core
specification. This document treats `Certificate` as an opaque byte string
`C`, with `n = len(C)`.

All multi-byte integers are unsigned little-endian.

## 2. Crockford Base32

### 2.1 Alphabet

```
0123456789ABCDEFGHJKMNPQRSTVWXYZ
```

Encoding:

1. start at the first byte of `C` and take 8 bits in big-endian bit order;
2. emit one character per 5 bits;
3. if fewer than 5 bits remain, pad on the right with zero bits and emit one
   character;
4. do not add `=` padding.

The output length is:

```
ceil(8 * n / 5)
```

Characters are uppercase. No spaces, hyphens, or line breaks are inserted.
A display layer may group the output in fives, but grouping is not data.

### 2.2 Decoding

A decoder MUST:

- accept ASCII uppercase letters and digits;
- ignore ASCII spaces and `-`;
- map `I` and `L` to `1`, and `O` to `0`;
- reject characters outside the alphabet;
- reject non-zero trailing padding bits;
- accept input without grouping spaces.

The decoded bytes MUST equal the original `C` byte for byte.

## 3. Data Matrix Fragments

### 3.1 Fragment Format

Each fragment payload is:

```
total(2 B, LE)
|| index(2 B, LE)
|| data
|| crc32(4 B, LE)
```

- `total`: total fragment count `N`;
- `index`: zero-based fragment number;
- `data`: contiguous slice of `C`;
- `crc32`: CRC-32/ISO-HDLC over `total || index || data`.

CRC parameters:

```
width        = 32
polynomial   = 0x04C11DB7 (reflected 0xEDB88320)
initial      = 0xFFFFFFFF
xorout       = 0xFFFFFFFF
reflect in   = true
reflect out  = true
```

`crc32` is stored as four little-endian bytes.

### 3.2 Fragmentation

```
N = ceil(n / chunk)
```

- fragment `i` carries `C[i*chunk : min((i+1)*chunk, n)]`;
- the last fragment MAY be shorter than `chunk`;
- empty fragments are prohibited;
- `N` MUST be within the profile's maximum fragment count.

### 3.3 Data Matrix Profiles

| Profile | Symbol | Data chunk `chunk` | Max fragments | Payload limit | Quiet zone |
|---|---|---:|---:|---:|---:|
| `DM52` | ECC 200 52×52 | 120 B | 8 | 128 B | 2 modules |
| `DM64` | ECC 200 64×64 | 160 B | 8 | 168 B | 2 modules |

- ECC 200 byte mode is used.
- Data Matrix structured append is not used.
- Fragment boundaries are defined here, not by the symbol layer.
- Each fragment is an independent Data Matrix symbol.

## 4. Reassembly

A verifier MUST:

1. check that `total` is in 1..8;
2. check that `index` is in 0..total-1;
3. check that all fragments are present and none is duplicated;
4. recompute CRC-32 for each fragment and require equality;
5. concatenate `data` in ascending `index` order;
6. require the result to equal the original `C` byte for byte;
7. reject the whole input on any missing, duplicate, out-of-range, CRC,
   or length error.

Base32 and Data Matrix are two encodings of the same certificate. Bytes from
the two sources MUST NOT be mixed.

## 5. Conformance

An implementation MUST pass:

- Base32 encode/decode round trips;
- fragment/reassemble round trips for arbitrary byte strings;
- CRC tamper rejection;
- missing, duplicate, and out-of-range fragment rejection;
- `DM52` and `DM64` boundary cases;
- the certificate, Base32, and fragment vectors.

Test vectors are in [02-vectors.md](02-vectors.md).
