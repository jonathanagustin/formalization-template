# New repository checklist

Follow these steps for each repository created from this template.

1. Create the repository from `jonathanagustin/formalization-template` only after the corresponding paper has a Zenodo DOI. Name it `formalization-erdos-<N>`, with a short suffix such as `-covers` when one problem has several papers. Make it public, with `develop` as the default branch.
2. Never put an unpublished result in this repository or any other public repository. Every branch, commit and pull request in a public repository is public.
3. Replace every placeholder: the project name in `lakefile.toml`, the library files, `Challenge.lean`, `Solution.lean`, `comparator.json`, `formalization.yaml` and `README.md`. Keep the `module` header in every Lean file.
4. Apply both rulesets, because template repositories do not copy rulesets:
   - signed commits: `required_signatures` on `~ALL`, with no bypass actors;
   - default-branch protection: `deletion` and `non_fast_forward` on `~DEFAULT_BRANCH`.
5. Build with `lake exe cache get` and `lake build Challenge Solution`.
6. Run the Palomar preflight workflow (`workflow_dispatch`) on the commit to submit, and continue only when its report says `status: pass`.
7. Submit to Palomar from this child repository, only with Jonathan's explicit confirmation for that repository and commit.
8. After registration, add this repository to the umbrella `jonathanagustin/formalization` as a git submodule at `erdos/<N>`, pinned to the registered commit.

## Commits

- Sign every commit.
- Use `jonathanagustin <5193877+jonathanagustin@users.noreply.github.com>` as both author and committer.
- Do not include any AI attribution or `Co-authored-by` trailers.
