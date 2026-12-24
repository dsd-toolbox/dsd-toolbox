<img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/icon-256.png" alt="" width="96">

# DSD Toolbox

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dsd-toolbox/dsd-toolbox/badge)](https://scorecard.dev/viewer/?uri=github.com/dsd-toolbox/dsd-toolbox)

Free tools to play Super Audio CD images (ISO files) and to convert DSD audio. This page tells
you which one to use.

## Quick start

**To play your SACD images you need one tool: [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start).**
It runs on a NAS, on Linux, on Windows and on macOS. It shows each ISO file as a folder of
tracks, and your player plays them. The ISO files are not changed. The sacdfs page lists the
NAS systems and has the steps for each.

The words: an **ISO file** is a copy of a whole disc in one file. **DSD** is the kind of audio
on an SACD. **DSD64** is the normal SACD rate; DSD128 is twice as fast, DSD256 four times. **DSF** is a file format for DSD. **PCM** is the kind of
audio on a CD; **WAV** and **FLAC** are file formats for it. A **DAC** turns
digital audio into sound.

| You want to | Do this |
|---|---|
| Play the discs on a player or DAC that plays DSD | sacdfs shows every track as a DSF file. Play those |
| Play the discs on a player that cannot play DSD | sacdfs also shows every track as a WAV file. Play those |
| Get DSD128, DSD256 or DSD512 while you play | Start sacdfs with `--upsample dsd256` ([how](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/user-guide.md#dsd128-dsd256-and-dsd512---upsample)). Check that your DAC supports the rate |
| Keep single tracks as files | Copy them out of the folder that sacdfs shows |
| Turn DSF files into WAV or FLAC files | [dsd2pcm](https://github.com/dsd-toolbox/dsd2pcm-rs#quick-start), one command for each file |
| Turn DSF, WAV or FLAC files into DSD128 up to DSD1024 files | [dsd-upsample](https://github.com/dsd-toolbox/dsd-upsample-rs#quick-start), one command for a file or a folder |

<!-- TODO-RELEASE: "WAV or FLAC" holds from dsd2pcm 0.3.3 on; the 0.3.1 downloads write WAV only. -->

You do not need to install the other tools to use sacdfs. The tools under "For developers"
below are not for listening.

## Projects

For listeners:

| Project | What it does | Latest |
|---|---|---|
| [sacdfs](https://github.com/dsd-toolbox/sacdfs) | Shows SACD images as folders of DSF and WAV tracks that any player reads. Nothing is extracted. Runs on a NAS, Linux, Windows and macOS | <!-- facts:release repo=dsd-toolbox/sacdfs fmt="[{version}]({url})" -->[0.12.0](https://github.com/dsd-toolbox/sacdfs/releases/tag/v0.12.0)<!-- /facts --> |
| [dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs) | Converts DSD files (DSF, DFF) to PCM. A command line tool, a Rust library and a C library | <!-- facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="[{version}]({url})" -->[0.3.1](https://github.com/dsd-toolbox/dsd2pcm-rs/releases/tag/v0.3.1)<!-- /facts --> |
| [dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs) | Converts DSD and PCM files to DSD128, DSD256, DSD512 or DSD1024. A command line tool, a Rust library and a C library | <!-- facts:release repo=dsd-toolbox/dsd-upsample-rs fmt="[{version}]({url})" empty="not yet released" -->[0.3.0](https://github.com/dsd-toolbox/dsd-upsample-rs/releases/tag/v0.3.0)<!-- /facts --> |
| [dsdbox](https://github.com/dsd-toolbox/dsdbox) | In development, no release yet. It will copy SACD discs, convert DSD and tag the files | <!-- facts:release repo=dsd-toolbox/dsdbox fmt="[{version}]({url})" empty="not yet released" -->not yet released<!-- /facts --> |

For developers:

| Project | What it does | Latest |
|---|---|---|
| [scarletbook-rs](https://github.com/dsd-toolbox/scarletbook-rs) | Reads SACD images and decodes DST. A Rust library and a C library, written only from sacd-spec | <!-- facts:release repo=dsd-toolbox/scarletbook-rs fmt="[{version}]({url})" -->[1.4.0](https://github.com/dsd-toolbox/scarletbook-rs/releases/tag/v1.4.0)<!-- /facts --> |
| [audioproof](https://github.com/dsd-toolbox/audioproof) | Checks the audio quality of DSD and PCM converters in continuous integration. A Rust library and a command line tool for developers. | <!-- facts:release repo=dsd-toolbox/audioproof fmt="[{version}]({url})" -->[0.2.1](https://github.com/dsd-toolbox/audioproof/releases/tag/v0.2.1)<!-- /facts --> |
| [sacd-spec](https://github.com/dsd-toolbox/sacd-spec) | A specification of the SACD disc format, with test images | <!-- facts:release repo=dsd-toolbox/sacd-spec fmt="[{version}]({url})" empty="no releases" -->none: cite the commit<!-- /facts --> |
| [pysacd](https://github.com/dsd-toolbox/pysacd) | Extracts SACD images to files, from Python. In maintenance: fixes only. dsdbox will replace it | <!-- facts:release repo=dsd-toolbox/pysacd fmt="[{version}]({url})" -->[0.6.0](https://github.com/dsd-toolbox/pysacd/releases/tag/v0.6.0)<!-- /facts --> |

The [developer guide](docs/developer-guide.md) shows which library to use for which task, with
an example. scarletbook-rs is built only from sacd-spec; if you want to contribute to one of
those two, read [clean room](docs/clean-room.md) before anything else here.

## Documentation

- [Developer guide](docs/developer-guide.md)
- [Quality](QUALITY.md): what the projects check, and how to check a download
- [Security](SECURITY.md): how to report a vulnerability
- [Contributing](CONTRIBUTING.md)
- [Documentation index](docs/README.md)

## Licence and credits

This repository holds documentation only. Text and data: [CC BY 4.0](LICENSE). Reuse it with
the credit "DSD Toolbox, https://github.com/dsd-toolbox". The libraries dsd2pcm, dsd-upsample, scarletbook and audioproof are MIT OR Apache-2.0. sacdfs
is GPL-3.0-or-later. Each project's README has its licence and credits.
