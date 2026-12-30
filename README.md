# Homebrew tap for Superior

Install [Superior](https://github.com/neurovariant/Superior) with its command-line search tool, MCP server and Git search daemon.

```sh
brew install neurovariant/sup/sup
```

To upgrade an existing installation, run `brew update && brew upgrade neurovariant/sup/sup`.

## Verify

```sh
sup --version
sup mcp --version
sup serve --version
```

## Indexed search

In a Git worktree, run `sup --explain Pattern .` twice. The first search builds a private index. The next checks for changes and reuses the index when possible. Use `--live` to skip indexing.

## Optional agent setup

Run `sup-setup -- codex` to route common `rg` searches through Superior for one agent session. Replace `codex` with `claude`, `pi` or another command.

For new zsh terminals and agents launched from them, run `sup-setup --zsh` once and reopen the terminal. To undo, remove the line marked `# Superior rg shim` from your zsh configuration.

Keep ripgrep installed for pipelines and unsupported flags. Set `SUP_RG_BYPASS=1` to force ripgrep. Built-in search tools and absolute executable paths can bypass the setup.

## License

MIT License.
