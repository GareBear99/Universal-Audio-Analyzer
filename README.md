# Universal Audio Analyzer

**Website: https://garebear99.github.io/Universal-Audio-Analyzer/**

## OPEN IT LIVE NOW

**https://garebear99.github.io/Universal-Audio-Analyzer/** — free, runs entirely in your browser, no uploads, no account.

Drop audio files in and get BPM (with half/double alt), key and mode, Camelot code, confidence, BS.1770 integrated loudness, true peak, loudness range, stereo correlation/width, mono fold-down, spectrum bands/centroid/rolloff, chord and structure estimates, energy, danceability, happiness and acousticness, then split stems or devoice the latest track into a downloadable instrumental WAV.

## What it does

- **Analyzer** — local heuristics, no server models. Tempo estimation with alt half/double BPM, tuning-aware key estimation with relative-key handling, Camelot mapping, and 0–1 energy / danceability / happiness / acousticness scores. Results persist locally, are searchable, click a row to copy its JSON, and export to CSV.
- **Stem Splitter** — 100% local, no uploads. A lightweight splitter (not a neural model) using mid/side plus band splitting: 2 stems (Vocals + Instrumental), 3 stems (Bass + Drums/Mid + Other/High), or 4 stems (Vocals + Bass + Drums/Mid + Other/High), optional peak normalization, in-page preview and WAV download per stem. Best for quick DJ prep.
- **Universal Site base** — Ritual / Orbs FX themes with a toggle panel and seed-grid debugger, three interaction-gated house ad spots (left / right / sticky, always at least one regular house creative), EVE deterministic local help widget with doc router and local ticket-payload generation, and a support panel.

## Honest limits

- Tempo/key analyse the full track up to 240 s, then three distributed windows; loudness/stereo/spectrum measure the complete file. BPM, key, chords and structure are estimates with reported confidence, not ground truth. Relative major/minor remains genuinely ambiguous from pitch-class content alone.
- The stem splitter is mid/side and band splitting, not neural source separation. Centered vocals are approximated by a 200 Hz–5.2 kHz band-pass of the mid signal; expect bleed. For neural separation, see the companion StemMaid tool.
- Sponsor and ticket endpoints from the base template are not wired to a backend: sponsor slots render house creatives, and ticket payloads are generated locally for you to wire to any backend. AdSense is not enabled.
- Decoded audio for stem splitting is held in page memory; reloading the page means re-dropping the track to split it.

## Files

- `index.html` — the live tool (finished wiring: house creatives, Share, supporter/donate links, support timer).
- `UniversalSite_AudioAnalyzer_v6_StemSplitter_annotated.html` — Gary's original annotated artefact, preserved exactly as the reference.
- `docs/PAPER.md` — mechanisms, measurements and limits.
- `docs/FAQ.md`, `docs/SUBMISSIONS_2026.md`, `docs/FEATURED_ON.md`, `CHANGELOG.md`.

## More from TizWildin Entertainment

- [Voxel Audio](https://garebear99.github.io/Voxel_Audio/) — local audio visualizer and export tool ([source](https://github.com/GareBear99/Voxel_Audio))
- [BannerBass](https://garebear99.github.io/BannerBass/) — static banner maker for music releases ([source](https://github.com/GareBear99/BannerBass))
- [MasterMaid](https://garebear99.github.io/MasterMaid/) — deterministic auto-mastering in your browser
- [GlueMaid Lite](https://garebear99.github.io/GlueMaid/) — free zero-latency bus glue compressor
- [SpaceMaid](https://garebear99.github.io/SpaceMaid/) — free zero-latency spatial reverb for macOS
- [TizWildin Entertainment HUB](https://garebear99.github.io/TizWildinEntertainmentHUB/) — plugins, music and tools
- [Gatorrent](https://garebear99.github.io/Gatorrent/) — peer distribution
- Support: https://buymeacoffee.com/garebear99

## Licence

MIT — see `LICENSE`.
