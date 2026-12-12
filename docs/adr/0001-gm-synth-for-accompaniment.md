# General MIDI synth (spessasynth + FluidR3 Mono) for accompaniment

Parts the player isn't playing are voiced by spessasynth_lib's AudioWorklet synthesizer loading the FluidR3 Mono soundfont (SF3, ~24 MB, MIT), bundled in the Docker image so the app works offline. We drive it note by note from our own scheduler, never its built-in sequencer, because wait mode must be able to stop the song at any step.

## Considered Options

- smplr: nicer per-note API, but no General MIDI program or drum mapping, and its samples are fetched from a third-party site.
- GeneralUser GS (8 MB): smaller, but its author notes some sample origins are uncertain; the repo is public.
- MuseScore Basic (51 MB, MIT): better sound, larger image. A drop-in swap later if quality matters.
- WebAudioFont (GPL-3.0), soundfont-player (archived), Tone.js Sampler (no SF2/GM): rejected.

See `docs/research/instrument-playback.md`.
