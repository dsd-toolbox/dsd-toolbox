[DSD Toolbox](../README.md) › [Documentation](README.md) › Developer guide

# Developer guide

This page shows which library to use for each task and where to start in each. It has one
example: a track from a disc image to PCM and to DSD256. Each project's own pages have the full
reference.

## Terms

- **DSD** is the audio of a Super Audio CD: one bit per sample at a very high rate. **DSD64**
  is 2,822,400 samples per second for each channel. DSD128, DSD256 and so on are multiples.
- **PCM** is the audio of a CD or a FLAC file: many bits per sample at a lower rate.
- **DSF** and **DFF** are the two common DSD file formats.
- A **disc image** (`.iso`) holds a whole SACD: a table of contents, a stereo area, a
  multichannel area or both, and the tracks of each. A disc can store its audio compressed
  with **DST** (Direct Stream Transfer), a lossless compression.

## The libraries

| Library | Task | Languages | Get it | Licence |
|---|---|---|---|---|
| [scarletbook](https://github.com/dsd-toolbox/scarletbook-rs#readme) | Read an SACD image: table of contents, text, tracks, DST decoding, DSF and DFF layout | Rust, C | `cargo add scarletbook` | MIT OR Apache-2.0 |
| [dsd2pcm](https://github.com/dsd-toolbox/dsd2pcm-rs#readme) | DSD64, DSD128 or DSD256 to 24-bit or 32-bit float PCM; read and write DSF, DFF and WAV | Rust, C | `cargo add dsd2pcm` | MIT OR Apache-2.0 |
| [dsd-upsample](https://github.com/dsd-toolbox/dsd-upsample-rs#readme) | PCM or DSD to DSD64 up to DSD1024, as files or block by block for a player | Rust, C | `cargo add dsd-upsample` | MIT OR Apache-2.0 |
| [audioproof](https://github.com/dsd-toolbox/audioproof#readme) | Measure a converter and fail a CI job when it gets worse | Rust, command line | [release archive](https://github.com/dsd-toolbox/audioproof/releases/latest) | MIT OR Apache-2.0 |

[sacdfs](https://github.com/dsd-toolbox/sacdfs#readme) is a program, not a library
(GPL-3.0-or-later). Its interface is a folder of files, so any program that reads files can
use it.

The crate names are `scarletbook`, `dsd2pcm` and `dsd-upsample`; the repositories carry `-rs`
in their names. dsd2pcm and dsd-upsample each also have a command line program, in the crates
`dsd2pcm-cli` and `dsd-upsample-cli` and in the release archives.

The output is deterministic: the same version, input and settings always give the same bytes,
on every processor and with any number of threads. The bytes can change from one release to
the next. If you cache converted audio, make the library version part of the cache key.

## Example: from an image to PCM and DSD256

You need Rust 1.85 or later ([rustup.rs](https://rustup.rs) installs it). The example uses a
small test image from the sacd-spec test set (public domain, a test signal, no music). Use
your own image if you like. The versions are pinned to those the example was compiled with.

<!-- docs-run: timeout=1500 setup="dnf -y -q --setopt=install_weak_deps=False install gcc cargo" expect="^dsd256: 11289600 Hz" -->
```sh
curl -fsSLo album.iso https://github.com/dsd-toolbox/sacdfs/raw/main/tests/corpus/images/album-set-disc-2-of-3.iso
cargo new -q guide
cd guide
# facts:release source=crates name=scarletbook fmt="cargo add -q scarletbook@={version}"
cargo add -q scarletbook@=1.5.0
# /facts
# facts:release source=crates name=dsd2pcm fmt="cargo add -q dsd2pcm@={version}"
cargo add -q dsd2pcm@=0.3.5
# /facts
# facts:release source=crates name=dsd-upsample fmt="cargo add -q dsd-upsample@={version}"
cargo add -q dsd-upsample@=0.4.2
# /facts
cat > src/main.rs <<'EOF'
use std::{fs::File, io::BufReader, path::Path};

use scarletbook::output::{Format, OutputOptions};
use scarletbook::Disc;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. scarletbook: open the image and list the first area.
    let mut disc = Disc::open(BufReader::new(File::open("../album.iso")?))?;
    let toc = disc.toc();
    println!("album: {}", toc.master.text.album_title.as_deref().unwrap_or("(untitled)"));
    let slot = toc.areas[0].slot;
    for t in &toc.areas[0].tracks {
        println!("track {}: {} frames", t.number, t.duration_frames);
    }

    // 2. scarletbook: lay track 1 out as a DSF file and write it.
    let (first, end) = disc.track_range_with_pause(slot, 1)?;
    let layout = disc.output_layout(slot, first, end, Format::Dsf, &OutputOptions::default())?;
    let mut out = vec![0u8; layout.size() as usize];
    let n = layout.read_at(&mut disc, 0, &mut out)?;
    std::fs::write("track1.dsf", &out[..n])?;

    // 3. dsd2pcm: DSF to 24-bit PCM at 176.4 kHz.
    let pcm = dsd2pcm::PcmOptions::new(dsd2pcm::PcmRate::Hz176400);
    let report = dsd2pcm::convert_file(Path::new("track1.dsf"), Path::new("track1.wav"), &pcm)?;
    println!("pcm: {} Hz, {:.2} s", report.out_rate, report.seconds);

    // 4. dsd-upsample: DSF to DSD256. The default leaves 6 dB of headroom.
    let dsd = dsd_upsample::Options::new(dsd_upsample::Output::Dsd { mult: 256 });
    let report = dsd_upsample::convert_file(Path::new("track1.dsf"), Path::new("track1-256.dsf"), &dsd)?;
    println!("dsd256: {} Hz, {:.2} s", report.out_rate, report.seconds);
    Ok(())
}
EOF
cargo run -q
```

*You should see* the album title, one line per track, then `pcm: 176400 Hz` and
`dsd256: 11289600 Hz`.

To adapt the example:

- **Areas.** `toc.areas` lists the areas of the disc: stereo, multichannel or both. The
  example takes the first. `slot` is the handle that the other calls take.
- **Tracks** are numbered from 1, as on the disc.
- **Frames.** An SACD frame is 1/75 of a second.
- **Memory.** The example reads the whole track into memory, which is fine for a test. For
  real tracks, call `read_at` in a loop with a buffer of fixed size.
- **PCM rates** are 88.2, 176.4 and 352.8 kHz (`PcmRate`). The output is 24-bit.
- **Headroom.** dsd-upsample makes its output 6 dB quieter by default, so that it never has
  to limit a legal DSD signal.


## scarletbook: read an image

- Start with `Disc::open`, which takes any reader that can seek. `toc()` gives the text and
  the areas.
- `track_audio(slot, n)` gives the decoded DSD frames of a track. `output_layout` lays a track
  out as a DSF or DFF file; its size is known from the table of contents alone, before any
  audio is read.
- Every value read from an image is treated as untrusted. Text from a disc can hold control
  characters: escape it before you print it.
- From 1.0 on, the Rust interface and the C interface follow semantic versioning.

Reference: [docs.rs/scarletbook](https://docs.rs/scarletbook) and the project's
[README](https://github.com/dsd-toolbox/scarletbook-rs#readme).

## dsd2pcm: DSD to PCM

- Start with `PcmOptions::new(rate)` and `convert_file`. `convert_file_with` adds progress
  and cancelling; `convert_file_to` adds output options.
- The default filter is `Filter::Precise`. `Filter::Fast` takes less processor time and
  measures lower.
- Errors are `dsd2pcm::Error`. The enum is non-exhaustive: match with a wildcard arm. A
  conversion writes to a temporary file and renames it at the end, so a failure leaves no
  partial output.
- A C library with the same functions is in the release archives named `libdsd2pcm-...`.
- For a player or a filesystem that decodes a disc itself, the frame-run interface converts
  SACD frames without a file.

Reference: [docs.rs/dsd2pcm](https://docs.rs/dsd2pcm), the
[C interface](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/docs/c-api.md) and the
[measured quality](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/docs/quality/README.md).

## dsd-upsample: to higher DSD rates

- Start with `Options::new(Output::Dsd { mult })` and `convert_file`.
- `mult` can be 128, 256, 512 or 1024. For PCM input it can also be 64.
- `Stream` converts block by block for a player and gives the same bytes as a file
  conversion. Whether it keeps up with playback depends on the rate and the processor.
- The output is 6 dB quieter than the input by default, so that the converter never has to
  limit a legal DSD signal.
- A C library (`libdsd_upsample`) is in the release archives.

Reference: [docs.rs/dsd-upsample](https://docs.rs/dsd-upsample) and the project's
[README](https://github.com/dsd-toolbox/dsd-upsample-rs#readme).

## audioproof: measure a converter in CI

audioproof makes test signals, runs your converter on them and measures the result. A
converter is any command that reads `{input}` and writes `{output}`. This suite file
measures the dsd2pcm command line (`cargo install dsd2pcm-cli` installs it):

```toml
[suite]
name = "dsd2pcm"
profile = "gate"          # gate, quick or full
out = "report"

[[device]]
name = "dsd2pcm"
class = "A"               # A: DSD to PCM. B: PCM to DSD. C: DSD to DSD
command = "dsd2pcm {input} {output} --rate 176400"
```

- `audioproof run suite.toml` writes `report/dsd2pcm/results.json` with every figure.
- `audioproof gate OLD NEW` compares two results and exits with status 1 when a figure got
  worse by more than its repeatability. That makes the measurement a regression test.
- The results carry an `analysis_version`; results of different versions are not compared.
- A converter that lowers the level on purpose, as dsd-upsample does for headroom, declares
  it with `gain_db` in its `[[device]]` block. Every figure refers to the level of the
  input, so the key changes none; `gain_error_db` in the result shows what is left.
- Exit status of `audioproof run`: 0 when everything asked for was measured, 1 when a test
  failed or nothing was measured, 2 for a wrong option or a missing suite file.
- The old Python releases (0.1.0 to 0.1.4, named dsd-measure) wrote tone levels 3.01 dB too
  low in `results.json` and `results.csv`. The
  [changelog](https://github.com/dsd-toolbox/audioproof/blob/main/CHANGELOG.md) names the
  figures and how to correct them.
- In 0.2.1, do not use the ringing, group delay and filter corners of a DSD to PCM converter
  (`impulse`, `group_delay_us`, `filter_summary`). They can be noise of the test signal,
  also where a number stands.

Reference: the project's [README](https://github.com/dsd-toolbox/audioproof#readme) and its
[options page](https://github.com/dsd-toolbox/audioproof/blob/v0.2.1/docs/options.md).


## sacdfs: images as files

Give sacdfs a folder of images and an empty folder. Each track then appears as a DSF file and
a WAV file with exact sizes and tags. Your program reads them like any other file:

```text
MOUNTPOINT/<folders of the image>/<image name>/Stereo/01 - <title>.dsf
                                                      01 - <title>.wav
```

Listing folders and reading tags decode no audio. The options and the layout are in the
sacdfs [user guide](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/user-guide.md).

## See also

- [Quality](../QUALITY.md): how to check a download, and where the measurements of each project are
- [Clean room](clean-room.md)
- [Contributing](../CONTRIBUTING.md)
