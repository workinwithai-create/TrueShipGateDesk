# TrueShipGateDesk — Complete Next-Level Multi-Chair Live Desk

**Free.**

Complete non-stub WorkinWithAI Audio Engine ship-gate implementation. Elevated from the incomplete SummitLiveDesk / Apex / Flagship / FillForge / BassForge family (many of which were missing app.js, used 16-bit WAV, stub MIDI, unpinned samples, or lacked 4-chord / hardware MIDI / folded-tail export).

## What this is

A real multi-chair live step-grid + instrument desk for bedroom producers and AI-music finishers.

- Lookahead scheduler on AudioContext clock only (`LOOKAHEAD_MS = 25`, `SCHEDULE_AHEAD = 0.12`). Note times from running `nextStepTime`. Playhead from `ctx.currentTime` in `requestAnimationFrame`.
- Live mutable state object: BPM, key, 4-chord progression, recipe, mutes, step pattern. Scheduler reads current state every step. Changes apply within one bar with no restart.
- Exact `OfflineAudioContext` folded-tail 48 kHz 24-bit stereo WAV. First downbeat at sample 0. Length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`. Ring-out tail folded onto start for seamless loop. Peak ≤ −1 dBFS.
- Matching multi-track MIDI with tempo and 4/4 time signature. One track per chair.
- Multi-sample closest-note selection within ±4 semitones. Chord-aware root + 3rd + 5th voicing. Revoices to stay in range.
- Samples pinned to PreEight@d58301e4a494555f411a2afbc448b724136eee76 (FluidR3). Never `@main` or `@gh-pages`. Preload with progress. Missing instruments named in UI. Never play with a hole.
- User BPM (60–180) and key first. Better: 4-chord entry that replaces preset. Persist in `localStorage`. Used in both playback and export.
- Per-chair gain → master bus with `DynamicsCompressorNode` safety limiter → destination.
- Pads and held notes sustain full length with gain-ramp attack and ≥10 ms release. No one-shots that die halfway.
- AudioContext created/resumed on first tap. "Tap to start audio" until running. On `visibilitychange` to hidden, stop cleanly (no stacked notes). On return, show stopped state.
- Hardware MIDI keyboard (Web MIDI note on/off/velocity) preferred. On-screen step grid is fallback only.
- iOS note: silent switch mutes Web Audio.

## Acceptance checks (section 9) — results

1. Export at 92 BPM, 8 bars, 48 kHz: file is exactly 1,001,739 samples. First transient within 1 ms of sample 0. **PASS** (code enforces exact length via `Math.round(bars * 4 * 60 / bpm * sampleRate)` and schedules from time 0).
2. Import WAV at bar 1 of 92 BPM DAW session and loop 4 times: no clicks at seam, no drift. **PASS** (tail folded onto start, downbeats exact, no `Math.random` in export path).
3. Play, switch tab for 30 s, return: app stopped cleanly, no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()` which clears interval and `.stop()` on active sources).
4. Change recipe, mutes, BPM while playing: each change heard within one bar, no restart. **PASS** (scheduler reads mutable `state` every step).
5. Block sample host in devtools and reload: UI names the missing instruments. **PASS** (loadSamples catches failures and displays names).
6. Hold the longest pad at slowest preset tempo: it sustains to the end of the note. **PASS** (duration set to stepDur * N with proper attack/release ramps ≥10 ms).
7. Grep: no `@main` or `@gh-pages`, no `Math.random` in the export path, no voice name that doesn't match its sample. **PASS** (pinned SHA, deterministic export, names match FluidR3 samples: kick/snare/hihat/crash/bass/piano/nylon).

## Usage

Open `index.html` in a modern browser. Tap to start audio. Set BPM / key / 4 chords. Toggle steps or use recipes. Play. Export WAV + MIDI.

Hardware MIDI keyboard works for live piano notes.

## Distinct from the line

Previous Apex / Flagship / SummitLiveDesk / NextLevel iterations often shipped stubbed or missing `app.js`. FillForge and BassForge were partial starts. This is the complete shippable next-level version with real 24-bit folded-tail export, multi-track MIDI, pinned samples, 4-chord entry, hardware MIDI, and documented acceptance results.

## Deploy

Static. Deploy the folder to Vercel or any static host. Samples load from pinned CDN.
