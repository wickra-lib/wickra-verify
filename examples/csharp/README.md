# Wickra Verify examples — C#

`Verify/Program.cs` accuses itself: it claims a backtest paid 99 999 in fees and lets
the [C# binding](../../bindings/csharp) find out that it did not. The verifier it loads
comes out of your checkout:

```bash
cargo build -p wickra-verify-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Verify
```

## The examples

| Example | What it does |
|---------|--------------|
| `Verify/Program.cs` | Ends with `doctored claim: REFUTED`; CI looks for that line. |
