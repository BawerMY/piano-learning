# Low-latency piano models: Mobile-AMT vs JKU minimum-latency vs key profiles

Research date: 2026-12-12. This follows up the "newer streaming / low-latency models" section of [polyphonic-note-detection.md](polyphonic-note-detection.md), which left gaps marked (unverified).

## TL;DR (plain language)

- **Mobile-AMT (Yamaha, 2024)** is accurate on recordings of real pianos: it gets about 96% of notes right on the standard test set. But **its code and trained model are not public**, so we can't use it. The JKU group also showed that its claimed 174 ms delay is wrong. One part of it looks at 10 seconds of audio at once, so it is not truly live as built.
- **JKU minimum-latency model (2025)** is a cut-down, strictly "live" version of Mobile-AMT. **Its code and one trained model are public** ([huispaty/rtt][rtt], Apache-2.0), and its built-in delay is only about 10–20 ms. The catch is accuracy. The released model finds roughly **4 in 10 notes correctly**, even when its timing is judged with 30 ms of slack (note F1 ≈ 37–38% on the standard test set). It was trained only on recordings of one Yamaha grand piano, not on a cheap keyboard like ours. As it stands, it would mark many correct notes wrong and invent notes the player never pressed.
- **Key profiles** (the plan already recommended: record each of the user's 61 keys once, then split each sound into those recordings) are still the best first step. It is cheap, needs no model download and no licence worries, and it is tuned to the exact keyboard we have. Its accuracy is still unmeasured, but the problem it solves is much easier: one known instrument on a clean cable.
- **Verdict:** don't adopt either model now. One small spike *is* worth it: run the public JKU model offline (Python, no browser work) on a few recordings of our PSR-F52, to get a real number for "how does a published piano model do on our keyboard". If key profiles later struggle with chords, the realistic upgrade path is to **train our own** small JKU-style model on audio built from our own key recordings, not to use either paper's weights.

## Side-by-side

| | **Mobile-AMT** (Kusaka & Maezawa, EUSIPCO 2024) | **JKU causal model** (Hu, Peter, Schlüter & Widmer, ISMIR 2025) | **Key profiles** (calibrated NMF, our plan) |
|---|---|---|---|
| What it is | Lightweight online version of the Kong/ByteDance piano model ([paper §III-A][mamt]) | Mobile-AMT made strictly causal, with shared convolutions and an asymmetric STFT window ([paper §4][jku]) | Each frame's spectrum explained as a mix of 61 recorded key templates ([Dessein 2010][dessein]) |
| Accuracy on MAESTRO (acoustic grand) | Note F1 **96.30%** (50 ms tolerance, mir_eval default); with offsets **76.80%** ([Table IV][mamt]) | Note onset F1 **37.38%** at 30 ms, **31.55%** at 10 ms; with offsets **10.37%** at 30 ms ([Table 4][jku]) | Not applicable (not a trained model) |
| Accuracy on other pianos | IDMT-PIANO-MM (upright/grand/digital pianos, phone mics): **78.84%** without augmentation, **93.15%** with ([Table V][mamt]) | Not evaluated ([paper][jku]) | Unknown. Must be measured on the PSR-F52. |
| Built-in (algorithmic) delay | Claimed **174 ms** ([§IV-B][mamt]). JKU: actually **10 s** as built, because of the SE "squeeze" ([§3.1][jku]). | **~10 ms** window delay (160 samples at 16 kHz) plus a 10 ms hop ([§4.2][jku], [spec_prep.py][rtt-spec]) | Window/2 + hop, **~40–90 ms** (design estimate) |
| Compute | RTF 0.25 on one i9 core (native ONNX Runtime), 129 MB peak memory ([§V-B][mamt]) | Not measured by the authors ("future work", [§5][jku]). My estimate: ~12.5 M multiply-adds per 10 ms frame. | Small: a few multiplicative updates over 61 templates |
| Size | 5.9 M params ([Table IV][mamt]) | ~5.5 M params (my count from [models.py][rtt-models]). Checkpoint 67.8 MB (Lightning, includes optimizer state). | KB |
| Code / weights | **None found** | **Both public**: [huispaty/rtt][rtt], Apache-2.0 | Ours |
| Training data | MAESTRO v3, + Pianoteq renders, + noise/room/mic augmentation ([§IV][mamt]) | MAESTRO v3 only, no augmentation ([§4][jku]) | The user's 61 keys |
| Fit for a sample-based keyboard on line-in | Robust to other pianos *if* trained with augmentation, but we have no weights | Untested on anything but MAESTRO | Built for exactly this case |
| Effort to ship in browser | Would have to be re-implemented and trained from scratch | Rewrite for streaming, export to ONNX, port the mel front end to JS: **days**. Accuracy problem remains. | **Days**, pure TS, no dependencies |
| Main risk | No weights; 174 ms is already over half our budget | Poor accuracy; MAESTRO-only timbre | Chord accuracy unknown; low-note resolution |

## How to read the accuracy numbers (important)

The two papers score accuracy in different ways, so their headline numbers can't be compared directly.

- **Mobile-AMT's 96.30%** uses mir_eval's default: a note counts as correct if its start is within **±50 ms** of the truth ([§IV-A][mamt]). The model was also allowed 174 ms of look-ahead, meaning it "listens" about 0.17 s into the future before deciding.
- **JKU scores at ±10, ±20 and ±30 ms** on purpose. Their argument is that a ±50 ms window "might mask latency issues by crediting the model for detections that would feel delayed" ([§4.1][jku]). They report no number at ±50 ms for their final model.
- JKU re-implemented Mobile-AMT and trained it for 2000 epochs. Under their stricter scoring, it got **66.80%** at 30 ms and **18.26%** at 10 ms ([Table 4][jku]). Part of the 96%→67% gap comes from the stricter tolerance, and part from their shorter training run (unverified which dominates).
- For our app, ±30–50 ms is the honest yardstick. A beginner practice tool needs "did you press the right keys, roughly on time", not studio-grade timing. By that yardstick, the JKU model's ~37% is still poor.

## Mobile-AMT in detail

Source: [Kusaka & Maezawa, EUSIPCO 2024][mamt] (5 pages; all facts below are from the PDF unless marked).

**Architecture.**
- Derived from the Kong et al. "regression" model ([ref 3 in paper][mamt]). It keeps three acoustic stacks (frame, onset, velocity) and drops the offset stack. The offset output is instead conditioned on the frame and onset outputs, and that path is "skipped during inference" ([Fig. 1][mamt]).
- Each acoustic stack ([Table I][mamt]) is:
  - one Conv2d (3×3, 32 channels, frequency stride 2);
  - seven MBConv blocks (MobileNetV3 style: 1×1 expand, depthwise conv, 1×1 project, expansion ratio 6). The last two blocks have Squeeze-and-Excitation with reduction 8;
  - then flatten (64×15 = 960), Linear 960→512, a **2-layer unidirectional GRU** (hidden 256), and Linear 256→88.
- Output heads are a uni-GRU (hidden 256), a linear layer and a sigmoid. BatchNorm and ReLU follow every layer ([§IV-B][mamt]).
- **Causality:** the GRUs are unidirectional, so they carry state forward. The convolutions are *centred* in time, with a temporal receptive field of r = 9 frames, i.e. 4 frames of look-ahead (§III-A; JKU confirms "4 frames into the past and 4 frames into the future", [§4.2][jku]).

**Input.**
- Mono, resampled to 16 kHz, high-pass at 30 Hz.
- STFT with a 2048-sample Hann window (N), hop 320 (H = 20 ms), 229-bin log-mel.
- Trained on random 10 s segments ([§IV-B][mamt]).

**Latency as they define it.**
- L = N/2 + H(r+2)/2. That is half a window, plus convolution look-ahead, plus peak-picking and time-shift in post-processing ([eqs. 1–2][mamt]). With their settings: 64 ms + 110 ms = **174 ms**.
- This is algorithmic latency only. Compute time is reported separately as a real-time factor (RTF).
- Their online loop puts mel frames into a buffer of size r and predicts the centre frame ([§III-A][mamt]).

**Compute.**
- MBConv cuts the CNN's multiply-adds by 36.0%. The whole model is 82.9% cheaper than the original Kong model ([§III-A][mamt]). The paper gives no absolute MAC/FLOP figure.
- Measured with ONNX Runtime on **one CPU core**: RTF **0.25** on a 2019 MacBook Pro i9, 0.35 on a 2019 iPad Pro, 0.6 on a Pixel 6. Peak memory was 129 MB on the MacBook ([§V-B][mamt]).
- RTF 0.25 at a 20 ms hop is roughly **5 ms of compute per frame** (my arithmetic).

**Accuracy** ([Table IV][mamt], MAESTRO test set, 50 ms tolerance):

| Model | Online | Latency | Params | Note F1 | +offset F1 | +offset+vel F1 |
|---|---|---|---|---|---|---|
| Mobile-AMT | ✓ | 174 ms | 5.9 M | 96.30 | 76.80 | 75.53 |
| Kong regression (offline) | – | – | 20.2 M | 96.72 | 82.47 | 80.92 |
| Onsets & Frames (offline) | – | – | 18.3 M | 95.32 | 80.50 | 77.54 |
| AR model (Kwon) | ✓ | 160 ms | 6.1 M | 94.38 | 74.03 | – |
| Onsets & Velocities | ✓ | 4–9 s | 3.1 M | 96.78 | – | – |

- No frame-level F1 is reported.
- No accuracy-vs-latency sweep is reported; there is only the single 174 ms operating point.

**Robustness / other pianos.** The augmentation targets four shifts ([Table II/III][mamt]):

| Shift | What they do |
|---|---|
| Timbre | Choose randomly between original MAESTRO, a re-recorded "Studio MAESTRO", and Pianoteq renders (Steinway D NY/Hamburg, YC5); then ±10 cent pitch shift |
| Room | Room impulse responses (271 RIRs) |
| Noise | LibriSpeech speech plus environmental and stationary noise |
| Recording setup | Microphone/device impulse responses (66 vintage mics, 5 phone-class devices); occasional clipping |

- **Test set:** IDMT-PIANO-MM, which is upright, grand and digital pianos in 8 rooms, recorded with phones and tablets ([§IV-A][mamt]).
- **Without augmentation:** note F1 **78.84 ± 14.23**.
- **With augmentation:** **92.94–93.15** ([Table V][mamt]).
- **Most important single augmentation:** sampling between piano sources. Removing it drops F1 from 92.20 to 86.43 ([Table VI][mamt]). For us this is the key finding: **a model trained on one acoustic piano loses ~17 F1 points on other pianos, and timbre variety is what fixes it.**
- Our line-in signal removes the room, noise and microphone shifts. Only the timbre shift is left, and it is the largest one.

**Training.**
- Batch 16, Adam at lr 1e-3 with a cosine schedule.
- Without augmentation: 3k epochs, **1.1 days on one A100 80 GB**. With augmentation: 10k–13k epochs ([§IV-B, Table V][mamt]).

**Code and weights.**
- No URL in the paper. I searched GitHub, Hugging Face, Google Scholar and OpenReview ([openreview][mamt-or]) and found no repository or checkpoint.
- One search snippet pointed to `bytedance/piano_transcription`. That repository is the Kong base model, not Mobile-AMT.
- Status: **not public (as far as I could find)**.

**Follow-up from the same authors.**
- Kusaka & Maezawa have an ISMIR 2026 paper, *"Low-Latency Real-Time Automatic Music Transcription with Band-Split RNN and Temporal Lookahead"* ([ISMIR 2026 accepted papers][ismir26]), covering piano and guitar.
- I found no PDF, numbers or code for it. Yamaha's news page returned 403 to my fetch. Worth checking again once the proceedings are out **(unverified)**.

## JKU minimum-latency model in detail

Source: [Hu, Peter, Schlüter & Widmer, ISMIR 2025, arXiv 2509.07586][jku] (camera-ready on [Zenodo][jku-zen], CC BY 4.0). Code: [github.com/huispaty/rtt][rtt].

**Goal.** Latency under 30 ms as a minimum requirement, with 10 ms as the target ([§1][jku]). That target comes from playing digital instruments. It is stricter than our ~100 ms key-to-feedback budget.

**The "squeeze" critique of Mobile-AMT** ([§3.1][jku]).
- Mobile-AMT's SE layers do global average pooling "over all spatial dimensions". The time axis is one of those dimensions, so every frame's output depends on the whole input block. Mobile-AMT is trained and run on 10 s blocks, so "the squeeze operation adds 10 seconds of latency, which is not accounted for in the authors' calculations."
- *My reading:* the paper describes a frame-by-frame loop with a 9-frame buffer. If run that way, SE would pool over only that buffer. That would not be a 10 s delay; it would be a mismatch between training and inference, with unknown accuracy cost. Either way, the reported 96.30% was not measured under a truly 174 ms streaming setup **(unverified; the paper does not say which mode produced Table IV)**.
- **Other non-causal parts JKU removes:**
  - **Regression "triangle" targets.** Onset/offset labels ramp up before the event, so the model must see the future. Peak-picking also needs future frames ([§3.2, §4.1][jku]).
  - **Centred STFT windows.** These add half a window, 64 ms, before anything is known ([§4.2][jku]).
  - **Centred convolutions** (4 future frames).

**Their changes.**
- **Targets and loss.** Binary per-frame onset/offset targets (only the frame nearest the annotation is positive). Positives weighted ×10 in BCE; a shift-tolerant loss was also tested ([§4.1][jku]).
- **Causal post-processing.** An onset fires when a frame crosses the threshold and the previous frame did not. Re-onsets within a minimum gap are suppressed. A note ends at whichever comes first: an offset activation or frame inactivity ([§4.1][jku]; implementation in [postprocessing.py][rtt-post]).
- **Asymmetric STFT window.**
  - The 2048-sample window is kept, so frequency resolution is unchanged. It is shifted so that it ends only *n_s* samples after the reference time; the window tapers over 2048−n_s samples before that point and n_s after it ([§4.2, Fig. 1][jku]).
  - A plain Hann window shifted to 10 ms delay gets ~0% F1, because the most recent audio is tapered to zero ([Table 2][jku]).
  - The cost is about 20 dB more spectral leakage at n_s = 160 ([§4.2][jku]).
- **Causal convolutions.** The receptive field of 9 frames now looks 8 frames into the past. SE layers are removed ([§4.2][jku]).
- **Architecture** ([§4.3–4.4][jku]):
  - Velocity conditioning on onsets is removed (A2), which strongly improves onsets.
  - Convolutions are shared across the frame, onset and velocity stacks (A5). This halves compute, "from 320 to 160 GFLOPs for 3 seconds of input" ([§5][jku]).
  - The released code shares the first block through `mbconv6`. Each stack keeps its own `mbconv7–8`, `fc9` and 2-layer GRU ([models.py][rtt-models]).
- **Input.** 16 kHz; 2048-sample asymmetric window with 160-sample delay; hop 160 (10 ms, double Mobile-AMT's frame rate); 229 mel bins from 30 Hz to 8 kHz; magnitude spectrum; `log1p(1000·x)` ([spec_prep.py][rtt-spec], [models.py][rtt-models]).
- **Recurrent state.** Per stack, a 2-layer GRU (256 hidden). Plus a 1-layer frame GRU and a 1-layer offset GRU (input 176, hidden 256). That is **8 GRU hidden-state tensors to carry** between frames when streaming ([models.py][rtt-models]).

**Parameters and compute (my calculation from the released code; not stated in the paper).**
- Params ≈ **5.55 M**. The unshared Mobile-AMT-style variant without SE comes to ≈ 5.69 M, consistent with Mobile-AMT's 5.9 M including SE.
- **≈ 12.5 M multiply-adds per 10 ms frame** if convolutions are run incrementally, which is about **1.25 GMAC/s** in real time.
- The paper's "160 GFLOPs for 3 s" works out to ~530 MFLOPs per frame. That is ~40× my figure; it would match if it were measured over a batch of 16 segments **(unverified)**.
- Over 80% of my estimate is the `fc9` (960→512) and GRU matrix-vector products, repeated in three stacks.

**Latency as they define it.**
- Algorithmic: window delay n_s (10 ms in the released configuration) plus hop quantisation (≤10 ms).
- Compute time across hardware was **not measured**; it is explicitly left as future work ([§5][jku]).

**Accuracy–latency trade-off** (MAESTRO v3 *validation*, 500-epoch runs, causal model, note-onset F1 % at the given evaluation tolerance; [Table 2][jku]):

| Window (delay) | 10 ms tol. | 20 ms tol. | 30 ms tol. |
|---|---|---|---|
| Centred Hann (64 ms) | 17.43 | 34.65 | 39.86 |
| Hann shifted to 10 ms | 0.00 | 0.00 | 0.04 |
| Asymmetric, 10 ms | 22.25 | 25.21 | 25.84 |
| Asymmetric, 20 ms | 28.61 | 33.76 | 34.65 |
| Asymmetric, 30 ms | 27.61 | 37.91 | 39.43 |
| Asymmetric, 40 ms | 24.39 | 37.51 | 39.87 |
| Asymmetric, 50 ms | 20.99 | 36.88 | 40.47 |
| Asymmetric 10 ms + shift-tolerant loss | 0.41 | 1.57 | 11.86 |

- At ±30 ms tolerance, a delay of 30 ms or more matches the centred 64 ms window.
- The released checkpoint uses the **10 ms** setting, which is the *least* accurate asymmetric option. Another 20 ms of window delay would cost little in our ~100 ms budget and add roughly 13 F1 points at 30 ms tolerance **(inference from Table 2; no checkpoint for it)**.

**Final comparison** (2000 epochs; MAESTRO v3 test, note onset F1 %; [Table 4][jku]):

| Tolerance | Causal (JKU) P / R / F1 | Mobile-AMT (JKU re-impl.) P / R / F1 |
|---|---|---|
| 10 ms | 43.51 / 25.60 / **31.55** | 22.70 / 15.57 / 18.26 |
| 20 ms | 50.86 / 29.71 / **36.70** | 59.28 / 41.87 / 48.52 |
| 30 ms | 51.85 / 30.24 / **37.38** | 81.17 / 57.84 / **66.80** |

- With offsets, F1 at 30 ms is 10.37 (causal) vs 15.26 (Mobile-AMT re-impl.).
- The paper reports no frame F1.
- The released [`results.csv`][rtt] has 177 per-piece rows, the size of the MAESTRO v3 test split. Averaging them gives note-onset F1 **38.48 / 37.38 / 31.22** at 30 / 20 / 10 ms and precision **35.46%** at 30 ms (my computation). These are close to Table 4, with lower precision.
- **The authors' diagnosis:** "the largest performance drops are attributed to the shifted window function and the causal convolutions" ([§4.4][jku]). With 10 ms of audio, the lowest two octaves don't even contain one full period of their fundamental ([§5][jku]).

**Training data and augmentation.**
- MAESTRO v3 only, with no augmentation. The 3 s segments are a training choice; note that the released inference script also processes audio in 3 s chunks.
- Most experiments ran 500 epochs (30k updates); the final model ran 2000 epochs ([§4][jku]).
- GPU hours are not stated.

**Robustness to other timbres.** Not evaluated. It was trained on a single Disklavier timbre with no timbre augmentation. Mobile-AMT's own ablation shows a single-timbre model loses ~17 F1 points on other pianos ([Table V][mamt]), so expect the same or worse here **(inference)**.

**Code and weights.**
- **[huispaty/rtt][rtt]**, Apache-2.0. Created 2025-09-21, last push 2025-10-07, 13 stars (GitHub API).
- **Contents:** inference and evaluation code; model code (`CustomAMT`); post-processing; the log-mel front end; and **`ckpts/CustomAMT.ckpt` (67,843,364 bytes)**, a PyTorch Lightning checkpoint. The size suggests it includes optimizer state, since 5.5 M fp32 params alone are ~22 MB.
- **Not included:** the training script (only a stale `train.cpython-39.pyc`), the data pipeline, and the other experiment variants.
- **Not streaming.** `inference.py` cuts audio into 3 s segments with 50% overlap and processes them in batches of 16. A frame-by-frame streaming wrapper would have to be written.
- The weights are trained on MAESTRO (CC BY-NC-SA 4.0). See the licence notes below.

**Later work citing it.**
- [JIT-MPE][jitmpe] (Kobayashi, arXiv 2610.33113, Oct 2026) borrows JKU's asymmetric windows, per its text. It is a causal *multi-pitch* model for mixed ensembles: 86k params, 20 ms frames, about 2.4 ms per frame on one CPU thread. Code and weights are public under MIT ([repo][jitmpe-repo]).
- It reports pitches sounding per frame, not piano note onsets, and it is not piano-specific. It is still worth knowing about: it is ~65× smaller than the JKU model and designed for deadlines.
- [STRAdi][stradi] (violin, ISMIR 2026) cites both papers but does not benchmark against them.

## Browser feasibility (for this app)

**ONNX export with carried state.** The JKU model can be exported: it uses Conv2d (some depthwise), BatchNorm, ReLU, Linear and GRU, all standard ONNX ops. The work involved (my estimate):
1. Write a `StreamingCustomAMT` wrapper. It takes **one new mel frame** plus state and returns probabilities plus new state. The state is:
   - **conv history:** 2 past frames for each of the four 3×3 causal convs (conv1, mbconv3/5/7), at their own channel and frequency sizes;
   - **8 GRU hidden states.**

   Alternatively, keep a 9-frame mel ring buffer and recompute the convs each frame. This is simpler and costs ~9× the small conv part, which is still cheap. GRU states must be carried either way: `torch.onnx.export` of `nn.GRU` with `h0` in and `h_n` out is standard.
2. Re-implement the log-mel front end in TypeScript, bit-close to torchaudio: an asymmetric window (1888-sample rising taper, 160-sample falling taper), `normalized="frame_length"`, magnitude, the torchaudio mel filterbank (HTK, 229 bins, 30 Hz–8 kHz) and `log1p(1000x)`. Then verify it against Python on test audio. Small mismatches here silently ruin accuracy.
3. Port the causal post-processing (around 100 lines) to TypeScript.
4. Resample 48 kHz → 16 kHz in the Worker.

**Per-frame cost on a laptop CPU.**
- Mobile-AMT measured ~5 ms of compute per 20 ms frame on one native i9 core with ONNX Runtime ([§V-B][mamt]). That was with buffer recompute and no shared convolutions.
- The JKU model is ~12.5 M MACs per 10 ms frame (my estimate), and that is dominated by matrix-vector products. onnxruntime-web on WASM with SIMD is typically slower than native **(unverified factor, often quoted as ~2–3×)**. Expect very roughly **3–10 ms per 10 ms frame** on one thread. That is real-time with little headroom on a slow laptop.
- **Mitigations:**
  - Run at a 20 ms hop.
  - Process two frames per call.
  - Use the multi-threaded WASM build. This needs `crossOriginIsolated`, which we already plan for `SharedArrayBuffer`.
  - Quantise to int8. The rtt repo's last commit is titled "added quant fn".
- Per-call overhead in onnxruntime-web is not negligible at 100 calls per second **(unverified)**. **Measure before committing.**

**WebGPU vs WASM.**
- WebGPU doesn't help here. The model is tiny and sequential, so GPU dispatch overhead per frame outweighs the maths. The onnxruntime-web WebGPU operator list ([webgpu-operators.md][ort-webgpu-ops]) has no GRU, so GRU nodes would fall back to CPU anyway.
- **Firefox stable on Linux still lacks WebGPU.** It shipped on Windows in 141 and macOS in 145/147. On Linux it is "Nightly" only, and "Mozilla expects to ship on Linux in 2026" ([gpuweb implementation status, edited May 2026][gpuweb-status]). Chrome on Linux has it for Intel Gen12+ and newer NVIDIA on Wayland only.
- **Use the WASM backend in both browsers.**

**Download size.**
- fp32 ONNX ≈ 22 MB, fp16 ≈ 11 MB, int8 ≈ 6 MB. These are estimates from 5.55 M params, not measured.
- onnxruntime-web's WASM binary adds several MB on top.
- That is acceptable for a local Docker app, since it is served from our own container and cached.

## If we train our own (applies to both, and is the only route for Mobile-AMT)

- **Data.**
  - MAESTRO v3: ~200 h of Disklavier audio with aligned MIDI ([Mobile-AMT §IV-A][mamt]). The download is on the order of 100 GB of WAV **(unverified)**.
  - **Licence:** CC BY-NC-SA 4.0 from Google LLC ([MAESTRO page][maestro]).
  - **What that means for weights in a public repo:** whether trained weights are a "derivative work" of the dataset is legally unsettled **(unverified)**. The cautious reading is to publish them only under non-commercial share-alike terms with attribution, kept separate from Apache/MIT code. The rtt repo publishes MAESTRO-trained weights under a plain Apache-2.0 repo licence; that is their call, not a precedent. For a private, non-commercial practice app this is fine.
- **GPU time.**
  - Mobile-AMT without augmentation: **1.1 days on one A100** for 3k epochs; with augmentation: 10–13k epochs ([§IV-B][mamt]).
  - JKU's epochs are much shorter (500 epochs = 30k updates), and their final model ran 2000 epochs ([§4][jku]).
  - Budget **1–3 GPU-days per run** and several runs to tune. On rented A100s that is low hundreds of dollars **(estimate)**.
  - There is no public training script for either model. The rtt repo has none, so we would write one around `CustomAMT`, borrowing the loss setup described in the paper.
- **Fine-tuning on our keyboard: more realistic than it sounds.**
  - The PSR-F52 plays back stored samples. If we record every key once, we can **render unlimited labelled training audio**: take MAESTRO's MIDI files and mix in our own recorded notes, without needing the user to play hours of labelled music.
  - **Caveats (unverified for the PSR-F52):** how much the keyboard responds to playing strength, its sample looping, the 32-note polyphony limit ([spec][psr-spec]), and any built-in reverb or limiter. Spot-check rendered audio against real recordings of the same passages.
  - This is the same idea as Mobile-AMT's "piano source sampling", which was its single most valuable augmentation ([Table VI][mamt]). Here it is aimed at exactly our timbre.
  - It reuses the key recordings the key-profiles feature already captures, so the work done for key profiles feeds this later.

## Effort and risk

| Option | Effort | Expected accuracy on PSR-F52 | Latency (algorithmic + compute) | Risk |
|---|---|---|---|---|
| Key profiles (NMF) | ~1 week incl. harness | Unknown. Plausibly good for single notes and simple chords, weaker for low/dense chords **(unverified)**. | ~40–90 ms + <5 ms | Medium: chords and low notes |
| JKU checkpoint as-is in browser | ~1–2 weeks (streaming wrapper, ONNX, TS mel, post-processing, perf) | Low: ~37% F1 on its *own* training timbre; likely worse on ours | ~10–20 ms + ~3–10 ms (est.) | High: accuracy too low to grade a beginner fairly |
| JKU architecture, retrained on our key renders (30–50 ms window delay) | ~3–6 weeks + GPU spend | Unknown; best ML upside | ~30–60 ms + ~3–10 ms | High: training pipeline from scratch, data-realism gap |
| Mobile-AMT | Same as above, with no code to start from | Unknown | 174 ms as published (too slow); would need JKU-style fixes anyway | Highest |

## Recommendation

1. **Keep key profiles as the primary detector.** Nothing here changes that.
2. **Don't integrate Mobile-AMT.** It has no code or weights, and its published latency is either 174 ms or effectively 10 s. Recheck the ISMIR 2026 band-split RNN follow-up when the proceedings are online.
3. **Do open one small spike ticket (½–1 day): "Offline JKU baseline on PSR-F52 recordings."**
   - Steps: clone [rtt][rtt], record 3–5 short pieces with known notes from the keyboard, run `inference.py` on CPU, and score note F1 at 30/50 ms.
   - The repo's 3 s segmented script is fine for this.
   - **Load the checkpoint carefully.** It is a pickle-based Lightning checkpoint: run it in an isolated environment and extract a `state_dict` with `torch.load(..., weights_only=True)` if possible.
   - Outcome: a real number for "published model vs our keyboard", and a reference to compare the NMF harness against on the same clips.
4. **Park "train our own causal model on rendered key samples"** as a v2 idea. Open it only if the NMF harness shows chord accuracy problems we can't fix with tuning. If it is opened, start from JKU's architecture and code (Apache-2.0) with a 30–50 ms asymmetric window, not 10 ms, because our budget allows it. Consider JIT-MPE's much smaller design as well.

## Sources

[mamt]: https://eurasip.org/Proceedings/Eusipco/Eusipco2024/pdfs/0000036.pdf
[mamt-or]: https://openreview.net/forum?id=1QTsNlmlDk
[jku]: https://arxiv.org/abs/2509.07586
[jku-zen]: https://zenodo.org/records/17706339
[rtt]: https://github.com/huispaty/rtt
[rtt-models]: https://github.com/huispaty/rtt/blob/main/src/models.py
[rtt-spec]: https://github.com/huispaty/rtt/blob/main/src/spec_prep.py
[rtt-post]: https://github.com/huispaty/rtt/blob/main/src/postprocessing.py
[jitmpe]: https://arxiv.org/abs/2610.33113
[jitmpe-repo]: https://github.com/Frieve-A/jit-mpe
[stradi]: https://arxiv.org/abs/2612.01513
[ismir26]: https://ismir2026.ismir.net/accepted-papers
[dessein]: https://hal.archives-ouvertes.fr/hal-00708682
[maestro]: https://magenta.tensorflow.org/datasets/maestro
[gpuweb-status]: https://github.com/gpuweb/gpuweb/wiki/Implementation-Status
[ort-webgpu-ops]: https://github.com/microsoft/onnxruntime/blob/main/js/web/docs/webgpu-operators.md
[psr-spec]: https://europe.yamaha.com/en/musical-instruments/keyboards/products/portable-keyboards/psr-f52/specs.html

- Kusaka & Maezawa, *Mobile-AMT: Real-time Polyphonic Piano Transcription for In-the-Wild Recordings*, EUSIPCO 2024, pp. 36–40: <https://eurasip.org/Proceedings/Eusipco/Eusipco2024/pdfs/0000036.pdf> (OpenReview: <https://openreview.net/forum?id=1QTsNlmlDk>)
- Hu, Peter, Schlüter & Widmer, *Exploring System Adaptations for Minimum Latency Real-Time Piano Transcription*, ISMIR 2025: <https://arxiv.org/abs/2509.07586>; camera-ready (CC BY 4.0): <https://zenodo.org/records/17706339>
- JKU code and checkpoint (Apache-2.0): <https://github.com/huispaty/rtt>. Files read: `README.md`, `src/models.py`, `src/spec_prep.py`, `src/inference.py`, `src/postprocessing.py`, `requirements.txt`, `results.csv`, plus repo metadata via the GitHub API.
- Kusaka & Maezawa, *Low-Latency Real-Time AMT with Band-Split RNN and Temporal Lookahead*, ISMIR 2026 (listing only): <https://ismir2026.ismir.net/accepted-papers>
- Kobayashi, *JIT-MPE: Just-in-Time Multi-Pitch Estimation under Output Deadlines*, 2026: <https://arxiv.org/abs/2610.33113>; code (MIT): <https://github.com/Frieve-A/jit-mpe>
- Lee, Park & Nam, *STRAdi: Real-Time Violin Transcription for Score Following*, ISMIR 2026: <https://arxiv.org/abs/2612.01513>
- MAESTRO dataset and licence: <https://magenta.tensorflow.org/datasets/maestro>
- WebGPU implementation status (Firefox/Chrome per platform): <https://github.com/gpuweb/gpuweb/wiki/Implementation-Status>
- onnxruntime-web WebGPU operator support: <https://github.com/microsoft/onnxruntime/blob/main/js/web/docs/webgpu-operators.md>
- Dessein, Cont & Lemaitre, real-time NMF transcription, ISMIR 2010: <https://hal.archives-ouvertes.fr/hal-00708682>
- Yamaha PSR-F52 specs: <https://europe.yamaha.com/en/musical-instruments/keyboards/products/portable-keyboards/psr-f52/specs.html>
