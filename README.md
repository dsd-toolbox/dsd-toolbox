<img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/icon-256.png" alt="" width="96">

# DSD Toolbox

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dsd-toolbox/dsd-toolbox/badge)](https://scorecard.dev/viewer/?uri=github.com/dsd-toolbox/dsd-toolbox)

> Contributing to sacd-spec or scarletbook-rs (the clean room)? Please work from sacd-spec only and don't read this repository: [how the clean room works](https://github.com/aclater/scarletbook-rs/blob/main/CLEANROOM.md).

Open tools for reading Super Audio CD disc images and DSD audio: a specification written from
scratch, a Rust library built from it, and the apps and tools that use it. This
repository is the map of how they fit together; it holds no code.

## Projects

The toolbox is written in Rust. Its conversion libraries publish their measurements alongside the
commands to reproduce them.

### Apps

|  | Project | What | Latest |
|---|---|---|---|
|  | [dsdbox](https://github.com/dsd-toolbox/dsdbox) | The toolbox's one app: desktop app, terminal app and CLI (no CLI subcommands yet). Copies SACD images to DSF or DFF (`scarletbook`), converts DSD64 (DSF, DFF) to PCM (`dsd2pcm`), upsamples DSD or PCM (`dsd-upsample`), and analyses DSD files for levels, dynamic range, bands and spectrum (`dsd-measure`, written as `.analysis.json`). The source on `main` also has PS3 network copy and MusicBrainz lookup. Converter measurement is not yet in the app; the full measurement toolkit stays [dsd-measure](https://github.com/dsd-toolbox/dsd-measure). Takes over [pysacd](https://github.com/dsd-toolbox/pysacd)'s role over time. | <!-- facts:release repo=dsd-toolbox/dsdbox fmt="[{version}]({url})" empty="not yet released" -->not yet released<!-- /facts --> |
|  | [dsdamp](https://github.com/dsd-toolbox/dsdAmp) | DSD and PCM music player with a classic skinned window, a terminal UI and a CLI. Native DSD output (tested on simulated devices only so far) and network outputs (Sonos, Cast, AirPlay 1 and the dsdamp network endpoint). Linux has Flatpak, RPM and deb; Windows has an unsigned MSI and zip. The skinned window ships in the Flatpak only, until beta.2. | <!-- facts:release repo=dsd-toolbox/dsdAmp tag=v0.1.0-beta.1 fmt="[{version}]({url}) (pre-release)" -->[0.1.0-beta.1](https://github.com/dsd-toolbox/dsdAmp/releases/tag/v0.1.0-beta.1) (pre-release)<!-- /facts --> |

### Libraries and tools

|  | Project | What | Latest |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/dsd-toolbox/sacdfs/main/docs/assets/icon-64.png" alt="" width="32"> | [sacdfs](https://github.com/dsd-toolbox/sacdfs) | Plays SACD images as DSF and WAV tracks in any player, without extracting them (Linux, NAS, Windows, macOS). Optional DSD128 and DSD256 view since 0.10.0 (Linux x86-64, stereo, DSF). | <!-- facts:release repo=dsd-toolbox/sacdfs fmt="[{version}]({url})" -->[0.11.1](https://github.com/dsd-toolbox/sacdfs/releases/tag/v0.11.1)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/pysacd/master/docs/assets/icon-64.png" alt="" width="32"> | [pysacd](https://github.com/dsd-toolbox/pysacd) | Extracts and converts SACD images to DSF, DSDIFF, FLAC or WAV, from the command line or Python. Still active; dsdbox takes over its role over time (pysacd is planned to become a thin Python package over `dsdbox extract`). | <!-- facts:release repo=dsd-toolbox/pysacd fmt="[{version}]({url})" -->[0.6.0](https://github.com/dsd-toolbox/pysacd/releases/tag/v0.6.0)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-measure/main/docs/assets/icon-64.png" alt="" width="32"> | [dsd‑measure](https://github.com/dsd-toolbox/dsd-measure) | Full measurement toolkit for DSD and PCM converters, with one readable report | <!-- facts:release repo=dsd-toolbox/dsd-measure fmt="[{version}]({url})" -->[0.1.3](https://github.com/dsd-toolbox/dsd-measure/releases/tag/v0.1.3)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd2pcm-rs/main/docs/assets/icon-64.png" alt="" width="32"> | [dsd2pcm‑rs](https://github.com/dsd-toolbox/dsd2pcm-rs) | Rust and C library and CLI: DSD to PCM, and DSF, DFF and WAV files | <!-- facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="[{version}]({url})" -->[0.2.1](https://github.com/dsd-toolbox/dsd2pcm-rs/releases/tag/v0.2.1)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-upsample-rs/main/docs/assets/icon-64.png" alt="" width="32"> | [dsd‑upsample‑rs](https://github.com/dsd-toolbox/dsd-upsample-rs) | Converts DSF, DFF, WAV and FLAC files to DSD128 or DSD256, and PCM to DSD64, with output designed to be byte-identical across platforms and thread counts within a release (Linux x86_64 library and CLI; other systems follow) | <!-- facts:release repo=dsd-toolbox/dsd-upsample-rs fmt="[{version}]({url})" empty="not yet released" -->[0.2.0](https://github.com/dsd-toolbox/dsd-upsample-rs/releases/tag/v0.2.0)<!-- /facts --> |

### Archived

These projects are not being worked on. Their repositories stay public and read-only (archived).

- [beets-pysacd](https://github.com/dsd-toolbox/beets-pysacd): imports SACD images into a beets library (archived)
- [dsdup-gst](https://github.com/dsd-toolbox/dsdup-gst): GStreamer plug-in for dsd-upsample (archived)
- [dsdup-recipes](https://github.com/dsd-toolbox/dsdup-recipes): install recipes for dsd-upsample (archived)
- [ffmpeg-dsf](https://github.com/dsd-toolbox/ffmpeg-dsf): FFmpeg patches for DSD upconversion (dropped, archived)

### Clean room

sacd-spec and scarletbook-rs are DSD Toolbox projects inside the clean-room wall; their contributors read only sacd-spec. They live under the aclater account by design: the wall keeps them apart from the other repositories.

|  | Project | What | Latest |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/projects/scarletbook-rs-64.png" alt="" width="32"> | [scarletbook‑rs](https://github.com/aclater/scarletbook-rs) | Rust and C library that reads SACD images and decodes DST | <!-- facts:release repo=aclater/scarletbook-rs fmt="[{version}]({url})" -->[1.3.4](https://github.com/aclater/scarletbook-rs/releases/tag/v1.3.4)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/projects/sacd-spec-64.png" alt="" width="32"> | [sacd‑spec](https://github.com/aclater/sacd-spec) | Specification of the SACD disc format, with a test corpus | <!-- facts:release repo=aclater/sacd-spec fmt="[{version}]({url})" empty="none: cite the commit" -->none: cite the commit<!-- /facts --> |

## Quick start

Which project do you need?

### Apps

- **Copy SACD discs, convert or upsample DSD, or analyse DSD files**:
  [dsdbox](https://github.com/dsd-toolbox/dsdbox), the toolbox's one app (desktop app, terminal
  app and CLI). It has no release yet and no CLI subcommands yet. Converter measurement stays in
  [dsd-measure](https://github.com/dsd-toolbox/dsd-measure#quick-start).
- **Play DSD and PCM**, with native DSD output (tested on simulated devices only so far) or
  network outputs: [dsdamp](https://github.com/dsd-toolbox/dsdAmp)
  ([0.1.0-beta.1](https://github.com/dsd-toolbox/dsdAmp/releases/tag/v0.1.0-beta.1),
  pre-release). Linux has Flatpak, RPM and deb; Windows has an unsigned MSI and zip. The skinned
  window ships in the Flatpak only, until beta.2.

### Libraries and tools

- **Play your SACD images** without extracting them:
  [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start). It runs on Linux, including NAS
  systems; Windows 10 and 11, x64, as a read-only drive letter with WinFsp; and macOS 11 or
  later, Apple Silicon and Intel. Any other system can play the discs over SMB or NFS from a
  NAS or Linux computer that runs sacdfs.
- **Extract or convert images**, from the command line or Python:
  [pysacd](https://github.com/dsd-toolbox/pysacd#quick-start). It needs Python 3.10
  or later and has wheels for Linux (x86_64 and aarch64), macOS (Intel and Apple Silicon) and
  Windows x64. Still active; dsdbox takes over its role over time.
- **Measure a DSD-to-PCM converter's accuracy** (full measurement toolkit), with readings like
  those published by [Archimago](https://archimago.blogspot.com/),
  [ASR](https://www.audiosciencereview.com/) and
  [Stereophile](https://www.stereophile.com/content/measurements-maps-precision):
  [dsd-measure](https://github.com/dsd-toolbox/dsd-measure#quick-start). It needs Python 3.11 or
  later and installs from GitHub with pipx.
- **Upconvert to DSD128 or DSD256** as files:
  [dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs#quick-start). The first release
  is the Linux x86_64 library and command line, installed with Cargo or from a release archive.
  Windows and macOS follow in a later release.
- **Build your own software**: the Rust library [scarletbook-rs](https://github.com/aclater/scarletbook-rs)
  for SACD images, [dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs#quick-start) for DSD to PCM
  and DSF/DFF/WAV files, or [sacd-spec](https://github.com/aclater/sacd-spec#quick-start) to
  write or test a reader of your own.

## Documentation

- [Documentation index](docs/README.md): every document in this repository
- [API guide](docs/api-guide.md): use the libraries from your own code, with runnable examples
- [Key bindings](docs/keybindings.md): shared keyboard shortcuts for dsdbox and dsdamp
- [Clean room](docs/clean-room.md): how sacd-spec and scarletbook-rs are kept independent
- [Decisions](DECISIONS.md): the major decisions and why they were made
- [Releases](RELEASES.md): what each minor version line brought, per project
- [Quality](QUALITY.md): how each project is tested and how its releases can be checked
- [CI/CD](docs/ci-cd.md): how changes are reviewed and releases are built, signed and published
- [Security](SECURITY.md): how to report a vulnerability in any of the projects (privately,
  never in a public issue)
- [Documentation tooling](docs/docs-tooling.md): the shared checks that keep every project's documentation to one standard
- [Contributing](CONTRIBUTING.md)
- [Board](https://github.com/users/aclater/projects/1): open issues and pull requests of the
  projects in one view

## Licence and credits

This repository holds documentation only.

Text and data: [CC BY 4.0](LICENSE). Reuse freely with attribution: "DSD Toolbox,
https://github.com/dsd-toolbox". Code: none here; each project has its own licence, listed in
[Projects](#projects), and credits its upstreams in its own README.
