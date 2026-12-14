# Agent instructions

## Creating a repository from this template

1. Create the repository from `jonathanagustin/formalization-template` only after the corresponding paper has a Zenodo DOI. Name it `formalization-erdos-<N>`, with a short suffix such as `-covers` when one problem has several papers. Make it public, with `main` as the default branch.
2. Never put an unpublished result in this repository or any other public repository. Every branch, commit and pull request in a public repository is public.
3. Replace every placeholder in angle brackets: `README.md`, `lakefile.toml`, the library files, `Challenge.lean`, `Solution.lean`, `comparator.json` and `formalization.yaml`. Delete the "Using this template" section from `README.md`.
4. Apply the repository rulesets and settings, because template repositories copy neither:
   - signed commits: `required_signatures` on `~ALL`, with no bypass actors;
   - default-branch protection: `deletion` and `non_fast_forward` on `~DEFAULT_BRANCH`;
   - the repository settings declared in `infra/github/` of `jonathanagustin/math-frontiers`.
5. Build with `lake exe cache get` and `lake build Challenge Solution`.
6. Run the Palomar preflight workflow (`workflow_dispatch`) on the commit to submit, and continue only when its report says `status: pass`.
7. Submit to Palomar from this repository at <https://submit.palomar-registry.org/>, only with Jonathan's explicit confirmation for that repository and commit.
8. After registration, add this repository to the umbrella `jonathanagustin/formalization` as a git submodule at `erdos/<N>`, pinned to the registered commit.

## Pre-submission checklist

Read the [Palomar submission policy](https://github.com/PalomarRegistry/PalomarPolicy/blob/main/CONTRIBUTING.md) and the [protocol specification](https://github.com/PalomarRegistry/PalomarPolicy/blob/main/docs/specification.md) before submitting.

- Research interest: the result, as stated in `Challenge.lean`, could plausibly warrant a research paper or serious research note, and a credible research area and audience can be identified. Trivial results, manufactured definitions and lightly repackaged work are not indexed.
- Statement alignment: every compared theorem matches its informal account in the README, the Challenge documentation and `formalization.yaml`, including definitions, quantifiers, hypotheses and claimed scope. No material hypothesis is hidden and no quantifier is weakened.
- Challenge: imports only Mathlib, stays under 1,000 lines and 100 KiB, and gives a docstring to every compared declaration and to every definition those declarations use.
- Solution: declares the same statements with the same types, with no `sorry`, no `native_decide` and no custom axioms. Only `propext`, `Classical.choice` and `Quot.sound` are permitted.
- Sources: every Lean file uses the `module` header, with module documentation after it, and has at most 10,000 lines.
- Metadata: `formalization.yaml` is complete and accurate, and `project.license` matches the root `LICENSE`.
- No promotional metadata: titles, descriptions and prose describe the mathematics without praise or unsupported novelty claims. If novelty has not been established by a literature search, say that it is unknown.
- Honest automation disclosure: `automation.methods` and the narrative account record each material automated method and model role. `project.authors` and `project.responsible_maintainers` list only people.
- Informal account: the README explains every compared theorem, known mismatches, limitations, sources, authorship, AI involvement, review and licence.

## Dependency updates

- Keep the `uses:` reference of `PalomarRegistry/PalomarSubmission/.github/workflows/submission.yml` and the `pipeline_commit` input on the same full commit SHA. Change them together, by hand, and rerun the preflight afterwards.
- Treat changes to `lean-toolchain`, `lake-manifest.json` and the Mathlib pin as deliberate: they change the verified environment and invalidate an earlier preflight. Regenerate the manifest, rebuild, and rerun the preflight.
- Renovate lists these updates on the dependency dashboard and does not open pull requests for them.

## Commits

- Sign every commit.
- Use `jonathanagustin <5193877+jonathanagustin@users.noreply.github.com>` as both author and committer.
- Do not include any AI attribution or `Co-authored-by` trailers.
