# native265

Makes videos smaller, fast. An H.265 / HEVC encoder that does all its thinking on your NVIDIA graphics card, for Windows and Linux.

**[Windows](https://github.com/LunarWerxs/native265/releases/latest/download/native265-windows-x64.zip)** · **[Linux](https://github.com/LunarWerxs/native265/releases/latest/download/native265-linux-x64.tar.gz)** · **[Claude Desktop extension](https://github.com/LunarWerxs/native265/releases/latest/download/native265-windows-x64.mcpb)** · [All releases](https://github.com/LunarWerxs/native265/releases)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/native265?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/native265/releases) [![License](https://img.shields.io/badge/license-free_under_%241M_revenue-2ea44f)](#license) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

## TL;DR

- **About 5 times as fast as x265 `fast`** on our test PC, start to finish; almost 7 times with the quickest setting.
- **Smaller files at the same measured quality:** about 7 to 12% smaller than x265 `fast`, by preset.
- **Drop a video on it.** The new file appears beside it with its sound, subtitles, chapters and HDR10. The original stays.
- **Works from a script, and with an AI** such as Claude, over MCP.
- **Private.** It runs on your computer and sends nothing anywhere.
- **Free,** paid work included, for people, schools and organisations under US$1 million of yearly revenue.

## How fast

One 1080p movie file to another, with an RTX 4070 Ti and a 32-thread processor, at quality 22:

| | Frames a second | File size at the same measured quality |
|---|---|---|
| native265 `faster` | **573** | about 7% smaller |
| native265 `fast` (the default) | **450** | about 9% smaller |
| native265 `small` | **233** | about 12% smaller |
| x265 `fast` | 85 | the yardstick |
| x265 `medium` | 65 | about 4% larger |

<details>
<summary>How we measured</summary>

The sizes are averages over nine clips of films, series, cartoons and anime that were not used while tuning the encoder. Each clip was encoded at several quality settings and compared at equal scores of several quality measures. Single clips differ: on some anime and cartoons x265 `medium` makes the smaller file. x265 ran in 10 bit. Your card, processor and video change the speeds: try a sample with `--start 10:00 --seconds 30`.

</details>

## What you need

- An **NVIDIA GTX 16, RTX 20, 30, 40 or 50** card, or a workstation or server card of those generations (T4, A10, L4, L40S, RTX PRO), with a current driver. GTX 10 and older, A100, H100, AMD and Intel cards do not work.
- About 2.3 GB of the card's memory for 1080p, 8 GB for 4K, 24 GB for 8K.
- Windows 10 or 11 (64 bit), or Linux (64 bit, glibc 2.35 or newer, such as Ubuntu 22.04).
- **ffmpeg**, once. On Windows: `winget install ffmpeg`. On Linux: the package `ffmpeg`.

## Use it

**Windows, without typing:** unzip it, then drop one or more videos on `native265.exe`. `movie.mkv` becomes `movie.native265.mkv`. This version is not signed yet, so Windows may warn about an unrecognised app: choose *More info*, then *Run anyway*.

**From a terminal** (on Linux write `./native265`):

```text
.\native265 movie.mkv
.\native265 --input movie.mkv --output small.mp4 --crf 24 --preset small
.\native265 --check
```

`--crf` sets the quality: lower is better and larger, 18 to 24 suits most video. `--check` says whether your computer is ready. `native265` alone lists every option.

<details>
<summary>From scripts and other programs</summary>

```text
native265 --input "in.mkv" --output "out.mkv" --crf 22 --json
```

`--json` writes progress and the result as one JSON object a line; the exit code is 0 when all went well. Any program that writes YUV4MPEG2 (ffmpeg, VapourSynth) can feed it: `... | native265 --input - --output out.hevc`. Several encodes at once on one card: add `--shared-card`.

</details>

<details>
<summary>For AI assistants (MCP)</summary>

The assistant can look at videos, encode samples, measure their quality and encode the whole film. It never changes an original and replaces no file unless told to.

- **Claude Desktop:** open [the extension](https://github.com/LunarWerxs/native265/releases/latest/download/native265-windows-x64.mcpb) (Windows).
- **Claude Code:** `claude mcp add native265 -- "C:\path\to\native265.exe" --mcp`
- **Others:** `{ "mcpServers": { "native265": { "command": "C:\\path\\to\\native265.exe", "args": ["--mcp"] } } }`

</details>

## Good to know

- The output is always 10 bit, 4:2:0. HDR10 and HLG stay. Dolby Vision and HDR10+ layers are left out; Dolby Vision profile 5 is refused, as its colours would be wrong.
- Interlaced video is deinterlaced, and a changing frame rate is made constant.
- Several encodes at once without `--shared-card` crashed about once in 1,500 encodes in our tests. The cause is not known yet.

## License

Proprietary, by **LunarWerx LLC**. This page holds the downloads, the documents and the issue tracker; the source code is private.

- **Free** for people, schools, and organisations with less than US$1 million of yearly revenue, paid work included.
- **Above that you need a paid license**, after a trial of up to 60 days: [ask for a quote](https://github.com/LunarWerxs/native265/issues/new?template=licence_quote.yml) or write to lunawerx@gmail.com.
- The videos you make are yours. Taking the program apart, reselling or renaming it is not allowed.
- Patents on H.265 belong to others and are not included.

The full terms are in [LICENSE](LICENSE), the parts by others in [CREDITS.txt](CREDITS.txt). native265 is not connected with the x265 project or NVIDIA.
