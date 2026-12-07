# .github

The organization profile of [etalii-adp](https://github.com/etalii-adp): `profile/README.md` is the page GitHub shows on the organization, with a row in its build table for every repository. Every ADP tool is a diagram, a designer or an editor; these words mean what [ADP terminology](https://github.com/etalii-adp/etalii.adp/blob/develop/docs/terminology.md) says they mean, which is their single source.

The build table is kept in step with the one in [etalii.adp.ide.akmeon](https://github.com/etalii-adp/etalii.adp.ide.akmeon) (`src/data/builds.ts`): a repository that is added, renamed or made private changes both, as etalii.adp's [docs/new-repository.md](https://github.com/etalii-adp/etalii.adp/blob/develop/docs/new-repository.md) says.

## How work is done here: spec-driven development (GitHub Spec Kit)

Every change starts as a specification, written in [etalii.adp](https://github.com/etalii-adp/etalii.adp) rather than here: this repository has no Spec Kit setup of its own. A feature is `specs/NNN-feature-name/` in etalii.adp, specified, planned and split into tasks with etalii.adp's Spec Kit skills as its `CLAUDE.md` describes; its tasks name files here as `.github/...`, and the code arrives here in a pull request of its own. That pull request's description links the feature's folder in etalii.adp and names the etalii.adp commit its tasks were taken from, and the tasks are ticked in etalii.adp only once it is merged.

Specs say *what* and *why*; plans say *how*. Do not put implementation choices in a spec.

## Branches and delivery

- `develop` is the integration branch, and what is on it is shown on the organization page.
- Feature work happens on its own branch named `features/<name>`; a Spec Kit feature's branch is named as etalii.adp's Spec Kit named it, `features/<number>-<name>`. The one exception is `claude/<name>`, which Claude's cloud sessions are handed by their harness.
- Nothing reaches `develop` except through a pull request. A ruleset on `develop` refuses direct pushes and requires the `Build` workflow's `terminology` job, so a pull request set to auto-merge merges once it passes.
- Pull requests are merged with a merge commit, never a squash or a rebase.
- When the pull request is merged or closed, delete the branch locally and on `origin`.

## Conventions

- End commit messages written by an agent with a `Co-Authored-By:` trailer naming the model.
- When writing markdown files do not split lines to ensure a maximum line length is honored.
