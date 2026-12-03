<h1 align="center">Darkrai — Browser MP3 Converter</h1>

<p align="center">A browser-based audio converter using the Web Audio API and a real MP3 encoder.</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-B59B00?style=flat-square" />
  <img alt="Web Audio API" src="https://img.shields.io/badge/Web%20Audio%20API-334155?style=flat-square" />
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-64748b?style=flat-square" /></a>
</p>

## Preview

<p align="center">
  <img width="900" alt="Darkrai audio converter interface" src="https://github.com/user-attachments/assets/4371f2a6-4a3d-4f66-ba5a-febe98afe550" />
</p>

## Overview

Darkrai decodes audio locally using the Web Audio API and encodes mono or stereo MP3 data with lamejs. It provides progress feedback, playback and download without a backend.

## Features

- File picker and drag-and-drop upload area
- Audio decoding through the browser
- Real MP3 encoding using lamejs 1.2.1
- MP3 bitrate selection (128–320 kbps)
- Encoding progress and audio playback

## Run locally

```bash
git clone https://github.com/Mgbaskan/darkrai.git
cd darkrai
```

Open [mp3.html](mp3.html) in a modern browser.

## Requirements and limitations

- A modern browser and internet access to load the pinned lamejs encoder from jsDelivr.
- Supported inputs depend on the browser's audio decoder; only mono and stereo audio are accepted.
- Large files may consume significant browser memory.
- End-to-end browser conversion has not yet been independently verified.

## Project structure

| Path | Purpose |
| --- | --- |
| [mp3.html](mp3.html) | Interface and audio-processing logic |
| [LICENSE](LICENSE) | Apache 2.0 license |

## License

See [LICENSE](LICENSE) for the Apache 2.0 license.
