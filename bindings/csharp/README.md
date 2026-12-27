<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/nuget.svg)](https://www.nuget.org/packages/Wickra.Verify)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — C#

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for C#. `dotnet add package Wickra.Verify` — prebuilt native library, no system dependencies.**

Ask .NET whether a strategy vendor's report is what their own strategy yields on the
candles they name: `true`, or the list of figures that are off.

## Install

```bash
dotnet add package Wickra.Verify     # .NET 8 or later; the namespace has the same name
```

### Building from this repository (contributors)

```sh
cargo build -p wickra-verify-c --release     # the tests load it from target/release
dotnet test bindings/csharp
```

## Quick start

`claimJson` is the claim as you received it, a file for instance:

```csharp
using System.Text.Json;
using Wickra.Verify;

string claimJson = File.ReadAllText("claim.json");

using var verifier = new Verifier();
string answer = verifier.Command($$"""{"cmd":"verify","claim":{{claimJson}}}""");

using var verdict = JsonDocument.Parse(answer);
if (verdict.RootElement.GetProperty("matches").GetBoolean())
{
    Console.WriteLine("verified");
}
else
{
    foreach (var m in verdict.RootElement.GetProperty("mismatches").EnumerateArray())
    {
        Console.WriteLine($"{m.GetProperty("field")}: claimed {m.GetProperty("claimed")}, actual {m.GetProperty("actual")}");
    }
}
```

This takes a claim with its candles inside (`inline`). For the other kind add
`"data":{...}` beside `"claim"`, as in
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier),
which also has the other commands. An answer without `matches` has `ok` and `error`
instead: the claim could not be judged.

### What travels with the package

`Wickra.Verify.dll` and, under `runtimes/<rid>/native/`, the verifier for each platform;
.NET picks the right one at run time.

## Benchmark

The core judges a claim over 1 000 bars in 12 ms. `Command` runs it twice, the first time
to learn how long the answer is, so count 24: some 2 500 claims a minute on one thread.
Longer histories cost in proportion:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md).

## Documentation

- **C# API page:** <https://verify.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Verify/Program.cs`](https://github.com/wickra-lib/wickra-verify/blob/main/examples/csharp/Verify/Program.cs)
- **How close is close enough:** [VERDICT.md, Tolerance](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#tolerance)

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
