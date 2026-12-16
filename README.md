<div align="center">

<pre>
██╗    ██╗██╗  ██╗██╗███████╗██████╗ ██╗   ██╗
██║    ██║██║  ██║██║██╔════╝██╔══██╗╚██╗ ██╔╝
██║ █╗ ██║███████║██║███████╗██████╔╝ ╚████╔╝
██║███╗██║██╔══██║██║╚════██║██╔═══╝   ╚██╔╝
╚███╔███╔╝██║  ██║██║███████║██║        ██║
 ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝╚══════╝╚═╝        ╚═╝
</pre>

**Push-to-talk speech → text, pasted at your cursor.**  
Free & open source — bring your own [OpenAI Whisper API](https://platform.openai.com/docs/guides/speech-to-text) key; no vendor lock-in, no subscription to *this* app.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

<p align="center">
  <img src="docs/whispy.gif" alt="Whispy screen recording: dictate with the global shortcut and paste transcription" width="720">
</p>

## Why Whispy

Subscription dictation tools tax everyone for a thin client. Whispy is a **native macOS menu-bar app** you build and run yourself: you pay only for API usage you control.

## Features

- Global shortcut → record → Finish & Paste, with pause/resume support (clipboard + simulated ⌘V)
- **Menu bar tray** → **Preferences...** for API key, Whisper model, language, and shortcut
- **Transcription History...** keeps the latest 100 successful transcriptions for copying later
- `.app` install via `scripts/install.sh` (Launch Agent optional)

## Configuration

Open the **Whispy** icon in the **menu bar**, then choose **Preferences...**. Settings are written to `~/Library/Application Support/whispy/config.json` and picked up again when you close the window and before each recording.

## Transcription History

Open the **Whispy** icon in the **menu bar**, then choose **History...** to see recent transcriptions with the newest items first. Use **Copy** to put an older transcription back on the clipboard.

Whispy stores the latest 100 successful non-empty transcriptions locally at `~/Library/Application Support/whispy/history.json`. Use **Clear** in the history window to remove them.

## Requirements

- **macOS** (tested on recent versions)
- **Rust** toolchain (`rustup`)
- **Microphone** and **Accessibility** permissions (for global hotkey and paste)
- OpenAI API key with Whisper access

## Quick start

```bash
git clone https://github.com/ardroh/whispy.git
cd whispy
cargo run
```

On first launch, use the tray icon → **Preferences...** and add your API key. The default shortcut is `⌃ ⌘ ⇧ Space` (change it there). Press it once to start and again to finish and paste. While recording, use `⌃ ⇧ P` or the pause button in the overlay to pause/resume without submitting.

**Release + `~/Applications/Whispy.app`:**

```bash
bash scripts/install.sh
```

Verbose logging: `RUST_LOG=info cargo run`.

## License

[MIT](LICENSE)
