# Speech-helper
Supports the speed and prompting of public speaking.

**Live app:** https://mstopel.github.io/Speech-helper/


Live words-per-minute feedback while you speak, with a pace graph, a timestamped transcript and optional audio recording.

Open the site in **Google Chrome** (desktop or Android) or **Microsoft Edge**, press **Start** and allow the microphone.

- **Install it as an app:** press **Install app** on the page, or use Chrome's menu → *Install app* / *Add to Home screen*.
- **Privacy:** the app has no server. Your transcript and recordings stay in the browser tab until you save them. Speech-to-text uses the browser's built-in service (Google's in Chrome), which needs internet.
- **Android:** live tracking and audio recording at the same time don't work on every phone. If tracking stops when recording is on, untick *Also record audio*.

It's plain static files (`index.html`, `manifest.webmanifest`, `sw.js`, icons), so any static host works. On GitHub: Settings → Pages → *Deploy from a branch* → `main` / root.

## Teleprompter and history

- **Teleprompter:** paste a script or upload a `.txt`, `.md` or `.docx`, then set a finish time or a target WPM. While you read, the app follows your voice and highlights where you are in yellow. A coral underline shows where the plan says you should be. You also see your pace now, the pace you need to finish on time, and how many seconds ahead or behind you are. Tap any word to jump there, or switch to *Scroll at plan pace*.
- **History:** every session is saved on the device when you stop: transcript, pace graph data and audio. You can view it, download the `.txt` and audio, delete it, or reuse a past transcript as a teleprompter script.

`mammoth.browser.min.js` (BSD-2-Clause, see `mammoth-LICENSE.txt`) reads Word files in the browser.
