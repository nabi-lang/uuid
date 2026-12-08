<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# uuid

[![CI](https://github.com/nabi-lang/uuid/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/uuid/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/uuid?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/uuid) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

UUIDs ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) for Nabi:
random version 4, time-ordered version 7 that increases within the
process, name-based versions 3 and 5, version 8 from your own bits, and
versions 1 and 6 from their fields. Reads the hyphenated, simple, braced
and URN forms in either case, writes each of them, and says what is
wrong with a text that is not a UUID.

A `Uuid` is two `u64`s: it is `Copy`, hashes cheaply, and orders as its
16 bytes do, so version 7 UUIDs sort by creation time.

## Add it

```sh
nabi add uuid
```

Needs Nabi 0.1.14 or later.

## Usage

```nabi
use uuid::{Uuid, Version};

let id = Uuid::v7();                  // 019b0c3e-5f2a-7c41-9a6e-...
let later = Uuid::v7();
assert(id < later);                   // each one sorts after the last

let key = Uuid::v4();                 // 122 bits from the OS
let name = Uuid::v5(uuid::NAMESPACE_DNS, "www.example.com");
assert(name.to_str() == "2ed6657d-e927-568b-95e1-2665a8aea6a2");

let u = try! uuid::parse("URN:UUID:017F22E2-79B0-7CC3-98C4-DC0C0C07398F");
assert(u.version() == Version::SortRand);
assert(u.unix_ms() == 1645557742000);
println(f"{key} {key.simple()} {u.braced()}");
```

A text that is not a UUID gives a `UuidError` naming the character and
what to write:

```nabi
let u = try uuid::parse("f81d4fae-7dec-11d0-a765-00a0c91e6bfg") catch e {
    // `g` at character 36 is not a hex digit; a UUID has only the hex digits 0-9 and a-f
    assert(e.position() == 36);
    return;
};
```

Version 4 and the random bits of version 7 come from the OS's secure
source (`std::random`). `Uuid::v7` keeps a 42-bit counter after the
millisecond (RFC 9562 section 6.2, method 1): within one millisecond,
across threads, or when the clock steps back, each UUID is greater than
the last. `Monotonic` is such a source of your own, with `next_at(ms)`
for a clock you choose.

## Docs

https://docs.nabi-lang.org/packages/uuid/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
