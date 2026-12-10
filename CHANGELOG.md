# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (2026-12-08)

First release.

- `Uuid`: 16 bytes as two `u64`s; `Copy`, ordered and hashed by its bytes.
- `Uuid::v4` from the OS's secure random source.
- `Uuid::v7`: Unix milliseconds and a 42-bit counter, increasing within
  the process across threads and clock steps back; `Monotonic` for a
  source of your own; `v7_at` and `v7_from` for a given time.
- Name-based `v3` (MD5) and `v5` (SHA-1), the RFC's namespaces, `v8`
  from custom bytes, `v1` / `v6` from their fields.
- `version`, `variant`, `unix_ms`, `gregorian_ticks`, `clock_seq`,
  `node`; `nil` and `max`.
- `parse` of the hyphenated, simple, braced and URN forms in either case,
  with errors that name the character and what to write; `to_str`,
  `to_upper`, `simple`, `braced`, `urn`, `Display`, `FromStr`.
- Tested against RFC 9562 Appendix A. Pure Nabi, every target including
  wasm. Needs Nabi 0.1.14 or later.
