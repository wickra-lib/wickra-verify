<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Verify — deterministically confirm or refute a claimed backtest report against its strategy and data, in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/ci.svg)](https://github.com/wickra-lib/wickra-verify/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-verify)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-verify)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-verify/license.svg)](https://github.com/wickra-lib/wickra-verify#license)

# Wickra Verify — Java

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Java. `org.wickra:wickra-verify` — prebuilt native library inside the jar, no JNI, no system dependencies.**

Audit a backtest on the JVM. The class runs the strategy again, over the candles it was
said to have seen, and compares every number of the report with its own.

## Requirements

- **Java 22 or later**, for the final version of the FFM API.
- `--enable-native-access=ALL-UNNAMED` on the command line of your application, or the
  JVM warns about the native verifier.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-verify</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-verify:0.2.3")
```

The jar holds the verifier for every platform and unpacks yours when it is first used.

### Building from this repository (contributors)

```sh
cargo build -p wickra-verify-c        # build the native C ABI library
mvn -Dnative.lib.dir=../../target/debug test
```

## Quick start

The three variables are JSON strings, read from wherever the claim came to you:

```java
import org.wickra.verify.Verifier;

try (Verifier verifier = new Verifier()) {
    String claim = "{"
        + "\"strategy\":" + strategySpec + ","          // a wickra-backtest StrategySpec
        + "\"dataset_ref\":{\"kind\":\"inline\",\"data\":" + data + "},"
        + "\"claimed_report\":" + report                // the report being checked (untrusted)
        + "}";
    String verdict = verifier.command("{\"cmd\":\"verify\",\"claim\":" + claim + "}");
    System.out.println(verdict); // the full Verdict as JSON
}
```

To run it with a verifier you built yourself, name its folder:
`-Dnative.lib.dir=/path/to/target/release`.

### Commands

Read the answer with your JSON library: `matches`, then `mismatches`, each with
`field`, `claimed`, `actual` and `delta`. An exception means a broken call, never a
false claim. The remaining commands and the `data` field are in
[VERDICT.md](https://github.com/wickra-lib/wickra-verify/blob/main/docs/VERDICT.md#the-commands-of-a-verifier).

## Benchmark

From 200 to 5 000 bars, 25 times the data, a verdict takes the core 28 times as long:
2.8 ms and 79 ms. Comparing the reports is under a millisecond of either. `command` makes
two passes, one for the length of the string and one for the string itself, and so takes
twice these times
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-verify/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://verify.wickra.org/api/java>
- **Example:** [`examples/java/Verify.java`](https://github.com/wickra-lib/wickra-verify/blob/main/examples/java/Verify.java)
- **What verification can and cannot tell you:** [THREAT_MODEL.md](https://github.com/wickra-lib/wickra-verify/blob/main/THREAT_MODEL.md)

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
