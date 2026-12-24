# Quality

What the DSD Toolbox projects check before a release, where each project shows its figures,
and how you can check a download yourself. Each project's own quality page has the detail and
wins over this page.

## What the projects check

- **The audio is the disc's audio.** sacdfs compares the tracks it shows for the test images
  with stored checksums, on every change.
- **Conversions are measured.** dsd2pcm and dsd-upsample measure their output with
  [audioproof](https://github.com/dsd-toolbox/audioproof) for every release candidate and
  compare it with the release before. A figure that got worse stops the release until it is
  explained.
- **Hostile input.** Every image and file is treated as untrusted. The readers are fuzzed.
- **Figures have conditions.** A published figure names the signal, the level, the rate and,
  for speed, the processor. Where no job measures a figure again for each release, the page
  says when it was measured and with which version.

## Where the figures are

| Project | Quality page | Security policy |
|---|---|---|
| sacdfs | [quality](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/quality/README.md) | [SECURITY.md](https://github.com/dsd-toolbox/sacdfs/blob/main/SECURITY.md) |
| dsd2pcm-rs | [quality](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/docs/quality.md) | [SECURITY.md](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/SECURITY.md) |
| dsd-upsample-rs | [quality](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/docs/quality.md) | [SECURITY.md](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/SECURITY.md) |
| audioproof | [accuracy](https://github.com/dsd-toolbox/audioproof/blob/main/docs/accuracy.md) | [SECURITY.md](https://github.com/dsd-toolbox/audioproof/blob/main/SECURITY.md) |
| scarletbook-rs | see its [README](https://github.com/dsd-toolbox/scarletbook-rs#readme) | [SECURITY.md](https://github.com/dsd-toolbox/scarletbook-rs/blob/main/SECURITY.md) |

<!-- TODO-RELEASE: the quality page links of dsd2pcm-rs and dsd-upsample-rs exist once their documentation branches are merged. -->

## Check a download

Every release file has a SHA-256 checksum and a build attestation. The checksum shows the
download is complete. The attestation shows that the project's release workflow built the
file from the tagged source. You need the [GitHub CLI](https://cli.github.com), signed in.

<!-- docs-run: skip="gh needs a signed-in GitHub token, which docs-run never passes to a container" -->
```sh
gh release download v0.3.1 -R dsd-toolbox/dsd2pcm-rs -p 'dsd2pcm-0.3.1-x86_64-linux.tar.gz*'
sha256sum -c dsd2pcm-0.3.1-x86_64-linux.tar.gz.sha256
gh attestation verify dsd2pcm-0.3.1-x86_64-linux.tar.gz -R dsd-toolbox/dsd2pcm-rs
```

*You should see* `dsd2pcm-0.3.1-x86_64-linux.tar.gz: OK` after the second command. The third
command must end without an error. The same three steps work for every file of every project.

## See also

- [Security](SECURITY.md): how to report a vulnerability
- [Developer guide](docs/developer-guide.md)
