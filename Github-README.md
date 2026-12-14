# AI Music Score Simplifier (MuseSimplifier V2.1)

[English](#english) | [中文](#中文)

---

<a id="english"></a>

## Intelligent Graded Music Score Simplification

**Rule engine + MidiBERT-Piano report + Viterbi S-lane continuity**

**Online demo**: [ModelScope Studio](https://www.modelscope.cn/studios/JeffreyZhou2026/AI-Music-Score-Simplifier-05)  
**Source code**: [GitHub](https://github.com/JeffreyZhou798/AI-Music-Score-Simplifier-05)

[![Python 3.10](https://img.shields.io/badge/Python-3.10-green)](https://www.python.org/)
[![Gradio 6.2](https://img.shields.io/badge/Gradio-6.2.0-orange)](https://www.gradio.app/)
[![PyTorch 2.1-2.2](https://img.shields.io/badge/PyTorch-2.1--2.2-red)](https://pytorch.org/)
[![ModelScope](https://img.shields.io/badge/Deploy-ModelScope-blue)](https://www.modelscope.cn/)
[![License](https://img.shields.io/badge/License-MIT-blue)](https://opensource.org/licenses/MIT)

AI Music Score Simplifier converts complex scores into graded simplified versions for music learners. It supports both monophonic single-staff scores, such as violin or flute music, and polyphonic grand-staff scores, such as piano music.

The system does not generate a new composition. Its core rule is:

> Keep original pitches, simplify rhythm and texture by removing, merging, muting, or extending existing notes.

### What's new in V2.1 (2026-12)

- **AI is report-only.** MidiBERT and the melody model fill report fields; they never decide which notes are kept, deleted, or locked. Output notes are identical with AI on or off.
- **Staff-constrained voice lanes.** Grand-staff voices come from staff position and exact onsets, not from a pitch-range classifier. A Viterbi pass keeps the Soprano line continuous across chord onsets.
- **Level semantics and bar safety.** Every measure is simplified with its own time signature, missing time is filled with rests, and measures are never truncated to fit.
- **Time-signature deduplication.** The internal score keeps per-measure signatures, but the exported MusicXML writes only the first signature and real changes, so every bar is not stamped with 4/4.
- **Build-time model pre-download.** `prepare_models.py` materialises the three MidiBERT files from ModelScope before users arrive; the app also runs an idempotent preload and warmup at startup as a safety net.
- **Deterministic export.** Stable file names and bytes, strict `makeNotation=False` export, and a re-parse self-check for part count, measure count, zero-length measures, and pitches outside the input.

---

## Key Features

- **Five simplification levels** from skeleton outline to near-original fidelity
- **Single-Staff mode** for monophonic instruments, with per-part selection for multi-part files
- **Grand-Staff mode** for piano-style polyphonic scores
- **SATB-aware voice lanes** for Soprano, Alto, Tenor, and Bass
- **Structure-based voice controls** in Grand-Staff mode: SB/SAB/STB/SATB chooses which sub-level dropdowns are visible
- **LOCKED note protection** for structurally important notes
- **MidiBERT-Piano report layer** for importance, melodic-contour, and melody-probability hints
- **Viterbi Soprano continuity** for chord onsets, on by default and note-count preserving
- **Pretrained, inference-only models**: no training and no user data labeling
- **music21-based deterministic parsing** for notation-level elements
- **MusicXML export** compatible with MuseScore and other notation software
- **ModelScope deployment** designed for CPU instances, with China-mainland model and package sources

---

## Supported Inputs and Outputs

| Input            | Output      |
| ---------------- | ----------- |
| `.xml`           | `.musicxml` |
| `.mxl`           | `.musicxml` |
| `.musicxml`      | `.musicxml` |
| `.mid` / `.midi` | `.musicxml` |

- Maximum upload size: **50 MB**.
- **Single-Staff multi-part files**: the *Melody Part* dropdown selects which part is simplified. Parts are never merged.
- **Grand-Staff files**: the first two parts are treated as the upper and lower staves. If the file has more than two parts, the report warns you to split it.

The exported score preserves title, composer, tempo, clefs, key signatures, and time signatures whenever they exist in the input.

---

## Simplification Levels (Single-Staff)

| Level | Name             | Rule                                                         |
| :---: | ---------------- | ------------------------------------------------------------ |
| **1** | Skeleton         | Keep the first sounding note of each measure and extend it to the end of the measure; the rest is filled with rests. |
| **2** | Strong Beats     | Keep notes on strong beats (plus LOCKED notes) and extend each kept note to the next kept event. |
| **3** | Beat Heads       | Keep the first note of each beat and remove intra-beat subdivisions. |
| **4** | Rhythm Preserved | Remove grace notes and ornaments; reduce short subdivisions (≤16th) to the first pitch of the group, lengthened to at most an eighth, with the remaining time written as a rest. LOCKED notes are kept. |
| **5** | Near Original    | Remove grace notes and ornaments only; preserve everything else. |

The UI default for Single-Staff is **Level 3**.

### Beat Semantics

One definition is used everywhere:

```text
beat_no = Fraction(measure_offset) / Fraction(beat_duration) + 1
```

`beat_no.denominator == 1` means a beat head. Compound meters are handled by the time signature's own `beatDuration` (for example 1.5 quarter-lengths in 6/8), so there is no hard-coded 6/8 special case.

| Time Signature          | Strong Beats (Level 2) |
| ----------------------- | ---------------------- |
| 2/4, 3/4, 2/2, 3/2, 3/8 | beat 1                 |
| 4/4, 5/4, 5/8           | beats 1 and 3          |
| 6/4, 6/8, 6/16          | beats 1 and 2          |
| 9/8                     | beats 1, 2, 3          |
| 12/8, 12/16             | beats 1, 2, 3, 4       |

If a score changes time signature, each measure is simplified with its own signature and the detected signatures are recorded in the pipeline warnings. AI CP encoding still uses the first signature for its report input; that does not affect the exported notes.

---

## Grand-Staff Simplification

Grand-Staff mode is designed for piano-style scores with two staves.

The system separates each staff into SATB-style lanes:

| Lane    | Source Rule                                                  |
| ------- | ------------------------------------------------------------ |
| Soprano | Highest tone at each onset in the upper staff                |
| Alto    | Remaining tones at that onset in the upper staff             |
| Tenor   | All tones except the lowest at each onset in the lower staff |
| Bass    | Lowest tone at each onset in the lower staff                 |

- Notes are grouped by **exact onset**, not by rounded floating-point offsets.
- The upper staff uses a **Viterbi continuity pass by default** instead of always taking the highest tone: it balances pitch continuity against the "highest tone" preference and may leave a chord onset to the Alto lane. The pass is deterministic and never changes note counts; the chosen tone moves to Soprano, every other tone stays in Alto.
- Cross-staff (hand-crossing) voices are out of scope: a note stays on the staff where it is notated.

### Voice Structure and Sub-Levels

After a file is uploaded, the structure is auto-detected as **SB / SAB / STB / SATB** and can be corrected manually.

The structure controls **which sub-level dropdowns are visible** (Alto for SAB/SATB, Tenor for STB/SATB). It does **not** choose the level values and it **never** drops a lane. Every non-empty lane is simplified and written, even when its dropdown is hidden.

| Voice   | Default Sub-Level |
| ------- | :---------------: |
| Soprano |         4         |
| Alto    |         2         |
| Tenor   |         2         |
| Bass    |         1         |

All four defaults are independent of the detected structure and remain user-editable. There is no global level and no Preset row in Grand-Staff mode: the four sub-levels are the only level inputs, and the report lists the values actually used.

Detection uses lane density: an inner lane counts as present when it has at least `max(5, 0.30 × outer-lane notes)`. These thresholds are defined in `voice_separator.detect_structure_from_counts`.

---

## LOCKED Note Protection

LOCKED notes survive simplification even when the selected level would normally remove them.

| LOCKED Type                   | Detection Rule                                               | Protection                                              |
| ----------------------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| Syncopation                   | weak-beat note tied into a strong beat                       | keep rhythm and tie                                     |
| Tie across beat or measure    | tie starts or continues across a beat or bar line            | keep the tie relation                                   |
| Dotted rhythm main note       | dotted note of at least an eighth                            | keep the dotted pattern                                 |
| Melodic contour turning point | local high/low point with a leap greater than 5 semitones    | keep the turning point; capped at 10% of analysed notes |
| Phrase or cadence endpoint    | long note (≥ 1 beat) ending near the bar line or followed by a rest, plus the final note of a lane | keep the endpoint; enabled by default                   |

- Anacrusis (pickup) notes are marked LOCKED and preserved.
- AI flags are ignored by default. The pipeline never lets MidiBERT decide a LOCKED state.

---

## Processing Pipeline

```text
MusicXML / MXL / MIDI input
        |
        v
music21 parsing + metadata extraction
        |
        v
anacrusis detection
        |
        v
staff-constrained voice lanes
  upper staff: highest tone -> S, others -> A
  lower staff: lowest tone -> B, others -> T
  Viterbi continuity for the S lane (default on)
        |
        v
MidiBERT + melody model (report only, default on)
  importance, melodic contour, melody probability
        |
        v
LOCKED rule protection
  syncopation, tie, dotted rhythm, turning point, cadence
        |
        v
per-voice level simplification
        |
        v
time-signature deduplication + tie sanitising
        |
        v
deterministic MusicXML export + re-parse self-check
```

The architecture deliberately separates **symbolic parsing**, **AI-assisted reporting**, and **rule-based rewriting**.

### What music21 Does

music21 is responsible for deterministic notation-level parsing:

- staff structure detection
- note and rest extraction
- pitch, duration, dot, tuplet, beam, and measure information
- clef, key signature, time signature, and tempo metadata
- ties, slurs, ornaments, and phrase-related notation
- strong-beat positions by time signature

### What MidiBERT-Piano Does

MidiBERT-Piano is used as a **semantic sensor**, not as a score generator and not as a voice assigner.

It helps report:

- melody and accompaniment likelihood
- note importance from embedding magnitude and local variance
- melodic contour turning points

It does **not**:

- parse clefs, key signatures, or time signatures
- assign notes to Soprano/Alto/Tenor/Bass lanes
- decide LOCKED notes
- rewrite the score
- generate new notes or new musical material

### AI Role Boundary

| Role                             | Included?        | Description                                                  |
| -------------------------------- | ---------------- | ------------------------------------------------------------ |
| Melody/accompaniment probability | Yes, report only | Displayed as a relative hint; values are not calibrated.     |
| Importance scoring               | Yes, report only | Hidden representations, L2 norm, and local variance are used as salience signals. |
| Voice-lane assignment            | No               | Lanes come from staff position and exact onsets, plus the Viterbi S-line pass. |
| LOCKED decision                  | No               | All LOCKED rules are deterministic and rule-based.           |
| Score rewriting                  | No               | All simplification operations are executed by the rule engine. |
| New note generation              | No               | The app only transforms existing score material.             |

The report shows the model load ratio for both MidiBERT and the melody model. `strict=True` is attempted first; if a dependency drift prevents it, a shape-filtered load runs and the achieved ratio is shown. A ratio below 99% is flagged as a warning.

### MidiBERT-Piano and Viterbi at a Glance

| Layer          | Decides notes? | What it does                                                 |
| -------------- | -------------- | ------------------------------------------------------------ |
| music21        | Yes (notation) | Parses pitches, durations, measures, clefs, key/time signatures, ties, and slurs |
| MidiBERT-Piano | No             | Fills report fields: importance, melodic contour, melody probability |
| Viterbi        | S vs A only    | Chooses which upper-staff tone at an onset is Soprano; total note count unchanged |
| Rule engine    | Yes            | Keep/delete/extend notes and apply LOCKED protection         |

#### MidiBERT-Piano

MidiBERT-Piano is the pretrained semantic model downloaded from ModelScope: `pretrain_model.ckpt` provides the contextual representation, and `melody_best.ckpt` provides the melody probability. It runs once per non-empty voice lane and writes only report fields. Its load ratio is printed (`strict=True` or shape-filtered), and a ratio below 99% is flagged. It never sees or changes the final note-selection decisions.

#### Viterbi S-Lane Continuity

Viterbi is the deterministic dynamic-programming pass in `backend/voice_separator.py`. For the upper staff, every tone at an onset is a candidate, plus a "no melody" state on chord onsets. The pass minimizes:

```text
|pitch_i - pitch_{i-1}|
+ lambda * (candidate is not the highest tone)
+ mu     * (chord onset skipped, all tones stay in Alto)
```

It runs in windows of `S_LANE_WINDOW_MEASURES` (default 4), carries the last chosen pitch into the next window, and is enabled by default (`S_LANE_CONTINUITY=True`). The chosen tone goes to Soprano and every other tone stays in Alto, so the total note count and the lower staff are untouched. It can be a no-op on simple textures; on the Turkish March test it selected the same tones as the highest-tone rule (0 of 61 onsets changed).

---

## Pretrained Models

The project uses **MidiBERT-Piano** pretrained checkpoints for inference only.

### Model Files

The canonical model directory is `models/midibert-piano/`:

```text
models/midibert-piano/
├── pretrain_model.ckpt    # 1,334,408,711 B (≈1.24 GiB)
├── melody_best.ckpt       # 1,335,819,719 B (≈1.24 GiB)
└── CP.pkl                 # 7,030 B
```

Total download size is about **2.67 GB**.

The default source is the ModelScope China-mainland repository:

```text
JeffreyZhou2026/midibert-piano   (revision: master)
```

No HuggingFace download is required.

### Build-Time Pre-Download

Run this during deployment/build, before the Space serves users:

```bash
python prepare_models.py --check-only   # check only; exits non-zero if missing
python prepare_models.py                # download and materialise
python prepare_models.py --force        # re-materialise
```

`prepare_models.py` downloads through ModelScope, then hard-links (or copies) the three files into `models/midibert-piano/`. It is idempotent: when the files are already complete, it returns without downloading.

In AI report mode, the app also runs the same preload at startup as a safety net (`MSS_PRELOAD_MODELS=1` by default) and loads the weights into memory (`MSS_WARMUP_MODELS=1` by default). If the build step is skipped, the first startup downloads the weights and takes longer; user clicks still do not trigger a download.

### Model Environment Variables

| Variable             | Default                          | Meaning                                                |
| -------------------- | -------------------------------- | ------------------------------------------------------ |
| `MSS_MODEL_DIR`      | unset                            | Use an existing model directory instead of downloading |
| `MSS_MODEL_REPO`     | `JeffreyZhou2026/midibert-piano` | ModelScope repository                                  |
| `MSS_MODEL_REVISION` | `master`                         | Model revision                                         |
| `MODELSCOPE_DOMAIN`  | `https://www.modelscope.cn`      | ModelScope endpoint                                    |
| `MSS_PRELOAD_MODELS` | `1`                              | Run the idempotent preload at startup                  |
| `MSS_WARMUP_MODELS`  | `1`                              | Load the weights into memory before the UI opens       |
| `MSS_USE_AI_REPORT`  | `1`                              | `0` = Rule-only (no torch import, no model download)   |

If the model is unavailable and AI report mode is on, the request reports `E_MODEL_MISSING` instead of silently pretending to be AI.

---

## Output Guarantees

- A measure is never truncated to fit. Missing time is filled with rests, including leading, internal, and trailing gaps.
- Every measure carries its own `TimeSignature` internally, so ties split on the real bar line. The exported MusicXML keeps only the first signature and real changes; repeated 4/4 on every bar is not written.
- Grand-staff output writes real `<voice>` layers and `<backup>`; each voice is padded to the full bar. Overlapping notes inside a lane are packed into the minimum number of non-overlapping voices.
- Pickup bars are marked `implicit="yes"`.
- Ties whose endpoint is no longer contiguous are removed and counted; slurs are remapped by position, and endpoints that disappeared are dropped and counted.
- MusicXML is exported with `makeNotation=False` (the measures are already legal), then re-parsed and checked for part count, measure count, zero-length measures, and pitches outside the input.
- File names and bytes are deterministic: `outputs/{stem}_{hash8}.musicxml`; the latest 20 files are kept.
- 8va/8vb lines are intentionally not carried across simplification: written pitches are preserved so a re-parse cannot transpose the score. The report shows how many octave marks were found in the source.

---

## Project Structure

```text
MuseSimplifier-ModelScope01/
├── app.py                          # Gradio UI and request handler
├── config.py                       # product switches and tuning
├── prepare_models.py               # build-time model pre-download
├── requirements.txt
├── README.md
└── backend/
    ├── __init__.py
    ├── model_store.py              # download, hard-link/copy, size check
    ├── score_processor.py          # pipeline and error codes
    ├── score_parser.py             # parsing cache, metadata, CP encoding
    ├── voice_separator.py          # staff-constrained lanes, Viterbi S continuity, structure detection
    ├── spanner_utils.py            # slur remap, tie sanitising
    ├── midibert_engine.py          # MidiBERT report layer
    ├── melody_model_loader.py      # melody model loader
    ├── engines/
    │   ├── __init__.py
    │   ├── single_staff_engine.py  # Level 1-5 rules
    │   ├── grand_staff_engine.py   # lane merge, real voices, alignment
    │   ├── locked_protector.py     # LOCKED rules
    │   ├── ornaments.py            # ornament gate
    │   └── duration_utils.py       # notatable durations and rest splitting
    ├── exporter/
    │   ├── __init__.py
    │   └── xml_exporter.py         # deterministic export + self-check
    └── midibert/
        ├── __init__.py
        └── model.py                # MidiBERT model definition
```

---

## Installation

Python **3.10** is recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate

pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
python prepare_models.py
python app.py
```

Open `http://localhost:7860`.

Optional custom port:

```bash
python app.py --port 8080
```

### Rule-Only Mode

Rule-only mode does not import `torch`, does not download a model, and produces the same notes as AI report mode:

```powershell
$env:MSS_USE_AI_REPORT = "0"
python app.py
```

```bash
MSS_USE_AI_REPORT=0 python app.py
```

---

## Configuration

`config.py`:

| Key                            | Default                                 | Meaning                                                      |
| ------------------------------ | --------------------------------------- | ------------------------------------------------------------ |
| `USE_AI_REPORT`                | `True` (`MSS_USE_AI_REPORT=0` disables) | Load MidiBERT and fill report fields only                    |
| `USE_AI_LOCK`                  | `False`                                 | Kept for auditability; not wired, because AI must not decide locks |
| `LOCK_USE_PHRASE_CADENCE`      | `True`                                  | Cadence locking with conservative evidence                   |
| `TURNING_POINT_MAX_RATIO`      | `0.10`                                  | Cap for turning-point locks                                  |
| `VOICE_STRUCT_MIN_INNER_NOTES` | `5`                                     | Declared for reference; detection currently uses the 5-note default in `voice_separator.py` |
| `VOICE_STRUCT_INNER_RATIO`     | `0.30`                                  | Declared for reference; detection currently uses the 30% default in `voice_separator.py` |
| `S_LANE_CONTINUITY`            | `True`                                  | Viterbi continuity for the upper-staff Soprano lane          |
| `S_LANE_WINDOW_MEASURES`       | `4`                                     | Viterbi window size in measures                              |
| `S_LANE_LAMBDA_LEAP`           | `4.0`                                   | Penalty for choosing a non-highest tone                      |
| `S_LANE_MU_NO_MELODY`          | `6.0`                                   | Penalty for skipping the melody at a chord onset             |
| `OUTPUT_KEEP`                  | `20`                                    | Number of output files kept in `outputs/`                    |

The Viterbi pass uses this cost:

```text
|pitch_i - pitch_{i-1}|
+ lambda * (candidate is not the highest tone)
+ mu     * (chord onset skipped, all tones stay in Alto)
```

"No melody" is only allowed on chord onsets; a single-tone onset is always kept. The pass is deterministic and never changes note counts.

---

## Deployment on ModelScope

| Item          | Setting                                                      |
| ------------- | ------------------------------------------------------------ |
| Platform      | [ModelScope Studio](https://www.modelscope.cn/studios/JeffreyZhou2026/AI-Music-Score-Simplifier-05) |
| SDK           | Gradio                                                       |
| Python        | 3.10                                                         |
| Image         | `ubuntu22.04-(cuda11.8.0)-py310-torch2.1.0-tf2.14.0-modelscope1.10.0` |
| CPU           | 2 vCPU recommended                                           |
| Memory        | 8 GB recommended (16 GB comfortable)                         |
| Disk          | ≥ 6 GB free                                                  |
| Start command | `python app.py`                                              |
| Queue         | `app.queue(default_concurrency_limit=1, max_size=5)`         |

Build/prewarm command:

```bash
pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
python prepare_models.py --check-only
python prepare_models.py
python app.py
```

Notes:

- ModelScope Studios may not expose a build hook. If not, run `prepare_models.py` as a one-off job on persistent storage, or mount an existing directory with `MSS_MODEL_DIR`.
- If neither is possible, the startup fallback still downloads the model before the UI opens; in the 2026-12-13 deployment this took about 14 seconds. Users do not wait for the download on their first click.
- `MSS_WARMUP_MODELS=1` loads the weights into memory before the UI opens, adding about 10 seconds to startup and about 3 GB of resident memory. Set it to `0` if the platform is sensitive to startup time; the first click then pays the load cost.
- The image includes TensorFlow 2.14, but this project does not use it. `USE_TF=0` is recommended to avoid importing TF and to reduce startup noise.
- The recommended deployment uses China-mainland sources for both packages and models: the Alibaba Cloud PyPI mirror and ModelScope.

---

## Validation

The codebase was validated with a deterministic rule-path regression suite and a larger simulation matrix:

| Test                                                         | Result                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Core regression (rule path, no model)                        | **112 / 112 PASS**                                           |
| Simulation matrix (single-staff L1-L5, grand-staff combinations, part selection, determinism) | **567 / 567 PASS**                                           |
| Musical fill check (per-voice bar coverage, pitch drift)     | **52 / 52 PASS**                                             |
| AI smoke test (MidiBERT + melody model)                      | **8 / 8 PASS**; both models loaded with `strict=True`, ratio 1.000 |

Online checks on the Turkish March (2026-12-13):

| Setting           | Output                     | Result                                                 |
| ----------------- | -------------------------- | ------------------------------------------------------ |
| STB, S4/A2/T2/B1  | 91 notes, 17,619 B, 3.7 s  | 2 `<time>` elements, 0 `<forward>`, all 13 bars 4.0 QL |
| SATB, S5/A4/T3/B2 | 194 notes, 32,217 B, 3.0 s | 2 `<time>` elements, 0 `<forward>`, all 13 bars 4.0 QL |

In both runs, every output pitch existed in the source score, and the output could be re-parsed by music21 without warnings. The STB run was byte-identical to the previous deployment with the same settings (same SHA-256). The 194-note SATB run had the same notes as an earlier pre-deduplication run, but only 2 time signatures instead of 26.

A note on Viterbi: on the Turkish March, the Viterbi pass selected exactly the same Soprano tones as the highest-tone rule (0 of 61 onsets changed). It is a continuity safeguard for chord onsets, not a claim of improvement on every score.

---

## Error Codes

| Code              | Stage    | Meaning                                           |
| ----------------- | -------- | ------------------------------------------------- |
| `E_PARSE`         | parse    | The file could not be parsed as MusicXML/MXL/MIDI |
| `E_NO_PARTS`      | parse    | The score contains no parts                       |
| `E_NO_NOTES`      | separate | The selected part or staff has no notes           |
| `E_EMPTY_OUTPUT`  | simplify | Simplification produced an empty score            |
| `E_MODEL_CONFIG`  | init     | Model paths are inconsistent                      |
| `E_MODEL_MISSING` | init     | The model files are missing or incomplete         |
| `E_TIMEOUT`       | any      | A pipeline stage exceeded its time limit          |
| `E_EXPORT`        | export   | MusicXML export failed                            |

The UI shows the stage and code, plus the detail message, in the error notification.

---

## Known Limitations

- **8va/8vb**: octave lines are not carried into the output; written pitches are preserved. The report shows how many octave marks were found.
- **`melody_prob_ai`**: a report-only, experimental field. It is not calibrated and never decides S/A ownership. Treat it as a relative hint.
- **Cross-staff voices**: hand-crossing is out of scope; notes stay on the staff where they are notated.
- **Grand-Staff files with more than two parts**: only the first two parts are used; split the file if another pair of staves should be simplified.
- **One-part Grand-Staff files**: a file that declares a grand staff but contains only one Part is treated as the upper staff; split it into two Parts for full S/A/T/B separation.
- **Visual notation check**: automated tests verify structure and XML validity, not MuseScore layout. A manual visual check is recommended before publishing a new score.
- **Viterbi**: may be a no-op on simple textures where the highest tone is already the musically correct melody; it is enabled by default and never changes note counts.

---

## Acknowledgments

- [music21](https://web.mit.edu/music21/) for symbolic music parsing
- [MidiBERT-Piano](https://github.com/wazenmai/MIDI-BERT) for pretrained symbolic-music representation learning
- [Gradio](https://www.gradio.app/) for the web interface
- [ModelScope](https://www.modelscope.cn/) for cloud deployment and model hosting

---

**Author**: Jeffrey Zhou  
**Document version**: v2.1  
**Last updated**: 2026-12-14  
**License**: MIT

---

<a id="中文"></a>

# AI 音乐乐谱简化器（MuseSimplifier V2.1）

## 面向音乐教育的智能分级简化系统

**规则引擎 + MidiBERT-Piano 报告 + Viterbi S 线连续性**

**在线体验**：[ModelScope Studio](https://www.modelscope.cn/studios/JeffreyZhou2026/AI-Music-Score-Simplifier-05)  
**源码仓库**：[GitHub](https://github.com/JeffreyZhou798/AI-Music-Score-Simplifier-05)

AI 音乐乐谱简化器用于将复杂乐谱转换为适合不同学习阶段的分级简化版本。系统同时支持单音乐器的单行谱，以及钢琴等复音乐器的大谱表。

本项目的核心原则是：

> 简化不是重新作曲，而是在保留原始音高的基础上，对已有音符进行删减、合并、静音或时值延长。

### V2.1 更新（2026-12）

- **AI 只做报告。** MidiBERT 与旋律模型只填写报告字段，不决定保留、删除或锁定哪些音；AI 开启与关闭时，输出音符完全一致。
- **谱表硬约束声部。** 大谱表按谱表位置与精确起音分 lane，不再用音域分类器猜声部；S 线默认启用 Viterbi 连续性处理。
- **级别语义与小节安全。** 每小节按自己的拍号简化，缺少的时间用休止符补齐，小节时长不会被截断。
- **拍号去重。** 内部保留逐小节拍号，导出的 MusicXML 只写首个拍号和真实变拍号，不再每小节重复 4/4。
- **构建期模型预下载。** `prepare_models.py` 在用户访问前从 ModelScope 物化三个模型文件；应用启动时再做一次幂等预加载与 warmup 作为兜底。
- **确定性导出。** 文件名与字节稳定，严格使用 `makeNotation=False` 导出，并重新解析自检：Part 数、小节数、零长小节、越界音高。

---

## 主要功能

- **五级简化**：从骨架轮廓到接近原谱
- **Single-Staff 单行谱模式**：适合小提琴、长笛等单音乐器，多 Part 文件可选手 Part
- **Grand-Staff 大谱表模式**：适合钢琴等复音乐器
- **SATB 声部 lane**：Soprano、Alto、Tenor、Bass 分层处理
- **按结构显隐的声部控件**：SB/SAB/STB/SATB 决定显示哪些子级别下拉框
- **LOCKED 结构重要音保护**
- **MidiBERT-Piano 报告层**：重要性、旋律轮廓、旋律概率提示
- **Viterbi Soprano 连续性**：处理和弦起音点，默认开启，音符总数不变
- **预训练模型、仅推理**：不训练，不需要用户标注数据
- **music21 确定性解析**：解析谱号、拍号、调号、音高、时值等底层元素
- **MusicXML 导出**：兼容 MuseScore 等制谱软件
- **ModelScope CPU 部署友好**：模型与依赖均走中国大陆稳定源

---

## 输入与输出

| 输入             | 输出        |
| ---------------- | ----------- |
| `.xml`           | `.musicxml` |
| `.mxl`           | `.musicxml` |
| `.musicxml`      | `.musicxml` |
| `.mid` / `.midi` | `.musicxml` |

- 上传文件大小上限：**50 MB**。
- **单行谱多 Part 文件**：用 *Melody Part* 下拉框选择要简化的 Part；Part 之间绝不合并。
- **大谱表文件**：前两个 Part 视为上下两行谱表；如果超过两个 Part，报告会提示拆分文件。

导出时会尽量保留标题、作曲家、速度、谱号、调号和拍号。

---

## 单行谱简化规则

| Level | 名称                      | 规则                                                         |
| :---: | ------------------------- | ------------------------------------------------------------ |
| **1** | Skeleton 骨架             | 每小节只保留第一个发声音符，并延长到小节末尾；其余时间用休止符补齐。 |
| **2** | Strong Beats 强拍         | 只保留强拍音符（以及 LOCKED 音符），并延长到下一个保留事件。 |
| **3** | Beat Heads 拍头           | 保留每拍的第一个音符，删除拍内细分音。                       |
| **4** | Rhythm Preserved 保留节奏 | 移除装饰音；短细分（≤十六分）取组内第一个音高，最长延长到八分，剩余时间写休止；LOCKED 音符保留。 |
| **5** | Near Original 近乎原谱    | 仅移除装饰音，其余尽量保留。                                 |

单行谱界面默认 **Level 3**。

### 拍点语义

全项目使用同一定义：

```text
beat_no = Fraction(measure_offset) / Fraction(beat_duration) + 1
```

`beat_no.denominator == 1` 表示拍头。复合拍号由拍号自身的 `beatDuration` 处理（例如 6/8 为 1.5 个四分音符），不再硬编码 6/8 特例。

| 拍号                    | 强拍位置（Level 2） |
| ----------------------- | ------------------- |
| 2/4、3/4、2/2、3/2、3/8 | 第 1 拍             |
| 4/4、5/4、5/8           | 第 1、3 拍          |
| 6/4、6/8、6/16          | 第 1、2 拍          |
| 9/8                     | 第 1、2、3 拍       |
| 12/8、12/16             | 第 1、2、3、4 拍    |

如果曲中变拍号，每小节按自己的拍号简化，检测到的拍号会记录在流水线警告中。AI 的 CP 编码仍使用首个拍号作为报告输入，不影响导出音符。

---

## 大谱表简化规则

大谱表模式适用于钢琴等双谱表乐谱。

系统按谱表把音符拆成 SATB 风格 lane：

| Lane    | 来源规则                         |
| ------- | -------------------------------- |
| Soprano | 上谱表每个起音点的最高音         |
| Alto    | 上谱表该起音点的其余音           |
| Tenor   | 下谱表该起音点除最低音外的其余音 |
| Bass    | 下谱表每个起音点的最低音         |

- 音符按**精确起音**分组，不用四舍五入的浮点偏移。
- 上谱表默认启用 **Viterbi 连续性处理**，在“音高连续”与“最高音优先”之间权衡，允许某个和弦起音点把旋律交给 Alto。该处理是确定性的，且绝不改变音符总数：被选中的音进 Soprano，其余音仍进 Alto。
- 跨谱表（双手交叉）声部不在处理范围内：音符留在它被记谱的谱表上。

### 声部结构与子级别

上传文件后，系统自动检测 **SB / SAB / STB / SATB**，并允许手动修正。

结构只决定**显示哪些子级别下拉框**（SAB/SATB 显示 Alto，STB/SATB 显示 Tenor）。它**不决定级别数值**，也**绝不丢弃 lane**。所有非空 lane 都会参与简化并写入输出，即使对应的下拉框被隐藏。

| 声部    | 默认子级别 |
| ------- | :--------: |
| Soprano |     4      |
| Alto    |     2      |
| Tenor   |     2      |
| Bass    |     1      |

四个默认值与检测到的结构无关，且都可由用户修改。大谱表没有全局 Level，也没有 Preset 行：四个子级别就是唯一的级别输入，报告会列出实际使用的值。

结构检测使用 lane 密度：当内声部音符数达到 `max(5, 0.30 × 外声部音符数)` 时，判定该内声部存在。阈值定义在 `voice_separator.detect_structure_from_counts` 中。

---

## LOCKED 结构重要音

被标记为 LOCKED 的音符，即使当前级别通常会简化它，也会被保留。

| 类型            | 识别标准                                                     | 保护内容                         |
| --------------- | ------------------------------------------------------------ | -------------------------------- |
| 切分音          | 弱拍起音，并延续到下一个强拍                                 | 保留节奏型和连线                 |
| 跨拍/跨小节连线 | 延音连线跨越拍点或小节线                                     | 保留连线关系                     |
| 附点节奏主音    | 附点八分或更长时值                                           | 保留附点模式                     |
| 旋律轮廓转折点  | 局部最高/最低点，且存在大于 5 个半音的跳进                   | 保留转折点；最多占分析音符的 10% |
| 乐句/终止落点   | 长音（≥ 1 拍）结束在小节线附近或后接休止，以及 lane 的最后一个音 | 保留终止音；默认开启             |

- 弱起小节音符整体标记为 LOCKED，并完整保留。
- 默认忽略 AI 锁定标记；流水线不会让 MidiBERT 决定 LOCKED 状态。

---

## 处理流程

```text
MusicXML / MXL / MIDI 输入
        |
        v
music21 解析 + 元数据提取
        |
        v
弱起小节检测
        |
        v
谱表硬约束声部 lane
  上谱表：最高音 -> S，其余 -> A
  下谱表：最低音 -> B，其余 -> T
  S 线 Viterbi 连续性处理（默认开启）
        |
        v
MidiBERT + 旋律模型（仅报告，默认开启）
  重要性、旋律轮廓、旋律概率
        |
        v
LOCKED 规则保护
  切分、连线、附点、转折点、终止式
        |
        v
逐声部级别简化
        |
        v
拍号去重 + 连线清理
        |
        v
确定性 MusicXML 导出 + 重新解析自检
```

系统将 **符号解析**、**AI 辅助报告**、**规则化改写** 三个环节明确拆开。

### music21 负责什么

music21 负责 100% 确定性的低级音乐元素解析：

- 谱表结构
- 音符与休止符
- 音高、时值、附点、三连音、符尾、小节信息
- 谱号、调号、拍号、速度标记
- 延音连线、连奏线、装饰音
- 按拍号计算强拍位置

### MidiBERT-Piano 负责什么

MidiBERT-Piano 在本项目中是**语义传感器**，不是生成器，也不是声部分配器。

它辅助报告：

- 旋律与伴奏概率
- 基于 embedding L2 范数和局部方差的音符重要性
- 旋律线轮廓转折点

它**不负责**：

- 解析谱号、调号、拍号等底层符号
- 把音符分配到 Soprano/Alto/Tenor/Bass lane
- 决定 LOCKED 音符
- 直接改写乐谱
- 生成新的音符或音乐材料

### AI 角色边界

| 角色           | 是否负责   | 说明                                               |
| -------------- | ---------- | -------------------------------------------------- |
| 旋律/伴奏概率  | 是，仅报告 | 作为相对提示显示；数值未校准。                     |
| 重要性评分     | 是，仅报告 | 基于隐藏表示、L2 范数和局部方差提供显著性信号。    |
| 声部 lane 分配 | 否         | lane 由谱表位置、精确起音和 Viterbi S 线处理决定。 |
| LOCKED 决策    | 否         | 所有 LOCKED 规则都是确定性规则。                   |
| 乐谱改写       | 否         | 所有简化操作由规则引擎执行。                       |
| 新音符生成     | 否         | 系统只转换已有乐谱材料，不生成新音乐。             |

报告会显示 MidiBERT 与旋律模型的加载率。优先尝试 `strict=True`；如果依赖漂移导致无法严格加载，会改用形状过滤加载并显示实际加载率。低于 99% 会给出警告。

### MidiBERT-Piano 与 Viterbi 一览

| 层             | 是否决定音符    | 作用                                                   |
| -------------- | --------------- | ------------------------------------------------------ |
| music21        | 是（记谱层）    | 解析音高、时值、小节、谱号、调号/拍号、连线、圆滑线    |
| MidiBERT-Piano | 否              | 填写报告字段：重要性、旋律轮廓、旋律概率               |
| Viterbi        | 仅决定 S/A 归属 | 选择和弦起音点中哪个上谱表音进入 Soprano；音符总数不变 |
| 规则引擎       | 是              | 保留/删除/延长音符，并应用 LOCKED 保护                 |

#### MidiBERT-Piano

MidiBERT-Piano 是从 ModelScope 下载的预训练语义模型：`pretrain_model.ckpt` 提供上下文表示，`melody_best.ckpt` 提供旋律概率。它对每个非空声部 lane 运行一次，只写报告字段。加载率会打印出来（`strict=True` 或形状过滤），低于 99% 会给出警告。它不参与、也不改变最终的选音决策。

#### Viterbi S 线连续性

Viterbi 是 `backend/voice_separator.py` 中的确定性动态规划处理。对上谱表的每个起音点，所有音都是候选，另外在和弦起音点允许“无旋律”状态。它最小化：

```text
|pitch_i - pitch_{i-1}|
+ lambda * (候选音不是最高音)
+ mu     * (和弦起音点跳过旋律，全部音留在 Alto)
```

它以 `S_LANE_WINDOW_MEASURES`（默认 4）个小节为窗口，把上一个窗口最后选中的音高带入下一个窗口，默认开启（`S_LANE_CONTINUITY=True`）。被选中的音进入 Soprano，其余音仍留在 Alto，因此音符总数与下谱表都不变。简单织体上它可能不产生差异；在土耳其进行曲测试中，它选出的音与“每次取最高音”完全相同（61 个起音点中 0 个改变）。

---

## 预训练模型

本项目使用 **MidiBERT-Piano** 预训练权重，仅做推理。

### 模型文件

标准模型目录为 `models/midibert-piano/`：

```text
models/midibert-piano/
├── pretrain_model.ckpt    # 1,334,408,711 B（约 1.24 GiB）
├── melody_best.ckpt       # 1,335,819,719 B（约 1.24 GiB）
└── CP.pkl                 # 7,030 B
```

合计下载约 **2.67 GB**。

默认来源为 ModelScope 中国大陆仓库：

```text
JeffreyZhou2026/midibert-piano   （revision: master）
```

不需要从 HuggingFace 下载。

### 构建期预下载

在部署构建阶段、用户访问之前执行：

```bash
python prepare_models.py --check-only   # 只检查；缺失时返回非 0
python prepare_models.py                # 下载并物化
python prepare_models.py --force        # 强制重新物化
```

`prepare_models.py` 通过 ModelScope 下载，然后用硬链接（失败时复制）把三个文件放入 `models/midibert-piano/`。它是幂等的：文件齐全时直接返回，不重复下载。

AI 报告模式下，应用启动时也会执行同样的预加载作为兜底（`MSS_PRELOAD_MODELS=1` 默认开启），并把权重加载进内存（`MSS_WARMUP_MODELS=1` 默认开启）。如果构建期漏了，首次启动会下载并变慢；但用户点击时不会触发下载。

### 模型环境变量

| 变量                 | 默认值                           | 含义                                       |
| -------------------- | -------------------------------- | ------------------------------------------ |
| `MSS_MODEL_DIR`      | 未设置                           | 直接使用已有模型目录，不下载               |
| `MSS_MODEL_REPO`     | `JeffreyZhou2026/midibert-piano` | ModelScope 仓库                            |
| `MSS_MODEL_REVISION` | `master`                         | 模型 revision                              |
| `MODELSCOPE_DOMAIN`  | `https://www.modelscope.cn`      | ModelScope 站点                            |
| `MSS_PRELOAD_MODELS` | `1`                              | 启动时执行幂等预加载                       |
| `MSS_WARMUP_MODELS`  | `1`                              | UI 打开前把权重加载进内存                  |
| `MSS_USE_AI_REPORT`  | `1`                              | `0` = 规则模式（不导入 torch、不下载模型） |

如果 AI 报告模式开启但模型不可用，请求会明确报 `E_MODEL_MISSING`，不会静默伪装成 AI。

---

## 输出保证

- 不会为了凑小节而截断小节时长。缺失的时间用休止符补齐，包括小节开头、中间和结尾的空隙。
- 内部每小节保留自己的 `TimeSignature`，因此连线会在真实小节线处拆分；导出的 MusicXML 只保留首个拍号和真实变拍号，不再每小节重复写 4/4。
- 大谱表输出真实的 `<voice>` 层和 `<backup>`；每个 voice 补齐到整小节。同一 lane 内重叠的音符会装入最少的非重叠 voice。
- 弱起小节标记 `implicit="yes"`。
- 不再连续的 tie 会被移除并计数；slur 按位置重映射，消失的端点会被丢弃并计数。
- 使用 `makeNotation=False` 严格导出（此时小节已经合法），随后重新解析并检查 Part 数、小节数、零长小节、越界音高。
- 文件名与字节确定：`outputs/{stem}_{hash8}.musicxml`；只保留最近 20 个文件。
- 8va/8vb 八度线有意不搬运：保留书写音高，避免重新解析时移调；报告会显示源谱中有多少八度标记。

---

## 技术架构

```text
MuseSimplifier-ModelScope01/
├── app.py                          # Gradio UI 与请求处理
├── config.py                       # 产品开关与参数
├── prepare_models.py               # 构建期模型预下载
├── requirements.txt
├── README.md
└── backend/
    ├── __init__.py
    ├── model_store.py              # 下载、硬链接/复制、体积校验
    ├── score_processor.py          # 流水线与错误码
    ├── score_parser.py             # 解析缓存、元数据、CP 编码
    ├── voice_separator.py          # 谱表硬约束 lane、Viterbi S 连续性、结构检测
    ├── spanner_utils.py            # slur 重映射、tie 清理
    ├── midibert_engine.py          # MidiBERT 报告层
    ├── melody_model_loader.py      # 旋律模型加载
    ├── engines/
    │   ├── __init__.py
    │   ├── single_staff_engine.py  # Level 1-5 规则
    │   ├── grand_staff_engine.py   # lane 合并、真实 voice、对齐
    │   ├── locked_protector.py     # LOCKED 规则
    │   ├── ornaments.py            # 装饰音门控
    │   └── duration_utils.py       # 可记谱时值与休止拆分
    ├── exporter/
    │   ├── __init__.py
    │   └── xml_exporter.py         # 确定性导出 + 自检
    └── midibert/
        ├── __init__.py
        └── model.py                # MidiBERT 模型定义
```

---

## 安装

建议使用 Python **3.10**。

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate

pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
python prepare_models.py
python app.py
```

访问 `http://localhost:7860`。

可指定端口：

```bash
python app.py --port 8080
```

### 规则模式

规则模式不导入 `torch`、不下载模型，产出的音符与 AI 报告模式相同：

```powershell
$env:MSS_USE_AI_REPORT = "0"
python app.py
```

```bash
MSS_USE_AI_REPORT=0 python app.py
```

---

## 配置

`config.py`：

| 键                             | 默认值                               | 含义                                                      |
| ------------------------------ | ------------------------------------ | --------------------------------------------------------- |
| `USE_AI_REPORT`                | `True`（`MSS_USE_AI_REPORT=0` 关闭） | 加载 MidiBERT，仅填写报告字段                             |
| `USE_AI_LOCK`                  | `False`                              | 保留用于审计；未接线，因为 AI 不应决定锁定                |
| `LOCK_USE_PHRASE_CADENCE`      | `True`                               | 使用保守证据的终止式锁定                                  |
| `TURNING_POINT_MAX_RATIO`      | `0.10`                               | 转折点锁定上限                                            |
| `VOICE_STRUCT_MIN_INNER_NOTES` | `5`                                  | 声明值；检测目前使用 `voice_separator.py` 中的 5 音默认值 |
| `VOICE_STRUCT_INNER_RATIO`     | `0.30`                               | 声明值；检测目前使用 `voice_separator.py` 中的 30% 默认值 |
| `S_LANE_CONTINUITY`            | `True`                               | 上谱表 Soprano lane 的 Viterbi 连续性                     |
| `S_LANE_WINDOW_MEASURES`       | `4`                                  | Viterbi 窗口（小节）                                      |
| `S_LANE_LAMBDA_LEAP`           | `4.0`                                | 选择非最高音的惩罚                                        |
| `S_LANE_MU_NO_MELODY`          | `6.0`                                | 和弦起音点跳过旋律的惩罚                                  |
| `OUTPUT_KEEP`                  | `20`                                 | `outputs/` 中保留的输出文件数                             |

Viterbi 使用以下代价：

```text
|pitch_i - pitch_{i-1}|
+ lambda * (候选音不是最高音)
+ mu     * (和弦起音点跳过旋律，全部音留在 Alto)
```

只有和弦起音点允许“无旋律”；单音起音点一定保留。该处理是确定性的，且绝不改变音符总数。

---

## ModelScope 部署说明

| 项目     | 配置                                                         |
| -------- | ------------------------------------------------------------ |
| 平台     | [ModelScope Studio](https://www.modelscope.cn/studios/JeffreyZhou2026/AI-Music-Score-Simplifier-05) |
| SDK      | Gradio                                                       |
| Python   | 3.10                                                         |
| 镜像     | `ubuntu22.04-(cuda11.8.0)-py310-torch2.1.0-tf2.14.0-modelscope1.10.0` |
| CPU      | 建议 2 vCPU                                                  |
| 内存     | 建议 8 GB（16 GB 更宽裕）                                    |
| 磁盘     | 至少 6 GB 可用                                               |
| 启动命令 | `python app.py`                                              |
| 队列     | `app.queue(default_concurrency_limit=1, max_size=5)`         |

构建/预热命令：

```bash
pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
python prepare_models.py --check-only
python prepare_models.py
python app.py
```

注意事项：

- ModelScope 创空间不一定提供构建钩子。若没有，请把 `prepare_models.py` 作为一次性 Job 在持久化磁盘上执行，或用 `MSS_MODEL_DIR` 挂载已有模型目录。
- 如果两者都做不到，启动兜底仍会在 UI 打开前下载模型；2026-12-13 的部署中这一步约 14 秒。用户首次点击不会等待下载。
- `MSS_WARMUP_MODELS=1` 会在 UI 打开前把权重加载进内存，启动多约 10 秒、常驻内存约 3 GB。若平台对启动时间敏感，可设为 `0`，首次点击再承担加载时间。
- 镜像自带 TensorFlow 2.14，但本项目不使用；建议设置 `USE_TF=0`，避免导入 TF 并减少启动噪音。
- 依赖与模型建议均使用中国大陆稳定源：阿里云 PyPI 镜像和 ModelScope。

---

## 验证

本项目已通过确定性规则回归与大矩阵模拟验证：

| 测试                                                    | 结果                                                   |
| ------------------------------------------------------- | ------------------------------------------------------ |
| 核心回归（规则路径，不加载模型）                        | **112 / 112 PASS**                                     |
| 综合模拟（单行谱 L1-L5、大谱表组合、Part 选择、确定性） | **567 / 567 PASS**                                     |
| 填充核验（逐 voice 小节覆盖、音高漂移）                 | **52 / 52 PASS**                                       |
| AI 冒烟（MidiBERT + 旋律模型）                          | **8 / 8 PASS**；两个模型均 `strict=True`，加载率 1.000 |

2026-12-13 土耳其进行曲线上复核：

| 设置              | 输出                    | 结果                                                |
| ----------------- | ----------------------- | --------------------------------------------------- |
| STB，S4/A2/T2/B1  | 91 音，17,619 B，3.7 s  | 2 个 `<time>`、0 个 `<forward>`、13 小节均为 4.0 QL |
| SATB，S5/A4/T3/B2 | 194 音，32,217 B，3.0 s | 2 个 `<time>`、0 个 `<forward>`、13 小节均为 4.0 QL |

两次输出的所有音高都来自原谱，且都能被 music21 无警告重新解析。相同设置的 STB 输出与上一版部署逐字节相同（SHA-256 一致）。SATB 的 194 音与更早一次去重前的音符结构相同，但拍号从 26 个降为 2 个。

关于 Viterbi：在土耳其进行曲上，Viterbi 选出的 Soprano 音与“每次取最高音”完全相同（61 个起音点中 0 个改变）。它是和弦起音点的连续性保护，不承诺在每首曲子上都产生差异。

---

## 错误码

| 错误码            | 阶段     | 含义                             |
| ----------------- | -------- | -------------------------------- |
| `E_PARSE`         | parse    | 文件无法解析为 MusicXML/MXL/MIDI |
| `E_NO_PARTS`      | parse    | 乐谱没有 Part                    |
| `E_NO_NOTES`      | separate | 选中的 Part 或谱表没有音符       |
| `E_EMPTY_OUTPUT`  | simplify | 简化后输出为空                   |
| `E_MODEL_CONFIG`  | init     | 模型路径不一致                   |
| `E_MODEL_MISSING` | init     | 模型文件缺失或不完整             |
| `E_TIMEOUT`       | any      | 某个处理阶段超时                 |
| `E_EXPORT`        | export   | MusicXML 导出失败                |

界面会在错误通知中显示阶段、错误码和详细信息。

---

## 已知限制

- **8va/8vb**：八度线不搬运到输出，保留书写音高；报告会显示检测到的八度标记数量。
- **`melody_prob_ai`**：仅用于报告的实验字段，未校准，不决定 S/A 归属，只能作为相对提示。
- **跨谱表声部**：双手交叉不在处理范围内，音符留在被记谱的谱表上。
- **超过两个 Part 的大谱表文件**：只使用前两个 Part；如果还有另一对谱表需要简化，请拆分文件。
- **只含一个 Part 的大谱表文件**：如果文件声明为大谱表但只有一个 Part，系统会把它当作上谱表处理；要获得完整的 S/A/T/B 分离，请拆成两个 Part。
- **视觉记谱检查**：自动化测试验证结构与 XML 合法性，不验证 MuseScore 排版；发布新乐谱前建议人工目视检查。
- **Viterbi**：在最高音本来就是正确旋律的简单织体上可能不产生差异；默认开启，绝不改变音符总数。

---

## 致谢

- [music21](https://web.mit.edu/music21/)：符号音乐解析
- [MidiBERT-Piano](https://github.com/wazenmai/MIDI-BERT)：符号音乐预训练表示学习
- [Gradio](https://www.gradio.app/)：Web 交互界面
- [ModelScope](https://www.modelscope.cn/)：云端部署与模型托管

---

**作者**：Jeffrey Zhou  
**文档版本**：v2.1  
**最后更新**：2026-12-14  
**许可**：MIT
