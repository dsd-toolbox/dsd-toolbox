# Contributing

This repository holds the overview pages of the DSD Toolbox and the shared documentation
checks. Code lives in the project repositories. Each says how to build and test it:
[sacdfs](https://github.com/dsd-toolbox/sacdfs/blob/main/CONTRIBUTING.md),
[dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/CONTRIBUTING.md),
[dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/CONTRIBUTING.md),
[audioproof](https://github.com/dsd-toolbox/audioproof/blob/main/CONTRIBUTING.md).

## Changes to this repository

Open a pull request against `main`. The branch is protected: changes come in by pull request only, and it
cannot be force-pushed or deleted. Before you do, run the documentation checks:

<!-- docs-run: skip="runs in a checkout of this repository" -->
```sh
python3 -I tools/docs/docs_lint.py .
python3 -I tools/docs/docs_links.py .
python3 -I -m unittest discover -s tools/docs/tests
```

The checks and how a project uses them are described in
[tools/docs/README.md](tools/docs/README.md). Pages are in British English, in short plain
sentences. A figure is given with its conditions. A version number in a table is generated
from the published release, not typed.

## The clean room

This rule binds only people who write code for the SACD disc format or the DST decoder in
sacd-spec or scarletbook-rs. They read sacd-spec and nothing else: not this repository, not
the other project repositories, not other SACD software. The reason is the licence:
scarletbook-rs is MIT OR Apache-2.0 and must not be derived from GPL code. Everyone else may
read and use everything. The rules are in [docs/clean-room.md](docs/clean-room.md).

## Issues

Report a problem in the repository of the tool you were using. An issue that says what you
ran, what you expected and what happened, with the log, gets the fastest answer.

## Security findings

Do not open an issue or a pull request for a vulnerability. Report it privately:
[SECURITY.md](SECURITY.md).

<!-- docs-audit:begin -->
## After the release: run the docs audit

After the release: run the docs audit. Do it once the tag, the packages and the release notes are public, and before the release is announced.

1. Run the `docs-audit` workflow from the Actions tab of the repository (Run workflow). It runs the docs lint, the link check with external URLs and the docs facts check, and fails if any of them does.
2. Open the checklist it prints: every page that mentions a version, a command-line option or a platform, to compare with the release just published. Fix each mismatch in a docs-only change, or write down why it is right.
3. Record the result in the release notes or the release checklist: the workflow run, and how many checklist items were fixed.

Every project also runs this audit each month (the `docs-monthly` workflow in the DSD Toolbox repository), so a missed audit shows up within a month.
<!-- docs-audit:end -->
