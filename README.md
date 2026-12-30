# arbitre-pre-commit-hook-base
A non-"local" `arbitre` pre-commit hook repo (since `arbitre` won't provide any)

The developer of `arbitre` doesn't want to support `pre-commit` (or `prek`) hooks,
strongly preferring the `hk` hook ecosystem. But auto-updating tools like Renovate
or Dependabot support `pre-commit` and don't support `hk`. The `pre-commit.ci`
CI service only supports `pre-commit`. If you want to use `pre-commit` (or `prek`)
with `arbitre`, the general advice is to configure a `local` Python hook listing
the `arbitre` PyPI package (a binary Rust wheel) in `additional_dependencies` and
using `arbitre` as its entry. While Renovate updates `additional_dependencies` in
a `local` hook, Dependabot does not currently update anything in a `local` hook.

This repository solves the Dependabot limitation by providing a minimal hook that
invokes `arbitre` without `additional_dependencies` - unless arbitre is already
installed, you have to provide that when you reference this repository (or better,
your own fork of it) in your `.pre-commit-config.yaml`. That way, when `arbitre`
has a new release, Dependabot or Renovate only need to update the version in your
own repository. (Renovate users don't need this repository, but it saves copying
and pasting some of the boilerplate you would need for a `local` hook.)

Here's what this looks like in your `.pre-commit-config.yaml` configuration:
```yaml
repos:
  - repo: https://github.com/dupuy/arbitre-pre-commit-hook-base
    rev: v0.1.0 # Prefer a frozen commit SHA, especially if you don't fork this
    hooks:
      - id: arbitre
        additional_dependencies:
          - 'arbitre==3.2.0' # required unless `arbitre` is pre-installed
          - 'shellcheck-py==0.12.0.1' # without this, a limited fast parse check
          # - 'pyflakes==4.1.0' # uncomment to check Python run steps
        language: python # only for Renovate; Dependabot uses base repo language
```

The `.pre-commit-hooks.yaml` file in this repo provides all the boilerplate you
need, and you can override any of it in your repo if you want custom arguments,
file patterns, or pre-commit stages, etc. for the `arbitre` pre-commit hook.
