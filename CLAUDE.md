# Toml

Follow [Faun's style guide](https://github.com/faun-lang/faun/blob/main/docs/STYLE.md)
for the API, its documentation and its `expect` examples.

Before a commit:

```sh
faun test src/toml.fn
faun docs src/toml.fn -o site --deny-warnings
faun build -o decode tests/decode.fn
go run github.com/toml-lang/toml-test/v2/cmd/toml-test@v2.2.0 test -toml=1.1 -decoder=./decode
```

Where the natural spelling runs slowly, report it to the compiler and keep
the spelling.
