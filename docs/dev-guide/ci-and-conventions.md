# CI & repository conventions

The SHiP software is spread over many repositories in the
[ShipSoft](https://github.com/ShipSoft) organisation: the frameworks
(FairShip, aegir, Shannon, Trout), the libraries they share
(data-model, Geometry, field_service and others) and the packaging
around them. Each has its own pull requests and its own releases, and
many people work on them at once.

Continuous integration (CI) is what keeps this manageable. On every
pull request, GitHub Actions builds the repository, runs its tests and
checks its code style and commit messages. In most repositories the
pull request can only be merged once these checks pass and someone has
reviewed it (the exceptions are under [What a pull request has to
pass](#what-a-pull-request-has-to-pass)). A
change that breaks the build is caught before it reaches `main`, not
by the next person who pulls it.

The conventions are the rules these checks enforce, and most
repositories share them: [Conventional
Commits](https://www.conventionalcommits.org/) messages, the same
linters, a linear history and one approving review. Once you know them
from one repository, you know them for the others. They also make
releases mostly automatic, since release notes are generated from the
commit messages.

The shared CI workflows, release tooling and repository settings live
in one repository,
[`ShipSoft/.github`](https://github.com/ShipSoft/.github), whose
README documents every workflow input. This page is the overview:
what is shared, which repositories use it, and what it means for you
when you open a pull request.

## Reusable workflows

A repository calls these from its own `.github/workflows/` with
`uses: ShipSoft/.github/.github/workflows/<name>.yml@main`. Callers as
of 2026-11:

| Workflow | What it does | Called by |
| --- | --- | --- |
| `pixi-cmake-build.yml` | Runs a list of pixi tasks (`configure`, `build`, `test`, …) with `--locked`, compiling through ccache | aegir, aegir-genie, data-model, field_maps, field_service, Geometry, geometry_service, integration-tests, Shannon, ship-ci-metrics, ship-random, Trout |
| `prek.yml` | Runs the prek hooks from the `lint` environment, check-only (see [Linting & git hooks](linting-and-hooks.md)) | every active pixi repository except sea-cucumber |
| `commit-check.yml` | Checks every commit of a PR against Conventional Commits with commitizen | same as `prek.yml` |
| `clang-tidy.yml` | clang-tidy ratchet: fails only on findings in changed lines | aegir, aegir-genie, data-model, field_service, Geometry, geometry_service, Shannon, ship-random |
| `pixi-lock-diff.yml` | Comments the per-package `pixi.lock` diff on Renovate's PRs | every active pixi repository except sea-cucumber |
| `config-sync.yml` | Scheduled PR that copies the shared config files from `sync/` | all active repositories except sea-cucumber |
| `release.yml` | Publishes a GitHub release for a pushed `v*` tag, with notes from git-cliff | aegir, aegir-genie, data-model, field_maps, field_service, Geometry, geometry_service, Shannon, ship-ci-metrics, ship-random, Trout |
| `doxygen-pages.yml` | Builds Doxygen and deploys it to GitHub Pages through Actions | aegir, aegir-genie, data-model, field_service, Geometry, geometry_service, Shannon, ship-random, Trout |
| `doxygen-gh-pages.yml` | The same, published to a `gh-pages` branch | FairShip |
| `physics-metrics.yml` | Stores physics metrics from `main` in git notes and compares PRs against them | aegir |
| `rattler-build-and-upload.yml` | Builds conda recipes and uploads them to `prefix.dev/ship-experiment/stable` | ship-conda-recipes (see [CI and secrets](../packaging/ci-and-secrets.md)) |

The workflows are referenced by `@main`, so a change in
`ShipSoft/.github` reaches every caller on its next run.

Callers of `config-sync.yml` pass the org
secret `APP_PRIVATE_KEY` as `app-private-key`. The PR is then opened by
the ship's mate GitHub App rather than with `GITHUB_TOKEN`, which
matters because GitHub doesn't start workflows for PRs opened with
`GITHUB_TOKEN`:

```yaml
    secrets:
      app-private-key: ${{ secrets.APP_PRIVATE_KEY }}
```

## What a pull request has to pass

Every repository listed in
[`repo-config/repos.json`](https://github.com/ShipSoft/.github/blob/main/repo-config/repos.json)
gets the same two rulesets on its default branch:

- no deletion and no force-push, with no bypass for anyone;
- linear history, a merge queue, one approving review, resolved
  conversations, and squash or rebase as the only merge methods.
  Repository admins may bypass this one.

Instead of requiring individual jobs, the rulesets require two
aggregator jobs with fixed names: `All checks passed` in the build
workflow and `Lint passed` in the lint workflow. Each repository
defines them to fail if any other job in the same workflow failed or
was cancelled. Both workflows must also run on `merge_group`, or the
merge queue waits for a check that never arrives. `commit-check.yml`
is skipped in the queue, which counts as a pass: commit messages are
checked on the pull request.

Some repositories have a different tier in `repos.json`. sea-cucumber
builds, tests and lints in one job, so it only requires
`All checks passed`. Trout, htcondor_submission_scripts, planning,
tutorials and `.github` itself have no required checks.

The settings are applied by hand with
`repo-config/apply-repo-config.sh` (a dry run prints the drift), not
by a scheduled job.

## Shared configuration files

Some files have to be identical everywhere. Their canonical copies
live in [`ShipSoft/.github/sync/`](https://github.com/ShipSoft/.github/tree/main/sync),
and each repository's `config-sync.yml` caller opens a PR on the first
of the month when its copy has drifted:

- `AI_POLICY.md` in every repository;
- `.clang-tidy` and `cliff.toml` in the C++ repositories.

Edit these in `ShipSoft/.github`, not in the repository you're working
on; a local edit is overwritten by the next sync. A repository that
needs extra clang-tidy settings adds a `.clang-tidy` with
`InheritParentConfig: true` in a subdirectory instead. `.clang-format`
is deliberately per repository.

## Naming

`SHiP` is the only top-level C++ namespace. Everything nested in it is
`lower_case` (`SHiP::geometry`, `SHiP::aegir::g4`), and a type inside
it doesn't repeat the prefix (`SHiP::GeometryService`, not
`SHiP::SHiPGeometryService`). The shared `.clang-tidy` enforces the
case rule. A `forbid-ship-namespace` hook that rejects the old
lower-case `ship` namespace exists in `ShipSoft/.github`, but can't be
used until that repository has its first tag.

## Dependency updates

[Renovate](https://docs.renovatebot.com/) keeps dependencies current.
Repositories opt in with a `renovate.json` that extends the shared
preset, `local>ShipSoft/.github`. It runs at weekends with at most five
open PRs and compares conda packages with conda versioning. It does two
things:

- It bumps the version ranges in `pixi.toml`, GitHub Actions versions
  and pre-commit revisions.
- Its lock file maintenance re-solves `pixi.lock` within those ranges
  every weekend, in one PR labelled `pixi`. `pixi-lock-diff.yml`
  comments the per-package diff on that PR. To get one sooner, tick the
  lock file maintenance box on the repository's Dependency Dashboard
  issue.

## Releases

data-model, Geometry, geometry_service, field_service and Trout
release with a `scripts/release.sh` in the repository:

1. `scripts/release.sh X.Y.Z` bumps the version in `CMakeLists.txt`
   (and, where present, `CITATION.cff`, the `[package]` version in
   `pixi.toml` or the dev recipe), regenerates `CHANGELOG.md` with
   git-cliff and creates a
   `chore(release): vX.Y.Z` commit.
2. Open a pull request with that commit and merge it.
3. Tag the release commit on `main` as `vX.Y.Z` and push the tag.
4. `release.yml` publishes the GitHub release with notes generated
   from the Conventional Commits since the previous tag.

The script's `--help` lists repository-specific steps (data-model, for
example, also writes a frozen compatibility reference file). Getting
the new version onto `prefix.dev/ship-experiment/stable` is a separate step in
`ship-conda-recipes`; see [Bump a version](../packaging/bump-a-version.md).

## Integration tests

Each package's own CI feeds it synthetic input, so it can't notice when
the output of the package upstream no longer fits. Shannon and Trout
both have a `make_test_input` that writes the format they expect.
[ShipSoft/integration-tests](https://github.com/ShipSoft/integration-tests)
runs the stages in order on real data instead:

1. `build_geometry` writes the full SHiP geometry.
2. aegir simulates a muon gun through it, with the field maps from
   `ship-field-maps`.
3. Shannon digitises aegir's output.
4. Trout reconstructs Shannon's output.

`scripts/validate_chain.py` then checks what each stage handed on:
detector ids, the hits per detector at every stage, the simulation
truth passed through, and whether Trout's spectrometer tracks match the
gun muons in number and momentum.

Two workflows run it:

| Workflow | When | What it runs |
| --- | --- | --- |
| `chain.yml` | pull requests, pushes to `main`, weekly | the released packages locked in its `pixi.lock` |
| `chain-mains.yml` (advisory) | nightly at 03:30 UTC | aegir, Shannon and Trout built from `main` against the released libraries, each in its own pixi environment |

The stages only exchange files, so in `chain-mains.yml` each stage runs
in its own repository's environment, through `AEGIR_RUN`, `SHANNON_RUN`
and `TROUT_RUN` in `scripts/run_chain.sh`. To try your branch in the
chain locally, check out the three repositories side by side, build
them with `pixi run install`, and point these variables at the
checkouts (the integration-tests README has the details).

Trout doesn't reconstruct real straw-tube hits yet
([Trout#46](https://github.com/ShipSoft/Trout/issues/46),
[#47](https://github.com/ShipSoft/Trout/issues/47),
[#48](https://github.com/ShipSoft/Trout/issues/48)). Until it does, `chain.yml` only reports the
track checks, and `chain-mains.yml`, which requires them, stays red.
Shannon's output also has no spill boundaries
([Shannon#51](https://github.com/ShipSoft/Shannon/issues/51)), so the
chain reconstructs all events as one spill.

## Physics metrics

aegir compares a set of physics metrics between a pull request and
`main` on every PR. The tools come from
[ship-ci-metrics](https://github.com/ShipSoft/ship-ci-metrics)
(`ship-metrics-extract`, `-compare`, `-render`, `-pr-comment`), which
started as FairShip's CI scripts. The CI job extracts metrics from its
output files according to a `metrics_config.yaml`, and
`physics-metrics.yml` stores them in git notes on `main` and posts a
comparison comment on pull requests. Each metric declares whether it
must match exactly, within a relative tolerance, or within its
statistical uncertainty.

## Shared random numbers

aegir, aegir-genie, Shannon and Trout take their random number
generator from [ship-random](https://github.com/ShipSoft/ship-random),
a header-only Philox generator (`SHiP::random::PhiloxRng`) seeded per
event from a seed, a stream key and a counter. Results are therefore
reproducible regardless of the number of threads. Use a different
stream key for each independent purpose.
