# Universal Audio Analyzer — technical document

## Mechanism

Single-file browser tool, no external dependencies, no uploads, no WASM. Audio is decoded with the Web Audio API (`decodeAudioData`), downmixed to mono, and analysed over the first 120 seconds.

Tempo: spectral-flux onset envelopes in low, mid, high and full bands (2048-sample Hann frames, 512 hop), smoothed and peak-normalized, scored for periodicity with octave and triplet variants, broad prior toward club range, alt BPM reported. Key: tuning-offset estimation in cents, then windowed chroma with per-bin exponential moving average suppression of percussive spikes, spectral-flatness and energy gating, Krumhansl–Kessler major/minor profiles with bass-tonic bias, relative key reported as alt, Camelot mapping. Energy, danceability, happiness and acousticness are 0–1 local heuristics derived from RMS, spectral shape, tempo, mode and confidence; they are not server-model outputs.

Stem splitter: mid/side decomposition. Vocals are approximated by a 200 Hz–5.2 kHz biquad band-pass (RBJ cookbook, Q 0.707) of the mid signal; instrumental is the residual mid plus side. Three-stem mode band-splits the mid at 160 Hz and 5.2 kHz; four-stem mode combines both. Optional peak normalization to 0.98. Stems encode as 16-bit stereo WAV in-page.

## Measured behaviour (2026-12-25)

Synthetic 16 s, 44.1 kHz stereo track, kick at exactly 120 BPM, C-major chord stack: BPM reported 120 exactly, alt 80, confidence 17%, key reported C minor (Camelot 5A) against the C-major construction — the relative-minor ambiguity is real heuristic behaviour and is recorded, not hidden. Energy 0.92, danceability 0.68, happiness 0.45, acousticness 0.94. Two-stem split produced Vocals and Instrumental WAV downloads with in-page preview. Desktop 1280×900 and mobile 390×844 renders eye-checked clean.

Faults found by audit and fixed in the live copy, preserved artefact untouched: annotation comments leaked as visible text; orphan stem declarations after the closing html tag; stem element references missing inside the script scope and in temporal-dead-zone order; `toMono` and `normalizeEnv` called but undefined; tuning estimator referenced an undeclared EMA spectrum; Share, Become Supporter, Donate and the support timer had no handlers; ad spots rendered placeholder text. Live copy now wires house creatives, share/clipboard, supporter links and a working timer.

## Limits

Heuristics, not ground truth. Mid/side splitting bleeds; it is not neural separation. Sponsor and ticket backends are not wired; ticket payloads are local, sponsor slots show house creatives, AdSense is off. Decoded audio lives in page memory only.
