<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/pypi.svg)](https://pypi.org/project/wickra-verify/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — Python

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Python. `pip install wickra-verify` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Somebody shows you a backtest with a Sharpe of 3. With their strategy, their candles and
their report this package runs the backtest again and lists every figure that is not
what they say.

## Install

```bash
pip install wickra-verify     # CPython 3.9 or newer, no dependencies
```

## Quick start

Fill in the three `...` with what you were given; candles are dicts with `time`, `open`,
`high`, `low`, `close` and `volume`:

```python
import json
from wickra_verify import Verifier

verifier = Verifier()  # default tolerances; Verifier('{"atol":1e-9,"rtol":1e-6}') to override

claim = {
    "strategy": {...},                       # a wickra-backtest StrategySpec
    "dataset_ref": {"kind": "inline", "data": {"BTCUSDT": [...]}},
    "claimed_report": {...},                 # the report being checked (untrusted)
}

verdict = json.loads(verifier.command(json.dumps({"cmd": "verify", "claim": claim})))
if verdict["matches"]:
    print("VERIFIED")
else:
    for m in verdict["mismatches"]:
        print(f"{m['field']}: claimed {m['claimed']}, actual {m['actual']}")
```

### Commands

`verify`, `explain`, `canonicalize` and `version`, each with its fields, are in
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier).
`explain` turns a verdict into two lines you can `print` as they are. A command that is
not JSON raises `ValueError`; a claim that cannot be judged comes back as a dict with
`"ok": False`, so test for that before you read `matches`.

## Benchmark

A year of hourly candles is about 8 800 bars. `verify` needs some 79 ms for 5 000 bars
with two indicators, and most of it is the backtest, not the check
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://verify.wickra.org/api/python>
- **Example:** [`examples/python/verify.py`](https://github.com/wickra-lib/wickra-verify/blob/main/examples/python/verify.py)
- **What a claim may contain:** [CLAIM_FORMAT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/CLAIM_FORMAT.md)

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
