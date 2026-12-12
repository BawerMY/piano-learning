# Playing the other parts aloud (instrument playback in the browser)

Research date: 2026-12-12. Scope: while the player plays some parts of a MIDI song, the app plays the **other** parts through the PC speakers with realistic General MIDI (GM) instruments. That means honouring GM program numbers and channel 10 drums, and giving each part its own mute and volume. Playback has to follow wait mode (the song pauses until the player hits the right notes) and an adjustable tempo, so we must be able to trigger, stop and pause notes one at a time. It shares one `AudioContext` with the AudioWorklet note detector (see [polyphonic-note-detection.md](polyphonic-note-detection.md)).

Anything marked **(unverified)** I could not confirm against a primary source. Repo and npm facts come from the GitHub API and the npm registry, queried on the research date.

## TL;DR

- **Recommended: [spessasynth_lib][spessa-lib] (Apache-2.0) with its `WorkletSynthesizer`, plus GeneralUser GS as an SF3 file (~8.4 MB) bundled in the image.** It is a complete SF2/SF3/DLS synthesizer that runs in an AudioWorklet on *our* `AudioContext`. It follows GM program changes and treats channel 10 as drums, as any GM synth does. Its `noteOn`/`noteOff`/`programChange`/`controllerChange` calls accept a scheduled `time` ([basic_synthesizer.ts][spessa-bs], [core types][spessa-core-types]). We **drive it note by note from our own scheduler** (data from `@tonejs/midi`), not from its built-in sequencer, so wait mode and tempo stay in our hands. The SpessaSynth app repo already ships a compressed `GeneralUserGS.sf3` of 8,423,728 bytes ([tree][spessa-app-tree]), and the GeneralUser GS licence lets us repackage it ([LICENSE.txt][gugs-lic]).
- **Fallback: [smplr][smplr] (MIT).** It is a sample player, not a synth. Its `Soundfont` instrument plays per-instrument GM samples (pre-rendered FluidR3_GM or MusyngKite from [gleitz/midi-js-soundfonts][gleitz]), and it has the nicest per-note API: `start({note, time, duration})` returns a stop handle, and `stop({time})` cancels notes scheduled later ([README][smplr]). Its weak points: it does not map GM programs or drum kits for you (we would map program → instrument name and build a drum kit), and its default samples load from GitHub Pages, so we would self-host them for offline use.
- **Don't build our own synth.** Oscillators sound like a toy, and a "simple sampler" that covers 128 GM programs plus drums means writing an SF2 player. A hand-made piano-only sampler (for example, Splendid Grand Piano samples, which are public domain) is a reasonable *extra* later, not a replacement.
- **Ruled out:** WebAudioFont (GPL-3.0, last npm release 2022), soundfont-player (archived, points to smplr), Tone.js `Sampler` (good scheduler, but no SF2 or GM; we would have to assemble every instrument ourselves).

## Comparison

| Library | Licence | Maintenance (GitHub push / latest npm) | GM programs + ch.10 drums | SF2/SF3 | Per-note schedule / stop / pause | AudioWorklet | npm unpacked size |
|---|---|---|---|---|---|---|---|
| **spessasynth_lib** 4.4.13 ([repo][spessa-lib]) | Apache-2.0 (core too) | 2026-12-07 / 2026-12-07 | Yes, it is a full GM/GS/XG synth ([README][spessa-lib]) | SF2, SF3, DLS | `noteOn/noteOff(..., {time})`, `stopAll(force)` ([src][spessa-bs]); built-in `Sequencer` has `play/pause/playbackRate/currentTime` ([src][spessa-seq]) | Yes: `WorkletSynthesizer` (one worklet) or `WorkerSynthesizer` (Worker + worklet) ([docs][spessa-compare]) | 5.3 MB + core 5.7 MB (bundle size **unverified**) |
| **smplr** 1.3.0 ([repo][smplr]) | MIT (npm/README; the repo has no LICENSE file, and the GitHub API reports none) | 2026-11-30 / 2026-11-30 | GM *instruments by name* via `Soundfont`. No program→name or ch.10 mapping built in. Drums are `DrumMachine` (808-style kits), not a GM kit. | `Soundfont2` reads .sf2, using the third-party `soundfont2` parser ([README][smplr]) | Best API: `start({note,time,duration})` → stop handle; `stop({time})` cancels future notes; `Sequencer` has `pause()`, tempo, per-track mute/volume ([README][smplr]) | No for playback (plain `AudioBufferSourceNode`s); reverb uses a worklet ([README][smplr]) | 1.3 MB |
| **js-synthesizer** 1.13.0 ([repo][jss]) | BSD-3 wrapper; bundled **libfluidsynth WASM is LGPL-2.1** ([README][jss]) | 2026-08-05 / 2026-04-20 | Yes (FluidSynth 2.4.6) | SF2; SF3 needs the libsndfile build ([README][jss]) | Real-time MIDI calls plus a FluidSynth `Sequencer` ([README][jss]); exact method names **unverified** | Yes: `AudioWorkletNodeSynthesizer` | 6.9 MB |
| **Tone.js** 15.1.22 ([repo][tone]) | MIT | 2026-12-05 / 2025-04-27 | No. `Sampler` takes a note→URL map ([Sampler.ts][tone-sampler]) | No | `triggerAttack/Release(time)`; `Transport` pause/BPM | No (plain nodes) | 5.4 MB |
| **WebAudioFont** 3.0.4 ([repo][waf]) | **GPL-3.0** | 2026-09-04 / 2022-06-28 | Yes, a full GM set of pre-converted presets ([README][waf]) | Pre-converted JS presets, not SF2 at runtime | `queueWaveTable(..., when, ..., duration)` returns an envelope you can cancel ([README][waf]) | No | 5.5 MB |
| **soundfont-player** 0.12.0 ([repo][sfp]) | MIT | **Archived** ("There are better alternatives … smplr") | Name-based, like smplr | No | `play(note, when)` | No | 0.1 MB |

Quality: a real SF2 synth (spessasynth, FluidSynth) applies the font's envelopes, loops, filters and modulators. Sample players like smplr `Soundfont` and soundfont-player play one pre-rendered mp3/ogg per note. smplr itself calls sustained-note looping "experimental" and says it "can produce clicks on lot of instruments" ([README][smplr]). For strings and pads under a beginner holding notes in wait mode, looping matters, which is the main reason a real synth is preferred.

## Sound sources and licences

| Source | Content | Size | Licence | Bundle in public repo / image? |
|---|---|---|---|---|
| **GeneralUser GS** v2.0.3 ([repo][gugs], [licence][gugs-lic]) | GM/GS: 261 presets, 13 drum kits | `.sf2` 32,319,396 B ([repo][gugs]); `.sf3` 8,423,728 B in the SpessaSynth repo ([tree][spessa-app-tree]) | Custom permissive: "use it in your software projects, and … modify the SoundFont bank or its packaging". The author admits some sample origins are uncertain, and asks people not to hotlink his downloads. | **Yes** (ship a local copy plus the LICENSE text). Which GU version the SpessaSynth SF3 is: **unverified**, so convert the 2.0.3 SF2 to SF3 ourselves or check. |
| **MuseScore fonts** ([share/sound][ms-sound]) | `MS Basic.sf3` 51,278,610 B; `FluidR3Mono_GM.sf3` 23,712,790 B | as listed | MIT, attribution notices must be kept ([licence file][ms-lic1], [licence file][ms-lic2]) | **Yes**, the cleanest licence. Note: MuseScore's licence files carry mismatched names (the "MS Basic" file holds MuseScore_General text), so record exactly which file we ship. |
| **FluidR3_GM** (original) | Full GM | 148 MB uncompressed SF2 ([gleitz README][gleitz]) | MIT per the author's README/COPYING ([reproduced by MuseScore][ms-lic1]). gleitz lists it as CC-BY 3.0. | Yes, but too large. Prefer the MuseScore SF3 derivative. |
| **gleitz/midi-js-soundfonts** ([repo][gleitz]) | Per-instrument mp3/ogg rendered as JS/base64 (FluidR3_GM, MusyngKite, FatBoy) | Total size **unverified** (large) | Repo MIT; FluidR3 CC-BY 3.0; MusyngKite and FatBoy **CC-BY-SA 3.0** | Fallback only, if we use smplr. Self-host the FluidR3_GM set. Avoid CC-BY-SA sets unless we accept share-alike for those assets. |
| **Salamander Grand Piano v3** ([repo][salamander]) | Piano only, SFZ + FLAC, 16 velocity layers | **unverified** (hundreds of MB) | CC-BY 3.0 | Possible, but too big and SFZ/ARIA-specific. Not needed. |
| **Splendid Grand Piano** ([repo][splendid]) | Piano only, 4 velocity layers (smplr's `SplendidGrandPiano`) | "256 MB version" | Public domain (Akai) | Option for a nicer piano later, via smplr. |

**Bundle or download?** Bundle. The app is self-hosted and should work offline. An 8–25 MB SF3 in the Docker image (served from `public/` or by the Node server, with long cache headers) is cheap, and it avoids smplr's own warning that GitHub Pages rate-limits its sample hosts ([README][smplr]). Keep large font files out of git history (fetch them in the Docker build or a `scripts/` step, with a checksum) **if** repo size matters. That is a project choice, not a licence issue. Allow a "custom SoundFont" setting later for users who want MS Basic or bigger fonts.

## How it fits wait mode and tempo

- **We own the clock.** Convert `@tonejs/midi` notes to song-time (beats). A small look-ahead scheduler (the classic `setInterval` + `context.currentTime` pattern, ~25 ms tick, ~50–100 ms window) sends `noteOn(ch, key, vel, {time})` / `noteOff(..., {time})` for accompaniment notes due inside the window. Tempo = song-beats → seconds factor. Changing tempo only affects notes not yet sent.
- **Wait mode:** the scheduler stops advancing song-time at the next expected player note. Notes already in the look-ahead window will still play. So keep the window short, and never schedule past the next wait point. While paused, either let held accompaniment notes ring (sustained pads sound natural) or send `noteOff` for them. On resume, re-anchor song-time to `context.currentTime`. Whether spessasynth can *cancel* an already-posted future-timed event is **unverified**, so the design must not rely on it (`stopAll(true)` is the hard reset). smplr can cancel (`stop({time})`).
- **Don't use the library sequencers for wait mode.** spessasynth's `Sequencer` (`pause`, `playbackRate`, `currentTime`) and smplr's `Sequencer` (`pause`, per-track mute) are fine for "listen to the whole song" preview, but not for note-level gating.
- **Per-part mute/volume:** give each part its own MIDI channel (keep the file's channel; force drums to channel 10 / index 9). Mute means not sending its notes. Volume means CC7 (`controllerChange(ch, 7, v)`) or a per-channel `GainNode` via `connectChannel` ([src][spessa-bs]) (split-channel setup **unverified** in detail).
- **The player's own parts** are not played by the synth, because the keyboard makes that sound itself. An optional "demo" toggle could play them too.

## Sharing the AudioContext with the note detector

- Both are AudioWorklets on one context. Each calls `audioWorklet.addModule()` once, and the nodes then run on the same audio render thread, so they share its CPU budget. spessasynth's worklet file has to be copied from `node_modules/spessasynth_lib/dist/` and kept in step with the npm version ([docs][spessa-import]). A Vite copy step handles that.
- The synth output goes to `destination`. The detector reads the line-in `MediaStreamSource`. These are separate graphs, so the speakers do not leak into detection (the input is electrical line-in, not a mic).
- Use `latencyHint: "interactive"`. Too many simultaneous voices could cause audio dropouts that also stall the detector, so cap polyphony and test on the target PC **(unverified risk level)**.

## Open risks

1. **CPU on the shared render thread:** synth voices + NMF detector in one thread. Measure. If it is tight, switch spessasynth to `WorkerSynthesizer`, which synthesizes in a Worker and only plays back in the worklet ([docs][spessa-compare]), at the cost of "less accurate real-time inputs".
2. **Chromium SF3 bug:** spessasynth's docs say the `WorkletSynthesizer` is "susceptible to the Chromium SF3 audio bug … weak devices with Chromium can be unusable" ([docs][spessa-compare], [issue #8][spessa-issue8]). Mitigation: ship an uncompressed **SF2** (32 MB GeneralUser) or use `WorkerSynthesizer`. Decide after a test on the target machine.
3. **Can't un-send future events** (spessasynth, **unverified**). Keep the look-ahead short.
4. **GeneralUser sample provenance:** the author admits uncertainty about where some samples came from. MuseScore's MIT fonts are the lower-risk alternative if that matters.
5. **smplr has no LICENSE file** in its repo; npm metadata and README both say MIT. That is minor, but note it if we fall back.
6. **Bundle size** of spessasynth_lib + core in the Vite build: **unverified**. Check it with `vite build`.

## Sources

- [spessa-lib]: https://github.com/spessasus/spessasynth_lib — README, features, licence
- [spessa-bs]: https://github.com/spessasus/spessasynth_lib/blob/master/src/synthesizer/basic/basic_synthesizer.ts — `noteOn/noteOff/stopAll/programChange/connectChannel`, default `{time: 0}`
- [spessa-core-types]: https://github.com/spessasus/spessasynth_core/blob/master/src/synthesizer/types.ts — `SynthMethodOptions.time`
- [spessa-seq]: https://github.com/spessasus/spessasynth_lib/blob/master/src/sequencer/sequencer.ts — `play/pause/playbackRate/currentTime`
- [spessa-compare]: https://github.com/spessasus/spessasynth_lib/blob/master/docs/extra/comparing-synthesizers.md
- [spessa-import]: https://github.com/spessasus/spessasynth_lib/blob/master/docs/extra/importing-the-worklet.md
- [spessa-issue8]: https://github.com/spessasus/spessasynth_lib/issues/8
- [spessa-app-tree]: https://github.com/spessasus/SpessaSynth/tree/master/soundfonts — `GeneralUserGS.sf3`
- [smplr]: https://github.com/danigb/smplr — README (API, Sequencer, Soundfont, Soundfont2, CacheStorage, licence)
- [sfp]: https://github.com/danigb/soundfont-player — archived notice
- [jss]: https://github.com/jet2jet/js-synthesizer — README (FluidSynth WASM, AudioWorklet, LGPL note, SF3)
- [tone]: https://github.com/Tonejs/Tone.js ; [tone-sampler]: https://github.com/Tonejs/Tone.js/blob/main/Tone/instrument/Sampler.ts
- [waf]: https://github.com/surikov/webaudiofont — README and LICENSE.md (GPL-3.0)
- [gugs]: https://github.com/mrbumpy409/GeneralUser-GS ; [gugs-lic]: https://github.com/mrbumpy409/GeneralUser-GS/blob/main/documentation/LICENSE.txt
- [ms-sound]: https://github.com/musescore/MuseScore/tree/main/share/sound ; [ms-lic1]: https://github.com/musescore/MuseScore/blob/main/share/sound/FluidR3Mono_License.md ; [ms-lic2]: https://github.com/musescore/MuseScore/blob/main/share/sound/MS%20Basic_License.md
- [gleitz]: https://github.com/gleitz/midi-js-soundfonts — README (sets, licences, sizes)
- [salamander]: https://github.com/sfzinstruments/SalamanderGrandPiano — README (CC-BY 3.0)
- [splendid]: https://github.com/sfzinstruments/SplendidGrandPiano — README (public domain, Akai)
- npm registry (versions, licences, unpacked sizes, publish dates): https://registry.npmjs.org/spessasynth_lib , /smplr , /js-synthesizer , /tone , /webaudiofont , /soundfont-player

[spessa-lib]: https://github.com/spessasus/spessasynth_lib
[spessa-bs]: https://github.com/spessasus/spessasynth_lib/blob/master/src/synthesizer/basic/basic_synthesizer.ts
[spessa-core-types]: https://github.com/spessasus/spessasynth_core/blob/master/src/synthesizer/types.ts
[spessa-seq]: https://github.com/spessasus/spessasynth_lib/blob/master/src/sequencer/sequencer.ts
[spessa-compare]: https://github.com/spessasus/spessasynth_lib/blob/master/docs/extra/comparing-synthesizers.md
[spessa-import]: https://github.com/spessasus/spessasynth_lib/blob/master/docs/extra/importing-the-worklet.md
[spessa-issue8]: https://github.com/spessasus/spessasynth_lib/issues/8
[spessa-app-tree]: https://github.com/spessasus/SpessaSynth/tree/master/soundfonts
[smplr]: https://github.com/danigb/smplr
[sfp]: https://github.com/danigb/soundfont-player
[jss]: https://github.com/jet2jet/js-synthesizer
[tone]: https://github.com/Tonejs/Tone.js
[tone-sampler]: https://github.com/Tonejs/Tone.js/blob/main/Tone/instrument/Sampler.ts
[waf]: https://github.com/surikov/webaudiofont
[gugs]: https://github.com/mrbumpy409/GeneralUser-GS
[gugs-lic]: https://github.com/mrbumpy409/GeneralUser-GS/blob/main/documentation/LICENSE.txt
[ms-sound]: https://github.com/musescore/MuseScore/tree/main/share/sound
[ms-lic1]: https://github.com/musescore/MuseScore/blob/main/share/sound/FluidR3Mono_License.md
[ms-lic2]: https://github.com/musescore/MuseScore/blob/main/share/sound/MS%20Basic_License.md
[gleitz]: https://github.com/gleitz/midi-js-soundfonts
[salamander]: https://github.com/sfzinstruments/SalamanderGrandPiano
[splendid]: https://github.com/sfzinstruments/SplendidGrandPiano
