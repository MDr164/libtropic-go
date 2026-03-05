# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- GitHub Actions CI workflow (build, test with race detector, vet, format, lint)
- GitHub Actions security workflow (govulncheck, gosec with SARIF output)
- golangci-lint configuration (`.golangci.yml`) with strict rules
- Dependabot configuration for automated Go module and Actions updates
- `CONTRIBUTING.md` with development setup and code style guidelines
- `SECURITY.md` with supported versions and vulnerability reporting process
- Firmware compatibility table in `README.md`
- CI and Go Reference badges in `README.md`

### Fixed
- `go.mod` minimum Go version corrected from `1.26` to `1.25`
- `README.md` Go version requirement corrected to "Go 1.25 or later"
- `gofmt` compliance in `tropic01/errors.go` and `tropic01/l2.go`
- Import paths in `README.md` quick-start example updated to canonical module path

## [0.1.0] - 2026-03-05

Initial release aligned with libtropic v3.2.0.

### Added
- Full TROPIC01 communication protocol implementation (L1/L2/L3)
- L3 Noise_KK1_25519_AESGCM_SHA256 encrypted session support
- Public device API: `Ping`, `SessionStart/Abort`, ECC key management, ECDSA/EdDSA signing, R-Memory, R-Config, I-Config, monotonic counters, `MacAndDestroy`, `RandomValueGet`
- Device information API: `GetInfo`, `GetInfoChipID`, firmware version reads, certificate store
- HAL implementations: Linux spidev+GPIO v2, USB devkit (CDC ACM), test simulator
- Minimal ASN.1 DER parser for certificate chain extraction
- Pre-shared pairing keys for engineering sample and production chips
- Example CLI (`cmd/tropic01-example-usb-devkit`) demonstrating common operations
- `LOWLEVEL.md` detailed API reference and protocol overview
