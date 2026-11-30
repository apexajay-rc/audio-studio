<div align="center">
  <h1>Universal Tab Audio Studio</h1>
  <p><strong>Shape the sound. Save the result.</strong></p>
  <p>A Chromium extension for applying real-time audio effects to the browser tab you choose — then recording and exporting the processed output locally.</p>
  <p>
    <a href="https://github.com/apexajay-rc/audio-studio/releases/tag/v1.0.2"><img alt="Latest release" src="https://img.shields.io/github/v/release/apexajay-rc/audio-studio?display_name=tag&label=release"></a>
    <a href="https://github.com/apexajay-rc/audio-studio/blob/main/LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/apexajay-rc/audio-studio"></a>
    <a href="https://github.com/apexajay-rc/audio-studio/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/apexajay-rc/audio-studio"></a>
    <a href="https://github.com/apexajay-rc/audio-studio/discussions"><img alt="GitHub Discussions" src="https://img.shields.io/badge/community-discussions-8250df"></a>
  </p>
  <p>
    <a href="https://github.com/apexajay-rc/audio-studio/releases/tag/v1.0.2"><strong>Download v1.0.2</strong></a>
    ·
    <a href="https://apexajay-rc.github.io/audio-studio/">Project website</a>
    ·
    <a href="https://apexajay-rc.github.io/audio-studio/privacy-policy.html">Privacy policy</a>
  </p>
</div>

---

## What is it?

**Universal Tab Audio Studio** is a source-independent browser-tab audio processor built as a Manifest V3 extension. Invoke it from a tab, shape the audio in real time, listen to the processed signal through your speakers, and optionally record that post-effects output.

It uses Chrome's `tabCapture` API and the Web Audio API. It does not need a separate integration for each supported website: it works with audio that the browser makes available to tab capture.

## Features

| Capability | What it does |
|---|---|
| **User-initiated tab capture** | Captures audio from the tab where you click the extension toolbar action. |
| **Live signal monitor** | Displays an audio-level meter and indicates when audio is detected. |
| **Presets** | Includes Slowed + Reverb and Nightcore starting points. |
| **Playback speed** | Adjusts supported HTML audio/video elements from 0.50× to 1.50×, with optional pitch preservation where available. |
| **Sound effects** | Reverb, echo, three-band EQ, stereo width, stereo pan and saturation. |
| **Processed recording** | Records the signal after the effects graph rather than the unprocessed input. |
| **Local export** | Exports WebM/Opus or WAV/16-bit PCM from the browser. |
| **Local-first processing** | Audio processing and recording happen in the browser; captured audio is not uploaded to a developer-operated server. |

### Effects at a glance

| Control | Range / behaviour |
|---|---|
| Playback speed | 0.50×–1.50× |
| Reverb | 0–100% |
| Echo | 0–100% |
| Bass, mid, treble | −12 dB to +12 dB per band |
| Stereo width | 0–200% |
| Pan | 100% left to 100% right |
| Saturation | 0–100% |

Presets are starting points, not locked modes. Adjust the controls after selecting a preset to create your own sound.

## Get the extension

**Latest release: [v1.0.2](https://github.com/apexajay-rc/audio-studio/releases/tag/v1.0.2)**

- [Extension package — universal-tab-audio-studio-v1.0.2.zip](https://github.com/apexajay-rc/audio-studio/releases/download/v1.0.2/universal-tab-audio-studio-v1.0.2.zip)
- [Complete source archive](https://github.com/apexajay-rc/audio-studio/releases/download/v1.0.2/universal-tab-audio-studio-v1.0.2-source.zip)

### Install in Chrome

1. Download the **extension package** from the release link above.
2. Extract the ZIP. It contains a folder named `universal-tab-audio-studio`.
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode**.
5. Select **Load unpacked** and choose the extracted `universal-tab-audio-studio` folder — the folder containing `manifest.json`.
6. Open a tab that is playing audio and click the Universal Tab Audio Studio toolbar icon.
7. The Studio opens in a new tab and starts the capture handoff.

**Minimum documented version:** Chrome 116 or later. The extension targets Chromium's Manifest V3 APIs. Other Chromium-based browsers may behave differently and have not been validated as a complete compatibility matrix.

> **Why does it open a new tab?** Chrome's tab-capture flow uses a user-initiated action on the source tab and a separate Studio page to receive and process the captured stream.

## How it works

```mermaid
flowchart TD
    A[User clicks extension action on source tab] --> B[Background service worker]
    B --> C[Chrome tabCapture stream ID]
    C --> D[Studio page receives capture session]
    D --> E[getUserMedia and captured MediaStream]
    E --> F[Web Audio effects graph]
    F --> G[Master output]
    G --> H[Speakers]
    G --> I[MediaStreamDestination]
    I --> J[MediaRecorder]
    J --> K[WebM / Opus]
    K --> L[Optional local WAV conversion]
```

The audio path is handled by a Web Audio graph. The signal is routed both to the speakers and to a `MediaStreamDestination` used by `MediaRecorder`, so the recording contains the processed output.

Playback-speed adjustment is separate from the captured-signal effects graph. It is applied to supported HTML media elements in the selected source tab through `chrome.scripting` under the `activeTab` grant.

## Compatibility and known limitations

The word *universal* describes the source-independent capture approach; it does **not** mean every page or protected stream is guaranteed to be capturable.

- The browser must expose the selected tab's audio through `chrome.tabCapture`.
- Browser-internal pages, some protected/DRM media, muted tabs and unusual player architectures may not provide usable audio.
- The extension does not bypass DRM, authentication or other access controls.
- Playback-speed control applies to supported HTML `<audio>` and `<video>` elements. A player implemented entirely with Web Audio or a surface that does not expose a media element may not expose a controllable speed.
- Pitch preservation depends on browser and media-element support.
- Track and artist recognition are not implemented. The Studio displays available source-tab information and an audio activity meter; it does not identify the playing recording.
- WAV export decodes the recorded WebM data locally before converting it to 16-bit PCM. WAV files are larger and conversion can use significant memory for long recordings.
- MP3 export is not included in v1.0.2.

When capture ends, the extension attempts to restore the original playback speed of supported source-tab media elements while the source tab remains reachable.

## Privacy and responsible use

Capture starts only after the user invokes the extension from the source tab. The extension accesses the selected tab's identifier, title, hostname and audio stream to establish and label the capture session. Temporary handoff data is kept in Chrome session storage; audio processing and recording happen locally in the browser.

The extension does not upload captured audio or exported recordings to a developer-operated server and does not include analytics or advertising tracking. See the full [Privacy Policy](https://apexajay-rc.github.io/audio-studio/privacy-policy.html).

The availability of a browser capture API does not grant permission to record or redistribute third-party content. Use the extension only with audio you own or are otherwise authorised to capture, and follow applicable laws, rights-holder permissions and source-service terms.

## Development

### Requirements

- Chrome 116 or later for browser testing.
- Node.js 18 or later for the included checks.
- Git for cloning the repository.

### Clone and run checks

```bash
git clone https://github.com/apexajay-rc/audio-studio.git
cd audio-studio
npm run check
```

This repository has no runtime package dependencies. `npm run check` runs JavaScript syntax checks and the Node.js test suite.

To load a development copy, open `chrome://extensions`, enable Developer mode, select **Load unpacked**, and choose the repository directory containing `manifest.json`.

### Test coverage

The current automated suite covers:

- Tab-capture constraint construction and invalid stream-ID handling.
- WAV header, PCM layout and sample conversion.
- Manifest permissions and minimum Chrome version.
- Capture handoff source invariants and error reporting.
- Post-effects recording/export wiring.
- Restoration of source-page media playback settings.

These tests do not replace a real browser end-to-end test. Capture, audio routing, audible effect quality and exported-file playback must also be checked in a desktop browser with a live, authorised audio source.

## Feedback, bugs and contributions

This is an initial public release. Reports from different browser versions, operating systems and media-player implementations are especially useful.

- **Questions and ideas:** [GitHub Discussions](https://github.com/apexajay-rc/audio-studio/discussions)
- **Bug reports:** [Open an issue](https://github.com/apexajay-rc/audio-studio/issues/new)
- **Release notes and downloads:** [GitHub Releases](https://github.com/apexajay-rc/audio-studio/releases)
- **Security concerns:** Please do not post sensitive details in a public issue; contact the maintainer through a private channel first.

When reporting a bug, include your browser and version, operating system, the steps to reproduce it, the capture status/error shown by the Studio, and whether the problem affects capture, effects or export. Do not attach private recordings or copyrighted material you are not authorised to share.

Contributions and focused pull requests are welcome. For substantial changes, start a Discussion first so the proposed behaviour and compatibility impact can be discussed before implementation.

## Project structure

```text
audio-studio/
├── manifest.json          # Chromium Manifest V3 configuration
├── background.js          # User action and tab-capture session handoff
├── audio-core.js          # Capture constraints and WAV encoder
├── studio.html            # Studio interface
├── studio.css             # Studio styling
├── studio.js              # Web Audio graph, controls and recording
├── icons/                 # Extension icons
├── tests/                 # Node.js test suite
└── docs/
    ├── privacy-policy.html
    ├── RELEASE_CHECKLIST.md
    └── STORE_LISTING.md
```

## Acknowledgements

The effect set and browser-extension workflow were informed by reviewing [Slowed & Reverb by Ozan Sahin](https://github.com/sahinozan/slowed-and-reverb). This project is an independent implementation; no source files from that repository are included. See [ATTRIBUTION.md](ATTRIBUTION.md).

## License

Released under the [MIT License](LICENSE).

---

<div align="center">
  <sub>Universal Tab Audio Studio · v1.0.2 · Chromium Manifest V3</sub>
  <br>
  <sub><a href="https://github.com/apexajay-rc/audio-studio">Source</a> · <a href="https://github.com/apexajay-rc/audio-studio/releases">Releases</a> · <a href="https://github.com/apexajay-rc/audio-studio/discussions">Community</a></sub>
</div>
