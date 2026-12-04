# Installation

SP Workshop runs from source on macOS, Windows and Linux.

## 1. Install what you need

- **Python 3.12** from [python.org](https://www.python.org/downloads/). During setup, tick **Add Python to PATH**. Other versions won't work.
- **FFmpeg (full build)**, on PATH. Burning subtitles needs a build with libass.
  - **macOS:** `brew install ffmpeg-full`
  - **Windows:** the "full" build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)
  - **Linux:** your package manager's `ffmpeg` usually includes it

## 2. Download SP Workshop

Open the latest [release](https://github.com/slappepolsen/sp-workshop/releases), download **Source code (zip)** under Assets, and unzip it.

## 3. Start it

Open the folder and:

- **macOS:** double-click `Start_SP_Workshop.command`
- **Windows:** double-click `Start_SP_Workshop.bat`
- **Linux:** run `./Start_SP_Workshop.sh`

Prefer the terminal? See [Usage](README.md#usage) in the README.

## Optional

[N_m3u8DL-RE](https://github.com/nilaoda/N_m3u8DL-RE/releases) is only needed for some stream downloads. Put it on PATH or set its location in the app's settings.

## Problems?

| Problem | Fix |
|---|---|
| `python` or `pip` not found | Reinstall Python 3.12 with Add to PATH ticked, or use `py -3.12` (Windows) / `python3.12` (macOS, Linux). |
| Wrong Python version | Delete the `.venv` folder and start again with Python 3.12. |
| `ffmpeg` not found, or subtitles won't burn | Install a full FFmpeg build (see above) and make sure it's on PATH. |

Back to the [README](README.md).
