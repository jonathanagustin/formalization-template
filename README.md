# <PROJECT TITLE>

Template for a Lean 4 formalization submitted to [Palomar](https://palomar-registry.org). It follows the layout of `erdos/513` in the umbrella repository [jonathanagustin/formalization](https://github.com/jonathanagustin/formalization).

| File | Purpose |
| --- | --- |
| `Challenge.lean` | The statement to prove, left as `sorry`. Imports only Mathlib. |
| `Solution.lean` | Imports the development that proves the statement. |
| `TemplateProject.lean`, `TemplateProject/` | The proof development. Rename to match the project. |
| `comparator.json` | Comparator configuration naming the challenge, the solution and the compared theorems. |
| `formalization.yaml` | Self-reported metadata in the [formalization.yaml](https://github.com/mathlib-initiative/formalization.yaml) format. |
| `.github/workflows/palomar-preflight.yml` | Runs Palomar's full mechanical preflight on demand. |

Replace every placeholder in angle brackets, such as `<PROJECT TITLE>`.

## Building

Run `lake exe cache get` and `lake build Challenge Solution` with the pinned toolchain.

## Checklist

See [AGENTS.md](AGENTS.md) for the steps to set up a new repository from this template.
