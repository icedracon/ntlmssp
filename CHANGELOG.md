# Changelog

All notable changes to `ntlmssp` will be documented in this file.

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
project adheres to [SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] — 2026-09-01

### Security

- Validate the complete 16-byte NTLM sealing signature, including version and
  expected sequence number, and reject checked-range overflow before slicing a
  hostile PDU.
- Reject out-of-range NTLM challenge target-info descriptors instead of
  silently treating them as empty.
- Zeroize RC4 state, directional signing/sealing keys, and sequence state on
  drop.
- Bound `zeroize` to its Rust-1.74-compatible 1.8 line so the declared MSRV
  remains enforceable after upstream adopted the 2024 edition.

### Added

- Add the fallible `Rc4::try_new` constructor for callers that accept dynamic
  key material; empty keys now have an explicit error path.

### Notes
- **Tier-1 crate stability audit in progress.** Every icedracon Rust crate
  that talks to Windows over the wire depends on this NTLMSSP client
  (NEGOTIATE / CHALLENGE / AUTHENTICATE flow, NTLMv2, MIC, sign+seal).
  A `1.0.0` declaration is on the roadmap — deliberately gated on:
  - A dedicated fuzz pass over `parse_challenge_target_info` /
    `parse_authenticate_message` with hostile `u32` length fields.
  - A cross-implementation byte-diff round-trip against a known-good
    NTLMv2 test vector set.
- Until then this crate is considered production-stable but not yet
  semver-frozen. No API break is planned.

## [0.1.0] — 2026-07-28

Initial release: pure-Rust NTLMSSP client.

### Added
- Full NEGOTIATE / CHALLENGE / AUTHENTICATE message roundtrip
  (MS-NLMP).
- NTLMv2 response computation (`NTOWFv2` + LM/NT response blob build)
  against a live Windows challenge.
- Session-key derivation + Message Integrity Code (MIC) generation.
- Sign+seal RC4 sealing (per-connection sequence + subkeys), the
  primitive DCE/RPC callers need for MS-RPCE sealed binds.
- Live-validated against Windows Server 2016/2019/2022/2025 through
  every downstream DCE/RPC + SMB2 client that consumes it.
