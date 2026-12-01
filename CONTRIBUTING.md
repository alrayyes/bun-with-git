# Contributing

## Getting set up

- **[bun](https://bun.sh) 1.3 or newer.** Runtime for the linter and the
  [lefthook](https://lefthook.dev) that runs the git hooks.
- **A container runtime** (Docker or compatible) to build the image and run
  `hadolint` locally against it.
- **[Vale](https://vale.sh)** needs nothing installed: `scripts/vale.sh` runs
  it under docker from a
  [container image](https://github.com/alrayyes/vale) that carries both style
  packages. `.github/vale/Dockerfile` is the one place the image is pinned, and
  Dependabot bumps it there.

  `ltex-cli-plus` needs nothing installed: the hook fetches and caches it
  on first use. The pre-push hook checks only the Markdown in your push, and
  all of it when `.ltex.json` or `scripts/lint-mechanics.sh` changed. CI, and
  `bun run lint:mechanics` by hand, check every document.

One command installs the linter, the git hooks, and their dependencies:

```sh
bun install
```

An uninstalled hook silently does nothing, which is worse than not having
one, so the `prepare` script runs `lefthook install` for you. You find out
at the pipeline otherwise, not at the commit.

## Everyday commands

Every one of these is what a hook or CI runs — see `lefthook.yml` and
`.github/workflows/*.yml` for exactly which.

```sh
docker build --pull -t bun-with-git:local .
docker run --rm -v "$PWD:/app" -w /app hadolint/hadolint:v2.15.1-alpine@sha256:a1d49ae1a4e83c1dbad26b8c1ad7588c8bd1e04f4866b34ad3cac50335198552 hadolint --config .hadolint.yaml Dockerfile

bun run lint                # biome check ., the check-only form
bun run format               # biome check --write ., the fixer

bun run format:check        # prettier --check, add --write to fix
bun run lint:md
bun run lint:prose          # vale
bun run lint:mechanics      # ltex-cli-plus
```

CI's `audit` job fails a pull request only for advisories that pull request adds
to `bun.lock`. What is already on `main` is tracked by `advisory-scan.yml`,
which keeps one open issue titled `Dependency advisories` and closes it when the
audit is clean. Nothing is ignored, so a finding with no patched release stays
in that issue until one ships.

`dependency-review` still runs as well: it reads the dependency graph, which
covers the GitHub Actions and Docker pins that `bun.lock` doesn't.

No hook runs the audit: it can't compare base and head, so it would fail on
advisories already on `main`. To run it by hand, use `bun run audit`.

## How it fits together

One `Dockerfile`. No entry point, no runtime code — the image exists to be
a container other jobs run in, not to run anything itself. CI asserts what
it needs to (`git`, `ca-certificates`, `bun` itself) resolve inside it on
every build, the same way [deploy-ssh](https://github.com/alrayyes/deploy-ssh)
does for its own package list.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):
`type(scope): description`, types `feat`/`fix`/`docs`/`style`/`refactor`/
`perf`/`test`/`build`/`ci`/`chore`/`revert`. Subject under 50 characters,
lowercase, no trailing full stop. commitlint enforces the shape at
commit-msg and again in CI; the length and case rules are tighter than what
it checks, so hold to them anyway.

A base image bump is `fix(deps):`, not `chore(deps):` — the base image is
what this repo ships, so a bump to it is a change to the artefact, not
housekeeping.

## Branching, review, and release

Every change goes through a pull request — nothing is pushed straight to
`main`. Branch protection on `main` requires every CI job green (no human
review) before a merge goes through, so this is enforced mechanically, not
just discipline.

Once a pull request's checks are green, squash-merge it and delete the
branch. [release-please](https://github.com/googleapis/release-please)
reads the Conventional Commits on `main` and keeps a release pull request
open with the next version and changelog entry; merging that one tags the
release, builds the image, and pushes it to `ghcr.io`. Nobody picks a
version by hand.
