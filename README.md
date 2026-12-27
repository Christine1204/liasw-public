# LIASW

Real-time guitar-to-synthesizer plugin (VST3 & Standalone) built in C++20 and JUCE. LIASW extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a multi-oscillator unison synthesizer — no MIDI pickup or hexaphonic hardware required.

---

## Demo

https://github.com/user-attachments/assets/c83cb3c8-3abc-4f39-bbfa-18715787ef34

Highlight from the full [LIASW Showcase on YouTube](https://youtu.be/bZYP3W8zWeM).

---

## Highlights

- **Input conditioning:** An Evenness control and automatic input conditioning keep pitch tracking stable across quiet and loud playing.
- **Pitch tracking:** Standard YIN, BACF Hybrid (50 Hz floor, covers Drop A), and ML Poly polyphonic mode. Includes Pick Noise Guard, Stable ↔ Faithful Pitch Tracking response, and Pitch Glide.
- **Sound engine:** Band-limited mipmapped Sine / Triangle / Saw / Square oscillators, three unison oscillators with up to 8 voices each, and a centered sub-oscillator (`-1` / `-2` octaves).
- **Dual stereo SVF filters:** Independent Filter 1 / Filter 2 routing with pitch tracking, envelope bite modulation, and L/R stereo spread.
- **Always-on envelope following:** Synth loudness follows the guitar with Attack / Release, and an Evenness control tames pick attacks and lifts quiet tails. Output is fixed at unity master level.
- **CI validated:** Automated cross-platform builds (Linux, macOS, Windows) verified with `pluginval` (strictness level 5).

---

## Benchmarks

Evaluated with the project's benchmark harness (`<= 25 ct` = within 25 cents of the reference pitch). Guitar-TECHS uses the `allsinglenotes` + `PalmMute` takes (4 takes, 119,404 voiced frames). LIASW uses 157 drop-C# DI clips (48,332 voiced frames) against a SWIPE reference.

| Metric | Standard YIN | BACF Hybrid |
|---|---:|---:|
| **Guitar-TECHS** (`<= 25 ct`) | 99.5% | 99.4% |
| **LIASW** Drop-C# DI (`<= 25 ct`) | 91.4% | 93.3% |

ML Poly is a polyphonic tracker and is not scored by the monophonic benchmark harness.

---

## Licensing

The LIASW source code is closed source. This repository is the public showcase for LIASW — documentation, demo, and benchmark results only.
