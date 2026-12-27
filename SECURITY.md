# Security Policy

`wickra-verify` is verification software: it recomputes a deterministic backtest
report and a canonical hash from a `(spec, data)` pair and compares it against a
claimed report. It places no orders, holds no secret material, and opens no
authenticated connections. The attack surface is therefore narrow — principally
the parsing of untrusted `Claim` (strategy + claimed report) and candle data JSON as it
crosses the C ABI and WASM boundary. See [THREAT_MODEL.md](THREAT_MODEL.md) for
the asset and trust-boundary breakdown.

## Supported versions

Security fixes are applied to the latest released version, `0.2.3`, only; please
upgrade to the newest release before reporting an issue.

| Version | Supported |
|---------|-----------|
| 0.2.3 (latest) | ✅ |
| < 0.2.3 | ❌ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via GitHub's
[security advisories](https://github.com/wickra-lib/wickra-verify/security/advisories/new)
form rather than a public issue. An acknowledgement follows
within 5 working days.

Because the entire product value is **determinism**, a report that a given
`(spec, data)` yields a **different `report_hash` across two languages or two
runs** is treated as a security-class defect: it breaks the verifiability
guarantee. Please include the spec, the data, and both hashes.

## Verifying the verifier

Before you trust its verdicts, check that your copy of the tool is the one this
repository built. Crates, wheels, sdist, NuGet package, jar and C ABI archives carry a
provenance attestation:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-verify
```

What the answer has to say, how the npm packages and the signed tag are checked, and
how dependencies get in, is on
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).

## Scope

In scope: memory-safety or panic issues reachable by parsing untrusted input at
the FFI/WASM boundary; any cross-language or cross-run divergence of
`report_hash` for identical input; canonicalization ambiguities.

Out of scope: the correctness of a strategy's economics; third-party registries;
denial of service from pathologically large inputs supplied by the caller.
