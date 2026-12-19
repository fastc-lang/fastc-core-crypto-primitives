# fastc-core-crypto-primitives

> **Not implemented yet.** Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). There is no `crypto_primitives` module in the fastC compiler or its prelude, and this repository contains no code (`src/lib.fc` is comments only, and so is the `v0.1.0` release). The API below is a design plan, not a shipped surface.
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not.*

Cryptographic primitives for fastC — SHA-256, HMAC, constant-time
compare, secure random.

## Planned API

Design intent only. None of these functions exist yet, and the signatures may change before they ship.

```fc
use crypto_primitives::sha256;
//   (data: slice(u8)) -> arr(u8, 32)
//   FIPS 180-4 SHA-256 hash of `data`.

use crypto_primitives::hmac_sha256;
//   (key: slice(u8), data: slice(u8)) -> arr(u8, 32)
//   RFC 2104 HMAC built on SHA-256.

use crypto_primitives::constant_time_compare;
//   (a: slice(u8), b: slice(u8)) -> bool
//   Timing-attack-resistant byte equality. Runs in time
//   proportional to max(len(a), len(b)) regardless of where
//   the first differing byte sits.

use crypto_primitives::random_bytes;
//   (cap: ref(CapRand), n: usize) -> Vec[u8]
//   `n` bytes drawn from the OS CSPRNG. Requires `CapRand`.
```

## Planned usage

Illustrative only: this does not compile today.

```fc
use crypto_primitives::sha256;
use crypto_primitives::constant_time_compare;
use io::println;

fn main() -> i32 {
    let msg: slice(u8) = b"hello, fastc";
    let digest_a: arr(u8, 32) = sha256(msg);
    let digest_b: arr(u8, 32) = sha256(msg);

    if (constant_time_compare(digest_a[..], digest_b[..])) {
        println(cstr("digests match"));
    } else {
        println(cstr("digests differ"));
    }
    return 0;
}
```

## Capability policy (planned)

- `sha256`, `hmac_sha256`, `constant_time_compare` — pure. No
  capability token required; these touch only their arguments.
- `random_bytes` — requires `ref(CapRand)`. The token is minted in
  `mod caps` and threaded down to whichever scope needs entropy.
  Pulling randomness without `CapRand` is a compile-time error,
  not a runtime one.

## Security disclaimer

Nothing in this package exists yet. When implemented, the SHA-256 core
is planned to follow FIPS 180-4 and HMAC RFC 2104, but it will **not
be independently audited or certified** unless a release says so. Users with FIPS 140-3, NIST validation, or any
other compliance obligation should consult their auditor before
relying on it once it exists; the right move there is usually to wrap a vetted
native library through fastC's FFI rather than ship this code into
a regulated boundary.

`constant_time_compare` is designed to avoid data-dependent branches
and memory accesses on the supported targets, but timing-channel
freedom is a property of the whole stack (compiler, CPU, OS).
Treat it as a strong default, not a formal proof.

## Status

**Not implemented.** The `v0.1.0` tag and release contain no code. Planned for a 1.x release; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65).

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
