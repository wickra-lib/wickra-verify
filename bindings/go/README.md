<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-verify-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — Go

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Go. `go get github.com/wickra-lib/wickra-verify-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Turn "trust me, it made 40 percent" into a test: strategy, candles and claimed report go
in, and what comes out is either agreement or the figures that were made up.

## Install

```bash
go get github.com/wickra-lib/wickra-verify-go     # needs cgo and a C compiler
```

The verifier for each platform is in the module. A program built for Windows needs
`wickra_verify.dll` beside it or on `PATH`; on Linux and macOS the path is linked in.

### Building from this repository (contributors)

```bash
cargo build -p wickra-verify-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_verify.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

`strategySpec`, `data` and `report` can be `json.RawMessage` straight out of the files
you were sent:

```go
package main

import (
    "encoding/json"
    "fmt"

    wickra "github.com/wickra-lib/wickra-verify-go"
)

func main() {
    v := wickra.New()
    defer v.Close()

    claim := map[string]any{
        "strategy":       strategySpec,                     // a wickra-backtest StrategySpec
        "dataset_ref":    map[string]any{"kind": "inline", "data": data},
        "claimed_report": report,                           // the report being checked (untrusted)
    }
    cmd, _ := json.Marshal(map[string]any{"cmd": "verify", "claim": claim})
    out, err := v.Command(string(cmd))
    if err != nil {
        panic(err)
    }
    fmt.Println(out) // the full Verdict as JSON
}
```

### Commands

A refuted claim is not an `error` in Go's sense. `err` is set only when the call itself
broke; unmarshal `out` and look at `matches`, and at `ok` when there is no `matches`.
`explain`, `canonicalize`, `version` and the `data` of a claim without candles:
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier).

## Benchmark

Ten indicators instead of two take a claim over 5 000 bars from 79 to 89 ms in the core:
the bars decide, not the size of the strategy. `Command` needs twice that, because it asks
for the length of the verdict before it fetches it. More in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md).

## Documentation

- **Go API page:** <https://verify.wickra.org/api/go>
- **Example:** [`examples/go/verify.go`](https://github.com/wickra-lib/wickra-verify/blob/main/examples/go/verify.go)
- **Claims to test against,** one honest and four not: [`golden/`](https://github.com/wickra-lib/wickra-verify/tree/main/golden)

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
