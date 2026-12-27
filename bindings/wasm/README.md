<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/npm.svg)](https://www.npmjs.com/package/wickra-verify-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — WASM

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for WASM. `npm install wickra-verify-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

Put a *Check this yourself* button next to a published backtest. The visitor's browser
runs the strategy over the candles again; neither has to leave the page, and your server
has no say in the verdict.

The backtest engine runs sequentially under WASM (no thread pool in a browser
sandbox), which is byte-identical to the native run — the exact cross-language
golden check.

## Install

```bash
npm install wickra-verify-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```sh
wasm-pack build --target web      # a page without a bundler; await init() before the first call
wasm-pack build --target nodejs   # for Node.js
```

## Quick start

```js
import { Verifier } from "wickra-verify-wasm";

const verifier = new Verifier(); // default tolerances; new Verifier('{"atol":1e-9,"rtol":1e-6}') to override

const claim = {
  strategy: {/* a wickra-backtest StrategySpec */},
  dataset_ref: { kind: "inline", data: { BTCUSDT: [/* candles */] } },
  claimed_report: {/* the report being checked (untrusted) */},
};

const verdict = JSON.parse(verifier.command(JSON.stringify({ cmd: "verify", claim })));
console.log(verdict.matches ? "VERIFIED" : verdict.mismatches);
```

### Commands

To show a visitor why a report fell, send the verdict on to `explain` and put its `text`
on the page. The fields of all four commands:
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier).
A command that is no JSON throws, everything else answers, `{ok: false, error}`
included. Free the verifier with `verifier.free()` when the page no longer needs it.

## Benchmark

There is no figure for a browser yet. The native build needs about 2.8 ms for 200 bars
and 12 ms for 1 000; expect more here, and run a long claim in a Web Worker
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://verify.wickra.org/api/wasm>
- **A page that does it:** [`examples/wasm/`](https://github.com/wickra-lib/wickra-verify/tree/main/examples/wasm)
- **Why the browser cannot disagree with Rust:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/DETERMINISM.md)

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
