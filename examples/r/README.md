# Wickra Verify examples — R

`verify.R` claims fees of 99 999 for a twelve-bar backtest and stops with an error unless
the verdict is `"matches":false`. It runs with the package from R-universe, or with the
[one of this checkout](../../bindings/r):

```bash
cargo build -p wickra-verify-c --release
export WKVERIFY_INC="$PWD/bindings/c/include" WKVERIFY_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKVERIFY_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/verify.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `verify.R` | Shows how to write candle times without R turning them into `1.7e+09`: `format(..., scientific = FALSE)`. |
