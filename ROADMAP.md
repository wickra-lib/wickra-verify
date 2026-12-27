# Roadmap

`wickra-verify` targets full wickra-grade parity with its sibling products
(`wickra-backtest` / `wickra-proof` / `wickra-screener`): the same versions, the
same structure, the same tests / fuzz / golden / examples / bindings / CI.

## Shipped

- [x] Repository scaffold, governance, supply-chain and licensing baseline.
- [x] `wickra-verify-core`: `Claim`, `Verdict`, canonicalization, tolerance-based
      field comparison, `verify()`, and the `command_json` boundary.
- [x] Reference CLI (`wickra-verify`): verify a claim against a data directory,
      text or JSON output, non-zero exit on refutal.
- [x] Ten language bindings over the JSON-over-C-ABI boundary -- native Rust,
      Python, Node.js, WASM, plus a C ABI hub for C, C++, C#, Go, Java, R.
- [x] Byte-exact golden corpus (honest + fudged claims), conformance /
      property / fuzz tests, benchmarks, one runnable example per language.
- [x] CI across all ten languages on three OSes; CodeQL, Scorecard, zizmor.
- [x] A static in-browser page without a server, in
      [`examples/wasm`](examples/wasm).
- [x] Releases to the language registries.

## Later

- Migrate canonicalization onto `wickra-proof` as a shared dependency, so a verdict
  and a proof take their fingerprint from the same code.

Trading tooling only -- no financial advice; see the disclaimer in the README.
