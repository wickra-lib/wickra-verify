# Wickra Verify examples — Go

`verify.go` turns twelve closing prices into candles, claims a report nobody computed,
and expects the [Go binding](../../bindings/go) to say so. In a checkout the binding
links against a library you stage for it:

```bash
cargo build -p wickra-verify-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_verify.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `verify.go` | Leaves with a non-zero code if the doctored claim is believed. |
