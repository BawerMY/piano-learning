# Polyphonic note detection from line-in audio (browser)

Research date: 2026-12-12. Scope: detecting which keys the player is holding down, in real time, from the PSR-F52's PHONES/OUTPUT signal captured with `getUserMedia`. It must handle chords and two hands, without knowing the expected notes. A second, optional mode then uses the song's expected notes to boost accuracy.

Anything marked **(unverified)** I could not confirm against a primary source.

## TL;DR

- **Primary: calibrated template decomposition (NMF-style), written in TypeScript and run in an AudioWorklet plus a Worker.** The player records every key once. Each frame's spectrum is then split into a mix of those 61 recorded templates (non-negative decomposition onto a fixed dictionary, [Dessein, Cont & Lemaitre 2010][dessein]), and a spectral-flux onset detector runs alongside it. This setup suits our case unusually well: there is one instrument and one voice, and the signal is a clean electrical line-in. It has no model download and no licence issues, the CPU cost is small, and the latency is set by the analysis window (about 40–90 ms is achievable). Its accuracy on piano is **not established by any benchmark for this setup**. We have to measure it with our own harness (see Risks).
- **Fallback / second opinion: Spotify basic-pitch-ts (TF.js) run over a sliding window in a Worker.** It is small (16,782 parameters, about 0.9 MB of weights), Apache-2.0, and handles polyphony out of the box. However, it is not designed for streaming: its input is a fixed 2 s window, and its note post-processing expects the whole clip. Its generic piano accuracy is modest (MAESTRO note F-no-offset 70.9% vs 95.2% for Onsets and Frames). Use its frame and onset posteriors directly, accepting roughly 0.3–1 s latency **(unverified estimate)**, or use it to score a take afterwards.
- **Not recommended now.** The piano-specific state-of-the-art models (ByteDance/Kong, Onsets and Frames, Mobile-AMT, the streaming seq2seq model) either use bidirectional recurrent layers or long segments, ship 30–170 MB checkpoints, have unmaintained JS packages, or have no public code.
- **Verification mode** sits on top of whichever detector runs. It reads the per-key activations or posteriors for the expected pitches with a lower threshold inside a timing window around each expected onset. Wrong notes are still reported at the normal, untouched threshold.

## Comparison

| Approach | Piano accuracy (source) | Latency | Browser feasibility | Size | Licence | Maintenance |
|---|---|---|---|---|---|---|
| **Calibrated NMF templates + onset detector** (own TS code) | No published number for this setup. Real-time NMF transcription with fixed learned templates is shown in [Dessein 2010][dessein]. Our numbers must be measured. | Window + hop + ~3 ms quantum, ~40–90 ms (design estimate) | High: plain JS/TS in an AudioWorklet or Worker, no dependencies | ~61 templates × a few hundred bins (KB) | Ours | Ours |
| **basic-pitch-ts** ([repo][bpts]) | MAESTRO Fno **70.9%**, F (with offsets) **10.5%** vs OaF 95.2% / 36.4% ([paper, Table 3][bp-paper]) | Fixed 43,844-sample (~2 s) input at 22,050 Hz, 256-sample hop (~11.6 ms frames) ([inference.ts][bpts-inf]). Not streaming ([maintainer][bp-issue19]). | Works (TF.js graph model) but is offline-oriented. Depends on `@tensorflow/tfjs ^3.2.0` ([npm][bpts-npm]); current tfjs is 4.22.0. | 16,782 params ([paper §3][bp-paper]); weights 742 KB + 175 KB JSON ([model dir][bpts-model]) | Apache-2.0 | npm 1.0.1 (registry modified 2025-08); repo last push 2023-05 |
| **Magenta Onsets & Frames** (`@magenta/music`) | OaF MAESTRO Fno 95.2% ([basic-pitch paper][bp-paper]). The unidirectional browser checkpoint's accuracy is **(unverified)**. | 16 kHz, 512 hop (32 ms frames) ([constants.ts][mm-const]). The API takes a whole buffer or file ([model.ts][mm-model]), not a stream. | Offline only, through the public API | `onsets_frames_uni` 60 MB, `_q2` 30 MB ([checkpoints.json][mm-ckpt]) | Apache-2.0 | Last npm release 1.23.1, 2021-11-01 (stale) |
| **ByteDance high-res (Kong et al.)** | Onset F1 **96.72%** MAESTRO ([paper][kong]) | 16 kHz, 10 ms hop, **biGRU** (non-causal) on 10 s segments ([paper §V][kong]) | Offline only. Third-party ONNX-in-browser use exists ([Pianolyze, Product Hunt][pianolyze]), with source **(unverified)**. | Checkpoint 171,966,578 bytes ([Zenodo][kong-ckpt]) | Apache-2.0 ([README][kong-repo]). Inference package MIT ([repo][kong-inf]). | Repo archived (GitHub API) |
| **Mobile-AMT** (Yamaha, EUSIPCO 2024) | Note F1 **96.30%** MAESTRO, 5.9M params ([paper Table IV][mobileamt]) | Claimed 174 ms. [Hu et al.][jku] report an oversight that makes it 10 s in practice. | Says it runs RTF < 1 on one mobile CPU core, using ONNX Runtime ([paper][mobileamt]) | 5.9M params | No public code found **(unverified)** | — |
| **JKU minimum-latency adaptation** (Hu et al., ISMIR 2025) | Strictly causal Mobile-AMT variants. Accuracy drops versus non-causal ([paper][jku]). | Targets < 30 ms. Asymmetric windows with 10–50 ms delay are explored. | Unknown. Small CNN+LSTM, could be exported to ONNX **(unverified)**. | Several sizes | Paper record CC-BY-4.0 ([Zenodo][jku-zen]). Code and weights: [huispaty/rtt](https://github.com/huispaty/rtt), Apache-2.0 (see `low-latency-models.md`). | New (2025) |
| **Streaming seq2seq** (Wei et al. 2025) | Note F1 **96.52%**, with offsets 89.44% ([paper Table 3][stream]) | **380 ms** | Autoregressive transformer decoder, heavy for a browser. Code **(unverified)**. | — | — | Research code only |
| **essentia.js MultiPitchKlapuri** | Generic multi-pitch "melodic lines" estimator ([Essentia ref][ess-klapuri]). No piano benchmark found. | Frame-based | Present in the essentia.js build ([included_algos.md][ess-algos]) as WASM | WASM bundle (several MB, **unverified**) | **AGPL-3.0** ([repo][essjs]) | Active (last push 2025-12) |

## Details per option

### 1. Calibrated template decomposition (primary)

- **Method.** Non-negative decomposition projects each incoming spectrum onto a fixed basis of templates learned offline, which allows real-time transcription ([Dessein et al. 2010, HAL][dessein]). With a β-divergence cost (β ≈ 0.5–1) and a sparsity penalty, the per-frame update is a handful of multiplicative iterations over 61 templates, which is cheap.
- **Why it fits.** General-purpose models have to cope with any piano, room and microphone. We have exactly one timbre (one keyboard, one voice preset), a direct electrical signal, and 61 keys ([Yamaha spec][psr-spec]). A one-time recording per key gives templates that match the real partials, including the keyboard's sample-based quirks.
- **Templates.** Learn 1–3 templates per key: the attack spectrum and the sustained or decayed spectrum. The sustained notes of a sample-playback keyboard change spectral shape as they decay. Optionally also store each key's RMS decay curve.
- **Front end.** Use a log-frequency spectrogram: an STFT (e.g. 2048–4096 samples at 48 kHz, hop 256–512) folded into semitone or third-semitone bins, or a CQT. Low notes are the hard case. Adjacent semitones near C2 (~65 Hz) are only about 3.9 Hz apart, so a short window cannot separate their fundamentals. The templates' upper partials do the disambiguation instead. This is a physics constraint, not a library choice.
- **Onsets.** Use per-pitch-band spectral flux to detect re-strikes of a held note, which activations alone smooth over. Report "note on" when an activation crosses its threshold **and** an onset is detected, and "note off" when the activation falls below a lower (hysteresis) threshold.
- **Octave errors.** NMF tends to explain a note's 2nd harmonic with the octave-above template. Fit the templates jointly (all keys at once) and use sparsity. A post-rule can then drop a detected key k+12 whose activation is explained by key k's template within a ratio learned during calibration.
- **Existing JS code.** I found no maintained JS/WASM library that implements template NMF for transcription. It is a few hundred lines of TypeScript (FFT, binning, multiplicative updates). An FFT can come from a small library or a hand-written radix-2 implementation.

### 2. Spotify basic-pitch / basic-pitch-ts (fallback)

- The model is fully convolutional, instrument-agnostic, and outputs frame, onset and contour posteriors ([paper][bp-paper]). Constants: 22,050 Hz, `FFT_HOP` 256, 88 note bins from 27.5 Hz, 2 s training window ([constants.py][bp-const]). The TF.js graph input is fixed at `[-1, 43844, 1]` ([model.json][bpts-model]), and the TS code frames audio with a 30-frame overlap ([inference.ts][bpts-inf]).
- **Accuracy on piano.** Against Onsets and Frames on MAESTRO it scores Fno 70.9 vs 95.2 and frame Acc 37.5 vs 43.8. The authors attribute most of the gap to onset detection ([paper §4.3][bp-paper]).
- **Streaming.** A maintainer says the post-processing "expects the output from fully processing the audio" and that real-time use would need a "major change" ([basic-pitch #19][bp-issue19], [basic-pitch-ts #12][bpts-issue12]). The same thread mentions inference ~3× faster than real time on a mid-range Chromebook, a figure the maintainer flagged as needing confirmation. Each sliding-window call reprocesses about 2 s of audio, so hopping every 100 ms costs about 20× the offline compute. Whether WebGL or WebGPU in Chrome or Firefox on Linux keeps up is **(unverified)**.
- **Use in this app.** (a) As an independent second opinion on held notes, at reduced frequency (e.g. every 250–500 ms), reading the raw note posteriors, not `outputToNotesPoly`. (b) Scoring a whole take after it ends. Resample to 22,050 Hz in the Worker.

### 3. Magenta Onsets and Frames (magenta-js)

- The paper uses bidirectional LSTMs. Its ablations include forward-only LSTMs, and it notes these could support online transcription ([OaF paper][oaf]). The JS checkpoints include `onsets_frames_uni` (60 MB) and a 2-byte-quantised 30 MB variant ([checkpoints.json][mm-ckpt]).
- The public API offers `transcribeFromAudioBuffer`, `...File`, `...URL` and `transcribeFromMelSpec` with `chunkLength` 250 frames ([model.ts][mm-model]): batch, not streaming. Streaming would mean driving the TF.js graph yourself and carrying LSTM state across calls **(unverified feasibility)**.
- The last `@magenta/music` release is from 2021, so it is effectively unmaintained.

### 4. ByteDance high-resolution piano transcription (Kong et al.)

- It regresses precise onset and offset times and reaches onset F1 96.72% on MAESTRO. Input is 16 kHz mono with a 10 ms hop over 10 s clips, a CNN followed by **biGRU** layers ([paper][kong]). The bidirectional recurrence needs future context, so it is offline unless retrained as a causal model.
- The checkpoint is 172 MB ([Zenodo][kong-ckpt]). Pianolyze reportedly runs it in-browser with ONNX Runtime and Web Workers ([Product Hunt][pianolyze]). That source is not public **(unverified)**. onnxruntime-web provides WASM and WebGPU backends ([docs][ort-web]). A third-party ONNX export of a different piano model (Transkun) exists on Hugging Face ([TuesdayCrowd/transkun-onnx][transkun-onnx]); I have not checked its quality **(unverified)**.
- **Use in this app:** none for live detection. At most an offline "analyse this recording" feature later.

### 5. Newer streaming / low-latency models (2023–2026)

- **Mobile-AMT** ([Kusaka & Maezawa, EUSIPCO 2024][mobileamt]): an online variant of the Kong model with efficient convolutions and causal recurrent layers. 5.9M params, F1 96.30, claimed 174 ms latency, RTF < 1 on one mobile CPU core, and trained with augmentation for in-the-wild recordings. No public code found.
- **Hu, Peter, Schlüter & Widmer, ISMIR 2025** ([arXiv 2509.07586][jku]): removes all non-causal processing from Mobile-AMT. They find a "squeeze" operation that silently adds 10 s of latency, and study asymmetric analysis windows with 10–50 ms delay. Accuracy drops under strict causality, with a trade-off against window delay. Code and weights are public at [huispaty/rtt](https://github.com/huispaty/rtt) (Apache-2.0); see `low-latency-models.md` for its accuracy.
- **Wei et al. 2025** ([arXiv 2503.01362][stream]): streaming encoder plus autoregressive transformer decoder, 380 ms latency, note F1 96.52. Too heavy and too slow for our feedback budget.
- **Takeaway:** published online piano models sit at about 160–380 ms of algorithmic latency ([Hu et al. intro][jku]), and none ships a browser build. A causal JKU-style model exported to ONNX is the most promising future upgrade, if its code becomes available.

### 6. Other DSP options

- **Harmonic-sum / Klapuri-style iterative estimation.** Essentia's `MultiPitchKlapuri` is in the essentia.js WASM build ([included_algos.md][ess-algos]). It targets "melodic lines" in general polyphonic music ([reference][ess-klapuri]) and is not tuned for dense piano chords. essentia.js is **AGPL-3.0** ([repo][essjs]). That is acceptable for a private local app but worth noting.
- **CQT multi-pitch with peak picking.** Simple, but suffers from harmonic overlap and octave errors in chords. Template NMF on CQT bins is strictly better when templates are available.

## Real-time concerns

- **Capture.** Request `getUserMedia({ audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false } })` ([MDN constraints][mdn-constraints]). Voice processing distorts music. The AudioWorklet processes 128-frame render quanta ([Web Audio spec][webaudio-quantum]), about 2.7 ms at 48 kHz. Create the `AudioContext` with `latencyHint: "interactive"`.
- **Sample rate.** Capture at the device rate (usually 48 kHz) and resample in the Worker for any model that needs 22,050 Hz (basic-pitch) or 16 kHz (OaF/Kong). Firefox has historically rejected connecting a `MediaStreamSource` to an `AudioContext` with a different sample rate **(unverified for current versions)**.
- **Threading.** The AudioWorklet only copies samples into a `SharedArrayBuffer` ring buffer, which needs cross-origin isolation (COOP/COEP headers from our Node server). If isolation isn't set, it posts the samples to a Worker instead. FFT and NMF run in a Worker, and TF.js or ORT models run in a separate Worker.
- **Latency budget (target < 100 ms key-to-feedback).** OS and line-in input ~5–20 ms **(unverified, depends on PipeWire/ALSA)**, plus analysis window centre ~20–45 ms, plus hop ≤ 10 ms, plus compute < 5 ms (NMF), plus UI frame ~16 ms. Result: about 50–95 ms. basic-pitch sliding cannot meet this budget.
- **Sustained and decaying notes.** Activations fall as notes decay. Use per-key, time-since-onset-aware off-thresholds (from the calibration decay curves) so long notes are not cut early. Use onset flux to catch re-strikes.
- **Keyboard settings.** Calibration is tied to the selected voice, and to transpose/octave settings if the keyboard has them **(unverified for PSR-F52)**. Store the voice with the calibration, and detect drift (residual error rising) to prompt recalibration.

## Recommended architecture

```
line-in ─▶ getUserMedia (no AEC/NS/AGC) ─▶ AudioWorklet (copy to ring buffer)
                                              │
                         ┌────────────────────┴───────────────────┐
                    Detector Worker (always on)            Model Worker (optional)
                    STFT→log-freq bins                     resample 22.05 kHz
                    NMF activations a[k,t] (61 keys)       basic-pitch posteriors
                    spectral-flux onsets o[k,t]            every 250–500 ms / post-take
                    note state machine (on/held/off)
                         │                                        │
                         └──────────▶ Note events + per-key scores ◀┘
                                              │
                          Verification layer (toggle) ─▶ UI feedback, stats (SQLite)
```

1. **Calibration (one-time, ~3–5 min).** Guided: play each of the 61 keys at mezzo-forte for ~1.5 s, then silence. Store attack and sustain templates, the decay curve, the noise floor and a gain reference. Then play a few known chords to learn per-key thresholds and octave-ambiguity ratios. Save to SQLite, keyed by keyboard voice.
2. **General detector (always on, needs no song).** Per frame: compute the spectrum, then NMF activations over all 61 keys, then hysteresis thresholds plus onset gating, then note events. Thresholds are per key, from calibration.
3. **Verification mode (toggle).** Given the expected notes E(t) at the current score position:
   - For each expected pitch p within a timing window around its expected onset (e.g. −100/+300 ms), accept it if `a[p,t] ≥ θ_p × λ` (λ ≈ 0.5–0.7) **and** there is onset evidence for p (or for a held note, continuous activation). This is the "lowered threshold" prior.
   - Optionally re-run the NMF with priors: down-weight the sparsity penalty for expected keys, keeping all 61 keys in the dictionary. Never drop non-expected keys, or wrong notes become invisible.
   - Report wrong notes only from the general detector at full threshold, so the prior cannot invent errors and cannot hide them.
   - For octave confusions involving an expected note (p vs p±12), prefer the expected one only if the calibration ratio says the evidence is ambiguous.
   - If basic-pitch runs, average its posterior for p into the score as a second opinion (post-take or slow cadence).
4. **Evaluation harness (build first).** Synthesise test audio by mixing the calibration recordings according to MIDI files (chords, two hands, repeated notes, pedal-like overlaps). This gives exact ground truth for tuning thresholds, β, window size and λ. Then check against a few real recorded takes. Report note-onset precision, recall and F1, plus measured latency.

## Open risks

- **Accuracy of the primary approach is unproven for this keyboard.** NMF benchmarks are on acoustic pianos, and none use a single calibrated sample-based voice. The harness must decide whether it is good enough. If it is not, a small piano-specific causal model is the next step.
- **Bass-register resolution and latency.** Separating low semitones quickly depends on upper partials. Templates help, but low chords may need longer windows (more latency).
- **Sample-playback quirks.** The keyboard may use one multisample across several keys, or loop and crossfade it. Templates may then differ between neighbours less than an acoustic piano's would, and the decay shape may vary with velocity. **(unverified)**
- **Mixing nonlinearity / 32-voice polyphony.** The keyboard's 32-note max polyphony ([Yamaha spec][psr-spec]) and any output limiting can change chord spectra versus summed single notes.
- **basic-pitch-ts dependency age** (tfjs 3.x) and its 2 s window cost in a browser on Linux GPUs are not measured.
- **No public code** for Mobile-AMT or Pianolyze could be confirmed. The JKU causal baseline is public ([huispaty/rtt](https://github.com/huispaty/rtt)); see `low-latency-models.md`.
- **Cross-origin isolation** is needed for `SharedArrayBuffer`. Without it, fall back to `postMessage`, which adds a little latency.

## Sources

[bp-paper]: https://arxiv.org/abs/2203.09893
[bp-const]: https://github.com/spotify/basic-pitch/blob/main/basic_pitch/constants.py
[bp-issue19]: https://github.com/spotify/basic-pitch/issues/19
[bpts]: https://github.com/spotify/basic-pitch-ts
[bpts-inf]: https://github.com/spotify/basic-pitch-ts/blob/main/src/inference.ts
[bpts-model]: https://github.com/spotify/basic-pitch-ts/tree/main/model
[bpts-npm]: https://www.npmjs.com/package/@spotify/basic-pitch
[bpts-issue12]: https://github.com/spotify/basic-pitch-ts/issues/12
[oaf]: https://arxiv.org/abs/1710.11153
[mm-const]: https://github.com/magenta/magenta-js/blob/master/music/src/transcription/constants.ts
[mm-model]: https://github.com/magenta/magenta-js/blob/master/music/src/transcription/model.ts
[mm-ckpt]: https://github.com/magenta/magenta-js/blob/master/music/checkpoints/checkpoints.json
[kong]: https://arxiv.org/abs/2010.01815
[kong-repo]: https://github.com/bytedance/piano_transcription
[kong-inf]: https://github.com/qiuqiangkong/piano_transcription_inference
[kong-ckpt]: https://zenodo.org/record/4034264
[pianolyze]: https://www.producthunt.com/posts/1033775
[transkun-onnx]: https://huggingface.co/TuesdayCrowd/transkun-onnx
[ort-web]: https://onnxruntime.ai/docs/tutorials/web/
[mobileamt]: https://eurasip.org/Proceedings/Eusipco/Eusipco2024/pdfs/0000036.pdf
[jku]: https://arxiv.org/abs/2509.07586
[jku-zen]: https://zenodo.org/records/17706339
[stream]: https://arxiv.org/abs/2503.01362
[dessein]: https://hal.archives-ouvertes.fr/hal-00708682
[ess-klapuri]: https://essentia.upf.edu/reference/std_MultiPitchKlapuri.html
[ess-algos]: https://github.com/MTG/essentia.js/blob/master/src/python/included_algos.md
[essjs]: https://github.com/MTG/essentia.js
[psr-spec]: https://europe.yamaha.com/en/musical-instruments/keyboards/products/portable-keyboards/psr-f52/specs.html
[mdn-constraints]: https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints
[webaudio-quantum]: https://www.w3.org/TR/webaudio/#render-quantum

- Bittner et al., *A Lightweight Instrument-Agnostic Model for Polyphonic Note Transcription and Multipitch Estimation*, ICASSP 2022: <https://arxiv.org/abs/2203.09893>
- basic-pitch (Python): <https://github.com/spotify/basic-pitch>, constants: <https://github.com/spotify/basic-pitch/blob/main/basic_pitch/constants.py>, real-time issue: <https://github.com/spotify/basic-pitch/issues/19>
- basic-pitch-ts: <https://github.com/spotify/basic-pitch-ts>, issue #12: <https://github.com/spotify/basic-pitch-ts/issues/12>, npm: <https://www.npmjs.com/package/@spotify/basic-pitch>
- Hawthorne et al., *Onsets and Frames*, ISMIR 2018: <https://arxiv.org/abs/1710.11153>
- magenta-js transcription source and checkpoints: <https://github.com/magenta/magenta-js/tree/master/music/src/transcription>, <https://github.com/magenta/magenta-js/blob/master/music/checkpoints/checkpoints.json>
- Kong et al., *High-resolution Piano Transcription with Pedals by Regressing Onset and Offset Times*: <https://arxiv.org/abs/2010.01815>; code <https://github.com/bytedance/piano_transcription>; inference <https://github.com/qiuqiangkong/piano_transcription_inference>; checkpoint <https://zenodo.org/record/4034264>
- Kusaka & Maezawa, *Mobile-AMT*, EUSIPCO 2024: <https://eurasip.org/Proceedings/Eusipco/Eusipco2024/pdfs/0000036.pdf>
- Hu, Peter, Schlüter & Widmer, *Exploring System Adaptations for Minimum Latency Real-Time Piano Transcription*, ISMIR 2025: <https://arxiv.org/abs/2509.07586>, <https://zenodo.org/records/17706339>
- Wei, Zhao, Wu & Yoshii, *Streaming Piano Transcription Based on Consistent Onset and Offset Decoding with Sustain Pedal Detection*, 2025: <https://arxiv.org/abs/2503.01362>
- Dessein, Cont & Lemaitre, *Real-time polyphonic music transcription with non-negative matrix factorization and beta-divergence*, ISMIR 2010: <https://hal.archives-ouvertes.fr/hal-00708682>
- Essentia MultiPitchKlapuri: <https://essentia.upf.edu/reference/std_MultiPitchKlapuri.html>; essentia.js: <https://github.com/MTG/essentia.js>
- onnxruntime-web: <https://onnxruntime.ai/docs/tutorials/web/>
- Pianolyze (third-party claim of ORT + ByteDance model in-browser): <https://www.producthunt.com/posts/1033775>
- Transkun ONNX export (third party): <https://huggingface.co/TuesdayCrowd/transkun-onnx>
- Yamaha PSR-F52 specs: <https://europe.yamaha.com/en/musical-instruments/keyboards/products/portable-keyboards/psr-f52/specs.html>
- Web Audio API render quantum: <https://www.w3.org/TR/webaudio/#render-quantum>; MDN MediaTrackConstraints: <https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints>
