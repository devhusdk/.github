<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devhusdk/.github/main/logo/wordmark-dark.svg">
  <img src="https://raw.githubusercontent.com/devhusdk/.github/main/logo/wordmark-light.svg" width="280" alt="DevHus">
</picture>

DevHus is a Danish software company. We build websites and apps, and the
open source build tools behind them.

## Build platform

[**rules_dx**](https://github.com/devhusdk/rules_dx) gives you one `dx` command
to build, test, lint, format and release code in many languages, on top of
Bazel. It is in active development and has no stable release yet.

[rules_dx_prebuilts](https://github.com/devhusdk/rules_dx_prebuilts) holds the
prebuilt tools that `rules_dx` downloads. You don't use it directly.

## Bazel rules

These rule sets are moving out of `rules_dx` into their own repositories. They
are not usable on their own yet; until they are, the working versions are in
`rules_dx`.

| Repository | What it is for |
| --- | --- |
| [rules_elixir](https://github.com/devhusdk/rules_elixir) | Elixir, built on `rules_erlang` |
| [rules_erlang](https://github.com/devhusdk/rules_erlang) | Erlang |
| [rules_lua](https://github.com/devhusdk/rules_lua) | Lua |
| [rules_msix](https://github.com/devhusdk/rules_msix) | Packaging and signing Windows apps as MSIX |
| [rules_ocaml](https://github.com/devhusdk/rules_ocaml) | OCaml |
| [rules_php](https://github.com/devhusdk/rules_php) | PHP |

## Also here

- [extconf](https://github.com/devhusdk/extconf): typed Python configuration
  from YAML, JSON and TOML, with inheritance. Planned, not published yet.

## Contact

[contact@devhus.com](mailto:contact@devhus.com)
