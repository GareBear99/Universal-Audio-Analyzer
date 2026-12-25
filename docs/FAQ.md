# FAQ

**Does it upload my audio?** No. Everything runs locally in your browser.

**How accurate are BPM and key?** They are local heuristics with reported confidence. Alt BPM covers half/double readings; key can land on the relative major/minor.

**Is the stem splitter neural?** No. It is mid/side plus band splitting, best for quick DJ prep. Expect bleed.

**Why did my stems disappear after reload?** Decoded audio is held in page memory. Re-drop the track to split again. Analysis results persist locally; audio does not.

**What do the ad spots show?** House creatives for TizWildin Entertainment properties. AdSense is not enabled.

**What does the Devoicer do?** It removes centre-panned vocal content with a spectral centre-dominance mask and gives you the instrumental plus the removed vocal as WAVs. Stereo backing survives; centre backing, kick, snare and reverb tails bleed or thin. It is not neural separation — StemMaid is the neural companion.

**How is loudness measured?** ITU-R BS.1770 K-weighting with absolute and relative gating over the complete file, plus loudness range and a 4x inter-sample true-peak estimate.
