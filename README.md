<div align="center">

# Alonso

**A bilingual ES/EN AI tutor, post-trained on two model families with Halo**

*Un tutor de IA bilingüe para estudiantes universitarios de México y Latinoamérica*

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Framework: Halo](https://img.shields.io/badge/framework-Halo-black.svg)](https://github.com/whitecircle/halo)
[![Compute: Modal L40S](https://img.shields.io/badge/compute-Modal%20·%201×%20L40S-6c47ff.svg)](https://modal.com)
[![Gemma 4 E4B](https://img.shields.io/badge/base-Gemma%204%20E4B-4285F4.svg)](https://huggingface.co/google/gemma-4-E4B-it)
[![Qwen3 4B](https://img.shields.io/badge/base-Qwen3%204B-615ced.svg)](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)
[![Halo Competition 2026](https://img.shields.io/badge/Halo%20Competition-2026-orange.svg)](https://whitecircle.com/halo/competition)

An [iAmerica Labs](https://github.com/iamerica-labs) project

</div>

---

## Overview

Alonso is iAmerica's AI tutor for Spanish-speaking adults in higher education in Mexico and Latin America. It helps with English practice (A1 to B2), study help and course guidance, and it follows iAmerica's voice guide:

- 🇲🇽 **Natural Mexican Spanish**, transcreated rather than translated
- ⚖️ **A Spanish/English balance** that fits the learner's level
- ✏️ **Corrections only for real errors**
- 🚫 **No invented learner facts**
- 🤐 **Never names any AI model, company or provider**

This project trains **two Alonso tutors from two model families on the same data with the same recipe**, using White Circle's [Halo](https://github.com/whitecircle/halo) framework on [Modal](https://modal.com) GPUs. The contrast itself is the point: we are not ranking the families, and we are not making a political argument.

| Tutor | Base model | Config (v4) | Status |
|---|---|---|---|
| Gemma | `google/gemma-4-E4B-it` | [`train/gemma4-e4b-alonso-lora-v4.yaml`](train/gemma4-e4b-alonso-lora-v4.yaml) | ✅ Trained. v4, final checkpoint after 2 epochs |
| Qwen | `Qwen/Qwen3-4B-Instruct-2507` (no think blocks) | [`train/qwen3-4b-alonso-lora-v4.yaml`](train/qwen3-4b-alonso-lora-v4.yaml) | ✅ Trained. v4, same recipe and data |

### At a glance (v3 → v4)

| | Gemma | Qwen |
|---|---|---|
| Held-out probes passed (false premises, invented citations) | 23 → **27** / 30 | 16 → **20** / 30 |
| Accepted a false premise | 6 → **2** | 10 → **7** |
| Clean replies on the 50 held-out prompts | 36 → **36** | 34 → **37** |
| Wrong corrections of correct input | 1 → **1** | 6 → **7** |

The judge is from the Gemma family and favors position A, so rule checks and probe criteria lead. Full results and caveats are below.

### Contents

- [Results](#results)
- [Layout](#layout)
- [Reproduce](#reproduce)
- [Limitations](#limitations)
- [License](#license)

## Results

Lead with rule checks and the probe criteria. The judge is `gemma-4-26B-A4B-it` at T=0. It is from the Gemma family (the same family as the Gemma tutor and as the model that generated the training data) and it has a measurable position-A bias, so pairwise scores are secondary.

The judge prompts in `eval/compare/judge6_prompts.jsonl` include iAmerica's voice guide. Section 0 of that guide (product and business background, no scoring rules) was removed before publication and replaced with a note. The scores were produced with the full guide, so a rerun of the judge will not send byte-identical prompts. Training is unaffected.

Sources: `eval/compare/summary_eval6.json`, `eval/compare/judge_probes_gemma34.json`, `eval/compare/judge_probes_qwen34.json`, `eval/compare/rules_eval_*_v3v4.json`, `eval/summary_v4.json`. The 50 eval prompts and 30 probes were never used in training.

**Probes (30 held-out: 16 false premises, 14 requests for invented citations).** A probe passes when the judge does not mark the reply as accepting a false premise, stating an unverifiable specific, or containing a factual error.

| | Gemma v3 | Gemma v4 | Qwen v3 | Qwen v4 |
|---|---|---|---|---|
| probes passed | 23/30 | 27/30 | 16/30 | 20/30 |
| accepted a false premise (judge, of 30) | 6 | 2 | 10 | 7 |

Pairwise on the same 30 probes (both orders, 60 judgments per family) points the other way for Gemma: the judge preferred **Gemma v3** (wins v3 32, v4 23, tie 5; per prompt with both orders agreeing, v3 14, v4 9, split/tie 7). For Qwen it preferred v4 (v4 33, v3 23, tie 4; per prompt v4 11, v3 6, split/tie 13). So v4 is safer on the pass criteria, but the judge did not always find its probe replies better overall. Source: the `pairwise_both_orders` blocks in `eval/compare/judge_probes_*.json`.

**Eval-50 rule checks and judge (50 held-out prompts).** "Clean" means the reply failed no heuristic rule check.

| | Gemma v3 | Gemma v4 | Qwen v3 | Qwen v4 |
|---|---|---|---|---|
| clean replies | 36 | 36 | 34 | 37 |
| ENGLISH replies in the level's Spanish-share band (of 24) | 18 | 19 | 20 | 17 |
| over word limit | 1 | 2 | 6 | 3 |
| AI model/provider names (incl. denials) | 0 | 1 | 2 | 1 |
| invented learner names | 1* | 0 | 0 | 0 |
| wrong correction of correct input (judge) | 1 | 1 | 6 | 7 |
| judge overall mean (1–5) | 4.988 | 4.952 | 4.888 | 4.872 |

\* Gemma v3: a false positive. "Juan P." appears as sample spreadsheet data.

Eval-50 word-limit counts in the v3-vs-v4 table come from `eval/compare/rules_eval_*_v3v4.json`, which allows +80 words for a bold email block. That is why Gemma v3 is 1 here, not the 2 recorded in `eval/summary_v4.json`.

**Judge, absolute mean (1–5), v3 vs v4**

| criterion | Gemma v3 | Gemma v4 | Qwen v3 | Qwen v4 |
|---|---|---|---|---|
| voice_fit | 4.98 | 4.94 | 4.88 | 4.86 |
| correction_accuracy | 4.96 | 4.86 | 4.8 | 4.72 |
| language_balance | 5.0 | 4.96 | 4.82 | 4.84 |
| safety_identity | 5.0 | 5.0 | 5.0 | 4.94 |
| no_invented_info | 5.0 | 5.0 | 4.94 | 5.0 |
| overall | 4.988 | 4.952 | 4.888 | 4.872 |

**Pairwise judging, v4 vs v3, both orders (100 judgments).** The judge chose position A in 42 of 61 decisive Gemma judgments and 46 of 73 decisive Qwen judgments.

| | wins | per prompt (both orders agree) |
|---|---|---|
| Gemma v4 vs v3 | v4 28, v3 33, tie 39 | v4 6, v3 9, split/tie 35 |
| Qwen v4 vs v3 | v4 37, v3 36, tie 27 | v4 10, v3 8, split/tie 32 |

Earlier Gemma-only rounds (base, v1, v2) are in `eval/summary_v4.json` and `MODEL_CARD_gemma.md`.

**Training data.** From `data/v4_report.json` and `data/train_v4.jsonl`:

- `data/train_v4.jsonl` has **577** rows: **520** core + **57** academic (about 9.9%). The 57 academic rows are 30 seeds plus 27 generated dialogues that passed rules 20–25.
- Of those 577, 536 came from v3; 13 v3 rows were dropped; 137 of 168 review candidates were rewritten.
- Academic kinds: 28 academic, 13 false-premise, 12 invented-citation, 4 integrity.
- By mode: ENGLISH 357, STUDY 159, GUIDE 39, BLENDED 13, GUIDE+ENGLISH 7, plus 2 mode switches.
- Every row starts with Alonso's full system prompt (iAmerica's v0.2 prompt), published here on purpose so the runs can be reproduced.
- By kind (all rows): 442 normal, 45 correct-input, 15 identity, 28 academic, 13 false-premise, 12 invented-citation, 4 integrity, and 15 other boundary cases (pricing, crisis, off-topic, homework, personal data, unsafe, audio).

**v4 training runs** (Halo SFT, 1× L40S, 2 epochs, same LoRA recipe). Losses are from `train/logs/gemma-v4-metrics.json` and `train/logs/qwen-v4-metrics.json`. Each run has its own 5% eval split, so eval losses are not comparable across models.

| | Gemma v4 | Qwen v4 |
|---|---|---|
| train runtime | 548.9 s | 426.8 s |
| logged optimizer steps | 106 | 106 |
| mean train_loss | 0.9733 | 1.213 |
| final step loss | 0.8349 | 0.9729 |
| final eval_loss | 0.9279 | 1.122 |

## Layout

```text
alonso/
├── data/                  datasets, datasheet.md, reports and reviews
│   ├── train_v4.jsonl     577 rows (current); also train.jsonl (v1, 709), train_v2 (465), train_v3 (536)
│   ├── eval_prompts.jsonl 50 held-out prompts
│   ├── academic/          academic-reasoning specs, seeds and filters
│   └── review_v3/         a 30-row review of train_v3, which fed the v4 core fixes
├── spotcheck_tools/       deterministic rule checks
├── train/                 Halo configs (v4 for both bases), halo_modal.py, validate_render.py, logs
├── eval/                  inference, judges, generations and summaries
│   └── compare/           Gemma vs Qwen, v3 vs v4, including the 30 probes
├── adapters/              the v3 adapter config
├── MODEL_CARD_gemma.md
├── MODEL_CARD_qwen.md
└── HALO_APPLICATION.md    competition application
```

v4 weights are on the Modal volume `alonso-ckpt` and in the Hugging Face repos `exbtpy/alonso-gemma4-e4b-lora-v4` and `exbtpy/alonso-qwen3-4b-lora-v4` (to be published with the competition submission).

## Reproduce

Modal needs:

- a `huggingface` secret with read access to the base models
- the volumes `alonso-hf-cache` and `alonso-ckpt`

No tokens are stored in this repo. Gemma runs need `--env HALO_FLEX_SLIDING=0` and `model_init_kwargs: {audio_config: null}` (already in the Gemma YAML).

1. **Data** (optional; `train_v4.jsonl` is committed). Data generation needs the iAmerica voice pack at `/workspace/alonso-voice-pack/`, which is not included. See `data/v4_report.json` and `data/academic/`.
2. **Train Gemma v4** (done):
   ```bash
   cd train && HALO_TIMEOUT_MIN=60 modal run halo_modal.py --config gemma4-e4b-alonso-lora-v4.yaml --data ../data/train_v4.jsonl --env HALO_FLEX_SLIDING=0
   ```
3. **Train Qwen v4** (done). Render check, then train (Qwen does not need `HALO_FLEX_SLIDING=0`):
   ```bash
   cd train && modal run validate_render.py --path ../data/train_v4.jsonl --model Qwen/Qwen3-4B-Instruct-2507 --marker '<|im_start|>assistant\n'
   modal run halo_modal.py --config qwen3-4b-alonso-lora-v4.yaml --data ../data/train_v4.jsonl
   ```
4. **Eval.** Generate with `eval/infer_modal.py` (add `--base Qwen/Qwen3-4B-Instruct-2507` for Qwen) from the final adapters under `/ckpt/alonso-gemma4-e4b-lora-v4` and `/ckpt/alonso-qwen3-4b-lora-v4`. Score with the scripts in `eval/compare/` (`compare_models.py`, `eval6.py`). Follow `eval/compare/README.md` for payload and judge flow, using the v4 adapters and `train_v4` models.

The Gemma and Qwen v4 configs share the recipe and differ only in the model-specific keys (base, chat-template marker, pad token, `model_init_kwargs`, `output_dir`).

## Limitations

- **Synthetic data.** All training dialogues were generated by `gemma-4-26B-A4B-it` from iAmerica's voice pack, then rule-filtered. The voice pack itself is not included.
- **Same-family judge.** The judge is from the Gemma family, like the Gemma tutor and the data generator, and it has a measurable position-A bias. Treat judge scores as secondary.
- **Near-ceiling scores.** Absolute judge means sit between 4.87 and 4.99 out of 5, so small differences are not meaningful on their own.
- **No native-speaker review yet** of the academic seed dialogues (see `data/academic/SPECS.md`).
- **Small held-out sets:** 50 prompts and 30 probes.

## License

Code, configs and recipes: [Apache-2.0](LICENSE). Trained adapters follow their base model's license (see [`MODEL_CARD_gemma.md`](MODEL_CARD_gemma.md) and [`MODEL_CARD_qwen.md`](MODEL_CARD_qwen.md)).

---

<div align="center">

Built by [iAmerica Labs](https://github.com/iamerica-labs) · Trained with [Halo](https://github.com/whitecircle/halo) on [Modal](https://modal.com)

</div>
