<img src="https://raw.githubusercontent.com/dsd-toolbox/dsd-toolbox/main/docs/assets/icon-256.png" alt="" width="96">

# DSD Toolbox

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dsd-toolbox/dsd-toolbox/badge)](https://scorecard.dev/viewer/?uri=github.com/dsd-toolbox/dsd-toolbox)

Free tools to play Super Audio CD images (ISO files) and to convert DSD audio. This page tells
you which tool to pick.

## Quick start

**To play your SACD images, use one tool: [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start).**
It runs on a NAS, Linux, Windows and macOS. It shows each ISO file as a folder of DSF and WAV
tracks, with tags, and your player plays them. Nothing is extracted and your ISO files are not
changed.

Words used on this page:

- **ISO file**: a copy of a whole Super Audio CD (SACD) disc in one file.
- **DSD**: the audio format on an SACD. **DSD64** is the standard SACD rate; DSD128 is twice as
  fast, DSD256 four times, DSD512 eight times and DSD1024 sixteen times.
- **DSF** and **DFF**: file formats for DSD audio.
- **PCM**: the audio format on a CD. **WAV** and **FLAC** are file formats for PCM audio.
- **DAC**: a digital-to-analogue converter, which turns digital audio into sound.
- **DST**: lossless compression used inside some SACD images.
- **CI**: continuous integration, automated checks that run when code changes.

| You want to | Do this |
|---|---|
| Play SACD images on a player or DAC that plays DSD | Start [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start) and play the DSF tracks it shows |
| Play SACD images on a player that cannot play DSD | Start [sacdfs](https://github.com/dsd-toolbox/sacdfs#quick-start) and play the 24-bit WAV tracks it shows |
| Listen to stereo discs at DSD128, DSD256 or DSD512 | Start sacdfs with `--upsample` ([how to set `--upsample`](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/user-guide.md#listening-in-dsd128-dsd256-and-dsd512---upsample)). Check that your DAC supports the rate |
| Keep single tracks as files | Copy them out of the folder that sacdfs shows |
| Turn DSF or DFF files into WAV files | Use [dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs#quick-start) (DSD64, DSD128 or DSD256, 44.1 kHz family) |
| Turn DSF, DFF, WAV or FLAC files into higher DSD rates | Use [dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs#quick-start) (PCM to DSD64; DSD or PCM to DSD128, DSD256, DSD512 or DSD1024) |
| Extract SACD images from Python or a PS3 running SACD Ripper | Use [pysacd](https://github.com/dsd-toolbox/pysacd#quick-start) (maintenance: fixes only; dsdbox is to replace it) |

You do not need the other tools to use sacdfs. The tools under "For developers" below are not
for listening.

## Projects

### For listeners

| Project | What it does | Latest |
|---|---|---|
| [sacdfs](https://github.com/dsd-toolbox/sacdfs) | Shows SACD images as folders of DSF and WAV tracks, with tags, without extracting them (NAS, Linux, Windows, macOS). Optional `--upsample` for stereo DSD128, DSD256 and DSD512 | <!-- facts:release repo=dsd-toolbox/sacdfs fmt="[{version}]({url})" -->[0.12.4](https://github.com/dsd-toolbox/sacdfs/releases/tag/v0.12.4)<!-- /facts --> |
| [dsd2pcm-rs](https://github.com/dsd-toolbox/dsd2pcm-rs) | Converts 44.1 kHz-family DSD64, DSD128 and DSD256 files (DSF, DFF) to 24-bit or 32-bit float PCM. Command line tool, Rust library and C library | <!-- facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="[{version}]({url})" -->[0.3.5](https://github.com/dsd-toolbox/dsd2pcm-rs/releases/tag/v0.3.5)<!-- /facts --> |
| [dsd-upsample-rs](https://github.com/dsd-toolbox/dsd-upsample-rs) | Converts DSF, DFF, WAV and FLAC files to DSD128, DSD256, DSD512 or DSD1024 (and PCM to DSD64). Command line tool, Rust library and C library | <!-- facts:release repo=dsd-toolbox/dsd-upsample-rs fmt="[{version}]({url})" empty="not yet released" -->[0.4.2](https://github.com/dsd-toolbox/dsd-upsample-rs/releases/tag/v0.4.2)<!-- /facts --> |
| [dsdbox](https://github.com/dsd-toolbox/dsdbox) | In development, no release yet. Desktop app, terminal app and command line tool to copy SACD discs and convert DSD audio; it is to replace pysacd | <!-- facts:release repo=dsd-toolbox/dsdbox fmt="[{version}]({url})" empty="not yet released" -->not yet released<!-- /facts --> |

### For developers

| Project | What it does | Latest |
|---|---|---|
| [scarletbook-rs](https://github.com/dsd-toolbox/scarletbook-rs) | Clean-room Rust and C library that reads SACD images, decodes DST, and lays out DSF and DSDIFF files. Written only from sacd-spec | <!-- facts:release repo=dsd-toolbox/scarletbook-rs fmt="[{version}]({url})" -->[1.5.0](https://github.com/dsd-toolbox/scarletbook-rs/releases/tag/v1.5.0)<!-- /facts --> |
| [audioproof](https://github.com/dsd-toolbox/audioproof) | Rust library and command line tool that checks the audio quality of DSD and PCM converters in CI. Its name was dsd-measure until December 2026 | <!-- facts:release repo=dsd-toolbox/audioproof fmt="[{version}]({url})" -->[0.4.0](https://github.com/dsd-toolbox/audioproof/releases/tag/v0.4.0)<!-- /facts --> |
| [sacd-spec](https://github.com/dsd-toolbox/sacd-spec) | Clean-room specification of the SACD disc format, with a conformance corpus of test images and expected results | <!-- facts:release repo=dsd-toolbox/sacd-spec fmt="[{version}]({url})" empty="no releases" -->no releases<!-- /facts --> |
| [pysacd](https://github.com/dsd-toolbox/pysacd) | Extracts and converts SACD images (and PS3 SACD Ripper servers) to DSF, DFF, WAV or FLAC from Python, and includes `pysacd-extract`. In maintenance: fixes only; dsdbox is to replace it | <!-- facts:release repo=dsd-toolbox/pysacd fmt="[{version}]({url})" -->[0.6.0](https://github.com/dsd-toolbox/pysacd/releases/tag/v0.6.0)<!-- /facts --> |

`scarletbook-rs` is written only from `sacd-spec`, so that the permissively licensed library is
not derived from GPL code. If you contribute to `sacd-spec` or `scarletbook-rs`, work from
`sacd-spec` only and do not read this repository or the other DSD Toolbox repositories
([clean room rules](docs/clean-room.md) and
[scarletbook-rs CLEANROOM.md](https://github.com/dsd-toolbox/scarletbook-rs/blob/main/CLEANROOM.md)).

### Related

[chiltuipa](https://github.com/chiltuipa/chiltuipa) is a music player for the terminal, by the same people. Its automated
checks measure the sound with audioproof.

### Retired

These repositories are archived and receive no further updates.

| Project | What it was | What to use today |
|---|---|---|
| [beets-pysacd](https://github.com/dsd-toolbox/beets-pysacd) | Imported SACD images into a beets music library, with MusicBrainz matching | Nothing replaces beets import. For playback with tags, `sacdfs` can look up tags with MusicBrainz |
| [dsdup-gst](https://github.com/dsd-toolbox/dsdup-gst) | GStreamer elements (`dsdupsample`, `dsdfilesrc`, `dsfsink`) for `dsd-upsample` | Nothing replaces the GStreamer plug-in. Use `dsd-upsample-rs` directly |
| [ffmpeg-dsf](https://github.com/dsd-toolbox/ffmpeg-dsf) | FFmpeg patches for a `libdsdupsample` encoder and a DSF muxer and demuxer | Nothing replaces the FFmpeg patches. Use `dsd-upsample-rs` directly |
| [dsdup-recipes](https://github.com/dsd-toolbox/dsdup-recipes) | Install recipes for `dsd-upsample` (Homebrew, Scoop, winget, RPM) | Nothing replaces the separate recipes repository. Use the release archives or `cargo install dsd-upsample-cli` from `dsd-upsample-rs` |

## Documentation

- [Developer guide](docs/developer-guide.md): which library to use, with one worked example
- [Quality](QUALITY.md): what the projects check, and how to check a download
- [Clean room](docs/clean-room.md): how `sacd-spec` and `scarletbook-rs` are kept independent
- [Security](SECURITY.md): how to report a vulnerability privately
- [Contributing](CONTRIBUTING.md): how to contribute and run the documentation checks
- [Documentation index](docs/README.md): all pages in this repository

## Licence and credits

This repository holds documentation only. Text and data are under [CC BY 4.0](LICENSE). Reuse
them with the credit "DSD Toolbox, https://github.com/dsd-toolbox".

Each project keeps its own licence in its repository:

- `sacdfs` and `dsdbox`: GPL-3.0-or-later (code); `sacdfs` documentation is CC BY 4.0.
- `pysacd`: GPL-2.0-or-later (code); documentation is CC BY 4.0.
- `dsd2pcm-rs`, `dsd-upsample-rs`, `scarletbook-rs` and `audioproof`: MIT OR Apache-2.0 (code);
  documentation for `dsd2pcm-rs`, `dsd-upsample-rs` and `audioproof` is CC BY 4.0, and the
  conformance corpus in `scarletbook-rs` is CC0 1.0.
- `sacd-spec`: CC BY 4.0 (specification and documentation); CC0 1.0 (conformance corpus and
  character-set tables).
- Retired repositories keep the licences in their own `LICENSE` files.
