# openHatter

A tunable spun-bronze and air hi-hat synthesizer plugin for electronic and trance drums, combining a 10-model air engine, modal bronze shell resonators, and pitch-tracking stick strikes.

[Download latest release](https://github.com/alanmarcero/openHatter-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openHatter](docs/screenshots/preview.png)

## Features

openHatter synthesizes closed ticks, off-beat open hats, rides, and held cymbal washes across four views (`Hat`, `Layers`, `Pattern`, and `Effects`) with an `Advanced controls` toggle for deeper shaping.

| Section | Highlights |
| --- | --- |
| Air tail | 10 models (`909 Crisp`, `Anjuna Silk`, `Velvet Shimmer`, `Lo-Fi Crunch`, `808 Analog Metal`, `Bronze Shimmer`, `Trance Sizzle`, `Spectral Wash`, plus `Pulse Stack` and `Digital Metal`), 20 to 2400 ms decay, attack/hold/curve shaping, high-pass/low-pass filters, and stereo air width |
| Bronze body & stick | 14-mode bronze cymbal bank and 4 shell resonators, fractional MIDI key tracking, 3 stick contacts (`Crisp Stick`, `Pedal Foot`, `Laser Tick`), and 1 to 5 micro-bounce strikes with spread, decay, pan, and humanization |
| Amplitude envelope | Switch between `One-shot` playback and `Hold notes` ADSR sustaining until MIDI note-off (release up to 20 s) with draggable breakpoints |
| Pattern & MIDI | Velocity response curve (0.25 to 4.0), host-grid-synced `1/8`, `1/16`, and `1/32` rolls, pitch bend, sustain, CC 121 reset, CC 7/74 defaults, right-click `Lock Param`, and right-click MIDI CC (0-127) mapping for parameters and editor buttons |
| Effects & Output | 4x oversampled Exciter (4 saturation types), parallel stereo compressor, gated FDN shimmer reverb, dotted-sixteenth stereo ping-pong echo, host-synced reverse swell, stereo width, note-snapped 3-band EQ (+/-12 dB), and brickwall limiter |
| Routing & presets | 112 factory presets across 13 styles (Uplifting, Rolling, Progressive, Psy, Tech, Classic, House, Garage, Breaks, Electro, Dub, Minimal, Hard Dance), Patch Library browser, Setup / Extended Settings, Hover info bar, main stereo output plus optional `Air`, `Chick`, and `Reverb` auxiliary buses, 0 samples latency, Undo/Redo, A/B compare, and `Lock in`, which keeps a rendered hit for `Drag WAV` export |

User presets save to `Documents/Alan Marcero/openHatter/Presets` with search and favorites in the preset browser.

## Screenshots

Amplitude envelope in Hold notes mode with a 20-second release:

![openHatter Hold notes envelope](assets/openHatter-envelope.png)

Effects view with Exciter, Dynamics, and Space panels:

![openHatter Effects panel](assets/openHatter-effects.png)

## Installation

Install with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) (recommended) to download and place plugin binaries automatically.

For manual installation on Windows x64, download `openHatter-Windows.zip` from the [latest GitHub Release](https://github.com/alanmarcero/openHatter-releases/releases/latest), extract it, and copy the formats you use into standard system plugin directories:

- VST3 (`openHatter.vst3`): `C:\Program Files\Common Files\VST3`
- CLAP (`openHatter.clap`): `C:\Program Files\Common Files\CLAP`
- LV2 (`openHatter.lv2`): `C:\Program Files\Common Files\LV2`
- Standalone (`openHatter.exe`): run from any folder

If macOS or Linux release archives are published later, standard plugin folders are `/Library/Audio/Plug-Ins/VST3`, `/Library/Audio/Plug-Ins/Components` (AU), and `/Library/Audio/Plug-Ins/LV2` on macOS, and `~/.vst3` and `~/.lv2` on Linux. Rescan plugins in your DAW after copying files.

## Platform status

All plugins in this collection are in beta, and features or parameters may change between releases. Prebuilt GitHub releases currently target Windows x64; macOS and Linux builds are not yet kept up to date. Source code is available at [alanmarcero/openHatter](https://github.com/alanmarcero/openHatter).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
