# Wickra Verify examples

A runnable example in every language. Each one submits a claim — an EMA-cross
strategy on a short V-shaped price path for symbol `AAA`, together with a report
that has been **doctored** (an inflated `fees_paid`) — and asserts the verifier
refutes it. Verification recomputes the report from the strategy and data and
compares field by field, so a fabricated number cannot pass; the verdict is
`matches: false` with the `fees_paid` mismatch.

Run the commands from the repository root. CI runs them on every change and looks for
`REFUTED` in what they print; only the web page is parsed and not opened.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Gets the true report from the engine and has it confirmed, then changes `fees_paid` in it to 99 999 and has it refuted. The only one here that shows both verdicts. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-verify-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `verify.c` | The claim is three string constants and one `snprintf`; the answer is searched for `"matches":false`. |
| `verify.cpp` | The same with `std::string` and raw string literals. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-verify-c --release
dotnet run --project examples/csharp/Verify
```

| Example | What it does |
| --- | --- |
| `Verify/Program.cs` | Prints the field that gave the claim away. |

## Go — `examples/go/`

```bash
cargo build -p wickra-verify-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `verify.go` | Computes the candles from twelve closing prices and marshals the claim. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/verify.R
```

| Example | What it does |
| --- | --- |
| `verify.R` | Pastes the claim together without a JSON package and ends in `stopifnot`. |

## Java — `examples/java/`

```bash
cargo build -p wickra-verify-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Verify.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Verify
```

| Example | What it does |
| --- | --- |
| `Verify.java` | One class, no dependency beside the binding. |

## Python — `examples/python/`

```bash
pip install wickra-verify
python examples/python/verify.py
```

| Example | What it does |
| --- | --- |
| `verify.py` | Builds the claim as a dict; an `assert` holds the verdict. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-verify` from `../../bindings/node`, so build the
addon first:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/verify.js
```

| Example | What it does |
| --- | --- |
| `verify.js` | Leaves the judgement to `assert.strictEqual`. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web --out-dir ../../examples/wasm/pkg
python -m http.server 8000 -d examples/wasm     # then open http://localhost:8000/
```

| Example | What it does |
| --- | --- |
| `index.html`, `app.js` | A text field with the claim in it: edit it, press *Verify*, read the verdict. |

## Example datasets

The programs carry their claim in the source. For the command line tool the same claim
is there as files, the fixtures of the cross-language tests being next door in
[`../golden/`](../golden):

| File | What it is |
|------|------------|
| [`data/candles/AAA.csv`](data/candles/AAA.csv) | the 12-bar V-shaped price path (`ts,open,high,low,close,volume`) |
| [`data/claims/fudged.json`](data/claims/fudged.json) | a `Claim` (`files` dataset ref) whose `claimed_report` inflates `fees_paid` |

```bash
cargo run -p wickra-verify-cli -- \
  --claim examples/data/claims/fudged.json --data examples/data/candles
```

```text
REFUTED: 1 field(s) disagree with the recomputed report (engine 0.2.4):
  fees_paid: claimed 99999, actual 9.815653535959473 (delta -99989.18434646)
```
