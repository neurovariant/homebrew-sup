# Homebrew Tap for Superior (`sup`)

Official Homebrew tap for [`neurovariant/Superior`](https://github.com/neurovariant/Superior).

Installs `sup`, `sup-aot`, `sup-mcp`, `supd`, and (on macOS) `sup-metal` together in one prefix so `sup aot`, `sup mcp`, `sup serve`, and `sup gpu` work out of the box.

## Install

```sh
brew tap neurovariant/sup
brew install sup
```

Or in one command:

```sh
brew install neurovariant/sup/sup
```

## Verify

```sh
sup --version
sup aot --version
sup mcp --version
sup serve --version
sup gpu --version   # macOS Apple Silicon only
```

## License

MIT License.
