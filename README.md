# LIASW

Real-time guitar-to-synthesizer VST and standalone built with JUCE. LIASW extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a synthesizer. No MIDI involved in the process.

---

## Demo

https://github.com/user-attachments/assets/d55581ed-ec34-4cfa-b4f8-db5b50e14780

[LIASW Showcase on YouTube](https://youtu.be/bZYP3W8zWeM)

---

## Highlights

- **Pitch tracking:** Two algorithms, one for bass and low guitar, and one for guitar down to Drop A that's much faster in performance and accuracy.
- **Neural engine:** Detects polyphonic input in less than 10 ms.
- **Sound engine:** Three oscillators and a sub oscillator, along with two filters with many modulation options based on the guitar input.
- Envelope following per string in polyphonic mode
- **Platforms:** Builds for Linux (first-class support), Windows, and macOS (untested).

---

## Benchmarks

| Metric | Bass & Low Guitar | Standard | Rabea X |
|---|---:|---:|---:|
| **<= 25 ct (all 38 clips)** | 82.6% | 82.1% | 81.1% |
| **<= 25 ct (35 monophonic clips)** | 95.5% | 95.3% | 94.3% |
| **<= 25 ct (3 solo clips)** | 42.7% | 44.6% | 43.5% |
| **Octave errors** | 11.8% | 11.0% | 9.4% |
| **Dropouts** | 2.64% | 0.45% | 0.13% |

Datasets used: LIASW (custom dataset, to be open sourced), Guitar-TECHS

---

## Licensing

The LIASW source code is closed source. This repository is the public showcase for LIASW.
