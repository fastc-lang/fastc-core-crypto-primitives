# fastc-core-crypto-primitives

> **This repository contains no code. The module lives in the fastC compiler's built-in prelude, as `mod crypto`, since 1.2 (unreleased).** It is on fastC `main` ([fastc-lang/fastC#138](https://github.com/fastc-lang/fastC/pull/138)) and ships with the 1.2 release; the 1.1 binary does not have it. `src/lib.fc` here is still comments only, and so is the `v0.1.0` release. The code will move here once the `fastc add` vendor flow lands; track [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65).
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not.*

Cryptographic primitives for fastC: SHA-256, HMAC-SHA-256,
constant-time compare, secure random bytes.

> **Security note.** Not audited and not certified (no FIPS 140-3, no
> NIST CAVP validation). It passes the NIST SHA-256 examples and RFC 4231
> HMAC test cases 1 to 7, but side-channel resistance is best effort only.
> For production secrets (keys, password hashing, tokens that guard money
> or personal data), call libsodium, or another vetted library, through
> fastC's FFI.

## API (fastC prelude, since 1.2)

No import or dependency is needed: every fastC program from a 1.2
compiler (or `main`) can call these. Bytes go in as `ref(Vec[u8])`
(text is `addr(s.data)` for a `Str s`); digests come back as a fresh
32-byte `Vec[u8]` the caller owns.

```fc
use crypto::sha256;                 // (data: ref(Vec[u8])) -> Vec[u8], 32 bytes, FIPS 180-4
use crypto::hmac_sha256;            // (key: ref(Vec[u8]), data: ref(Vec[u8])) -> Vec[u8], RFC 2104
use crypto::constant_time_compare;  // (a: ref(Vec[u8]), b: ref(Vec[u8])) -> bool
use crypto::random_bytes;           // (c: ref(CapRand), n: usize) -> Vec[u8], OS entropy

use crypto::Sha256;                 // streaming state
use crypto::sha256_new;             // () -> Sha256
use crypto::sha256_update;          // (ctx: mref(Sha256), data: ref(Vec[u8])) -> void
use crypto::sha256_finish;          // (ctx: mref(Sha256)) -> Vec[u8]; frees the state
```

The module is `crypto`, not `crypto_primitives`, and the signatures
differ from this README's earlier plan (`slice(u8)` in, `arr(u8, 32)`
out): fastC v1 slices have no length accessor and functions cannot
return arrays.

## Usage

```fc
fn main() -> i32 {
    let bundle: Caps = caps::init();
    let msg: Str = str::from_cstr(cstr("hello, fastc"));
    let a: Vec[u8] = crypto::sha256(addr(msg.data));
    let b: Vec[u8] = crypto::sha256(addr(msg.data));
    if (!crypto::constant_time_compare(addr(a), addr(b))) {
        return 1;
    }
    let key: Vec[u8] = crypto::random_bytes(addr(bundle.rand), cast(usize, 32));
    let tag: Vec[u8] = crypto::hmac_sha256(addr(key), addr(msg.data));
    let h: Str = hex::encode(addr(tag));
    str::write_line(addr(h));
    return 0;
}
```

## Capability policy

- `sha256`, `hmac_sha256`, `constant_time_compare` and the streaming
  functions are pure. No capability token.
- `random_bytes` requires `ref(CapRand)`. It reads the operating
  system's secure source through `rand::fill_bytes` (`getrandom(2)`,
  `arc4random_buf(3)`, WASI `random_get`) and traps if there is none.
  The token is minted in `main` by `caps::init()`; fabricating one is a
  compile-time error.

## Constant time, and its limits

`constant_time_compare` visits every byte position up to the longer
length and folds the differences into an accumulator tested once at the
end; its only branches compare the loop index with the (public)
lengths. The generated C has no early exit (fastC's test suite checks
it), and gcc and clang at `-O2` on x86-64 and AArch64 keep it that way
today. But a C compiler may, in principle, turn branch-free C into
branching machine code, and timing-channel freedom is a property of the
whole stack (compiler, CPU, OS). Buffers holding key material are
overwritten before they are freed, but a C compiler may remove those
stores. Treat all of this as a strong default, not a guarantee.

## Status

**Available in the fastC prelude since 1.2 (unreleased); this
repository has no code.** Documentation:
[fastc-core.md](https://github.com/fastc-lang/fastC/blob/main/documentation/docs/language/fastc-core.md#crypto-primitives).
The `v0.1.0` tag and release contain no code.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
