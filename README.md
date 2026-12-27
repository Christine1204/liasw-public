# LIASW

Real-time guitar-to-synthesizer plugin (VST3 & Standalone) built in C++20 and JUCE. LIASW extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a synthesizer. No MIDI involved in the process.

---

## Demo

https://github.com/user-attachments/assets/c83cb3c8-3abc-4f39-bbfa-18715787ef34

Highlight from the full [LIASW Showcase on YouTube](https://youtu.be/bZYP3W8zWeM).

---

## Architecture

Guitar input → Pitch detector → Voice allocator → Oscillators → Filters

---

## Highlights

- **Pitch tracking:** Two algorithms — one for bass and low guitar, and one for guitar down to Drop A that's much faster in performance and accuracy.
- **Neural engine:** Detects polyphonic input in less than 10 ms.
- **Sound engine:** Three oscillators and a sub oscillator, along with two filters with many modulation options based on the guitar input.
- **Envelope following:** Per string in polyphonic mode.
- **Platforms:** Builds for Linux (first-class support), Windows, and macOS (untested).

---

## Benchmarks

| Metric | Standard YIN | BACF Hybrid | Rabea X |
|---|---:|---:|---:|
| **<= 25 ct (all 38 clips)** | 82.6% | 82.1% | 81.1% |
| **<= 25 ct (35 monophonic clips)** | 95.5% | 95.3% | 94.3% |
| **<= 25 ct (3 solo clips)** | 42.7% | 44.6% | 43.5% |
| **Median abs error** | 3.44 ct | 3.09 ct | 2.97 ct |
| **Mean abs error** | 233.8 ct | 228.4 ct | 180.8 ct |
| **P95 abs error** | 325.9 ct | 275.5 ct | 267.7 ct |
| **Octave errors** | 11.8% | 11.0% | 9.4% |
| **Dropouts** | 2.64% | 0.45% | 0.13% |

---

## Licensing

The LIASW source code is closed source. This repository is the public showcase for LIASW — documentation, demo, and benchmark results only.
