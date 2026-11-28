<h1 align="center">Fujifilm X Raw Studio 2026 - Camera-Native RAW Converter on Windows 10/11</h1>

<p align="center"><i>Fujifilm X Raw Studio 2026 drives a connected Fujifilm camera as an external image processor, so RAW conversions use the same color engine as the body itself. It is aimed at photographers, studio retouchers and workflow admins who need repeatable film simulation output on Windows 10/11. This page covers requirements, configuration paths, CLI flags, shortcuts and failure modes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6f42c1?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fujifilm X Raw Studio 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sophia-li09.github.io/fujifilm-x-raw-studio-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Fujifilm X Raw Studio 2026 converts RAF files over USB by delegating the render to the attached camera's image processor. Parameters are edited on the PC, transmitted to the body, and the resulting JPEG or TIFF is written back to disk.

### What It Does

The application reads a RAF file, sends the chosen exposure, film simulation, white balance and sharpness values to the camera, and receives the processed result. Because the body performs the conversion, output matches in-camera rendering rather than a desktop approximation.

### Who It Is For

Studio operators batch-converting shoots, retouchers matching JPEG proofs to RAW edits, and administrators scripting conversions across multiple bodies. A tethered camera is mandatory, so it suits bench workflows more than travel editing.

### What Ships in the Build

The installer deploys the main GUI binary, a helper conversion service used for queued jobs, the USB driver package, and the bundled profiles directory. A sample job file and a command reference are included under the install root.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 4 GB | 8 GB or more |
| GPU or display | 1280x800, DirectX 11 | 1920x1080, DirectX 12 |
| Storage | 400 MB free | 2 GB free on an SSD |
| Camera link | USB 2.0, supported X-series body | USB 3.0, body with AC adapter |

## Key Features

* **Camera-Processor Conversion** , renders RAF files on the connected body using its native color and sharpening pipeline.
* **Non-Destructive Parameter Editing** , stores exposure, film simulation and tone adjustments in a sidecar profile without touching the original RAF.
* **Film Simulation Library** , exposes every simulation available on the attached body, including ACROS and Classic Neg where supported.
* **Bulk Queue Processing** , converts large selection sets through the helper service while keeping the GUI responsive.
* **JPEG and TIFF Export** , writes 8-bit JPEG or 16-bit TIFF from the camera result with selectable quality presets.
* **Job File Automation** , replays saved parameter sets across folders from the helper binary.
* **Before/After Proof View** , compares the current conversion against a reference JPEG at 100 percent.
* **Profile Sync** , copies custom film profiles between the PC registry store and the camera.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Fujifilm\XRawStudio2026\settings.ini` | Main application preferences, window state and update channel |
| `%LOCALAPPDATA%\Fujifilm\XRawStudio2026\Cache` | Thumbnail and preview cache, safe to clear |
| `%APPDATA%\Fujifilm\XRawStudio2026\Profiles` | Saved conversion profiles and sidecar parameter sets |
| `%PROGRAMDATA%\Fujifilm\XRawStudio2026\Drivers` | USB driver package staged for device assignment |
| `%PROGRAMDATA%\Fujifilm\XRawStudio2026\Logs` | Rolling conversion and USB transport logs |
| `%LOCALAPPDATA%\Fujifilm\XRawStudio2026\Jobs` | Incoming job files polled by the helper service |

| Setting | Default | Notes |
|---|---|---|
| `UpdateChannel` | `stable` | Switch to `beta` only for pre-release bodies |
| `LogLevel` | `info` | Set `debug` to capture USB handshake details |
| `JobPollInterval` | `5` (seconds) | Higher values reduce idle USB traffic |
| `AutoConnectOnLaunch` | `true` | Disable when multiple bodies share a hub |
| `ExportFormat` | `jpeg` | `tiff16` available for archiving |
| `TelemetryOptIn` | `false` | Off by default, toggles anonymous crash counters |
| `CopyProfileToCamera` | `false` | Writes edited profiles back to slot when enabled |

## Format Comparison

| Output Format | Bit Depth | Relative Convert Time | File Size (approx) | When to Pick |
|---|---|---|---|---|
| JPEG Quality 90 | 8-bit | 1.0x baseline | 6 MB | Fast proofs and client previews |
| JPEG Quality 100 | 8-bit | 1.1x | 14 MB | Final delivery with camera rendering |
| TIFF 8-bit | 8-bit | 1.3x | 48 MB | Editing in external retouch apps |
| TIFF 16-bit | 16-bit | 1.6x | 96 MB | Archival masters and print prep |
| RAF (untouched) | 14-bit | not applicable | 55 MB | Keep as negative, convert later |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Import RAF files | `Ctrl+O` |
| Open folder as session | `Ctrl+Shift+O` |
| Convert selected images | `Ctrl+Enter` |
| Toggle before/after proof | `Ctrl+B` |
| Copy current parameters to selection | `Ctrl+Shift+C` |
| Paste parameters | `Ctrl+Shift+V` |
| Reset parameters to defaults | `Ctrl+R` |
| Cycle film simulation | `F` |
| Fit image to window | `Ctrl+0` |
| Zoom to 100 percent | `Ctrl+1` |

## Command-Line Options

The GUI binary and the helper service accept a shared flag set. Flags are passed after the executable name and the helper exits non-zero on transport failure.

| Flag | Argument | Purpose |
|---|---|---|
| `--input` | `path` | RAF file or folder to convert |
| `--output` | `path` | Destination folder for JPEG or TIFF results |
| `--profile` | `name` | Named profile from the Profiles store |
| `--format` | `jpeg` / `tiff16` | Output format selector |
| `--film` | `simulation` | Overrides film simulation for the run |
| `--watch` | `folder` | Monitors a folder and converts new RAF files |
| `--log` | `level` | Sets log verbosity for the run |
| `--no-gui` | none | Runs the helper headless, required for scheduled tasks |

```
xrawstudio2026.exe --input "D:\Shoot\RAF" --output "D:\Shoot\Out" --profile StudioPortrait --format tiff16 --no-gui
```

| Exit Code | Meaning |
|---|---|
| `0` | Conversion completed and all files written |
| `1` | Generic failure, check the log under `%PROGRAMDATA%` |
| `2` | No camera detected over USB |
| `3` | Input path missing or unreadable |
| `4` | Camera rejected the parameter set for one or more files |

## Troubleshooting

### Camera Not Detected Over USB

The GUI shows an empty device list even though the body is powered on and connected.

1. Set the camera to USB tethering mode in its connection settings menu.
2. Confirm the body appears under Device Manager, then assign the bundled driver from `%PROGRAMDATA%\Fujifilm\XRawStudio2026\Drivers`.
3. Replace hub connections with a direct port, since the helper drops handshakes behind unpowered hubs.
4. Restart the helper service from the tray menu to force a fresh USB enumeration.

### Conversion Fails Mid-Batch With Exit Code 4

The helper aborts when the body rejects a parameter combination a profile was not validated against.

1. Open the profile and confirm the film simulation exists on that specific body.
2. Split the batch by camera model and rerun each subset separately.
3. Check the log under `%PROGRAMDATA%\Fujifilm\XRawStudio2026\Logs` for the rejected field name.
4. Save the profile with `CopyProfileToCamera` disabled to skip slot writes.

### TIFF Export Takes Far Longer Than JPEG

16-bit TIFF export serializes camera transfers and can appear stalled on slower links.

1. Confirm the body reports USB 3.0 speed in the device status panel.
2. Lower `JobPollInterval` behavior by converting smaller subsets per run.
3. Disable the proof view during bulk jobs to reduce preview transfers.
4. Use an AC adapter, since battery bodies throttle USB throughput.

### Scheduled Job Never Picks Up New Files

The helper watches a folder but new RAF files are ignored.

1. Verify the job folder matches `%LOCALAPPDATA%\Fujifilm\XRawStudio2026\Jobs` or the `--watch` argument.
2. Check the service account has read access to the source folder.
3. Set `LogLevel` to `debug` and confirm the watcher reports file events.
4. Restart the helper after profile changes, since watchers cache profiles at start.

## FAQ

### Why does output color differ slightly between two camera bodies?

Each body ships its own processor firmware and calibration data. The same profile can render slightly differently across models, so validate profiles per body and store separate copies in the Profiles folder.

### Can I convert without the camera connected?

No. Fujifilm X Raw Studio 2026 delegates rendering to the body, so a tethered camera is required for every conversion. Scripts should treat exit code 2 as a hard stop and report the missing device.

### Does the helper service keep running after I close the GUI?

Yes, if scheduled jobs or `--watch` folders are configured. Stop it from the tray icon or set the service to manual startup in Windows Services to prevent background USB polling.

## Notes

Fujifilm X Raw Studio is a trademark of FUJIFILM Corporation. This page documents the 2026 Windows build only. Camera firmware, body support and bundled profiles may change between releases; verify behavior against the version installed on your system.