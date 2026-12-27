# Wickra Verify WASM examples

A page on which a claim can be checked without sending it anywhere. The text field
starts with a doctored one; change `fees_paid` to `9.815653535959473` and it is
verified.

## Build

`app.js` imports `./pkg/wickra_verify_wasm.js`, so the build goes next to it:

```bash
wasm-pack build bindings/wasm --target web --out-dir ../../examples/wasm/pkg
```

## Serve

```bash
python -m http.server 8000 -d examples/wasm     # then open http://localhost:8000/
```

Opened as a file the page stays empty, because browsers load modules over HTTP only.

## Demos

| File | What it holds |
|------|---------------|
| `index.html` | The field, the button and the badge that turns green or red. |
| `app.js` | The example claim, `await init()`, and one `command` per press of the button. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package, which is
  built for bundlers and starts without `init()`.
- [`docs/CLAIM_FORMAT.md`](../../docs/CLAIM_FORMAT.md) — what else may stand in a claim.
