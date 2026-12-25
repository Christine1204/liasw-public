# LIASW

Real-time guitar-to-synthesizer plugin (VST3 & Standalone) built in C++20 and JUCE. LIASW extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a multi-oscillator unison synthesizer — no MIDI pickup or hexaphonic hardware required.

---

## Demo

https://github.com/user-attachments/assets/7e2da6e3-5aa9-4003-a5d5-c9715924ad24

Screen recording of LIASW running in Bitwig Studio.

---

## Architecture

```text
Guitar DI ─▶ InputFx (leveling + pitch-locked fundamental EQ)
                ├─▶ Pitch Detector (Standard YIN / BACF Hybrid / ML Poly) ─▶ Voice Allocator ─┐
                └─▶ Envelope Follower (always on; Attack / Release) ────────────────────────────┤
                                                                                               ▼
                                                                                3× Unison Oscs + Sub
                                                                                               │
                                                                                               ▼
                                                                                 Dual Stereo SVFs (F1 / F2) ─▶ Output
```

---

## Highlights

- **Pre-pitch InputFx stage:** Evenness leveling and a pitch-locked fundamental EQ run before the detectors; noise gating stays inside each pitch algorithm.
- **Pitch tracking:** Standard YIN, BACF Hybrid (50 Hz floor, covers Drop A), and ML Poly — a streaming ONNX polyphonic tracker (7 voices, 88 MIDI bins, 5.33 ms hop). Includes Pick Noise Guard, Stable ↔ Faithful Pitch Tracking response, and Pitch Glide.
- **Band-limited mipmapped waveforms:** Sine / Triangle / Saw / Square use 4 band-limited tables per octave (44 tables across 11 octaves), synthesized via radix-2 IFFT with sub-band interpolation; a Custom placeholder and base-table LFO reader are retained for future custom wavetables and LFO support.
- **Stereo unison engine:** Three main oscillators (up to 8 voices each, non-linear detune spread, randomized initial phases, Thue-Morse balanced L/R panning) and a centered sub-oscillator (`-1` / `-2` octaves).
- **Dual stereo SVF filters:** Independent Filter 1 / Filter 2 routing matrix with pitch tracking, envelope bite modulation, and L/R stereo cutoff spread.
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
