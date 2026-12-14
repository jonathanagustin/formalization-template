# <RESULT TITLE>

<One paragraph in plain language: what the result says, where it comes from (paper, preprint or problem source, with a stable link), and what this repository proves.>

## Result

<State the main theorem informally, with its hypotheses and any restrictions. Define the notions a reader needs, in their ordinary mathematical meaning.>

<Compared declaration: `<Namespace.main_theorem>`>

## Informal account

<Explain the proof architecture and its decisive steps as they appear in the Lean development, including important assumptions and computational components. Say what is original, translated, adapted, proved or still missing, and describe the relation to earlier work and earlier formalizations. If novelty has not been established by a literature search, say that it is unknown.>

## Scope and limitations

<List every known mismatch with the cited source, extra assumption, scope restriction, degenerate case and other limitation. Write "None known" only after checking.>

## Challenge and Solution

| Declaration | Role | Files |
| --- | --- | --- |
| `<Namespace.main_theorem>` | <main result> | [`Challenge.lean`](Challenge.lean), [`Solution.lean`](Solution.lean) |

[`Challenge.lean`](Challenge.lean) states the result and imports only Mathlib. [`Solution.lean`](Solution.lean) imports the proof development in [`TemplateProject/`](TemplateProject/). [`comparator.json`](comparator.json) names the compared declarations.

## How to verify

With [elan](https://github.com/leanprover/elan) installed, run in the repository root:

```sh
lake exe cache get
lake build Challenge Solution
lake env lean --stdin <<'LEAN'
import Solution
#print axioms <Namespace.main_theorem>
LEAN
```

The expected axioms are `propext`, `Classical.choice` and `Quot.sound`. The `sorry` in `Challenge.lean` is the intentional placeholder for the statement. The [Palomar preflight workflow](.github/workflows/palomar-preflight.yml) runs the registry's full mechanical check on a chosen commit.

## Provenance and metadata

<Say who wrote the mathematics and the formalization, how automated tools were used, and what review took place.> Structured metadata is in [`formalization.yaml`](formalization.yaml).

## License

Apache-2.0. See [LICENSE](LICENSE).

<!-- TEMPLATE INSTRUCTIONS: delete this section after creating a repository from the template. -->
## Using this template

1. Choose **Use this template** and name the new public repository `formalization-erdos-<N>`.
2. Replace every placeholder in angle brackets in this README, the Lean files, `comparator.json`, `formalization.yaml` and `lakefile.toml`.
3. Run `lake exe cache get` and `lake build Challenge Solution`.
4. Run the **Palomar preflight** workflow on the commit to submit, and continue only if its report says `status: pass`.
5. Submit that commit at <https://submit.palomar-registry.org/>.
6. After registration, add the repository to [jonathanagustin/formalization](https://github.com/jonathanagustin/formalization) as a git submodule at `erdos/<N>`, pinned to the registered commit.

Repository rulesets and settings are managed by Terraform and are not copied by the template. See [AGENTS.md](AGENTS.md).

Requirements: [Palomar submission policy](https://github.com/PalomarRegistry/PalomarPolicy/blob/main/CONTRIBUTING.md) and [protocol specification](https://github.com/PalomarRegistry/PalomarPolicy/blob/main/docs/specification.md).
<!-- END TEMPLATE INSTRUCTIONS -->
