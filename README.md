# AutoGate Cut

**AutoGate Cut** is a lightweight Adobe Premiere Pro CEP extension (`CSXS.11` / `CSXS.12`) that analyzes a selected timeline clip's audio waveform in real time and automatically cuts silent pauses below a configurable dB threshold.

Designed with a dark-mode hardware rack noise-gate aesthetic in pure vanilla HTML, CSS, and JavaScript—no external UI frameworks or cloud services required.

## Features

- **Real-Time RMS Waveform Scope:** Reads local media files via Node.js (`fs`) and decodes audio with the Web Audio API (`AudioContext.decodeAudioData`) in 15 ms analysis windows.
- **Interactive Threshold Preview:** Drag the Audio Threshold fader—or drag directly on the `<canvas>` waveform scope—to preview kept speech segments (green) vs. cut silence regions (red) live.
- **Breath Protection & Padding:** Configure **Before Padding (Pre-roll)**, **After Padding (Post-roll)**, and **Min Pause Duration** so natural breaths stay intact; overlapping padded ranges merge automatically and clamp to the clip's original `inPoint` and `outPoint`.
- **Linked Video + Audio Support:** Cuts linked video and audio clips together on the active sequence, as well as audio-only or video-only clips.
- **Ripple Delete Toggle:** Switch between closing all silent gaps automatically (**ON**) or keeping each segment at its original timeline timestamp with gaps preserved (**OFF**).

## Requirements

| Component | Supported Version |
| :--- | :--- |
| Adobe Premiere Pro | 12.0+ (CC 2018 and later) |
| CEP Runtime | CSXS.11 / CSXS.12 |
| Operating System | Windows 10 / 11 |

## Installation (Recommended — `.zxp`)

1. Download the latest **`AutoGateCut.zxp`** from the **Releases** tab of this repository.
2. Open [Anastasiy's Extension Manager](https://install.anastasiy.com/) or [ZXPInstaller](https://zxpinstaller.com/).
3. Drag and drop `AutoGateCut.zxp` into the installer window and wait for installation to complete.
4. Restart Adobe Premiere Pro and open **Window > Extensions > AutoGate Cut**.

## Usage

1. Select a video/audio or audio-only clip on your active sequence timeline.
2. Click **LOAD SELECTED CLIP** to analyze the media and render the waveform scope.
3. Tune the gate controls to match your recording:

| Parameter | Range | Default | Purpose |
| :--- | :--- | :--- | :--- |
| **Audio Threshold** | `-60 dB` to `0 dB` | `-35 dB` | Minimum RMS level treated as speech |
| **Before Padding (Pre-roll)** | `0 ms` to `1000 ms` | `120 ms` | Buffer kept before each speech segment starts |
| **After Padding (Post-roll)** | `0 ms` to `1000 ms` | `200 ms` | Buffer kept after each speech segment ends |
| **Min Pause Duration** | `100 ms` to `2000 ms` | `300 ms` | Shortest silence eligible to be cut (preserves brief breaths) |
| **Ripple Delete** | `ON` / `OFF` | `ON` | Closes silent gaps automatically when `ON`, or leaves gaps when `OFF` |

4. Click **CUT** to apply the edits to your active sequence.

## Manual / Developer Setup

If you want to run or modify the extension from source without signing a `.zxp`:

1. Clone this repository and ensure Adobe's official `CSInterface.js` (from `CEP_12.x` or `CEP_11.x` in [Adobe-CEP/CEP-Resources](https://github.com/Adobe-CEP/CEP-Resources)) is placed at `js/CSInterface.js`.
2. Copy the `AutoGateCut` folder into:
   ```text
   C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\AutoGateCut
   ```
   *(Or `%APPDATA%\Adobe\CEP\extensions\AutoGateCut` for a per-user install without Administrator rights.)*
3. Enable unsigned CEP extensions in PowerShell:
   ```powershell
   reg add "HKCU\Software\Adobe\CSXS.11" /v PlayerDebugMode /t REG_SZ /d 1 /f
   reg add "HKCU\Software\Adobe\CSXS.12" /v PlayerDebugMode /t REG_SZ /d 1 /f
   ```
4. Restart Adobe Premiere Pro and open **Window > Extensions > AutoGate Cut**.

## Project Structure

```text
AutoGateCut/
├── CSXS/
│   └── manifest.xml       # CEP 11/12 manifest (PPRO 12.0+, Node.js + mixed-context)
├── css/
│   └── style.css          # Dark-mode hardware rack styling (vanilla CSS)
├── js/
│   ├── CSInterface.js     # Adobe CEP CSInterface library
│   └── main.js            # Node fs reader, Web Audio RMS analyzer, canvas renderer
├── jsx/
│   └── hostscript.jsx     # Premiere Pro ExtendScript (ES3) timeline engine
└── index.html             # Panel UI markup
```

## Packaging a `.zxp` Release

Using **`ZXPSignCmd.exe`** from `ZXPSignCMD/4.1.3` in [Adobe-CEP/CEP-Resources](https://github.com/Adobe-CEP/CEP-Resources):

```powershell
# Generate a self-signed certificate (one-time)
.\ZXPSignCmd.exe -selfSignedCert US NY "AutoGateCut" "AutoGateCut" "YourPassword" cert.p12

# Sign and package into AutoGateCut.zxp
.\ZXPSignCmd.exe -sign .\AutoGateCut AutoGateCut.zxp cert.p12 "YourPassword" -tsa http://timestamp.digicert.com
```

> **Note:** Keep `cert.p12` out of version control (add `*.p12` to your `.gitignore`) and upload `AutoGateCut.zxp` as a GitHub Release asset.

## License

Add your preferred license (e.g., MIT) to a `LICENSE` file in this repository.
