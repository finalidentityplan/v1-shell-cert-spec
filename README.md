# Final Identity Plan v1 - Shell Certificate Encoding Specification

Website: [finalidentityplan.org](https://finalidentityplan.org)

Repository: https://github.com/finalidentityplan/v1-shell-cert-spec

This repository defines the byte-level shell encoding for a Final Identity
Plan certificate:

- canonical Crockford Base32;
- fragmented Data Matrix payloads;
- CRC-32 framing;
- reassembly rules;
- test vectors.

## Documents

| Document | Content |
|---|---|
| [01-transport.md](en/01-transport.md) | Fragment format, Base32, Data Matrix profiles |
| [02-vectors.md](en/02-vectors.md) | Certificate, Base32, and fragment vectors |

Chinese counterparts:

- [01-transport.md](zh/01-transport.md)
- [02-vectors.md](zh/02-vectors.md)

The certificate input is defined by the core specification:

https://github.com/finalidentityplan/v1-core-spec

## License

Copyright 2026 Final Identity Plan contributors.

Licensed under CC BY 4.0. See [LICENSE](LICENSE).
