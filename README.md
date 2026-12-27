<a href="https://gpu265.lunarwerx.com/"><img src="assets/readme.webp" alt="GPU265 Ultraviolet: big videos in, small videos out. Runs on your GPU, not your CPU. A cheerful piece of film pulls a tape measure tight around its waist." width="100%"></a>

# GPU265 Ultraviolet

**A GPU-native H.265 (HEVC) video encoder for NVIDIA graphics cards, on Windows and Linux.** It makes your videos much smaller and keeps them looking good, and it does its thinking on your graphics card instead of your processor. Not NVENC, and not x265.

**A real one:** the 4K film *Tears of Steel* went from 6.7 GB to 1.1 GB in under 3 minutes. [See before and after](https://gpu265.lunarwerx.com/).

**[Windows](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-windows-x64.zip)** · **[Linux](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-linux-x64.tar.gz)** · **[For Claude Desktop](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-windows-x64.mcpb)** · [Website](https://gpu265.lunarwerx.com/) · [What is this?](#what-is-this)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/GPU265?sort=semver&color=6b3df5)](https://github.com/LunarWerxs/GPU265/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/GPU265?color=f6b02e)](https://github.com/LunarWerxs/GPU265/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

## Three steps

1. **[Download it](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-windows-x64.zip)** and unzip it. There is nothing to install.
2. **Double-click `gpu265.exe`** and pick your videos. Or drop them on it.
3. **Done.** `movie.mkv` gets a smaller twin beside it: `movie.gpu265.mkv`. Your original stays as it is.

The first time, it may ask to fetch one free helper, ffmpeg. Press Enter.

## TL;DR

- **GPU-native.** Built from the ground up for the graphics card. Every decision about your video is made there.
- **Your processor gets to rest.** It only reads the file and writes the result down.
- **Quick.** A 2-hour film in 1080p takes about 6 minutes on an RTX 4070 Ti, at the speed we measured [below](#how-fast).
- **Everything comes along:** sound, subtitles, chapters and HDR10.
- **Plays almost everywhere.** The new file is H.265 (also called HEVC), which phones, TVs and players of the last years know.
- **Private.** Your videos never leave your computer.
- **Free,** paid work included, for people, schools and organisations under US$1 million of yearly revenue.

## Will it run on my computer?

You need an **NVIDIA GTX 16, RTX 20, RTX 30, RTX 40 or RTX 50** card and Windows 10 or 11, or Linux.

Not sure? Open a terminal in the folder and type `.\gpu265 --check`. It says *Ready* or what is missing.

<details>
<summary>The small print</summary>

- Workstation and server cards of those generations work too (T4, A10, L4, L40S, RTX PRO). GTX 10 and older, A100, H100, AMD and Intel cards do not.
- 1080p takes about 2.3 GB of the card's memory, 4K about 8 GB, 8K 24 GB.
- 64 bit only. Linux needs glibc 2.35 or newer, such as Ubuntu 22.04, and the package `ffmpeg`.
- The output is always 10 bit, 4:2:0. HDR10 and HLG stay. Dolby Vision and HDR10+ layers are left out; Dolby Vision profile 5 is refused, as its colours would be wrong.
- Interlaced video is deinterlaced, and a changing frame rate is made constant.

</details>

## What is this?

<details>
<summary>What is an encoder?</summary>

Raw video is enormous: one film would fill a whole hard drive. An *encoder* is the packer. It finds what repeats from picture to picture and writes that down only once. A better packer makes a smaller file that looks as good. H.265 is the packing method; GPU265 is our packer for it.

</details>

<details>
<summary>What does "GPU-native" mean?</summary>

Most careful encoders, x265 among them, were written for the processor (CPU), which works through a video with a few dozen threads at best. A graphics card (GPU) has thousands of small cores. GPU265 was designed for those from the first line: searching for motion, choosing how to split each picture, deciding what to keep, all of it runs there. The processor reads the file and writes the finished bits.

</details>

<details>
<summary>Is this x265, or a version of it?</summary>

No. H.265 is the *format*, the kind of file that comes out. x265 is one well-known program that makes such files, on the processor. GPU265 is another, written by us, for the graphics card. We compare ourselves with x265 because it is the one people measure by.

</details>

<details>
<summary>Is this NVENC, the encoder already built into NVIDIA cards?</summary>

No. NVENC is a fixed chip on the card that encodes in its own way. GPU265 does not use it. It runs as a program on the card's main cores, so how your video is packed is decided by our own encoder. How the two compare is [below](#how-fast).

</details>

<details>
<summary>Can I record with it in OBS?</summary>

Yes, with the free [add-on for OBS Studio](https://gpu265.lunarwerx.com/obs/). It is for recording, not for live streaming.

</details>

<details>
<summary>And HandBrake?</summary>

HandBrake is a window around encoders such as x265. GPU265 is an encoder of its own. If you make a program like that, see "Inside your own program" below.

</details>

<details>
<summary>My video was already small. Why did it not shrink much?</summary>

It was packed well before. Large files gain the most: recordings, discs, camera footage, older H.264 videos. Packing a file again and again costs a little quality each time, so keep your original until you have looked at the new one.

</details>

<details>
<summary>Can I make it even smaller, or better looking?</summary>

Yes, from a terminal. A higher `--crf` is smaller, a lower one looks better; 22 is the default, and 18 to 24 suits most video. `--preset small` takes longer and saves more.

```text
.\gpu265 --input movie.mkv --output small.mkv --crf 24 --preset small
```

</details>

## How fast

One 1080p movie file to another, with an RTX 4070 Ti and a 32-thread processor, at quality 22:

| | Runs on | Frames a second | File size at the same measured quality |
|---|---|---|---|
| GPU265 `faster` | GPU | **573** | about 7% smaller |
| GPU265 `fast` (the default) | GPU | **450** | about 9% smaller |
| GPU265 `small` | GPU | **233** | about 11% smaller |
| x265 `fast` | CPU | 85 | the yardstick |
| x265 `medium` | CPU | 65 | about 4% larger |

Against the encoder chip in NVIDIA's own cards, on an RTX PRO 4500, whose chip is their newest, in 1080p:

| | Frames a second | File size at the same measured quality |
|---|---|---|
| GPU265 `fast` | **537** | about 9% smaller than x265 `fast` |
| GPU265 `small` | **288** | about 11% smaller |
| NVENC H.265, best setting | 105 | about 2% smaller |
| NVENC AV1, best setting | 132 | about 17% smaller |
| NVENC AV1, middle setting | 416 | about 2% larger |

So AV1 at its best still makes the smallest files, and takes its time. Films differ: on the 4K film on our site, NVENC H.265 made a smaller file than GPU265 `fast` too (0.88 GB against 1.08 GB), in about three times the time. [All the numbers, and when to use which](https://gpu265.lunarwerx.com/compare/).

<details>
<summary>How we measured</summary>

The sizes are averages over nine clips of films, series, cartoons and anime that were not used while tuning the encoder. Each clip was encoded at several quality settings and compared at equal scores of several quality measures. Single clips differ: on some anime and cartoons x265 `medium` makes the smaller file. x265 ran in 10 bit. Your card, processor and video change the speeds: try a sample with `--start 10:00 --seconds 30`.

</details>

## For tinkerers

<details>
<summary>From a terminal or a script</summary>

On Linux write `./gpu265` instead of `.\gpu265`.

```text
.\gpu265 movie.mkv
.\gpu265 --input movie.mkv --output sample.mkv --start 10:00 --seconds 30
.\gpu265 --input in.mkv --output out.mkv --crf 22 --json
```

`--json` writes progress and the result as one JSON object a line; the exit code is 0 when all went well. Any program that writes YUV4MPEG2 (ffmpeg, VapourSynth) can feed it: `... | gpu265 --input - --output out.hevc`. `gpu265` alone in a terminal lists every option.

Several encodes at once on one card: add `--shared-card`. Without it about one encode in 1,500 crashed in our tests; the cause is not known yet.

</details>

<details>
<summary>With an AI assistant (MCP)</summary>

Ask your assistant to "make this video smaller". It can look at videos, encode samples, measure their quality and encode the whole film. It never changes an original and replaces no file unless told to.

- **Claude Desktop:** open [this file](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-windows-x64.mcpb) (Windows).
- **Claude Code:** `claude mcp add gpu265 -- "C:\path\to\gpu265.exe" --mcp`
- **Others:** `{ "mcpServers": { "gpu265": { "command": "C:\\path\\to\\gpu265.exe", "args": ["--mcp"] } } }`

</details>

<details>
<summary>Inside your own program</summary>

GPU265 also comes as a library for [Windows](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-library-windows-x64.zip) and [Linux](https://github.com/LunarWerxs/GPU265/releases/latest/download/gpu265-library-linux-x64.tar.gz): one file, a plain C header, a complete example. Open an encoder, send pictures, receive packets. Same bytes and same speed as the program, no CUDA to install, and it says so politely when there is no fitting card. You may ship it with your program; the header is free for any use.

It is made for files, not for live streaming: it looks some twenty pictures ahead.

</details>

## Stuck?

[Tell us what happened](https://github.com/LunarWerxs/GPU265/issues/new?template=bug_report.yml) or ask on [Discord](https://discord.gg/PsWpeNUzhk).

## Why "Ultraviolet"?

It is the name of this edition. Each big new version of GPU265 gets named after another kind of light. Ultraviolet is the first, and every 1.x version belongs to it.

## License

Proprietary, by **LunarWerx LLC**. This page holds the downloads, the documents and the issue tracker; the source code is private.

- **Free** for people, schools, and organisations with less than US$1 million of yearly revenue, paid work included.
- **Above that you need a paid license**, after a trial of up to 60 days: [ask for a quote](https://github.com/LunarWerxs/GPU265/issues/new?template=licence_quote.yml) or write to lunawerx@gmail.com.
- The videos you make are yours. Taking the program apart, reselling or renaming it is not allowed.
- Patents on H.265 belong to others and are not included.

The full terms are in [LICENSE](LICENSE), the parts by others in [CREDITS.txt](CREDITS.txt). GPU265 is not connected with the x265 project or NVIDIA.
