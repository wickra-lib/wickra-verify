# Wickra Verify — C / C++ examples

A claim checked in a single file and without a JSON parser: the strategy, twelve
candles and the doctored report stand in `verify.c` as string constants. `verify.cpp`
does it with `std::string`. Both use the C functions of
[`wickra_verify.h`](../../bindings/c/include/wickra_verify.h) directly; a RAII class for
C++ is in [`wickra_verify.hpp`](../../bindings/c/include/wickra_verify.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-verify-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/verify.c -I bindings/c/include -L target/release -lwickra_verify -lm -o verify
LD_LIBRARY_PATH=target/release ./verify        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/verify.c -I bindings/c/include target/release/wickra_verify.dll -lm -o verify.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `verify.c` | Asks for the length of the verdict, allocates, asks again, and looks for `"matches":false`. |
| `verify.cpp` | The two calls wrapped in one function that returns a string. |
| `golden_test.c` | A test, not an example: the verdicts of [`golden/`](../../golden), compared byte for byte. |

## Usage shape

Exit code 0 means the doctored claim was refuted, as it should be. For a check of your
own turn that round: succeed on `"matches":true`. The negative return codes are in
[`bindings/c/README.md`](../../bindings/c/README.md).
