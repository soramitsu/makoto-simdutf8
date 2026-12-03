# UTF-8 validation

`simdutf8::valid_utf8(data, at, end)` checks the half-open byte range
`[at, end)`. It rejects reversed or out-of-bounds ranges and accepts empty
in-bounds ranges. Bytes outside the range cannot complete a truncated scalar.

The public contract equates the result with `accepts` in
[`simdutf8.spec.mkt`](src/simdutf8.spec.mkt). The model consumes ASCII and
short multibyte sequences one scalar at a time. At a non-ASCII byte with at
least 16 bytes remaining, it checks eight-byte little-endian blocks. Each
block carries the previous word so continuation checks cross word boundaries.
The final zero-padded block exposes missing continuations, including when
the input ends exactly on a block boundary.

The loop proofs preserve the decision for the unconsumed suffix. The
cross-word example separately checks each packed word, a valid sequence,
truncation, an overlong encoding and a scalar above U+10FFFF. The block model
uses the same bit masks as the implementation. Equivalence of those masks
to an independent Unicode grammar and correctness of native code generation
are outside these source contracts.

Run the checks from the repository root.

```sh
kamotsu test --native
kamotsu prove
```

Run `cargo test -p kamotsu --test utf8_words` in the Makoto compiler checkout to exercise its native backend.

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `simdutf8`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-simdutf8.git simdutf8
kamotsu --package simdutf8 check
kamotsu --package simdutf8 test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
simdutf8 = { path = "../simdutf8" }
```

## License

[Apache License 2.0](LICENSE).
