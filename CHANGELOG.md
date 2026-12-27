# Changelog

## 1.2.0 Ultraviolet (2026-12-27)

- **For makers of video programs: GPU265 as a library.** One file, a plain C header and a small example; it takes pictures and gives back H.265. The encoder itself is the same.
- Without an NVIDIA driver the program now says that no NVIDIA card was found, not that the driver is too old.
- The license says it plainly: we may update GPU265 or stop, and promise no support. Free use stays as it was.

## 1.1.0 Ultraviolet (2026-12-26)

- **New name: native265 is now GPU265,** and this edition is called Ultraviolet. Each big new version will be named after another kind of light.
- The program is now `gpu265`, and new files are called `movie.gpu265.mkv`. If you use it in a script, change the name there. In Claude Desktop, remove the old native265 extension and open the new one.
- The encoder itself is the same.

## 1.0.1 (2026-12-26)

- Double-click it and pick your videos in a normal window.
- When ffmpeg is missing, it offers to install it: press Enter.
- It has a face now, and an icon.

## 1.0.0 (2026-12-26)

The first release: H.265 encoding on NVIDIA cards, for Windows and Linux, with four presets and an MCP server for AI assistants.
