<h1 align="center">Darkrai — Audio Converter UI Prototype</h1>

<p align="center">A browser-based audio conversion interface experiment with local decoding, playback and a simulated MP3 workflow.</p>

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

Darkrai demonstrates a client-side audio processing interface using the Web Audio API. Files are selected and decoded in the browser, with progress feedback and a playback/download interface.

## Features

- File picker and drag-and-drop upload area
- Audio decoding through the browser
- PCM WAV generation from decoded audio buffers
- Bitrate selection interface (128–320 kbps)
- Simulated encoding progress and audio playback

## Run locally

```bash
git clone https://github.com/Mgbaskan/darkrai.git
cd darkrai
```

Open [mp3.html](mp3.html) in a modern browser.

## Important limitation

**Real MP3 encoding is not implemented.** The current demo generates WAV data and simulates MP3 encoding; the downloaded file may have an `.mp3` extension despite containing WAV data. Bitrate selection does not produce a real MP3 stream. Input compatibility depends on the browser's decoder.

## Project structure

| Path | Purpose |
| --- | --- |
| [mp3.html](mp3.html) | Interface and audio-processing prototype |
| [LICENSE](LICENSE) | Apache 2.0 license |

## License

See [LICENSE](LICENSE) for the Apache 2.0 license.
