# toml

[TOML 1.1](https://toml.io/en/v1.1.0) for
[Faun](https://github.com/faun-lang/faun): decode a document into your own
types, read or change it as a tree, and write a tree as TOML.

```ruby
import toml {Toml, Decode, Fields}

Server = {host: Str, port: U16, tags: List(Str)}

server : Toml -> Decode(Server)
server(value) -> (
  fields = Fields.of(value)
  fields.finish(Decode.sequence.{
    host: fields.string("host").required(),
    port: fields.u16("port").default(443),
    tags: fields.array("tags", Toml.string).default([]),
  })
)

expect Toml.decode_str("host = \"example.org\"", server)
  == Ok({host: "example.org", port: 443, tags: []})
```

An error says what is wrong and where, in words for whoever wrote the file:

```text
`servers[0].port`: expected an integer from 0 to 65535, found 70000
unknown key `levle`
expected a value at line 3, column 8
```

[`examples/config.fn`](examples/config.fn) is a whole program with nested
tables, a choice of names and its errors.
[`examples/release.fn`](examples/release.fn) changes a document and writes it
back. The [documentation](https://faun-lang.github.io/toml/) lists the API.

## Speed

The time this library takes as a multiple of the time the
[toml](https://docs.rs/toml) crate for Rust takes, so below 1 is faster.

| Work                            |  Time |
| ------------------------------- | ----: |
| Parse a lock file               | 0.42x |
| Parse settings                  | 0.47x |
| Parse and decode settings       | 0.90x |
| Write settings                  |  1.1x |

The programs are in the
[benchmarks](https://github.com/faun-lang/benchmarks) repository, in
`libraries/toml`. Rust is built with link-time optimization.

## How to add to your project

Each [release](https://github.com/faun-lang/toml/releases)'s notes give the
line to add to your package's `uses`.

## Decisions

- **A key that nothing read is an error.** Most mistakes in a settings file
  are misspelled keys, and a default would hide one. `finish_loose` accepts
  such keys.
- **A decoder has the shape of the [json](https://github.com/faun-lang/json)
  library's,** so knowing one is knowing both.
- **Dates and times are plain records.** They need no library for dates, and
  one can take them as they are. A date and time with an offset is one moment,
  so it also decodes to the standard library's `Timestamp`.
- **Only TOML 1.1 is read.** It accepts every document of TOML 1.0. What this
  library writes is also TOML 1.0, except an integer of more than 64 bits,
  which many programs reject.
- **An integer keeps every digit, and a float too big to be finite is an
  error.** Neither is changed in silence.
- **A table is a `Map`.** Its keys cannot repeat, it keeps their order, and two
  tables with the same keys and values are equal.
- **Comments and layout are not kept.** A tree says what a document means, so
  writing one back loses its comments. Keeping them needs another kind of tree,
  as Rust has in its separate `toml_edit`.

The parser passes every test of
[toml-test](https://github.com/toml-lang/toml-test) for TOML 1.1, and reads
back what the library writes for each valid one.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
to GitHub Pages. A breaking change raises the minor version, and anything
else the patch version.

## License

[Zero-Clause BSD](LICENSE), as Faun is.
