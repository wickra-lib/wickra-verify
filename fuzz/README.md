# Fuzzing Wickra Verify

A claim comes from somebody who may want to cheat, so everything in it is hostile until
it is recomputed. Three [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html)
targets throw bytes at the parts that read it; the fourth makes sure honest people are
believed.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `claim_parse` | Arbitrary bytes as a `Claim`, in JSON and in TOML, and as a `Config`. |
| `compare_reports` | Any two JSON values under a range of tolerances. A value must equal itself, and swapping the two may change only the sign of the delta. |
| `canonicalize` | Any JSON value. Its canonical form must canonicalize to itself. |
| `verify_roundtrip` | Random but valid candles under a fixed strategy: the true report must verify, twice, without a mismatch. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu claim_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu compare_reports
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu canonicalize
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu verify_roundtrip
```

They run until you stop them. CI stops each after half a minute:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu claim_parse -- -max_total_time=30
```

A claim that cannot be read is an `Err`. A crash would be a way to keep a verdict from
being spoken.
