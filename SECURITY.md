# Security Policy

## Supported Versions

Only the latest release of libtropic-go is supported with security fixes.

| Version | Supported |
|---------|-----------|
| latest  | Yes       |
| older   | No        |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please report security vulnerabilities privately using [GitHub Security Advisories](https://github.com/tropicsquare/libtropic-go/security/advisories/new).

You can expect an initial response within 5 business days. We will keep you informed as we investigate and work toward a fix.

## Security Considerations

This library is a host-side driver for the TROPIC01 secure element. It implements the Noise_KK1_25519_AESGCM_SHA256 session protocol and handles cryptographic key material.

- **Pre-shared keys** in `tropic01/keys` are well-known engineering/production pairing keys published by Tropic Square. Do not use these as secret keys in your application.
- **Transport security** is provided by the L3 Noise session layer; the underlying SPI/USB transport is untrusted by design.
- For a full description of the TROPIC01 security model, refer to the [Tropic Square documentation](https://tropicsquare.com/tropic01).
