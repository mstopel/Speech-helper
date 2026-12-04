# Speech-helper
Supports the speed and prompting of public speaking.

**Live app:** https://mstopel.github.io/Speech-helper/


Live words-per-minute feedback while you speak, with a pace graph, a timestamped transcript and optional audio recording.

Open the site in **Google Chrome** (desktop or Android) or **Microsoft Edge**, press **Start** and allow the microphone.

- **Install it as an app:** press **Install app** on the page, or use Chrome's menu → *Install app* / *Add to Home screen*.
- **Privacy:** the app has no server. Your transcript and recordings stay in the browser tab until you save them. Speech-to-text uses the browser's built-in service (Google's in Chrome), which needs internet.
- **Android:** live tracking and audio recording at the same time don't work on every phone. If tracking stops when recording is on, untick *Also record audio*.

It's plain static files (`index.html`, `manifest.webmanifest`, `sw.js`, icons), so any static host works. On GitHub: Settings → Pages → *Deploy from a branch* → `main` / root.

## Analyse a recorded transcript

Paste or upload a transcript with timestamps (Samsung Voice Recorder with timestamps turned on, `[00:15]` style, or `.srt`/`.vtt` subtitles). You get the average WPM, the fastest and slowest 15 seconds, time in target, a pace graph, a per-minute breakdown and each section's WPM. You can pick one speaker, and save the result to History.

## How the WPM is measured

Live mode uses the browser's speech recognition (Google's in Chrome) and counts recognised words over the last 15 seconds, pauses included. Words the recogniser misses aren't counted, so very fast speech can read low. In the teleprompter, pace comes from your position in the script instead, which doesn't depend on every word being recognised.

## Modes

- **Words + live transcript:** the browser's speech recognition (Google's in Chrome). Exact words and a transcript, but it needs internet, and Android plays a beep whenever listening (re)starts. Very fast speech can read low because missed words aren't counted.
- **Quiet:** measures pace on the device from the sound of your voice. It counts syllables in the loudness envelope (after de Jong & Wempe, 2009) and divides by syllables per word (1.4 by default, adjustable). No beeps, no internet, no transcript, and it records audio without conflicts on Android. In tests with synthetic speech at 147, 182 and 218 WPM it read 159, 184 and 207, so within about ±8%.

## Teleprompter and history

- **Teleprompter:** paste a script or upload a `.txt`, `.md` or `.docx`, then set a finish time or a target WPM. While you read, the app follows your voice and highlights where you are in yellow. A coral underline shows where the plan says you should be. You also see your pace now, the pace you need to finish on time, and how many seconds ahead or behind you are. Tap any word to jump there, or switch to *Scroll at plan pace*.
- **History:** every session is saved on the device when you stop: transcript, pace graph data and audio. You can view it, download the `.txt` and audio, delete it, or reuse a past transcript as a teleprompter script.

`mammoth.browser.min.js` (BSD-2-Clause, see `mammoth-LICENSE.txt`) reads Word files in the browser.
