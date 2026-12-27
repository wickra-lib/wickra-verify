# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.3
  -> =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden verdicts are re-blessed: only the recorded engine
  version and inputs hash move; every report hash is unchanged.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The packages are on the registries; the
  C# namespace is `Wickra.Verify`; the command line tool is the crate
  `wickra-verify-cli`; the npm WebAssembly package is wasm-pack's bundler build without
  `init()`, and its example page loads the module from `examples/wasm/pkg`.
  `docs/VERDICT.md` describes the four commands of a `Verifier` and where the
  tolerances can be set.
- **Dependency updates from Dependabot (#151-#153):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and thirteen GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.2
  -> =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden verdicts are re-blessed: only the recorded engine
  version and inputs hash move; every report hash is unchanged.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.1
  -> =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden verdicts are re-blessed: only the recorded engine
  version and inputs hash move; every report hash is unchanged.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 68 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; run every entry on the family's schedule and
  cooldown; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.

## [0.2.1] - 2026-10-28

A maintenance release: the verifier and its verdicts are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release, reached through the family crates; the `2.0` requirement already
  admitted it. It adds `RunningDrawdown` and updates `MaxDrawdown` in amortised
  O(1) with the same values; nothing here computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.0
  -> =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden verdicts are re-blessed: only the recorded engine
  version and inputs hash move; every report hash is unchanged.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` 2.0, the
  formula-audit release of the indicator core, arrives through wickra-backtest;
  the exact pin on `wickra-backtest-core` moves from =0.1.9 to =0.2.0 (root and
  `fuzz/`); every tracked lockfile follows. Indicators the audit corrected
  return the values of their published definitions; wickra's changelog lists
  them, with the warmup changes and the new defaults.
- **The golden verdicts are re-blessed.** Only the recorded engine version and
  inputs hash move; every report hash is unchanged.

## [0.1.5] - 2026-09-27

A follow-up release: the verifier and its bindings are unchanged. It pins
wickra-backtest 0.1.9, whose strategy-spec schema is now generated by schemars
1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest-core`
  moves from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the
  family crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27
  (new), `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0. The golden verdicts are re-blessed:
  only the recorded engine version and inputs hash move; every report hash is
  unchanged.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.4] - 2026-09-23

A maintenance release: the verifier and its bindings are unchanged. It publishes
the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release, reached through `wickra-backtest`; nothing here names it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden verdicts are re-blessed: only the recorded engine
  version and inputs hash move; every report hash is unchanged.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 33 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

## [0.1.3] - 2026-09-18

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest-core 0.1.6.** The pin moves from `=0.1.4` to the release
  the family is on, in the workspace and in `fuzz/Cargo.toml`; the lock
  follows. A cross-repo scan lined the 24 wickra-lib repositories up, and the
  rest is what this one spelled differently: the C example's
  `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the fuzz job on a
  rolling nightly rather than the family's pinned `nightly-2026-07-01`, and the
  example job's `dotnet-version`, which now reads `8.0.x`.

### Changed

- **wickra-backtest-core 0.1.6.** The pin moves from `=0.1.4` to the release
  the family is on, in the workspace and in `fuzz/Cargo.toml`; the lock
  follows. The golden corpus is re-blessed against it: every report hash is
  unchanged — the 0.1.6 engine produces the same reports for the same inputs —
  and only `engine_version` and, because the engine version is part of the
  hashed inputs, `inputs_hash` move. A cross-repo scan lined the 24 wickra-lib repositories up, and the
  rest is what this one spelled differently: the C example's
  `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the fuzz job on a
  rolling nightly rather than the family's pinned `nightly-2026-07-01`, and the
  example job's `dotnet-version`, which now reads `8.0.x`.

### Changed

- **The Python 3.9 CI row installs no pytest.** pytest 9.x requires 3.10, so
  the 3.9 row could only pin 8.4.2, which is below the fix for
  GHSA-6w46-j5rx-g56g and has no backport. The dev requirements are locked
  twice now (`ci-dev-py3.txt`, `ci-dev-py39.txt`, both hash-pinned), the 3.9
  lock carries maturin alone, and the row runs the suite through
  `run_without_pytest.py` -- the same modules, rewritten as plain functions
  with plain asserts, which 3.10 and up still run under pytest.

- **uv 0.12.15 for the lockfile script.** `scripts/update-lockfiles.sh`
  bootstraps 0.12.15 (was 0.12.13); the pin and all four release
  checksums move together, taken from the release's `.sha256` files.

## [0.1.2] - 2026-09-13

### Fixed

- **The R package builds on Windows again.** `bindings/r/.Rbuildignore`
  excluded `src/Makevars.win` from the source tarball, so every Windows build
  on r-universe linked the package object without the C ABI import library
  (`undefined reference to wickra_verify_version`) and failed to load. The
  file ships with the package now, and the ignore list names the staged
  files as configure actually names them.
- **The exported R functions are documented.** `wkverify_new`,
  `wkverify_command` and `wkverify_version` carried roxygen comments but no
  generated `man/` pages, which `R CMD check` reported as a WARNING on every
  platform.

## [0.1.1] - 2026-09-13

### Fixed

- **The release front, after the first release ran it.** The v0.1.0 Maven
  Central deployment was accepted and then took longer than the plugin's
  30-minute wait to publish, so the job failed while the artifact went live
  anyway, and the assets, the provenance and the GitHub Release behind it
  never ran; a re-run could not repair that, because Central refuses a second
  deployment of the same version. The Maven step now skips a version already
  on the repository and waits up to two hours. The gate's sweep of the tagged
  commit grades only the newest run per workflow again (a first run cancelled
  by its successor no longer makes a green commit unreleasable) while still
  counting a cancelled run as red. The semver check covers the library crate
  only: `cargo-semver-checks` errors on the CLI, a binary with no public API,
  the moment it is on crates.io. Two `setup-go` pins named v6.0.0 beside a
  v7.0.0 SHA.
- **The Python CI tools come from the hash-locked requirements**, compiled
  universally from 3.9 up; the 3.9 job could not resolve a lock compiled by a
  newer interpreter (`iniconfig` 2.3.0 requires 3.10).

The packages are the same code as 0.1.0; this release exists so that the
GitHub Release, its assets and its provenance are produced for the version
on every registry.

## [0.1.0] - 2026-09-13

### Changed

- **Every binding tests both operating modes, and the C ABI is tested at
  all.** A claim names its candles by reference (`dataset_ref.kind: files`,
  the data supplied with the `verify` command) or inline (embedded in the
  claim); the verdict must not depend on which, and only `inputs_hash` may
  differ, because it binds the reference. Python, Node, C#, Go, Java, R, WASM
  and C now re-issue every golden claim inline and assert exactly that. The C
  ABI, which six of the ten reaches sit on, had no test beside its examples;
  `examples/c/golden_test.c` runs the golden corpus and the mode check under
  ctest, with the claim list globbed by CMake. The WASM tests load the
  nodejs build directly and run under `node --test` in the WASM job, which
  replaces the parity script that used to do only the golden half.

- **The Examples job runs every example and checks what it prints.** It
  used to parse the Python, Node and R files and `cargo check` the Rust one;
  the Go, Java and C# examples were never built, and the WASM demo never
  looked at. Now each example is executed against the library it ships with
  and must print `doctored claim: REFUTED` -- an example that starts and
  prints nothing fails. The browser demo moves from `examples/web/` to
  `examples/wasm/`, the name every sibling uses, and its module is
  parse-checked with `node --check`.

- **The engine pin moves from a git rev to the published release.**
  `wickra-backtest-core` is `=0.1.4` from crates.io in the workspace and in
  the fuzz manifest, which is the same source code as the pinned rev
  `d58e357` minus one Java pom. The rev was the defect: cargo treats "this git
  URL, default branch" and "this git URL at rev X" as two sources, the fuzz
  manifest pinned the branch while the workspace pinned the rev, and the fuzz
  build carried two copies of the engine -- `verify_roundtrip` failed to
  compile with `expected &[Candle], found &Vec<Candle>`, two `Candle` types
  that share nothing. A registry version cannot split that way, and
  `cargo publish` needs one anyway.

- **The core crate is renamed `verify-core` -> `wickra-verify-core`.** It was
  one of the last two core crates in the organisation without the `wickra-`
  prefix, and the other one just cost wickra-proof its crate name: `proof-core`
  1.0.0 was published on crates.io by an unrelated project on 2026-09-09, before
  that repository had released anything. `verify-core` is still free; the point
  of taking the prefix now is that an unprefixed generic name is a name someone
  else can reach first, and the failure only shows up at `cargo publish`, after
  the tag.

  **Nothing a user types changes.** The CLI binary keeps the name
  `wickra-verify`, and the Python, npm, NuGet, Maven and R package names never
  carried the crate name. The Rust library is now
  `cargo add wickra-verify-core`, and `use verify_core::` becomes
  `use wickra_verify_core::`.

### Fixed

- **Maven Central would have rejected the first publish, after the job reported
  success.** `<scm>` and `<developers>` are validated by Central and their
  absence is refused outright; the `release` profile did not exist at all, so
  `mvn -Prelease deploy` matched no profile, warned, and deployed bare -- no
  sources jar, no javadoc jar, no signatures, and no publishing plugin to send
  them with. The profile now carries the same four plugins the rest of the
  organisation publishes with, including `waitUntil=published` so a green job
  means the artefact is on the repository rather than merely accepted. The two
  licences are split into separate entries, since `MIT OR Apache-2.0` in one
  `<name>` is an SPDX expression, not a licence Central recognises.

- **The engine was pinned by name, not by revision.** `wickra-backtest-core`
  came from a branch with no `rev`, so it tracked whatever upstream had last
  pushed. Beyond the drift, it makes this crate unusable by a consumer that
  pins the engine: cargo treats "this URL, default branch" and "this URL at rev
  X" as two sources, so a downstream pin produces two copies of
  `wickra-backtest-core` in one graph, and two copies share no types. wickra-zk
  hit exactly that against wickra-proof.

  Pinning moved the linked engine from `0.1.0` to `0.1.4`, so the goldens are
  re-blessed through `cargo run -p wickra-verify-core --example bless_golden`. Every
  verdict keeps its meaning: `honest` still matches, and the four doctored
  claims still fail with the same mismatch counts.

- **A dependency nothing used and that could not resolve.** `wickra-data =
  "0.9"` was declared for "the CLI's data input" and referenced by no crate.
  The pin was also unreachable -- `wickra-data` is published at `1.0.x` -- so
  it never produced a Dependabot PR either. Removed, with the reason recorded
  in the manifest: `Candle` comes from the engine, so adding it back would mean
  two crates defining the same row.

### Added
- Repository scaffold, governance, and supply-chain baseline for `wickra-verify`.
- `wickra-verify-core`: the deterministic core — `Claim` / `Verdict` / `Mismatch` wire
  types, engine-recompute verification, tolerant field-by-field comparison, and
  wickra-proof-compatible canonicalization + blake3 hashing.
- `wickra-verify` CLI: `--claim` / `--data` / `--explain`, exit 2 on a refuted
  claim for CI gating.
- Ten language bindings — Rust, Python (PyO3), Node.js (napi), WASM
  (wasm-bindgen) natively, and C, C++, C#, Go, Java, R over the C ABI hub — all
  driving the same `verify` / `explain` / `canonicalize` / `version` commands.
- Byte-exact golden corpus (`golden/`) with a committed bless tool, and
  cross-language golden tests asserting every binding returns identical bytes.
- Rust integration suite (conformance, golden, CLI-equals-binding, property
  tests), four `cargo-fuzz` targets, and the `verify-bench` Criterion crate.
- One runnable example per language, a static in-browser WASM demo, and shared
  example data.
- CI across the full ten-language matrix on Linux/macOS/Windows, plus CodeQL,
  OpenSSF Scorecard, zizmor, link-check, benchmark and metadata-audit workflows;
  the tag-triggered release workflow is authored but unpublished.
- Documentation: architecture, claim format, verdict, canonicalization,
  determinism and a cookbook under `docs/`.

[Unreleased]: https://github.com/wickra-lib/wickra-verify/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-verify/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-verify/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-verify/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-verify/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.5...v0.2.0
[0.1.5]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-verify/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-verify/releases/tag/v0.1.0
