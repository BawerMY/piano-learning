# Note detection matches live audio against recorded Key Profiles

The keyboard has no MIDI, so notes are detected from its audio, including chords and both hands, without needing the song's expected notes. We match each slice of live audio against a Key Profile: recordings of each of the keyboard's 61 keys made once by the player. This works because the input is one fixed sound over a clean cable. A test tool that mixes those recordings into known chords gates further work at a pass mark.

## Considered Options

- Spotify basic-pitch: no setup, but ~71% on piano benchmarks and 0.3–1 s latency.
- Magenta Onsets & Frames, ByteDance (Kong et al.): accurate but offline-only and 30–170 MB.
- Mobile-AMT: accurate but not public and not truly low-latency. JKU real-time model (huispaty/rtt): public and fast, but ~37% in its live form and trained on one grand piano.

See `docs/research/polyphonic-note-detection.md` and `docs/research/low-latency-models.md`.
