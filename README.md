<div align="center">

<img src="docs/images/icon.png" alt="" width="112">

<h1>Vroom</h1>

<p><strong>Record your screen, a window or an area, with camera, voice and system audio, and keep every video in your own Cloudflare R2 bucket.</strong><br/>
A small, free replacement for the basic Loom workflow: press ⌥⇧R, talk, stop, and the share link is already on your clipboard while the video uploads.</p>

<a href="https://github.com/estevecastells/vroom/releases/latest/download/Vroom-macos-arm64.zip"><img src="https://img.shields.io/badge/Download_for_Mac-Apple_Silicon-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="Download Vroom for Mac (Apple Silicon)" height="44"/></a>
&nbsp;
<a href="https://github.com/estevecastells/vroom/releases/latest/download/vroom-windows-x64.zip"><img src="https://img.shields.io/badge/Windows-preview-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download Vroom for Windows (preview)" height="44"/></a>

<p>
<a href="https://github.com/estevecastells/vroom/releases/latest"><img src="https://img.shields.io/github/v/release/estevecastells/vroom?label=latest&style=flat-square" alt="Latest release"/></a>
<img src="https://img.shields.io/badge/macOS-14%2B-555?style=flat-square&logo=apple" alt="macOS 14 or later"/>
<a href="https://github.com/estevecastells/vroom/actions/workflows/ci.yml"><img src="https://github.com/estevecastells/vroom/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license"/></a>
</p>

**Install on a Mac in one line** (no security prompt; verifies the checksum):

</div>

```sh
curl -fsSL https://raw.githubusercontent.com/estevecastells/vroom/main/scripts/get.sh | bash
```

<div align="center"><sub>
The app is not notarized. If you download the zip instead, macOS may refuse to open it the first time: go to System Settings › Privacy &amp; Security and press <b>Open Anyway</b>.
The Windows app is new and still being tested on real PCs: see <a href="crates/vroom-win/README.md">what works so far</a>. Until the next release, the Windows download has only the <code>vroom</code> command-line tool.
</sub></div>

### Homebrew

```sh
brew tap estevecastells/tap
brew install --cask --no-quarantine estevecastells/tap/vroom
# Optional CLI:
brew install estevecastells/tap/vroom-cli
```

## Vroom vs. Loom

Measured on the same Mac (M5 Pro, 64 GB, macOS 26.6), Loom desktop 0.382.0 against Vroom 0.1.0, both open and not recording, measured one to two minutes after launch. Memory is the sum over every process of the app (physical footprint, as Activity Monitor shows it); CPU is the average over 60 seconds, from the processes' cumulative CPU time.

| | Loom | Vroom |
|---|---:|---:|
| App size on disk | 850 MB | 5.4 MB |
| Processes | 15 | 1 |
| Memory, idle | 1,250 MB | 19 MB |
| CPU, idle | 11.9% | 0.01% |
| CPU / memory while recording 1080p30 + mic | not measured | 2.4% / 15 MB |
| Extra system components | an audio driver (`LoomAudioDevice`) that stays loaded when Loom is closed | none |
| Where videos live | Loom's cloud | a folder on your Mac and your own R2 bucket |
| Cost | per-seat subscription | free; R2 storage is $0.015/GB-month, no egress fees, first 10 GB free |

Loom's recording figures need someone to drive its UI, so they are not in the table yet.

### What $24 a month buys

R2 charges $0.015 per GB stored per month, with the first 10 GB free and no fees for people watching. For $24 a month, the price of one Loom seat:

| | |
|---|---:|
| Storage | **1,610 GB** |
| Video at 1080p | **about 930 hours** |
| Viewers and downloads | free, unlimited |

Hours are worked out at 1.7 GB per hour, measured on 11 videos (3.7 hours) imported from Loom at 1080p. Vroom's own 1080p30 recordings use at most about 2 GB per hour (4.4 Mbit/s), and usually less, since frames are only encoded when the screen changes; at 2 GB per hour, $24 still holds about 800 hours. Requests cost extra but stay in cents: uploading a video is a few write operations at $4.50 per million.

Put the other way round: a library of 56 hours (about 96 GB) costs about $1.30 a month, for everyone in the team.

## Features

- **Pick what to record.** The whole screen, one window (click it), or an area (drag it). The camera shows as a round bubble you can drag, and the control bar is never in the video.
- **Folders.** Organise recordings in folders and subfolders. A Loom import keeps Loom's folder tree and titles.
- **Subtitles on your Mac.** When a recording ends, Whisper (whisper.cpp) transcribes it on this Mac and the share page shows the subtitles. The audio never leaves the computer. It uses MacWhisper's models if you have them, or downloads the open large-v3-turbo model (574 MB, SHA-256 checked); a 2.5-minute video takes about 11 seconds on an M5 Pro.
- **Local first.** Recordings are plain MP4 files in `~/Movies/Vroom/<id>/`, each with its `meta.json` and thumbnail. You can open, copy or back them up without the app.
- **Your bucket.** Every recording goes to R2 when it is saved. If the Mac breaks or is stolen, install Vroom on another one and run **Restore from R2**: the whole library comes back, and videos download when you open them.
- **Light.** 0% CPU and about 18 MB when idle. While recording, ScreenCaptureKit sends frames only when the screen changes, already in the encoder's format, and the hardware H.264/HEVC encoder writes them. The file is fragmented every 4 seconds, so a crash or power cut keeps what was recorded.
- **Leaving Loom.** `vroom loom import` downloads every video you created in Loom, including those in folders, with their captions, and uploads them to R2.

The apps speak English and Spanish, following your system's languages (or the language picked in Settings). [Translations](CONTRIBUTING.md#translations) are welcome.

## Layout

| Part | What it does |
|---|---|
| `crates/vroom-core` | The library on disk, the config file, the bucket layout, the share page and the CLI's JSON protocol. Cross-platform. |
| `crates/vroom-cloud` | R2 through its S3 API (`rusty-s3` + `ureq`, no async runtime): resumable multipart uploads, restore, download, delete and links. |
| `crates/vroom` | The `vroom` CLI. The apps use it for everything except capture, and it works on its own on macOS, Windows and Linux. |
| `crates/vroom-win` | The Windows app (preview): tray, recording, library and settings. |
| `app/` | The macOS menu bar app (SwiftUI): recording with ScreenCaptureKit + AVAssetWriter, camera bubble, control bar, library and settings. |

The Mac app runs `vroom --json …` and reads one event per line (`fixtures/` holds samples that both the Rust tests and `KitChecks` decode). The Windows app in `crates/vroom-win` does the same: it records with Windows.Graphics.Capture and Media Foundation, and runs `vroom.exe` for everything else.

## Build

Needs Rust and the Xcode Command Line Tools on macOS 14+.

```sh
make app       # build/Vroom.app (the vroom CLI is inside)
make install   # copy it to /Applications
make test      # Rust tests (including a fake S3 server) + Swift protocol checks
```

The first recording asks for Screen Recording permission (then reopen the app), and for the camera and microphone if you use them. An ad-hoc signature changes with every build, and macOS then forgets the permission. Run `scripts/make-signing-cert.sh` once: it creates a local self-signed identity that `make app` picks up from then on, so permissions survive rebuilds. Installed releases keep their permissions across updates and update themselves (Settings › Recording); see [docs/RELEASING.md](docs/RELEASING.md).

## Connect Cloudflare R2

**From the Cloudflare CLI** (`npm i -g cf && cf auth login`):

```sh
scripts/setup-r2.sh vroom --public
```

This creates the `vroom` bucket and an API token that can only read and write that bucket. It saves the secret in the macOS Keychain and connects Vroom. `--public` turns on the bucket's r2.dev URL, so share links open a page with the video and never expire. r2.dev is rate-limited, so for heavy use attach a custom domain to the bucket and set it as the public URL. Without a public URL, links are signed and last 7 days.

**By hand:** create a bucket and an R2 API token with *Object Read & Write* in the dashboard (R2 › Manage API tokens), then fill in **Settings › Cloudflare R2**, or run:

```sh
vroom config r2 --account-id <id> --bucket vroom --access-key-id <key> [--public-url https://videos.example.com]
# then paste the Secret Access Key
```

Public objects are stored as `recordings/<id>/{video.mp4, thumb.jpg, captions.vtt, index.html}`. Titles, folders and Loom ids are not public: they go to `library/<random>/meta/<id>.json`, uploaded last, so a restore only picks up recordings that finished uploading. Ids carry 100 random bits, so public links can't be guessed.

## Import from Loom

Loom has no public API for listing or downloading videos and no bulk export ([LOOM-168](https://jira.atlassian.com/browse/LOOM-168)). Vroom uses the private GraphQL API of loom.com with your browser session, as the maintained open-source archivers do.

1. Sign in to loom.com, open the developer tools › Application › Cookies, and copy `connect.sid`.
2. In **Settings › Import from Loom**, paste it and press **Count videos**, then **Import all**. Or from the terminal:

```sh
VROOM_LOOM_COOKIE='<connect.sid>' vroom loom list
VROOM_LOOM_COOKIE='<connect.sid>' vroom loom import --free-local   # --free-local keeps only the R2 copy
```

Re-running skips what is already imported, so it can stop and resume. Videos that Loom serves only as HLS (some long ones) need `ffmpeg` (`brew install ffmpeg`). Only videos you created are listed, so a workspace admin has to run it for each member.

## Subtitles

Vroom runs [whisper.cpp](https://github.com/ggml-org/whisper.cpp) locally:

```sh
brew install whisper-cpp ffmpeg
vroom transcribe --download-model     # large-v3-turbo (574 MB); or base, small, large-v3-turbo
vroom transcribe <id>                 # or --missing for every recording without subtitles
```

With MacWhisper installed, its models are used without downloading anything. In the app: **Settings › Transcription**, and right-click › **Transcribe** in the library. A new transcription of a recording that is already in R2 goes up on the next sync.

### Automatic titles

Optional. With an [Anthropic API key](https://console.anthropic.com/settings/keys) in **Settings › Transcription** (or `vroom config anthropic`, which reads it from stdin), Claude titles each recording after it is transcribed, as long as it still has its default "Recording …" title. Only the caption text goes to Anthropic, never the video. The key stays in the Keychain. `vroom title --missing` titles the ones already transcribed; `vroom title <id> --force` replaces a title you set.

## CLI

```text
vroom list | sync | upload <id>|--pending | share <id> | download <id> | restore
vroom rename <id> <title> | move <id> [folder/sub] | free <id> | delete <id> [--keep-cloud]
vroom config | config r2 … | config set library|auto_upload|keep_local_days <value> | check
vroom transcribe <id>|--missing [--language es] [--model file.bin] | transcribe --download-model [name] | --status
vroom loom list | loom import [--no-upload] [--free-local] [--limit N]
```

`--json` prints one JSON event per line. `VROOM_CONFIG` points to another config file, and `VROOM_R2_SECRET` overrides the Keychain.

## Contributing

Pull requests are welcome. The test suite has to pass locally before you push (`make ci`); see [CONTRIBUTING.md](CONTRIBUTING.md). Security issues go through [SECURITY.md](SECURITY.md).

## More open-source macOS apps

- **[MacBrightness](https://github.com/estevecastells/macbrightness)** — External monitor brightness over DDC/CI from the menu bar and brightness keys (BetterDisplay alternative)
- **[MenuNest](https://github.com/estevecastells/menunest)** — Group macOS menu bar icons in a dropdown bar below the notch (Bartender / Ice alternative)
- **[MacDimScreen](https://github.com/estevecastells/macdimscreen)** — Warm and dim your Mac screen after sunset, including on M5 Macs (f.lux alternative)
- **[MacFanOptimizer](https://github.com/estevecastells/macfanoptimizer)** — Automatic, temperature-driven fan control for Apple Silicon MacBooks (Macs Fan Control alternative)
- **[WebcamBright](https://github.com/estevecastells/webcam-bright)** — Auto exposure for your face instead of the window behind you on USB webcams
- **[MacDetour](https://github.com/estevecastells/macdetour)** — Menu bar switch that routes only blocked IPs through your own SSH tunnel

Install any of these via Homebrew: `brew tap estevecastells/tap` ([homebrew-tap](https://github.com/estevecastells/homebrew-tap)).

## License

MIT
