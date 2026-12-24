[DSD Toolbox](../README.md) › [Documentation](README.md) › API guide

# API guide

How to use the DSD Toolbox from your own code: which library does what, how to install it, a short working example in its language, the types and functions you will meet, how errors, progress and cancellation work, and what each project promises about stability. The last section chains the libraries into one pipeline.

Everything here is checked against the **released** packages, not against any development branch. The version numbers below are generated from the published releases, and the commands on this page run in CI against them.

## What you need to know about DSD

- **PCM** is the audio of a CD or a FLAC file: many bits per sample at a modest sample rate, for example 24 bits at 176.4 kHz.
- **DSD** is the audio of a Super Audio CD (SACD): one bit per sample at a very high rate. **DSD64** is 2 822 400 samples per second per channel (64 times 44.1 kHz); **DSD128** and **DSD256** are two and four times that.
- **DSF** and **DFF** (DSDIFF) are the two common DSD file formats. A **disc image** (`.iso`) holds a whole SACD, with its table of contents (TOC), one or two **areas** (stereo and multichannel) and the tracks in each.
- A disc stores audio in **frames**, 75 per second. A frame is 4704 bytes per channel of DSD, or the same audio compressed with **DST**. Every library below decodes DST for you.
- **DSD to PCM** needs a low-pass filter and a decimator (dsd2pcm); **PCM to DSD** needs a sigma-delta modulator (dsd-upsample). Both are deterministic: the same input and settings give the same bytes.

## The libraries at a glance

| Project | For | Language | Install | Licence |
|---|---|---|---|---|
| [pysacd](#pysacd-extract-from-sacd-images) | Reading SACD images and PS3 SACD Ripper servers; extracting to DSF, DSDIFF, FLAC or WAV | Python 3.10 or later, and a command line | `pip install pysacd` | GPL-2.0-or-later |
| [scarletbook](#scarletbook-the-sacd-format-crate) | The clean-room SACD reader the others build on: TOC, audio, DST, DSF and DSDIFF layout | Rust, and a C library | `cargo add scarletbook` | MIT OR Apache-2.0 |
| [dsd2pcm](#dsd2pcm-dsd-to-pcm) | DSD64 to 24-bit PCM, and reading and writing DSF, DFF and WAV | Rust, a C library and a command line | `cargo add dsd2pcm` | MIT OR Apache-2.0 |
| [dsd-upsample](#dsd-upsample-pcm-to-dsd) | PCM or DSD to DSD64, DSD128, DSD256, DSD512 or DSD1024 | Rust, a C library and a command line | `cargo add dsd-upsample` | MIT OR Apache-2.0 |
| [audioproof](#audioproof-measure-a-converter) | Checking the audio quality of a DSD or PCM converter | A command line, `results.json`, and a Rust library | release archive, or built from source | MIT OR Apache-2.0 |
| [sacdfs](#sacdfs-sacd-images-as-a-filesystem) | Showing SACD images as folders of DSF and WAV files | A filesystem (mount options) | release archive, packages, container | GPL-3.0-or-later |

The licences are those of the published packages. The Rust libraries are permissive. pysacd and sacdfs are GPL: if you link pysacd into your own program or build on sacdfs, read what that licence asks of your program.

Releases that this page was checked against: pysacd <!-- facts:release source=pypi name=pysacd fmt="{version}" -->0.6.0<!-- /facts -->, scarletbook <!-- facts:release source=crates name=scarletbook fmt="{version}" -->1.3.4<!-- /facts -->, dsd2pcm <!-- facts:release source=crates name=dsd2pcm fmt="{version}" -->0.2.1<!-- /facts -->, dsd-upsample <!-- facts:release source=crates name=dsd-upsample fmt="{version}" -->0.2.0<!-- /facts -->, audioproof <!-- facts:release repo=dsd-toolbox/audioproof fmt="{version}" -->0.2.1<!-- /facts --> and sacdfs <!-- facts:release repo=dsd-toolbox/sacdfs fmt="{version}" -->0.11.0<!-- /facts -->.

### Set up to follow along

The examples work in one folder and use an image named `album.iso`. Use your own image, or let the setup of this page's tests generate a tiny synthetic one (a stereo area of three short tracks of test signals, no real music). You need Python 3.10 or later with `venv`, a Rust toolchain (1.85 or later) and a C compiler.

<!-- docs-run: setup="dnf -y -q --setopt=install_weak_deps=False install gcc git cargo python3-pip python3-numpy && git clone -q --depth 1 --branch v0.6.0 https://github.com/dsd-toolbox/pysacd /tmp/pysacd-src && python3 -I /tmp/pysacd-src/tools/docs_fixtures.py ~" expect="^album.iso" -->
```sh
ls album.iso
```

## pysacd: extract from SACD images

pysacd reads SACD images (and discs served by a PS3 or Blu-ray player running SACD Ripper) and writes DSF, DSDIFF, FLAC or WAV. It is a Python package with a command line; its engine is native code inside the wheel.

<!-- docs-run: skip="the example below installs the same package in a virtual environment" -->
```sh
# facts:install kind=pip name=pysacd
pip install pysacd
# /facts
```

Wheels exist for Linux, macOS and Windows; see [its install page](https://github.com/dsd-toolbox/pysacd/blob/master/docs/install/README.md). The reference pages are the [Python API](https://github.com/dsd-toolbox/pysacd/blob/master/docs/api.md), the [user guide](https://github.com/dsd-toolbox/pysacd/blob/master/docs/user-guide.md#use-it-as-a-library) and the [PS3 protocol and client](https://github.com/dsd-toolbox/pysacd/blob/master/docs/ps3-protocol.md#client).

### Read a table of contents

<!-- docs-run: expect="^Docs Artist - Docs Album" -->
```sh
python3 -m venv env
. env/bin/activate
pip install -q pysacd
cat > toc.py <<'EOF'
import sys
from pysacd import SACDError, read_toc

try:
    disc = read_toc(sys.argv[1])          # a path, or any seekable binary file object
except (OSError, SACDError) as e:
    sys.exit(f"cannot read {sys.argv[1]}: {e}")

print(disc.artist, "-", disc.title)
for area in disc.areas:                   # also disc.stereo and disc.multichannel
    print(area.kind, area.speaker_config, area.frame_format_name)
    for t in area.tracks:
        print(f"  {t.number}. {t.title}  {t.duration.seconds_float:.2f} s  LSN {t.start_lsn}+{t.length_lsn}")
EOF
python3 toc.py album.iso
```

The key types, all importable from `pysacd`: `read_toc` returns a `Disc`; a `Disc` has `areas` of type `Area`, an `Area` has `tracks` of type `Track`; `SACDImage` keeps an image open (a context manager) so that you can read the TOC and then convert; `Timecode` is a position in frames (75 per second). `SACDError` is raised for a file that is not a readable SACD image, and ordinary `OSError` (for example `FileNotFoundError`) for a file that cannot be opened. A damaged TOC copy does not raise: the reader uses the intact copy and records a warning in `area.warnings`.

### Extract tracks

From the command line, `pysacd-extract` takes the options of `sacd_extract` and adds `--flac` and `--wav` with PCM settings; `pysacd convert` writes a tagged library. From Python, `pysacd._native.run_area` writes any number of files in one pass over an area:

<!-- docs-run: expect="^wrote track1.flac" -->
```sh
. env/bin/activate
cat > extract.py <<'EOF'
import sys
from pysacd import SACDImage
from pysacd._native import NativeError, OutputSpec, run_area

with SACDImage("album.iso") as img:
    area = img.read_toc().stereo
    first = area.tracks[0].start.total_frames
    end = first + area.tracks[0].duration.total_frames
    specs = [
        OutputSpec("dsf",  "track1.dsf",  first, end),     # DSD, untouched
        OutputSpec("flac", "track1.flac", first, end),     # 24-bit PCM
    ]
    try:
        info = run_area(img, "album.iso", area, specs, pcm_rate=176400,
                        progress=lambda p: print(f"{p.frames_done}/{p.frames_total} frames", file=sys.stderr))
    except NativeError as e:
        sys.exit(f"extraction failed: {e}")
    print("wrote track1.flac and track1.dsf; samples clipped:", info.pcm_clipped)
EOF
python3 extract.py
ls track1.dsf
```

`OutputSpec` takes a format (`"dsf"`, `"dff"`, `"flac"` or `"wav"`), a path and a half-open frame range. For FLAC and WAV, `pcm_rate` is 88200 or 176400, `pcm_filter` is `"precise"` (the default) or `"pysacd"`, `pcm_cutoff` is `"standard"`, `"low"` or `"wide"`, and `gain_db` runs from -120 to +24; a combination the filter does not have raises `NativeError` before anything is written. The result, a `RunInfo`, counts the samples clipped to 24 bits in `pcm_clipped`.

**Progress and cancellation.** `progress` receives a progress object with `frames_done` and `frames_total`, called about twice a second (`interval=` sets it). To cancel, raise any exception from the callback, or press Ctrl-C: the engine stops and the exception reaches you. A cancelled run can leave partial output files; remove them yourself.

**Threads.** `threads` sets the worker threads of the engine; the default, 0, lets it choose.

**Errors.** `NativeError` is the engine's error (a subclass of `RuntimeError`) and carries a readable message; `SACDError` is a bad image.

### Read from a PS3 or another SACD Ripper server

`pysacd.remote.RemoteDisc` behaves as a seekable, read-only file of 2048-byte sectors, so everything that takes a binary file object works on it. The protocol has no authentication or encryption: use it on a trusted network only.

<!-- docs-run: expect="^Docs Artist - Docs Album" -->
```sh
. env/bin/activate
pysacd ps3sim album.iso > ps3sim.log 2>&1 &
sleep 2
python3 - <<'EOF'
from pysacd import read_toc
from pysacd.remote import RemoteDisc

with RemoteDisc("127.0.0.1", 2002, timeout=10) as disc:      # host, port; port defaults to 2002
    toc = read_toc(disc)
    print(toc.artist, "-", toc.title)
EOF
kill $!
```

`pysacd ps3sim` serves an image the way a PS3 does, which is also how to test your code without a PS3. `RemoteDisc(host, port=2002, timeout=60.0, readahead=512)` raises `OSError` when the server cannot be reached. `pysacd.remote.fetch()` copies a disc, or only the sector ranges you need, into an ISO and resumes after a dropped connection.

**Stability.** pysacd follows [semantic versioning](https://semver.org/spec/v2.0.0.html) with the usual 0.x rule: before 1.0, a minor version may change behaviour and a patch version only adds or fixes ([changelog](https://github.com/dsd-toolbox/pysacd/blob/master/CHANGELOG.md)). `read_toc`, `SACDImage` and the objects they return are the documented API. `pysacd._native` has a leading underscore; its `run_area` is documented in the [Python API page](https://github.com/dsd-toolbox/pysacd/blob/master/docs/api.md#converting-run_area) and used in the user guide, but pin the version if you depend on it.

## scarletbook: the SACD format crate

scarletbook is the clean-room Rust reader that pysacd, sacdfs and dsd2pcm build on: the TOC and its text, the audio areas and tracks, DST decoding, and DSF or DSDIFF files laid out from a disc. It also ships as a C library with a stable ABI. It was written from the [sacd-spec](https://github.com/aclater/sacd-spec) specification and its conformance corpus.

<!-- docs-run: skip="needs a Cargo project; the example below runs the same line in one" -->
```sh
# facts:release source=crates name=scarletbook fmt="cargo add scarletbook@={version}"
cargo add scarletbook@=1.3.4
# /facts
```

The reference is on [docs.rs](https://docs.rs/scarletbook); the guides are the [Rust guide](https://github.com/aclater/scarletbook-rs/blob/main/docs/rust.md), the [C ABI guide](https://github.com/aclater/scarletbook-rs/blob/main/docs/c-abi.md) and [using it from Python](https://github.com/aclater/scarletbook-rs/blob/main/docs/python.md).

### Example: list a disc and write a track as DSF

<!-- docs-run: timeout=1500 expect="^wrote track1.dsf" -->
```sh
cargo new -q guide
cd guide
# facts:release source=crates name=scarletbook fmt="cargo add -q scarletbook@={version}"
cargo add -q scarletbook@=1.3.4
# /facts
mkdir -p src/bin
cat > src/bin/disc.rs <<'EOF'
use std::{fs::File, io::BufReader};

use scarletbook::output::{Format, OutputOptions};
use scarletbook::Disc;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut disc = Disc::open(BufReader::new(File::open("../album.iso")?))?;
    let toc = disc.toc();
    println!("album: {}", toc.master.text.album_title.as_deref().unwrap_or("(untitled)"));
    let slot = toc.areas[0].slot;
    for t in &toc.areas[0].tracks {
        println!("track {}: {} frames", t.number, t.duration_frames);
    }

    // Lay track 1 out as a DSF file, then read every byte of it.
    let (first, end) = disc.track_range_with_pause(slot, 1)?;
    let layout = disc.output_layout(slot, first, end, Format::Dsf, &OutputOptions::default())?;
    let mut out = vec![0u8; layout.size() as usize];
    let n = layout.read_at(&mut disc, 0, &mut out)?;
    std::fs::write("../track1.dsf", &out[..n])?;
    println!("wrote track1.dsf, {n} bytes");
    Ok(())
}
EOF
cargo run -q --bin disc
```

`Disc::open` takes any `Read + Seek` reader. The `toc()` gives the master text and the areas; `track_audio(slot, n)` yields decoded DSD frames (`channels x 4704` bytes, DST already decoded); `range_frames` yields the frames as stored, so DST can be copied unchanged; `output_layout` lays a track or a frame range out as DSF or DSDIFF, and its size and every non-audio byte come from the TOC alone, so a filesystem can list a file before reading any audio.

**Errors.** Everything returns `scarletbook::Error`; every value read from an image is treated as hostile, and no input makes the crate panic or allocate without bound. Titles and other text come from the disc and can hold control characters: escape them before printing, as the crate's own quick start does.

**Threads.** A `Disc` is `Send` when its reader is, and reads take `&mut self`, so read one image on several threads with one `Disc` per thread (`Disc::share`). `CancelToken` and `Progress` are made to be used while another thread reads. With the `parallel` feature, DST decoding uses rayon.

**Stability.** From 1.0 the Rust API and the C ABI follow semantic versioning: no breaking change before 2.0.0, each release checked with `cargo semver-checks`. The C library keeps ABI version 2 and the library name `libscarletbook_ffi.so.2` throughout 1.x; compare `sb_abi_version()` with `SB_ABI_VERSION` at start-up. The minimum Rust version is 1.85 and rises only in a minor release ([stability](https://github.com/aclater/scarletbook-rs/blob/main/docs/stability.md)).

## dsd2pcm: DSD to PCM

dsd2pcm converts DSD64 (DSF and DFF files, or SACD frames) to 24-bit PCM at 88.2, 176.4 or 352.8 kHz, and reads and writes DSF, DFF and WAV, and reads FLAC. It is a Rust crate, a C library and a command line (`dsd2pcm-cli`). The library takes DSD64 only; other DSD rates are not read in the released version.

<!-- docs-run: skip="needs a Cargo project; the example below runs the same line in one" -->
```sh
# facts:release source=crates name=dsd2pcm fmt="cargo add dsd2pcm@={version}"
cargo add dsd2pcm@=0.2.1
# /facts
```

The reference is on [docs.rs](https://docs.rs/dsd2pcm); the C interface is in the [C interface page](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/v0.2.1/docs/c-api.md) and the command line in the [options](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/v0.2.1/docs/options.md). Those two links point at the pages as released, since the development branch moves on.

### Example: convert a file

<!-- docs-run: timeout=1500 expect="Hz, " -->
```sh
cd guide
# facts:release source=crates name=dsd2pcm fmt="cargo add -q dsd2pcm@={version}"
cargo add -q dsd2pcm@=0.2.1
# /facts
cp ../track1.dsf first.dsf
cat > src/bin/to_pcm.rs <<'EOF'
use std::ops::ControlFlow;
use std::path::Path;

use dsd2pcm::{convert_file_with, Error, PcmOptions, PcmRate, Threads};

fn main() {
    let opts = PcmOptions::new(PcmRate::Hz176400).with_threads(Threads::All);
    let mut hook = |p: dsd2pcm::Progress| {
        eprintln!("{} of {} samples per channel", p.done, p.total);
        ControlFlow::Continue(())          // return ControlFlow::Break(()) to cancel
    };
    match convert_file_with(Path::new("first.dsf"), Path::new("first.wav"), &opts, &mut hook) {
        Ok(r) => println!("{} Hz -> {} Hz, {:.2} s, clipped {:?}", r.in_rate, r.out_rate, r.seconds, r.clipped),
        Err(Error::Cancelled) => eprintln!("cancelled"),
        Err(e) => {
            eprintln!("conversion failed: {e}");
            std::process::exit(1);
        }
    }
}
EOF
cargo run -q --bin to_pcm
```

The key items, all at the crate root: `PcmOptions` (start from `PcmOptions::new(rate)` and chain `with_cutoff`, `with_gain_db`, `with_threads`, `with_filter`), `PcmRate`, `Cutoff`, `Filter` (`Precise` is the default; `Fast` is the lighter filter of earlier releases; `Pysacd` is pysacd's), `Threads`, `Report`, and the functions `convert_file`, `convert_file_with` (a progress hook) and `convert_file_to` (also `OutputOptions`, for example `no_clobber`). Lower down are the containers (`dsf`, `dff`, `wav`, `flac`), the streaming `decimator::Decimator` and `frames`, which converts SACD frame runs.

**Errors.** `dsd2pcm::Error` has the variants `Io`, `Format`, `Unsupported`, `InvalidArgument` and `Cancelled`; the enum and the kinds inside it are non-exhaustive, so match with a wildcard arm. No operation panics on bad input. A conversion writes to a temporary file next to the output and renames it into place only on success, so a failure or a cancel never leaves a partial WAV under the output name.

**Progress, cancellation, threads.** The hook runs on the calling thread at block boundaries; returning `ControlFlow::Break(())` stops with `Error::Cancelled`. `Threads::All` (the default), `Single` or `Count(n)` choose the worker threads; the output bytes are the same with any setting.

### The C library

The release archives `libdsd2pcm-<version>-<platform>` hold the header, a shared and a static library and a pkg-config file. Every function returns a status, `dsd2pcm_last_error()` gives the message, structs start with a `struct_size` set by their `*_INIT` macro, and no panic crosses the interface.

<!-- docs-run: expect="^version " -->
```sh
# facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="curl -fsSLO https://github.com/dsd-toolbox/dsd2pcm-rs/releases/download/{tag}/libdsd2pcm-{version}-x86_64-linux.tar.gz"
curl -fsSLO https://github.com/dsd-toolbox/dsd2pcm-rs/releases/download/v0.2.1/libdsd2pcm-0.2.1-x86_64-linux.tar.gz
# /facts
tar xzf libdsd2pcm-*-x86_64-linux.tar.gz
cat > convert.c <<'EOF'
#include <stdio.h>
#include "dsd2pcm.h"

static int progress(uint64_t done, uint64_t total, void *user_data) {
    (void)user_data;
    fprintf(stderr, "\r%3d%%", total ? (int)(100 * done / total) : 100);
    return 0;                              /* any other value cancels */
}

int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "usage: convert IN.dsf OUT.wav\n"); return 2; }
    if (dsd2pcm_abi_version() != DSD2PCM_ABI_VERSION) return 1;     /* header and library must agree */
    dsd2pcm_file_options opts = DSD2PCM_FILE_OPTIONS_INIT;
    opts.rate_hz = 176400;
    opts.progress = progress;
    dsd2pcm_file_report report = DSD2PCM_FILE_REPORT_INIT;
    if (dsd2pcm_convert_file(argv[1], argv[2], &opts, &report) != DSD2PCM_OK) {
        fprintf(stderr, "dsd2pcm: %s\n", dsd2pcm_last_error());
        return 1;
    }
    printf("\nversion %s: %.2f s of audio\n", dsd2pcm_version(), report.seconds);
    return 0;
}
EOF
# facts:release repo=dsd-toolbox/dsd2pcm-rs fmt="cc -std=c99 -Wall -Wextra -Ilibdsd2pcm-{version}-x86_64-linux/include convert.c libdsd2pcm-{version}-x86_64-linux/lib/libdsd2pcm.a -lpthread -ldl -lm -o convert"
cc -std=c99 -Wall -Wextra -Ilibdsd2pcm-0.2.1-x86_64-linux/include convert.c libdsd2pcm-0.2.1-x86_64-linux/lib/libdsd2pcm.a -lpthread -ldl -lm -o convert
# /facts
./convert track1.dsf track1-c.wav
```

The ABI version (1) is in the header and in the library's name (`libdsd2pcm.so.1`); an incompatible change raises it. The C page also covers SACD frame runs (`dsd2pcm_frames_*`) for programs that decode a disc themselves.

**Stability.** dsd2pcm uses semantic versioning, and below 1.0 a minor release may change the Rust API (0.2.0 did). The converted samples are deterministic within a release (same version, input and settings: same bytes on every CPU and thread count) and can change between releases when measured quality improves; each change is in the [changelog](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/CHANGELOG.md) with its measured effect. Cache converted audio by `dsd2pcm` version.

## dsd-upsample: PCM to DSD

dsd-upsample converts DSF, DFF, WAV or FLAC to DSD128, DSD256, DSD512 or DSD1024, and PCM to DSD64, for listeners who want upsampled DSD as files. It also converts DSD64 to PCM through dsd2pcm. It is a Rust crate, a C library and a command line (`dsd-upsample-cli`).

<!-- docs-run: skip="needs a Cargo project; the example below runs the same line in one" -->
```sh
# facts:release source=crates name=dsd-upsample fmt="cargo add dsd-upsample@={version}"
cargo add dsd-upsample@=0.2.0
# /facts
```

The reference is on [docs.rs](https://docs.rs/dsd-upsample); see also the [user guide](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/docs/user-guide.md), the [options](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/docs/options.md) and the [C interface](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/docs/c-api.md). DSD512 and DSD1024 are new, not yet quality-checked, and few devices play them.

### Example: PCM in, DSD256 out

<!-- docs-run: timeout=1500 expect="Hz -> 11289600 Hz" -->
```sh
cd guide
# facts:release source=crates name=dsd-upsample fmt="cargo add -q dsd-upsample@={version}"
cargo add -q dsd-upsample@=0.2.0
# /facts
cat > src/bin/to_dsd.rs <<'EOF'
use std::path::Path;

use dsd_upsample::{convert_file_with, is_cancelled, Options, Output};

fn main() {
    // PCM or DSD in, DSD256 out. The defaults leave 6 dB of headroom.
    let opts = Options::new(Output::Dsd { mult: 256 });
    let mut seen = 0u64;
    let mut progress = |done: u64, total: u64| {
        seen = done;
        eprintln!("{done} of {total} samples per channel");
        true                                // return false to cancel
    };
    match convert_file_with(Path::new("first.wav"), Path::new("first256.dsf"), &opts, Some(&mut progress)) {
        Ok(report) => {
            println!("{} Hz -> {} Hz, {:.2} s", report.in_rate, report.out_rate, report.seconds);
            for (ch, c) in report.counters.iter().enumerate() {
                println!("channel {ch}: limited {} clipped {} resets {}", c.limited, c.clipped, c.resets);
            }
        }
        Err(e) if is_cancelled(&e) => eprintln!("cancelled after {seen} samples"),
        Err(e) => {
            eprintln!("conversion failed: {e}");
            std::process::exit(1);
        }
    }
}
EOF
ls first.wav
cargo run -q --bin to_dsd
```

The key items: `Options::new(Output)` with `Output::Dsd { mult }` (64 for PCM input only, 128, 256, 512 or 1024) or `Output::Pcm(rate)`; `Options` fields `order`, `gain_db` (default -6 dB for DSD), `filter` (`FilterPreset`), `dither`, `threads` and `salvage`; `convert_file`, `convert_file_with` (progress callback) and `convert_file_to` (`FileOutput`: container, ID3 tags, `no_overwrite`); `convert` and `convert_with`, which take an opened input and write to a writer you supply; `Stream`, which takes input as it arrives and hands back DSD as it is produced; and `Report`, whose `counters` say how often the modulator limited its input. `engine_id()` returns `dsd-upsample/X.Y.Z` for cache keys and logs.

**Errors.** `Error` and `Result` are re-exported from the `dsd2pcm` crate this version builds on, and the crate re-exports `dsd2pcm` itself so the types match. Test for cancellation with `is_cancelled(&e)`. Every file conversion writes a temporary file next to the output and renames it into place only on success.

**Progress, cancellation, threads.** The callback gets samples done and the total per channel, after every chunk; returning `false` cancels with an error that `is_cancelled` recognises. `Options::threads` runs each channel as a two-stage pipeline of threads, and the output is the same with any setting.

**Stability.** Semantic versioning, with the 0.x rule: a minor release may change the API, and the changelog lists each change. Within a release the output is designed to be byte-identical on every platform and thread count (golden hashes in CI); between releases it may change, so key caches by `engine_id()`. A change of the `dsd2pcm` dependency changes the types re-exported here: pin the version.

### Command line

<!-- docs-run: timeout=1500 expect="^usage:" -->
```sh
cargo install --quiet --locked dsd-upsample-cli --root ~/.local
dsd-upsample --help
```

`dsd-upsample IN OUT --rate 256` is the whole interface for one file; `--out-dir` with `--json` converts a batch and prints one JSON object per line (progress and done events), which is the way to drive it from another program.

## audioproof: measure a converter

audioproof measures a DSD to PCM decoder (class A), a PCM to DSD modulator (class B) or a DSD to DSD converter (class C) with synthetic test signals. It is made for continuous integration: you describe devices in a TOML suite file, read `results.json`, and use the exit status. It is one program without other parts. The release has it for Linux (x86-64 and ARM) and Windows x64; everywhere else it builds from source with Rust 1.85 or later. It is not on crates.io.

<!-- docs-run: skip="the example below runs the same lines" -->
```sh
# facts:install kind=download repo=dsd-toolbox/audioproof asset=x86_64-unknown-linux-gnu
curl -LO https://github.com/dsd-toolbox/audioproof/releases/download/v0.2.1/audioproof-0.2.1-x86_64-unknown-linux-gnu.tar.gz
# /facts
tar xzf audioproof-*-x86_64-unknown-linux-gnu.tar.gz
install -Dm755 audioproof-*-x86_64-unknown-linux-gnu/audioproof ~/.local/bin/audioproof
```

The reference pages are the [command line options and suite file](https://github.com/dsd-toolbox/audioproof/blob/v0.2.1/docs/options.md), the [library interface](https://github.com/dsd-toolbox/audioproof/blob/v0.2.1/crates/audioproof/API.md) and [what the figures can and cannot show](https://github.com/dsd-toolbox/audioproof/blob/v0.2.1/docs/methodology-limits.md).

### Example: measure a command-line converter

A device is any command that takes `{input}` and writes `{output}`. This suite measures the dsd2pcm command line as a class A device; the gate profile takes a few seconds.

<!-- docs-run: timeout=1500 expect="^dsd2pcm: measured" -->
```sh
cargo install --quiet --locked dsd2pcm-cli --root ~/.local
# facts:install kind=download repo=dsd-toolbox/audioproof asset=x86_64-unknown-linux-gnu
curl -LO https://github.com/dsd-toolbox/audioproof/releases/download/v0.2.1/audioproof-0.2.1-x86_64-unknown-linux-gnu.tar.gz
# /facts
tar xzf audioproof-*-x86_64-unknown-linux-gnu.tar.gz
install -Dm755 audioproof-*-x86_64-unknown-linux-gnu/audioproof ~/.local/bin/audioproof
cat > suite.toml <<'EOF'
[suite]
name = "dsd2pcm"
profile = "gate"          # gate, quick or full
out = "report"

[[device]]
name = "dsd2pcm"
class = "A"               # A: DSD to PCM. B: PCM to DSD. C: DSD to DSD
command = "dsd2pcm {input} {output} --rate 176400"
EOF
audioproof run suite.toml && echo "dsd2pcm: measured"
```

What you get, in `report/dsd2pcm/`: `results.json` with every figure, and `plots/`.

**Reading `results.json`.** Its top-level keys are `run` (the conditions: profile, rates, tests), `metrics`, `not_run` (tests without a figure, with the reason), `not_applicable`, `errors` (tests that failed) and `notes`. `metrics` starts with `analysis_version`, `device_class` and `dsd_rate`, then holds one object per test, for example `tone_0dbsacd.sinad_db` and `dynamic_range.dr_a_db`. Do not use the ringing, group delay and filter corners of a DSD to PCM converter (`impulse`, `group_delay_us`, `filter_summary`) from 0.2.1: they can be noise of the test signal, also where a number stands.

<!-- docs-run: expect="^analysis version 4" -->
```sh
python3 - <<'EOF'
import json

r = json.load(open("report/dsd2pcm/results.json"))
m = r["metrics"]
print("analysis version", m["analysis_version"], "class", m["device_class"])
print("SINAD at 1 kHz, 0 dB SACD:", round(m["tone_0dbsacd"]["sinad_db"], 1), "dB")
print("failed tests:", r["errors"])
EOF
```

**Exit status.** 0: everything that was asked for was measured. 1: a test failed, nothing was measured, or the suite file has a mistake; a test you named with `--only` and that could not run counts as failed. 2: a wrong option on the command line, or a suite file that is not there. `audioproof gate OLD NEW` compares two results of the same suite and exits 1 when a figure of `NEW` is worse than `OLD` beyond its repeatability, or missing. That turns a measurement into a regression test.

**Threads and cancellation.** Up to four tests run at a time (`--jobs N`; the figures do not depend on it). `--timeout SECONDS` is the longest time a converter may take for one file. `--json` prints the progress as one JSON object per line on standard error.

**Stability.** There is no stated compatibility promise before 1.0. The figures in `results.json` carry an `analysis_version`, and `audioproof gate` refuses to compare results of different analysis versions, so pin the version you measure with and read the [changelog](https://github.com/dsd-toolbox/audioproof/blob/main/CHANGELOG.md) when you update. Treat key names beyond those listed here as subject to change.

## sacdfs: SACD images as a filesystem

sacdfs is a filesystem, so its interface is a mount: you give it a folder of SACD images and a mount point, and it shows each track as a DSF file and a WAV file, with exact sizes and tags, without extracting anything. Any program that reads files uses it: players, taggers, `ffmpeg`, your own code.

Install it from a release archive, a Linux package (`.rpm` or `.deb`), a container image or the one-line installer; the [install guide](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/install/README.md) has a page for each NAS, Linux, macOS and Windows. A release archive for Linux x86-64:

<!-- docs-run: expect="^sacdfs " -->
```sh
# facts:release repo=dsd-toolbox/sacdfs fmt="curl -fsSLO https://github.com/dsd-toolbox/sacdfs/releases/download/{tag}/sacdfs-{version}-x86_64-linux.tar.gz"
curl -fsSLO https://github.com/dsd-toolbox/sacdfs/releases/download/v0.11.0/sacdfs-0.11.0-x86_64-linux.tar.gz
# /facts
tar xzf sacdfs-*-x86_64-linux.tar.gz
./sacdfs-*-x86_64-linux/sacdfs --version
```

### Mount and read

<!-- docs-run: skip="needs /dev/fuse and a mount, which the docs-run container does not have" -->
```sh
mkdir -p ~/sacd-images ~/sacd-mount
cp album.iso ~/sacd-images/
sacdfs ~/sacd-images ~/sacd-mount            # returns once mounted; -f stays in the foreground
ls -R ~/sacd-mount
umount ~/sacd-mount                          # or fusermount3 -u, or Ctrl-C with -f
```

`SOURCE` is one image or a folder searched recursively for `*.iso`; `MOUNTPOINT` is an empty folder. The reference is the [options page](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/options.md), the `sacdfs(1)` manual page and the [user guide](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/user-guide.md).

**What the mount shows.** [Layout](https://github.com/dsd-toolbox/sacdfs/blob/main/docs/layout.md) has the details:

```text
MOUNTPOINT/<folder of the image>/<image name>/Stereo/01 - <title>.dsf
                                                       01 - <title>.wav
                                         .../Multichannel/...
```

- Each track is a DSF file (DSD64, byte-identical to what pysacd extracts, with an ID3v2.4 tag from the disc text) and a 24-bit WAV (88.2, 176.4 or 352.8 kHz; the same conversion as dsd2pcm). Sizes are exact, and listing, `stat` and reading tags convert nothing.
- Files that are not SACD images are left out, except sidecars (cover art, scans, playlists), which pass through byte for byte.
- `--upsample dsd128,dsd256` adds `Stereo [DSD128]` and `Stereo [DSD256]` folders, converted on first read and cached.

**Mount options.** The ones you will use most: `--format dsf|wav|dsf,wav`, `--pcm-rate`, `--areas stereo|multichannel|both`, `--pauses dropped|kept`, `--flatten`, `--tags DIR` (your own tags and art), `--musicbrainz` (the only network use, off by default), `--index-cache`, `--threads`, `--cache-mb`, `--log-file`. Every option is also a `-o` mount option, so `mount -t fuse.sacdfs` and `fstab` work.

**Control interface.** There is no runtime API beyond the mount. For service control, `sacdfs-ctl start|stop|restart|status` ([manual page](https://github.com/dsd-toolbox/sacdfs/blob/main/man/sacdfs-ctl.8)) starts and stops it safely on a NAS without systemd, reading `NAME=value` settings from a file; the packages ship a systemd unit. Other commands of the `sacdfs` program: `sacdfs verify` (check extracts against the image before deleting them), `sacdfs tags import` and `sacdfs tags fetch`. `sacdfs-nfs` serves the same view over NFS.

**Errors and cancellation.** A read the source cannot satisfy within `--request-timeout` (30 s by default) fails with an I/O error and a log line, and other images keep being served. Stop it with `umount` or SIGTERM; after SIGINT, SIGTERM or SIGHUP it detaches the mount at once and serves open files for `--stop-grace` seconds (10 by default).

**Stability.** Semantic versioning with the 0.x rule. The deprecated spellings of options keep working through 1.0 at least. The file names and folder layout above are what players see; changes are in the [changelog](https://github.com/dsd-toolbox/sacdfs/blob/main/CHANGELOG.md).

## Putting them together

This pipeline takes one track from a disc image to a DSD256 file and measures the converter that made it. Each step is a program you could replace.

1. **pysacd** extracts the track to DSF.
2. **dsd2pcm** converts the DSF to 24-bit PCM at 176.4 kHz.
3. **dsd-upsample** turns the PCM into DSD256.
4. **audioproof** measures dsd-upsample as a PCM to DSD modulator.

The first step reuses `extract.py` from above. Steps 2 and 3 are one small Rust program that calls both libraries (the two crates share the container code, and their versions can differ, which Cargo handles):

<!-- docs-run: timeout=1500 expect="^dsd256: " -->
```sh
cd guide
cat > src/bin/pipeline.rs <<'EOF'
use std::path::Path;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Step 2: DSF (DSD64) to 24-bit PCM, 176.4 kHz.
    let pcm = dsd2pcm::PcmOptions::new(dsd2pcm::PcmRate::Hz176400);
    let report = dsd2pcm::convert_file(Path::new("../track1.dsf"), Path::new("pipeline.wav"), &pcm)?;
    println!("pcm: {} Hz, {:.2} s", report.out_rate, report.seconds);

    // Step 3: PCM to DSD256.
    let dsd = dsd_upsample::Options::new(dsd_upsample::Output::Dsd { mult: 256 });
    let report = dsd_upsample::convert_file(Path::new("pipeline.wav"), Path::new("pipeline256.dsf"), &dsd)?;
    println!("dsd256: {} Hz, limited {:?}", report.out_rate, report.counters.iter().map(|c| c.limited).collect::<Vec<_>>());
    Ok(())
}
EOF
cargo run -q --bin pipeline
ls -l pipeline256.dsf
```

Step 4 measures dsd-upsample as a class B device, a PCM to DSD modulator at DSD256. The `{input}` file is a WAV that audioproof makes and `{output}` the DSF the tool writes. dsd-upsample leaves headroom and writes its output 12.02 dB lower. Every figure refers to the level of the input, so that changes none; `gain_db` declares it, and `gain_error_db` in the result shows what is left:

<!-- docs-run: timeout=1500 expect="^dsd-upsample: measured" -->
```sh
cargo install --quiet --locked dsd-upsample-cli --root ~/.local
cat > modulator.toml <<'EOF'
[suite]
name = "dsd-upsample"
profile = "gate"
out = "report-modulator"

[[device]]
name = "dsd-upsample"
class = "B"
dsd_rate = 11289600       # DSD256
gain_db = 12.0206
command = "dsd-upsample {input} {output} --rate 256"
EOF
audioproof run modulator.toml && echo "dsd-upsample: measured"
```

The same suite file can hold both devices, so one run measures the decoder and the modulator; each gets a folder of its own in the report.

## Coming

A desktop and a terminal application that bring these tools together are planned, and with them a shared Rust core for the libraries that are written in Python today. This page will describe their interfaces when they are released. Until then, what is on this page is what is released.

## See also

- [Releases](../RELEASES.md): what each version of each project brought
- [Quality](../QUALITY.md): how each project is tested
- [CI/CD](ci-cd.md): how releases are built, signed and published
- [Contributing](../CONTRIBUTING.md)
