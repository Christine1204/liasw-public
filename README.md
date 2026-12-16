# Polyphonic

Real-time monophonic guitar-to-synthesizer plugin (**VST3** & **Standalone**) built in **C++20** and **JUCE**. Polyphonic extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a multi-oscillator unison synthesizer — no MIDI pickup or hexaphonic hardware required.

---

## Demo

<video src="https://github.com/user-attachments/assets/848b6be7-21f4-429b-91f8-379095103f2e" width="100%" controls></video>

Screen recording of Polyphonic running in Bitwig Studio during pitch-tracking tests.

---

## Architecture

```text
Guitar DI ─┬─▶ Pitch Detector (YIN / BACF Dual / Hybrid / Drop A) ──┐
           │                                                          ▼
           └─▶ Envelope Follower (Attack / Release + Gate) ──▶ 3× Unison Oscs + Sub + Noise
                                                                      │
                                                                      ▼
                                                            Dual Stereo SVFs (F1 / F2) ──▶ Output
```

---

## Highlights

- **Pitch tracking:** Standard YIN, BACF Dual, BACF Hybrid (default, drop C#) and BACF Drop A (50 Hz floor), with pick-transient masking, sensitivity gating and portamento/glide.
- **Sound engine:** band-limited IFFT wavetables (44 tables across 11 octaves), three unison oscillators per voice (up to 8 voices), centered sub-oscillator, noise and hard sync.
- **Dual stereo SVF filters:** independent Filter 1 / Filter 2 routing with pitch tracking, envelope bite modulation and L/R stereo spread.
- **Plugin formats:** VST3 and Standalone, built and validated on Linux, macOS and Windows with `pluginval` (strictness level 5).

---

## Benchmarks

Evaluated via `Polyphonic_Bench` and `Polyphonic_Profiler` (`48 kHz`, `64-sample` blocks = `1.33 ms` budget):

| Metric | Standard YIN | BACF Hybrid | BACF Drop A |
|---|---:|---:|---:|
| **GuitarSet** (180 excerpts, `<= 25 ct`) | 88.1% | 89.0% | 88.1% |
| **LIASW** Drop-C# DI (`<= 25 ct`) | 92.3% | 90.1% | 90.4% |
| **CPU Load** (880 Hz sustained) | `147.7 µs` | `14.3 µs` | — |
| **Cold-Start Latency** (`>= 69 Hz`) | `11.73 ms` | `12.80 ms` | `13.20 ms` |
