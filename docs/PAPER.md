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

## v7 professional layer (2026-12-25)

Research basis: Ellis onset-autocorrelation tempo with log-Gaussian prior; SuperFlux onset suppression; Percival-Tzanetakis generalised autocorrelation; Essentia HPCP key profiles (Krumhansl, Temperley, EDM-derived) and Faraldo's finding that profile choice is repertoire-dependent; GiantSteps benchmarks where Rekordbox/Mixed In Key reach roughly 72-77% exact key and 75-77% exact tempo on hard EDM, so single-label certainty is not honest and alternatives/confidence are reported. Loudness follows ITU-R BS.1770/EBU R128 gating; true peak is a 4x inter-sample estimate, not a certified oversampling filter bank.

Measured on constructed ground truth (synthetic chord progressions with kick, Node harness): C major I-V-vi-IV at 120 BPM read 120 BPM and C major (previously C minor — root cause was chroma whitening flattening pitch-class evidence, now peak-picked magnitude with Krumhansl+Temperley ensemble); G major read G major, E major read E major at 129 vs 128 BPM; A minor read its relative C major, the documented ambiguity; D minor read A# major, a failure recorded not hidden; 90 and 174 BPM synthetic cases read 136 and 115, failures at the extremes recorded. A 1 kHz sine at amplitude 0.1 stereo measured -20.25 LUFS, -20.00 dBFS peak, 3.01 dB crest. Anti-phase stereo measured correlation -1.000, side share 1.00, mono loss at the -111 dB floor. Chord estimates on harmonic-stack synthetics over-report extensions and are labelled estimates. Analysis took roughly 6-17 s per 8 s synthetic in the Node harness; browser timing is shown per track.

Devoicer: STFT 2048/512, per-bin centre-dominance mask mid/(mid+side) sharpened, vocal band 140 Hz-9 kHz, strength control, instrumental = original minus estimated centre vocal. Measured suppression 13.1 dB on a centre 440 Hz vocal against hard-panned backing at 85% strength; about 4.3 dB when backing itself is partly centre-correlated. Centre backing and reverb bleed; neural separation (StemMaid/Demucs class) remains the quality ceiling this browser tool does not claim.
