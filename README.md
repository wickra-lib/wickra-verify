<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/status.svg)](https://github.com/wickra-lib/wickra-verify)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codeql.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/release.svg)](https://github.com/wickra-lib/wickra-verify/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/crates.svg)](https://crates.io/crates/wickra-verify-cli)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/pypi.svg)](https://pypi.org/project/wickra-verify/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/npm.svg)](https://www.npmjs.com/package/wickra-verify)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/nuget.svg)](https://www.nuget.org/packages/Wickra.Verify)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-verify)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-verify-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-verify)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/best-practices.svg)](https://www.bestpractices.dev/projects/18843)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/provenance.svg)](https://github.com/wickra-lib/wickra-verify/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/docs.svg)](https://verify.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/verified.svg)](golden/)

---

**Verify any backtest. Hand over a `(strategy, data, claimed report)` triple and
get a deterministic verdict — confirmed or refuted — that anyone can recompute in
ten languages.**

**Part of the [Wickra ecosystem](https://github.com/wickra-lib).** Built on the
same deterministic backtest engine and ten-language binding surface as
[wickra-backtest](https://github.com/wickra-lib/wickra-backtest),
[wickra-proof](https://github.com/wickra-lib/wickra-proof) and the rest.

How a claim is written and checked in your language is on **[verify.wickra.org](https://verify.wickra.org)**; what an indicator in a claimed strategy computes, on [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).

`wickra-verify` takes a **claim** — a strategy spec, the candle data it was run
over, and the `BacktestReport` someone says that run produced — and **recomputes
the report** with the pinned [`wickra-backtest`](https://github.com/wickra-lib/wickra-backtest)
engine. It then compares the claimed report against the fresh one, field by
field, within an explicit tolerance, and returns a **verdict**: `matches: true`
if every metric agrees, or a stable, sorted list of the exact mismatches if not.

It is a **free anti-fraud tool against doctored backtests** — not a hosted
service, not a SaaS, not a backend. A CLI plus ten language bindings, and an
optional **static** in-browser WASM demo. Nothing you submit ever leaves your
machine.

```rust
use wickra_verify_core::{verify, Claim, DatasetRef};

// A claim is the strategy, the candles it ran over, and the report someone
// says that run produced. `verify` recomputes the report and compares.
let claim = Claim {
    strategy: strategy_json,
    dataset_ref: DatasetRef::Inline { data: candles_by_symbol.clone() },
    claimed_report: claimed_report_json,
};
let verdict = verify(&claim, &candles_by_symbol)?;

// `matches` is the whole answer; `mismatches` names every field that differs.
// The same triple yields the same verdict in all ten languages, byte for byte.
assert!(!verdict.matches);
assert_eq!(verdict.mismatches[0].field, "fees_paid");
```

The same call from the command line, against the doctored claim shipped in
`examples/data` (exit 2 = refuted, which is what a CI gate wants):

```bash
cargo run -p wickra-verify-cli -- \
  --claim examples/data/claims/fudged.json \
  --data examples/data/candles
```

## Status

**0.2.3 — the current release.** It is on every registry named under
[Use in any language](#use-in-any-language); the command line tool comes with
`cargo install wickra-verify-cli`. What is planned stands in [ROADMAP.md](ROADMAP.md).

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — how the pieces fit together.
- [`docs/CLAIM_FORMAT.md`](docs/CLAIM_FORMAT.md) — the `Claim` and its embedded
  `StrategySpec` / `BacktestReport`.
- [`docs/VERDICT.md`](docs/VERDICT.md) — the `Verdict`, mismatches and tolerance.
- [`docs/CANONICALIZATION.md`](docs/CANONICALIZATION.md) — the hashing contract
  shared with wickra-proof.
- [`docs/DETERMINISM.md`](docs/DETERMINISM.md) — why the verdict is identical
  everywhere.
- [`docs/Cookbook.md`](docs/Cookbook.md) — recipes, including "gate a claim in
  CI: exit 2 = fraud".

## Determinism is the product

- **Recompute, never trust** — the verdict comes from re-running the backtest,
  not from comparing two supplied numbers. A fudged Sharpe, an inflated PnL, a
  quietly-changed parameter all surface as a concrete mismatch.
- **Explicit tolerance** — floats are compared within a fixed
  `atol + rtol·max(|a|,|b|)` tolerance (the `numpy.allclose` rule), never
  bitwise, so legitimate last-ULP noise never causes a false refutal.
- **Stable, sorted mismatches** — the mismatch list is ordered by field, so the
  verdict is byte-identical across all ten languages.
- **Canonical hashes** — every verdict carries the blake3 hashes of the claimed
  report, the recomputed report and the full inputs, under the same
  canonicalization [`wickra-proof`](https://github.com/wickra-lib/wickra-proof)
  uses; a verdict's `inputs_hash` equals the proof hash of the same inputs.

## Quickstart

`--claim` is a JSON/TOML Claim; `--data` a CSV or a directory of `<SYMBOL>.csv`
files (omit `--data` when the claim carries its candles inline). Exit 0 =
verified, 2 = refuted (CI-friendly), 1 = error; `--explain` renders the
mismatches and forces exit 0.

The example claim inflates `fees_paid`, so the verdict is **refuted** and names
the `fees_paid` mismatch — a fabricated number cannot pass a recomputation.

## Claim format

A **claim** is the assertion to be checked — "this strategy on this data produced
this report":

- **`strategy`** — the embedded [`wickra-backtest`](https://github.com/wickra-lib/wickra-backtest)
  `StrategySpec` (indicators, entry/exit rules, sizing, costs, risk).
- **`dataset_ref`** — where the candles come from: `inline` (embedded per symbol,
  fully self-contained) or `files` (named symbols resolved out of band).
- **`claimed_report`** — the `BacktestReport` the claimant asserts this run
  produced. **Untrusted**: verification recomputes and compares, so a doctored
  `claimed_report` cannot pass.

Full schema in [`docs/CLAIM_FORMAT.md`](docs/CLAIM_FORMAT.md).

## Verdict and tolerance

`verify` returns a `Verdict`:

- **`matches`** — `true` iff every compared field agrees within tolerance.
- **`mismatches`** — a field-sorted list of `{field, claimed, actual, delta}`.
- **`claimed_report_hash` / `actual_report_hash` / `inputs_hash`** — 64-hex
  blake3 digests over the canonical forms.
- **`engine_version`** — the `wickra-backtest` version the verdict was reached
  under.

Two floats count as equal when `|a − b| ≤ atol + rtol·max(|a|,|b|)`, with tight
defaults (`atol = 1e-9`, `rtol = 1e-6`) that absorb last-bit float noise and
nothing more. See [`docs/VERDICT.md`](docs/VERDICT.md).

## Canonicalization and hashing

The hashes are only as trustworthy as the serialization they run over, so
canonicalization is byte-for-byte the contract
[`wickra-proof`](https://github.com/wickra-lib/wickra-proof) uses (see
[`crates/wickra-verify-core/src/canon.rs`](crates/wickra-verify-core/src/canon.rs)): keys
sorted by code point, no structural whitespace, floats quantized to `1e-8` with
trailing zeros trimmed and whole values collapsed to integers, no `NaN`/`±inf`.
`blake3` over that canonical string yields each 64-hex hash. A verdict's
`inputs_hash` therefore equals the wickra-proof hash of the same inputs — the two
products share one determinism moat. See
[`docs/CANONICALIZATION.md`](docs/CANONICALIZATION.md).

## Anti-fraud use in CI

Because a refuted claim exits `2`, verification drops straight into a pipeline:

```bash
# Fails the job (exit 2) if the committed report does not match a fresh run.
wickra-verify --claim claim.json --data candles/
```

Wire this into a strategy repo's CI and a doctored `claimed_report` can never be
merged — the recomputation is the gate. Recipes in
[`docs/Cookbook.md`](docs/Cookbook.md).

## Use in any language

A `Verifier` takes one JSON command and answers with one JSON object, and the string is
the core's own in every language: `verify`, `explain`, `canonicalize` and `version`,
laid out in [`docs/VERDICT.md`](docs/VERDICT.md#the-commands-of-a-verifier). The
programs under [`examples/`](examples) all submit the same doctored claim.

| Language | Package | README |
| -------- | ------- | ------ |
| Rust | `cargo add wickra-verify-core` | [crate](crates/wickra-verify-core) |
| Python | `pip install wickra-verify` | [python](bindings/python/README.md) |
| Node.js | `npm install wickra-verify` | [node](bindings/node/README.md) |
| WASM | `npm install wickra-verify-wasm` | [wasm](bindings/wasm/README.md) |
| C / C++ | header and library from the [releases](https://github.com/wickra-lib/wickra-verify/releases) | [c](bindings/c/README.md) |
| C# | `dotnet add package Wickra.Verify` | [csharp](bindings/csharp/README.md) |
| Go | `go get github.com/wickra-lib/wickra-verify-go` | [go](bindings/go/README.md) |
| Java | `org.wickra:wickra-verify` | [java](bindings/java/README.md) |
| R | `wickraverify` from R-universe | [r](bindings/r/README.md) |

## Project layout

```
crates/wickra-verify-core          the library: claim + compare + canonicalize + verify
crates/wickra-verify-cli    reference CLI (verify), binary `wickra-verify`
crates/verify-bench         Criterion benchmarks
bindings/{c,python,node,wasm,go,csharp,java,r}   ten-language surface
golden/                     fixed claims -> expected verdicts (byte-exact)
examples/                   runnable per-language demos + static web demo
fuzz/                       cargo-fuzz targets (claim parse, compare, canonicalize, verify)
```

## Building everything from source
```bash
cargo build --workspace
cargo test --workspace --all-features
```

Each binding builds with its own toolchain; see `bindings/<lang>/README.md`. The
C-ABI consumers (C/C++, C#, Go, Java, R) need the C ABI library first:
`cargo build --release -p wickra-verify-c`.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-verify-core`** — unit tests for canonicalization (key ordering, float
  quantization, whitespace), the verify/round-trip path, tamper detection, and
  the engine-version pin. The golden fixtures in `golden/` are the anchor: the
  same `(spec, data)` pair must fold to the same canonical bytes and the same
  blake3 hash here as in every binding.
- **Every binding** judges the five claims of [`golden/`](golden), one honest and four
  doctored, and must return the stored verdicts to the byte: Python with pytest, Node with `node --test`, WASM
  with `wasm-bindgen-test`, C and C++ through `ctest`, C# with `dotnet test`,
  Go with `go test`, Java with JUnit, and R with the shipped `tests/smoke.R`
  plus the repository-level `tests/run_tests.R`.
- **`fuzz/`** — libfuzzer targets over the JSON boundary, run as a time-boxed
  smoke in CI. The goal is catching a regression in the harness, not
  discovering novel bugs; long campaigns belong on dedicated infrastructure.
- **Repository checks** — `scripts/check_version_sync.py`,
  `check_license_copies.py` and `check_readme_links.py` run in CI and assert
  what the repository ships rather than what it computes.

## Requirements

Rust **1.86** (workspace) / **1.88** (Node binding). Per-binding toolchains:
Python 3.9+, Node.js 22+, .NET 8, JDK 22+, Go 1.23+, R ≥ 4.1, and a C11/C++14
compiler with CMake for the C example.

## Benchmarks

Checking a claim costs what the backtest costs; the comparison and the hashes behind it
stay below a millisecond. Indicative times of `verify` on a Windows x86-64 machine:

| Bars | Indicators | Time |
|-----:|-----------:|-----:|
| 200 | 2 | ~2.8 ms |
| 1 000 | 2 | ~12 ms |
| 5 000 | 2 | ~79 ms |
| 5 000 | 10 | ~89 ms |

`cargo bench -p verify-bench` measures it on yours. [BENCHMARKS.md](BENCHMARKS.md) says
what each row does.

## Ecosystem

The recomputation is
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest), pinned to one
exact release so that a verdict never depends on which engine happens to be installed.
What to use when a claim is not the whole story:

- [**wickra-proof**](https://github.com/wickra-lib/wickra-proof) — publish your own
  backtest with a hash others can recompute, instead of judging theirs. The input hash
  is the same in both.
- [**wickra-zk**](https://github.com/wickra-lib/wickra-zk) — convince somebody of the
  result while the strategy and the candles stay with you.

Everything else from Wickra is at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md). Every change runs the full CI matrix (all
ten languages × three OSes) plus CodeQL, Scorecard and zizmor.

## Security

Report vulnerabilities per [SECURITY.md](SECURITY.md). The threat model is in
[THREAT_MODEL.md](THREAT_MODEL.md).

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

`wickra-verify` is research and engineering tooling, not financial advice. A
verdict attests only that a claimed report is (or is not) the deterministic
result of a given strategy over given data — it makes no claim about the quality,
profitability or future performance of any strategy, nor about whether the data
itself is genuine. Trading carries risk; you are responsible for your own
decisions. `wickra-verify` is free software you run yourself: no hosted service,
no data collection, no warranty.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-verify">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-verify/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-verify/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-verify star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/star-history.svg">
</p>
