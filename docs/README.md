# Documentation

To check a claim from your language, start at
**[verify.wickra.org](https://verify.wickra.org)**. These pages define what is checked,
and how strictly:

- [`CLAIM_FORMAT.md`](CLAIM_FORMAT.md) — strategy, candles, report: what a claim holds
- [`VERDICT.md`](VERDICT.md) — the answer, its tolerance, and the four commands of a
  `Verifier`
- [`CANONICALIZATION.md`](CANONICALIZATION.md) — the bytes the three hashes are taken over
- [`DETERMINISM.md`](DETERMINISM.md) — why ten languages give one verdict
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — the crates and who calls whom
- [`Cookbook.md`](Cookbook.md) — recipes, a CI gate among them

That split is deliberate. A page describing *how the thing works* belongs where
the thing is, so a change to the mechanism and a change to its description are
reviewed together. A page describing *how to use it* belongs on the site, where
it can be versioned, searched, and read without cloning anything.

## Editing the docs

A change to the tolerance, to a field of the verdict or to the canonical form changes
what other people's claims are answered. Say so in `VERDICT.md` or
`CANONICALIZATION.md` in the pull request that does it, next to the re-blessed
[`golden/`](../golden) verdicts. The site is
[wickra-verify-site](https://github.com/wickra-lib/wickra-verify-site).
