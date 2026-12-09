# zTOC

Cross-file links into [TODO.md](TODO.md), each heading tried with one, two, and three hyphens.

## Cross-file links

| Heading | 1 hyphen | 2 hyphens | 3 hyphens |
|---|---|---|---|
| `### feat: alpha delete --force` | [alpha-1](TODO.md#feat-alpha-delete-force) | [alpha-2](TODO.md#feat-alpha-delete--force) | [alpha-3](TODO.md#feat-alpha-delete---force) |
| `### feat: beta delete -force` | [beta-1](TODO.md#feat-beta-delete-force) | [beta-2](TODO.md#feat-beta-delete--force) | [beta-3](TODO.md#feat-beta-delete---force) |
| `### feat: gamma delete force` | [gamma-1](TODO.md#feat-gamma-delete-force) | [gamma-2](TODO.md#feat-gamma-delete--force) | [gamma-3](TODO.md#feat-gamma-delete---force) |

## Results

The link that lands on its heading, tested 2026-12-09 with Zed 1.32.0 on Linux and with
github.com in a browser:

| Heading | Zed, same file | Zed, cross file | GitHub, same file | GitHub, cross file |
|---|---|---|---|---|
| alpha, ` --force` | alpha-1 | alpha-1 | alpha-3 | alpha-3 |
| beta, ` -force` | beta-2 | beta-2 | beta-2 | beta-2 |
| gamma, ` force` | gamma-1 | gamma-1 | gamma-1 | gamma-1 |

The two differ over `--` alone. GitHub makes each space a hyphen and keeps the hyphens that are
there, so ` --force` is `---force`, and the `id`s it gives the three headings are
`feat-alpha-delete---force`, `feat-beta-delete--force`, and `feat-gamma-delete-force`. Zed's anchor
for ` --force` has one hyphen, `feat-alpha-delete-force`, so a link written for GitHub misses in
Zed and one written for Zed misses on GitHub.

A guess at the cause, untested: Zed's markdown parser reads `--` as a dash, smart punctuation,
and the dash is then dropped from the anchor as punctuation is.
