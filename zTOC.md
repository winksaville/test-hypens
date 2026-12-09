# zTOC

Cross-file links into [TODO.md](TODO.md), each heading tried with one, two, and three hyphens.

## Cross-file links

| Heading | 1 hyphen | 2 hyphens | 3 hyphens |
|---|---|---|---|
| `### feat: alpha delete --force` | [alpha-1](TODO.md#feat-alpha-delete-force) | [alpha-2](TODO.md#feat-alpha-delete--force) | [alpha-3](TODO.md#feat-alpha-delete---force) |
| `### feat: beta delete -force` | [beta-1](TODO.md#feat-beta-delete-force) | [beta-2](TODO.md#feat-beta-delete--force) | [beta-3](TODO.md#feat-beta-delete---force) |
| `### feat: gamma delete force` | [gamma-1](TODO.md#feat-gamma-delete-force) | [gamma-2](TODO.md#feat-gamma-delete--force) | [gamma-3](TODO.md#feat-gamma-delete---force) |

## Results

Fill in which column lands on its heading:

| Heading | Zed, same file | Zed, cross file | GitHub, same file | GitHub, cross file |
|---|---|---|---|---|
| alpha, ` --force` | | | | |
| beta, ` -force` | | | | |
| gamma, ` force` | | | | |
