# tree-sitter-starlark

[![CI](https://github.com/grammar-grove/tree-sitter-starlark/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-starlark/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Starlark](https://github.com/bazelbuild/starlark/blob/master/spec.md), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-starlark](https://github.com/tree-sitter-grammars/tree-sitter-starlark)
with its history, and carrying [upstream pull request 11](https://github.com/tree-sitter-grammars/tree-sitter-starlark/pull/11),
a rewrite from the language spec in place of the earlier tree-sitter-python derivative. The scanner and parts of the
queries derive from [tree-sitter-python](https://github.com/tree-sitter/tree-sitter-python). Upstream changes are merged
in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Dialect

The grammar follows the specification, so Python-only syntax such as `class`, `import`, `try`, decorators, `**` as an
operator, `is` and set literals does not parse. It also accepts the type annotations and f-strings of
[starlark-rust](https://github.com/facebook/starlark-rust), used by Buck2, and the `while` loop that Tilt and
starlark-go allow, and Bazel's type syntax: `x: int` declarations, `type` aliases and generic `def f[T]()`. Rules that
are not syntax, such as argument order and where `load` may appear, are not enforced.

## Known limitations

- Parsing is quadratic in a block of comment lines indented less than the code that follows them inside a block.
  It only shows with thousands of lines: the scanner reads to the next code line to place a dedent and cannot keep
  what it saw.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
