# Contributing

Thanks for your interest in contributing to `brewfile-tools`.

## Before you start

- **Bugs:** search existing issues, then open one with steps to reproduce, what you expected and what
  happened.
- **Features and larger changes:** open an issue or a discussion first so we can agree on the approach
  before you spend time on a pull request.
- **Questions:** use the repository's Discussions tab rather than an issue.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Setting up

You need the tools listed under [Requirements](README.md#requirements) in the README, plus
[bats-core](https://github.com/bats-core/bats-core) to run the tests (`brew install bats-core`; set
`BATS_BIN` if it is not at `/opt/homebrew/bin/bats`). On macOS the system Ruby (2.6) and bash (3.2) are
too old: `brew install ruby bash`.

To try your checkout as the real command, link it into your `PATH` and remove the link again when you are
done:

```shell
./install                  # links bin/brewfile into ~/.local/bin
./install /usr/local/bin   # or another directory you can write to
./uninstall                # removes that link
```

## Running the tests

```shell
./run-tests                                         # bats tests plus Ruby specs
./run-tests tests/bin/add.bats                      # one bats file
./run-tests tests/helpers/brewfile_spec.rb          # one Ruby spec
./run-tests --filter "symlink"                      # tests matching a pattern
```

`brew`, `git` and `fzf` are stubbed in the tests, so Homebrew does not need to be installed. The CLI is
covered by `tests/bin/*.bats` and the Ruby helpers by `tests/helpers/*_spec.rb`. `tests/fixtures/` holds
output copied from real `brew info --json=v2` and `brew bundle dump` runs: refresh a fixture by capturing
the command again and removing anything machine-specific, not by editing the JSON by hand. There is no
separate lint step; CI runs the same `./run-tests` on macOS and Linux and also smoke-tests
`./install` and `./uninstall`.

## Sending a pull request

1. Fork the repository and create a branch from `main`.
2. Make a focused change. Keep unrelated cleanups in separate pull requests.
3. Add or update tests, and make sure `./run-tests` passes.
4. Keep the docs in step. The leading comment block of `bin/brewfile` and of each script in
   `libexec/brewfile/` is its `--help` text, and the README usage section mirrors it.
5. Add a line under `[Unreleased]` in [`CHANGELOG.md`](CHANGELOG.md) for any user-visible change. The
   format is [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Releases are cut by the
   maintainer; do not bump versions or date the changelog yourself.
6. Write clear commit messages in the imperative mood ("Add X", not "Added X").
7. Open the pull request. Mark it as a draft if it is not ready for review.

Stay with bash 4 and Ruby 2.7 features, and the standard library only: the project supports those as its
minimum.

CI runs on pull requests from forks only after a maintainer approves it. Changes to `.claude/`,
`CLAUDE.md` and `.github/CODEOWNERS` need the maintainer's review, because they steer Claude Code on the
machine of whoever opens the repository.

## Review

I review pull requests as time allows and may ask for changes. A pull request that sits with no activity
for a while may be closed; you are welcome to reopen it.

## License of contributions

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE) that covers
the repository.
