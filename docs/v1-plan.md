# v1 plan

Decisions from the grilling session (2026-12-12). Terms follow `GLOSSARY.md`; hard-to-reverse choices are in `docs/adr/`.

## Hardware constraints

- Yamaha PSR-F52: no USB/MIDI. Only DC IN and a 3.5mm PHONES/OUTPUT jack.
- A 3.5mm cable runs from PHONES/OUTPUT to the PC line-in. Plugging it in mutes the keyboard's speakers.

## Decisions

1. **Monitoring is done by the app.** The app plays the line-in back through the PC audio output, with an on/off switch and a volume control, on by default. A Y-splitter or PipeWire loopback are documented as lower-latency alternatives, not built.
2. **Chords are in scope from v1, detected natively.** The player may be asked to play several notes at once (chords, or both hands). The detector must recognise multiple simultaneous notes on its own, without knowing what the song expects. Using the song's expected notes to boost accuracy is an optional setting the player can switch on. Approach pending research: `docs/research/polyphonic-note-detection.md`.
3. **Two song views, switchable.** Falling notes (bars dropping onto an on-screen 61-key keyboard) and sheet music (notation with a cursor). The player can switch between them.
4. **The player picks which parts they play.** Per song, the player chooses their parts (e.g. right hand). For the other parts they choose: the app plays them aloud through the PC, or they stay silent. Instrument playback approach pending research: `docs/research/instrument-playback.md`.
5. **Accompaniment uses a General MIDI synth.** spessasynth_lib with the FluidR3 Mono soundfont (MIT), bundled in the Docker image. The app schedules notes itself so wait mode and tempo stay in its control. See ADR-0001.
6. **Three practice modes in v1.** Wait mode (the song stops at each Step until it is played), play-along (the song keeps its tempo and timing is scored) and listen (the app plays the player's Parts too).
7. **Step completion rules are settings.** "Chord entry": build up (notes may arrive in any order and the Step completes once all are sounding) or strike together (all notes must start within a short window). "Wrong key": counted only, or resets the Step's progress. Defaults: build up, counted only.
8. **Note naming is a setting.** Letter names (C D E F G A B) or solfège (Do Re Mi Fa Sol La Si), used everywhere the app labels a note. Default: solfège.
9. **Tempo slider and bar looping.** Tempo from 25% to 150% of the Song's original speed; a loop repeats a chosen bar range.
10. **Song files: MIDI and MusicXML.** MusicXML gives clean sheet music; MIDI gets best-effort generated notation. Both work in every mode.
11. **Out-of-range notes move into range.** Notes in the player's Parts outside the keyboard's 61 keys are shifted by whole octaves into range and marked as shifted.
12. **Stats: all four kinds.** Practice time and streak; per-Song progress (best accuracy, plays, completion, last played, per mode); weak notes and chords (keyboard heatmap of misses and slow responses); per-session replay (each Step: played vs expected, mistakes highlighted). Replay means storing every Step result, not just session totals as the draft schema does.
13. **One player, no login.** No user accounts or profile picker for now.
14. **Chromium and Firefox are both supported.** Every feature is checked in both, on Linux.
15. **Fresh start.** The earlier draft code was removed; only the five built-in practice Songs were kept, in `samples/`.
16. **Stack: React + Vite in the browser, a small Node server with SQLite, one Docker container.** See ADR-0002.

17. **Note detection uses Key Profiles.** The player records each of the keyboard's 61 keys once; the detector matches live audio against those recordings. Profiles are redoable and several can be kept (per keyboard or keyboard sound). An accuracy test tool is built before anything depends on the detector; pass mark (default, adjustable): >=95% on single notes and 2–3-note chords across the middle 3 octaves. The expected-notes boost is an optional setting. basic-pitch and the low-latency research models are not used now (see `docs/research/low-latency-models.md`). See ADR-0003.
18. **Modular monolith.** One app and one container, split into features with narrow interfaces, so any feature's internals (e.g. the detector) can be replaced without touching the others. See ADR-0004 and the module map below.

## Module map

Each module hides its internals behind a small interface; other modules use only that interface.

| Module | Owns | Interface (what others see) |
|---|---|---|
| Line-in | Capturing the keyboard audio, Monitoring | an audio source; monitoring on/off + volume |
| Key Profiles | Recording the 61 keys, storing profiles | list/record/select a Key Profile |
| Note Detection | Turning line-in audio into notes | a stream of "notes now sounding" events; optional expected-notes hint |
| Songs | Importing MIDI/MusicXML, built-in Songs, range shifting | a Song: Parts, Steps, bars, tempo |
| Practice | Wait mode, play-along, listen; Step rules; tempo; loops | start/stop a Session; emits Step results |
| Accompaniment | Voicing Parts with the GM synth | play/pause/seek notes on a shared clock |
| Views | Falling notes, sheet music | render a Song + current position + results |
| Stats | Sessions, Step results, streaks, weak notes | record results; query summaries |
| Settings | Note naming, Step rules, toggles | read/update settings |
| Storage server | SQLite + files over HTTP | REST API used by Songs, Key Profiles, Stats, Settings |
