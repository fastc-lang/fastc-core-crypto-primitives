# AGENTS.md

**Status: this repository contains no code.** The module lives in the
fastC compiler's built-in prelude as `mod crypto` since 1.2 (unreleased;
on fastC `main`, fastc-lang/fastC#138). `src/lib.fc` is comments only,
and so is the `v0.1.0` tag. Track fastc-lang/fastC#65.

## For agents

- Call `crypto::sha256`, `crypto::hmac_sha256`,
  `crypto::constant_time_compare` and `crypto::random_bytes` directly
  (see `README.md`); they need a fastC 1.2 compiler or one built from
  `main`. There is no `crypto_primitives` module.
- Compare MACs and digests with `crypto::constant_time_compare`, never
  with `str::eq` or a loop that stops at the first difference.
- This code is not audited. For production secrets, call libsodium
  through `extern "C"` and say so.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them
  outside `mod caps`.
- Don't try to `fastc add` this repo: the consumption flow isn't
  wired, and there is no code here to vendor. The prelude has it.

## License

MIT.
