# Open Animation Toolkit

An early-stage, dependency-free browser prototype for independent creators who want to plan short vertical animated scenes on modest hardware. It runs locally and does not send files to a server.

## Features
- 9:16 canvas with a stylized, pseudo-3D animated cube and landscape
- Configurable duration, FPS, title and timeline scrubbing
- PNG export of the current frame
- JSON export with frame indices and timestamps for external rendering workflows

## Getting started
Open `index.html` in a modern browser, or serve this folder using `python3 -m http.server 8000` and open `http://localhost:8000`. For a hosted mobile experience, publish the folder with GitHub Pages.

## Limitations
This is a 2D canvas prototype with pseudo-3D artwork, not a full 3D renderer. It does not export MP4, import audio, or synchronize voiceovers yet. No adoption or download metrics have been established. Mobile Safari export has not been tested.

## Roadmap
- Voiceover timing markers and multiple scenes
- Resumable frame rendering and video export
- Accessibility and mobile testing

Contributions and reproducible bug reports are welcome. Released under the MIT license.
