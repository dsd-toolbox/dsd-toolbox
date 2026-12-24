<img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/icon-256.png" alt="" width="96">

# DSD Toolbox

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dsd-toolbox/dsd-toolbox/badge)](https://scorecard.dev/viewer/?uri=github.com/dsd-toolbox/dsd-toolbox)

Open tools, written in Rust, for people who keep their SACDs as ISO files and want to play
them, and for developers who work with DSD audio. This page shows which tool to use; the
repository holds no code.

## Projects

|  | Project | What it does | Latest |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/dsd-toolbox/sacdfs/main/docs/assets/icon-64.png" alt="" width="32"> | [sacdfs](https://github.com/dsd-toolbox/sacdfs) | Shows SACD images as folders of DSF and WAV tracks that any player reads. Nothing is extracted. Runs on a NAS, Linux, Windows and macOS | <!-- facts:release repo=dsd-toolbox/sacdfs fmt="[{version}]({url})" -->[0.12.0](https://github.com/dsd-toolbox/sacdfs/releases/tag/v0.12.0)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd2pcm-rs/main/docs/assets/icon-64.png" alt="" width="32"> | [dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs) | Converts DSD files (DSF, DFF) to PCM. A command line tool, a Rust library and a C library | <!-- facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="[{version}]({url})" -->[0.3.1](https://github.com/dsd-toolbox/dsd2pcm-rs/releases/tag/v0.3.1)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-upsample-rs/main/docs/assets/icon-64.png" alt="" width="32"> | [dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs) | Converts DSD and PCM files to DSD128, DSD256, DSD512 or DSD1024. A command line tool, a Rust library and a C library | <!-- facts:release repo=dsd-toolbox/dsd-upsample-rs fmt="[{version}]({url})" empty="not yet released" -->[0.3.0](https://github.com/dsd-toolbox/dsd-upsample-rs/releases/tag/v0.3.0)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/audioproof/main/docs/assets/icon-64.png" alt="" width="32"> | [audioproof](https://github.com/dsd-toolbox/audioproof) | Checks the audio quality of DSD and PCM converters in continuous integration. A Rust library and a command line tool for developers. | <!-- facts:release repo=dsd-toolbox/audioproof fmt="[{version}]({url})" -->[0.1.4](https://github.com/dsd-toolbox/audioproof/releases/tag/v0.1.4)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/projects/scarletbook-rs-64.png" alt="" width="32"> | [scarletbook-rs](https://github.com/dsd-toolbox/scarletbook-rs) | Reads SACD images and decodes DST. A Rust library and a C library, written only from sacd-spec | <!-- facts:release repo=dsd-toolbox/scarletbook-rs fmt="[{version}]({url})" -->[1.4.0](https://github.com/dsd-toolbox/scarletbook-rs/releases/tag/v1.4.0)<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/projects/sacd-spec-64.png" alt="" width="32"> | [sacd-spec](https://github.com/dsd-toolbox/sacd-spec) | A specification of the SACD disc format, with test images | <!-- facts:release repo=dsd-toolbox/sacd-spec fmt="[{version}]({url})" empty="none: cite the commit" -->none: cite the commit<!-- /facts --> |
|  | [dsdbox](https://github.com/dsd-toolbox/dsdbox) | Copies SACD discs, converts DSD and tags the files, from a window, a terminal or the command line. In development | <!-- facts:release repo=dsd-toolbox/dsdbox fmt="[{version}]({url})" empty="not yet released" -->not yet released<!-- /facts --> |
| <img src="https://raw.githubusercontent.com/dsd-toolbox/pysacd/master/docs/assets/icon-64.png" alt="" width="32"> | [pysacd](https://github.com/dsd-toolbox/pysacd) | Extracts SACD images to files, from Python. In maintenance: fixes only. dsdbox will replace it | <!-- facts:release repo=dsd-toolbox/pysacd fmt="[{version}]({url})" -->[0.6.0](https://github.com/dsd-toolbox/pysacd/releases/tag/v0.6.0)<!-- /facts --> |

Each project has release notes: follow the link in the last column. sacdfs, dsd2pcm-rs,
dsd-upsample-rs and dsdbox are for listeners. audioproof, scarletbook-rs and sacd-spec are for
developers.

Archived, read-only: [beets-pysacd](https://github.com/dsd-toolbox/beets-pysacd),
[dsdup-gst](https://github.com/dsd-toolbox/dsdup-gst),
[ffmpeg-dsf](https://github.com/dsd-toolbox/ffmpeg-dsf),
[dsdup-recipes](https://github.com/dsd-toolbox/dsdup-recipes).

## Quick start

If you only want to listen, you need one tool:
[sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start). The other tools are for converting
files and for developers.

Find your case. Each link goes to the quick start of that project.

| You want to | Use | Route |
|---|---|---|
| Play your SACD images on a NAS or a computer | [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start) | Install sacdfs on the NAS or computer that holds the images. It shows each disc as a folder of tracks. Point your player at that folder. The DSF tracks need a player that plays DSD; the WAV tracks play everywhere |
| Get DSF or WAV files out of an image | [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start) | Start sacdfs and copy the tracks you want out of the folder it shows. dsdbox will do this in one step; it has no release yet |
| Turn DSF or DFF files into PCM (WAV) | [dsd2pcm](https://github.com/dsd-toolbox/dsd2pcm-rs#quick-start) | One command per file, for DSD64, DSD128 and DSD256 |
| Make FLAC files | [dsd2pcm](https://github.com/dsd-toolbox/dsd2pcm-rs#quick-start) and a FLAC encoder | The published dsd2pcm program writes WAV only. Make the WAV file, then convert it with a FLAC encoder such as `flac` |
| Make DSD128, DSD256 or higher from DSD64 or PCM files | [dsd-upsample](https://github.com/dsd-toolbox/dsd-upsample-rs#quick-start) | One command per file or per folder, up to DSD1024. sacdfs can also do it while you play, up to DSD512, with its `--upsample` option. Your DAC must accept the rate you choose |
| Read SACD images in your own Rust or C program | [scarletbook](https://github.com/dsd-toolbox/scarletbook-rs#readme) | Add the crate; see the [developer guide](docs/developer-guide.md) |
| Convert DSD in your own program | [dsd2pcm](https://github.com/dsd-toolbox/dsd2pcm-rs#readme), [dsd-upsample](https://github.com/dsd-toolbox/dsd-upsample-rs#readme) | Rust crates and C libraries; see the [developer guide](docs/developer-guide.md) |
| Check in CI that your audio code did not get worse | [audioproof](https://github.com/dsd-toolbox/audioproof#quick-start) | Describe your converter in a suite file; the tool measures it and compares with the last result |

## How they work together

```text
SACD image (.iso)
   |
   |  scarletbook reads the image and decodes DST
   v
sacdfs  ----------------------->  DSF tracks (the disc's own DSD)
   |                         \-->  WAV tracks        (made by dsd2pcm)
   |                          \->  DSD128 to DSD512  (made by dsd-upsample)
   v
your player, on the same computer or over the network

```

sacdfs, dsd2pcm and dsd-upsample can each be used alone. sacdfs contains the other libraries:
you do not install them for it.

The words: **DSD** is the audio of an SACD. **DSD64** is the rate on the disc; DSD128, DSD256
and so on are multiples of it. **DSF** and **DFF** are file formats for DSD. **PCM** is the
audio of a CD; WAV and FLAC are file formats for it. **DST** is the lossless compression that
some discs use for their DSD.

scarletbook-rs is built only from sacd-spec. Its authors did not read other SACD software. If
you want to contribute to one of those two projects, read [clean room](docs/clean-room.md)
before you read anything else here.

## Documentation

- [Developer guide](docs/developer-guide.md): which library for which task, with an example
  that was compiled against the released crates
- [Quality](QUALITY.md): what "measured" means here, and how to check a download
- [Clean room](docs/clean-room.md): how sacd-spec and scarletbook-rs are kept independent
- [Security](SECURITY.md): how to report a vulnerability in any of the projects
- [Contributing](CONTRIBUTING.md)
- [Documentation index](docs/README.md)

## Licence and credits

This repository holds documentation only. Text and data: [CC BY 4.0](LICENSE). Reuse it with
the credit "DSD Toolbox, https://github.com/dsd-toolbox". The libraries dsd2pcm, dsd-upsample, scarletbook and audioproof are MIT OR Apache-2.0. sacdfs
is GPL-3.0-or-later. Each project's README has its licence and credits.
