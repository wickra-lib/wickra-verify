<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — R

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for R. `install.packages("wickraverify", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

For reviewers: a paper reports a backtest, its strategy and its prices are public, and
you want to know whether the table is what they give. One call recomputes it.

## Install

```r
install.packages("wickraverify", repos = "https://wickra-lib.r-universe.dev")
```

This compiles a few lines of C (Rtools on Windows) and downloads the verifier of the same
version. One from your own checkout is used instead when these are set:

```sh
cargo build -p wickra-verify-c --release
export WKVERIFY_INC=/path/to/bindings/c/include
export WKVERIFY_LIB=/path/to/target/release     # also on LD_LIBRARY_PATH, or PATH on Windows
R CMD INSTALL bindings/r
```

## Quick start

The three parts are JSON text, for example from `readLines` on the authors' files:

```r
library(wickraverify)

verifier <- wkverify_new()

claim <- paste0(
  '{"strategy":', strategy_spec, ',',              # a wickra-backtest StrategySpec
  '"dataset_ref":{"kind":"inline","data":', data, '},',
  '"claimed_report":', report, '}'                 # the report being checked (untrusted)
)
verdict <- wkverify_command(verifier, paste0('{"cmd":"verify","claim":', claim, '}'))
cat(verdict)  # the full Verdict as JSON
```

### Commands

Pass the verdict to `explain` for a sentence you can quote in a review. Its fields, and
the place for prices that are not inside the claim, are in
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier).
R raises an error only for a broken call; a strategy that cannot be run is reported in
the string, as `"ok":false`.

## Benchmark

Twenty years of daily prices are about 5 000 bars, and the core judges a claim over them
in some 79 ms, 89 with ten indicators. The package has it done twice per call, the first
time only to size the string, so expect double
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://verify.wickra.org/api/r>
- **Example:** [`examples/r/verify.R`](https://github.com/wickra-lib/wickra-verify/blob/main/examples/r/verify.R)
- **Candles, strategy and report as JSON:** [CLAIM_FORMAT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/CLAIM_FORMAT.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-verify/blob/main/SECURITY.md>.

## Disclaimer

`wickra-verify` is research and engineering tooling, not financial advice. A
verdict attests only that a claimed report is (or is not) the deterministic
result of a given strategy over given data — it makes no claim about the quality,
profitability or future performance of any strategy, nor about whether the data
itself is genuine. Trading carries risk; you are responsible for your own
decisions. `wickra-verify` is free software you run yourself: no hosted service,
no data collection, no warranty.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-verify/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-verify/blob/main/LICENSE-MIT) at your option.
