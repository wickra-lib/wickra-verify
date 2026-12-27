# Wickra Verify examples — Java

`Verify.java` hands a false claim to the [Java binding](../../bindings/java) and checks
that it comes back refuted. Two things have to exist first, the native verifier and the
classes of the binding:

```bash
cargo build -p wickra-verify-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Verify.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Verify
```

`native.lib.dir` is the folder with the library; an installed jar does not need it. Use
`;` between the class paths on Windows.

## The examples

| Example | What it does |
|---------|--------------|
| `Verify.java` | Writes the claim as one JSON string and reads the verdict the same way. |
