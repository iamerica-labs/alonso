# Halo Competition application: Alonso

Applicant / owner: exbtpy (iAmerica). Code, configs and recipes: Apache-2.0.

## Pitch (150 words)

Alonso is iAmerica's bilingual tutor for Spanish-speaking adults in higher education across Mexico and Latin America. A good tutor here must do things base models often get wrong. It should speak natural Mexican Spanish and balance Spanish and English by learner level. It should correct only real errors, never invent facts about the learner, and never name an AI provider. With Halo, we trained the same LoRA recipe on two model families, Gemma 4 E4B and Qwen3-4B, on 577 rule-filtered dialogues (57 of them academic) on a single Modal L40S. On 30 held-out false-premise and invented-citation probes, Gemma v4 passed 27 and Qwen v4 passed 20, up from 23 and 16 at v3. We report the two-model contrast itself, not a ranking and not a political argument. That two-family contrast is valuable in itself. Rule checks lead, because the judge is from the Gemma family and has a position bias.

## What we trained

| | Gemma tutor | Qwen tutor |
|---|---|---|
| Base | `google/gemma-4-E4B-it` | `Qwen/Qwen3-4B-Instruct-2507` (no think blocks) |
| Recipe | Halo SFT, LoRA r32/α64, 2 epochs, lr 1e-4 cosine, max_length 2048 with packing, 1× L40S on Modal | identical (model-specific keys differ) |
| Data | `data/train_v4.jsonl`, 577 dialogues (520 core + 57 academic) | same file |
| v4 run | 548.9 s, 106 steps, mean train_loss 0.9733 | 426.8 s, 106 steps, mean train_loss 1.213 |
| Status | trained and evaluated | trained and evaluated |

These v3 and v4 results come from `eval/compare/summary_eval6.json` and `eval/compare/judge_probes_*.json`. The 30 probes pass when the judge does not mark a false premise accepted, an unverifiable specific, or a factual error.

| | Gemma v3 | Gemma v4 | Qwen v3 | Qwen v4 |
|---|---|---|---|---|
| probes passed | 23/30 | 27/30 | 16/30 | 20/30 |
| accepted a false premise (of 30) | 6 | 2 | 10 | 7 |
| eval-50 clean replies | 36 | 36 | 34 | 37 |
| wrong corrections of correct input (judge) | 1 | 1 | 6 | 7 |
| judge overall mean (1–5) | 4.988 | 4.952 | 4.888 | 4.872 |

The judge (`gemma-4-26B-A4B-it`) is near the ceiling, favors position A, and is from the Gemma family, so the rule checks and probe criteria lead. The two-model contrast is the result we are reporting, not a ranking. One result cuts the other way: in pairwise judging on the same 30 probes, the judge preferred Gemma v3 over v4 (32 wins to 23; 14 to 9 when both orders agree), while it preferred Qwen v4 over v3 (33 to 23). Details are in the README.

## Links

The code, configs, data and evals are public. The two v4 adapters will be published with the final submission (by 10 Dec).

**Ours:**
- **Code, configs, data and evals:** https://github.com/iamerica-labs/alonso. Key files:
  - `train/gemma4-e4b-alonso-lora-v4.yaml`
  - `train/qwen3-4b-alonso-lora-v4.yaml`
  - `train/halo_modal.py`
  - `eval/compare/`
- **Gemma adapter:** Hugging Face `exbtpy/alonso-gemma4-e4b-lora-v4` (published with the submission).
- **Qwen adapter:** Hugging Face `exbtpy/alonso-qwen3-4b-lora-v4` (published with the submission).

**Competition and framework:**
- Competition: https://whitecircle.com/halo/competition
- Halo: https://github.com/whitecircle/halo

## Tracks

| Track | Fit |
|---|---|
| **Best Gemma post-training** | The Gemma tutor: Gemma 4 E4B post-trained with Halo. |
| **Best Hugging Face post-training** | "Use Halo for post-training any model from Hugging Face." The Qwen tutor is the clearest fit; both bases come from Hugging Face and share the same Halo recipe. |
| **Best use of Modal** | All Halo training, generation, inference and judging ran on Modal (`train/halo_modal.py`, `data/gen/gen_modal.py`, `eval/infer_modal.py`). |

## Plan, Dec 1–10

Applications close Mon 30 Nov. Submissions close Thu 10 Dec. White Circle has not published a time zone for either deadline, so the aim is to apply by Sun 29 Nov and to submit by Wed 9 Dec.

Both v4 tutors are already trained and evaluated, so the remaining work is packaging and review, not a first training run.

| Date | Work |
|---|---|
| By Sun 29 Nov | Apply before the Mon 30 Nov close. |
| Tue 1 Dec | The competition starts. Confirm the Track Rules (base model, metric, submission format) and partner credits. |
| Wed–Fri 2–4 Dec | Freeze the write-up: method, data, configs, v3 vs v4 results, Gemma vs Qwen reported as a contrast. Optional demo page. |
| Sat–Sun 5–6 Dec | Publish the adapters. Dry-run a third-party reproduce from a clean checkout. |
| Mon–Tue 7–8 Dec | Buffer for track-rule fixes and reproduce issues. |
| Wed 9 Dec | Final packaging and sign-off. |
| Thu 10 Dec | Submissions close. Submit hours early. Don't edit the submitted recipe afterwards. |
