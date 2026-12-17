# Code is not public

# LIASW

Real-time monophonic guitar-to-synthesizer plugin (VST3 & Standalone) built in C++20 and JUCE. LIASW extracts pitch and amplitude envelope directly from a standard guitar DI signal to drive a multi-oscillator unison synthesizer, no MIDI pickup or hexaphonic hardware required.

---

## Demo

https://github.com/user-attachments/assets/7e2da6e3-5aa9-4003-a5d5-c9715924ad24

Screen recording of LIASW running in Bitwig Studio.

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

---

## Benchmarks

Evaluated with the project's benchmark harness (`<= 25 ct` = within 25 cents of the reference pitch). Guitar-TECHS uses the `allsinglenotes` + `PalmMute` takes. CPU measured in the profiler at `48 kHz`, `64-sample` blocks (`1.33 ms` budget).

| Metric | Standard YIN | BACF Hybrid | BACF Dual |
|---|---:|---:|---:|
| **Guitar-TECHS** (`<= 25 ct`) | 99.6% | 99.5% | 97.5% |
| **LIASW** Drop-C# DI (`<= 25 ct`) | 92.3% | 93.0% | 78.3% |
| **CPU Load** (880 Hz sustained) | `11.92%` (`158.9 µs`) | `1.55%` (`20.7 µs`) | `1.88%` (`25.1 µs`) |
