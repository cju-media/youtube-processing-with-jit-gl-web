# jit.gl.web~ YouTube Tutorial

A Max patch that loads a YouTube video into Jitter with `jit.gl.web~`, routes its audio into MSP, and uses that audio to drive an audio-reactive feedback effect built with `jit.gl.pix`.

## Watch the tutorial

[![jit.gl.web~ YouTube tutorial](https://img.youtube.com/vi/2x3B5xqxctI/maxresdefault.jpg)](https://youtu.be/2x3B5xqxctI)

▶️ **[Watch on YouTube](https://youtu.be/2x3B5xqxctI)**

## What's in the patch

[`jit.gl.web-tutorial.maxpat`](jit.gl.web-tutorial.maxpat):

- **`jit.gl.web~ @dim 1920 1080`** renders a YouTube page as a GL texture and outputs its audio as a signal.
- **`jit.world`** and **`jit.gl.videoplane`** display the result in a 960×540 window.
- **Audio analysis**: the web audio goes to `dac~` and through `send~`/`receive~`. A chain of `delta~`, `abs~`, `slide~` and `snapshot~` turns it into a smoothed control value.
- **Feedback effect**: two `jit.gl.pix` shaders, plus a `jit.gl.texture` that feeds the frame back in. The audio value drives the `pos` and `feedback` parameters, so the image smears and shifts with the sound.

## Requirements

- Max 9 or later. `jit.gl.web~` with audio output is a recent addition to Jitter.
- An internet connection to load the YouTube video.

## Usage

1. Open `jit.gl.web-tutorial.maxpat` in Max.
2. Turn on audio (DSP).
3. Click the `url …` message to load the video. To use a different one, edit the URL in that message.
