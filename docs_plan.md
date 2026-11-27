# Alonso build plan — White Circle Halo Competition

**Author:** Fine Tune Lead (for exbtpy / exbtpy, iAmerica)  
**Date:** Thursday, 26 November 2026 (America/Mexico_City, UTC-6)  
**Status:** Research and plan only. Nothing was registered, applied for, or submitted.  
**Rule used throughout:** facts and prices are quoted or calculated from named sources. Estimates are labeled as estimates. If a detail was not found, it is marked unknown.

This plan folds in the Grants Lead brief at `/workspace/fine-tune-lead/brief-from-grants-lead.md` (figures marked UNVERIFIED there) after checking them against official pages.

---

## 1. Halo Competition — sourced facts

**Official competition page:** [https://whitecircle.com/halo/competition](https://whitecircle.com/halo/competition)  
**Official terms (last updated 26 November 2026):** [https://whitecircle.com/halo/competition/terms](https://whitecircle.com/halo/competition/terms)  
**Apply flow (Luma, approval required):** [https://luma.com/ykoj0t48](https://luma.com/ykoj0t48)  
**Framework repo:** [https://github.com/whitecircle/halo](https://github.com/whitecircle/halo)  
**Docs:** [https://whitecircle.com/halo/docs](https://whitecircle.com/halo/docs)

### What it is

White Circle’s page calls it “the largest post-training competition ever.” It is a free, worldwide, online competition built on Halo, White Circle’s open-source post-training framework (“from SFT to multi-turn RL”). The page states the event “Runs on: Halo.”

The FAQ says you may build on prior work, “as long as your submission uses Halo and the partner's technology for that track.” Terms §4.2: “Each Submission must use the version of Halo specified in the Track Rules and, in a Track run with a Partner, that Partner's technology.”

**Implication for Alonso:** training must go through Halo. A standalone TRL/PEFT script would not satisfy the submission rule.

### Dates and timezone

From the official page timeline:

1. Now — Applications open (Apply link goes to Luma)
2. Now – Nov 30 — “You get a Discord invite once accepted”
3. **Nov 30 — Applications close**
4. **Dec 1 — The competition starts**
5. **Dec 10 — Submissions close**
6. Dec 11–17 — “We rerun and judge every submission”
7. Dec 18 — Winners announced

**Timezone / exact clock time for the Nov 30 apply deadline is not stated on the official competition page or in the terms** (terms §2.1 only say registration “closes on the date stated on the Competition Page”).

The Luma event page lists the event window as **Tuesday, December 1, 12:00 PM – December 10, 12:00 PM EST** (America/New_York). It is not clear whether that clock time also governs the Nov 30 application close or the Dec 10 submission close on the official page, which give dates only.

**Practical recommendation:** treat Nov 30 as a hard date with an unknown zone, and submit the application by **Sunday 29 November 2026 evening, America/Mexico_City**, or at the latest **Monday 30 November morning, America/Mexico_City**, so it is in before end-of-day in US Eastern and UTC.

### Eligibility

From the official page and terms:

- Open to “AI researchers, AI engineers, AI scientists, PhD students.”
- Teams of **1 to 4 people**. Each team member must be accepted individually (terms §2.3). A person may belong to only one team per track and may enter any number of tracks.
- Must be at least **18** and of majority age in the place of residence (terms §1.1).
- **Not eligible** if you reside or are located in Russia, Belarus, or a country/region under comprehensive US sanctions (terms give as examples Cuba, Iran, North Korea, and the Crimea, Donetsk and Luhansk regions of Ukraine), or if you are on / acting for someone on US, UK, EU, or UN sanctions lists (terms §1.2).
- White Circle employees, contractors, affiliates, and their household members are not eligible (terms §1.3).
- Partner employees may participate, except in a track their partner organizes or judges (terms §1.4; official FAQ also says partner employees may enter).
- Void where prohibited (terms §1.6).
- If an employer or school holds rights in the work, the applicant represents that it has authorized participation and the licenses in terms §6 (terms §1.5).
- Registration is free; White Circle reviews applications and accepts participants **at its sole discretion**, “primarily on the basis of their experience in training or optimizing models” (terms §2.1). Official FAQ: “We're looking for people who can train or optimize models. Tell us what you've trained, built or published, and link to it.”
- One application and one account per person; **real name** required (terms §2.2).

### Application requirements (fields, demo, repo, model, video)

- Apply at [https://luma.com/ykoj0t48](https://luma.com/ykoj0t48) (“Request to Join”; “Approval Required”).
- **Exact Luma form fields were not captured.** The registration form is behind a “Request to Join” control. This plan did not open or submit that form, so the field list is **unknown**.
- Officially stated inputs: accurate and complete information including real name (terms §2.2); linked examples of what you have trained, built, or published (FAQ).
- **A demo, video, public repo, or model is not listed as a requirement to apply** on the official competition page. Those items are relevant to the **Dec 10 submission**, and a working demo can strengthen the application story, but they are not officially required at apply time on the pages reviewed.

### What a competition submission must include

Terms §4.1: a Submission is “any material you submit for a Track, including code, configurations, training recipes, claimed results, model links and write-ups,” in the format required by the Track Rules, before the deadline. Late submissions are not accepted.

Official FAQ: “Does my submission have to be open source? Yes. We rerun submissions to verify them, so your code and configs have to be public.”

Terms §6.2 require the **final submission in each track to be public**, under:

- (a) Halo License for modifications / derivative works of Halo;
- (b) Apache License 2.0 for separable code, configs, and recipes;
- (c) third-party materials keep their licenses; **trained models follow the base model’s license**.

If the team does not publish the final submission after the deadline, White Circle may publish it with attribution (terms §6.2). Participants **retain ownership** (terms §6.1; official FAQ: “Who owns what I build? You do.”). Entering grants White Circle a broad license to use, modify, and incorporate submissions into Halo, and grants the track partner the right to run, evaluate, and publish results (terms §6.3–6.4).

Terms §2.4 say each track has “Track Rules” on “its page” (base model, hardware, metric, limits, submission format). **Those per-track rule pages were not found as separate, detailed pages** from the main competition page; only the track blurbs on the main page were retrieved. Treat detailed format/metric rules as **to be confirmed after acceptance / on Discord**.

### Judging

Official FAQ: “Outputs from the optimization tracks will be run on our hardware and the results will be measured. The other tracks are judged by White Circle and the track's partner.”

Terms §7.1: in optimization tracks, only White Circle’s measurements count; in other tracks, White Circle and the partner assess submissions “against the criteria stated on the Track page,” and White Circle reruns leading recipes for reproducibility. The in-competition leaderboard is provisional; final standings can use hidden data after the deadline (terms §7.2).

**A published scoring rubric (weights, dimensions) for the Gemma post-train or “best use of” tracks was not found on the main competition page.** Unknown until track pages or Discord materials appear.

### Tracks and prizes

Official page: **17 tracks**, **$200k** cash, **$1.5M** “total in compute and API credits,” **top three overall $30k, $15k, $10k**. “Every track pays” **1st $5k, 2nd $3k, 3rd $1k**, “plus a special prize from each partner.”

Tracks listed on the official page (relevant Alonso targets marked):

| Partner | Track | Official blurb |
| --- | --- | --- |
| OpenAI | Best gpt-oss optimization / post-train | Optimize Halo on gpt-oss, or post-train gpt-oss for a chosen task |
| **Google DeepMind** | Best Gemma optimization | “Make Halo faster and leaner on Gemma” |
| **Google DeepMind** | **Best Gemma post-train** | **“Post-train Gemma with Halo for a task of your choice”** |
| Mistral | Best Mistral optimization / post-train | Same pattern for Mistral models |
| Thinking Machines | Best Inkling optimization / post-train | Same pattern for Inkling |
| NVIDIA | Best Nemotron optimization / post-train | Same pattern for Nemotron |
| **Modal** | **Best use of Modal** | **“Build the most interesting Halo project using Modal”** |
| **Baseten** | **Best use of Baseten** | **“Build the most interesting Halo project using Baseten”** |
| Nebius Token Factory | Best use of Token Factory | “Build the most interesting Halo project using Nebius” |
| OpenRouter | Best use of OpenRouter | “Build the most interesting Halo project using OpenRouter” |
| AWS | Best overall project | “Awarded to the best project across all competition tracks, as selected by AWS.” |
| **Lovable** | **Best use of Lovable** | **“Use Lovable to showcase your results or build useful tools for Halo users”** |
| White Circle | Best use of White Circle | “Optimize an agent with Halo, with White Circle scoring its RL trajectories” |

You may enter several tracks (official FAQ). A Gemma-based Alonso run can target **Best Gemma post-train** and, if those partners’ tech is actually used, **Best use of Modal / Baseten / Lovable**. A Qwen-based run is **not** a Gemma post-train and would not qualify for the Gemma track; it can still target Modal / Baseten / Lovable if those tools are used.

**Note:** the Luma event description says “There are 16 tracks.” That conflicts with the official page’s “Tracks: 17.” **Prefer the official competition page (17).**

**Also unclear:** whether AWS “Best overall project” is the same prize as the $30k/$15k/$10k “Best projects overall,” or an additional award. The official page lists both the overall cash amounts and AWS as a track.

### Compute credits

Official page: “$1.5M total in compute and API credits — Free for every accepted participant,” from OpenAI, Mistral, Modal (“Serverless GPUs and sandboxes for your Halo runs”), Baseten (sandboxes and data-generation API credits), Nebius Token Factory (synthetic data), OpenRouter (data generation and judging), AWS (training and verification GPUs), Lovable, and White Circle (agent-trajectory grading).

**Per-person or per-team credit amounts are not stated.** Terms §3.1–3.2: credits are limited, granted while supplies last, may expire or be exhausted, may be used **only for competition work**, may not be sold or shared, have no cash value, and may be revoked for breach.

### Openness / data / model rules

- Final code and configs must be public (FAQ + terms §6.2).
- You may use existing open-source code, models, and datasets and your own prior work if licenses allow; you must attribute third-party materials and list models and datasets with versions (terms §4.2).
- Trained models follow the **base model license** (terms §6.2(c)).
- You may use AI tools, including tools covered by partner credits (terms §4.3).
- Fair-play rules (terms §5) ban reporting results you did not obtain, submitting a model not produced by the submitted recipe, privately sharing code with other teams (public sharing is allowed), and related misconduct.

---

## 2. Verification of the Grants Lead brief

Source of claims: `/workspace/fine-tune-lead/brief-from-grants-lead.md` (26 November 2026, 1:12 PM CST / America/Mexico_City). Checked mainly against [https://whitecircle.com/halo/competition](https://whitecircle.com/halo/competition), [https://whitecircle.com/halo/competition/terms](https://whitecircle.com/halo/competition/terms), [https://github.com/whitecircle/halo](https://github.com/whitecircle/halo), [https://modal.com/pricing](https://modal.com/pricing), and [https://modal.com/docs/guide/budgets](https://modal.com/docs/guide/budgets).

| Brief claim | Verdict | Source / note |
| --- | --- | --- |
| Official URL is https://whitecircle.com/halo/competition | **Verified** | Official page itself |
| Apply by Mon Nov 30 | **Verified** as the stated date; clock time and timezone **not verified** (not published on that page or in the terms) | Official page; terms §2.1 |
| Runs online Dec 1–10 | **Verified** as dates; Luma additionally lists 12:00 PM–12:00 PM EST, which is **not repeated** on the official page | Official page; [https://luma.com/ykoj0t48](https://luma.com/ykoj0t48) |
| Free to apply / take part | **Verified** | Official FAQ: “Applying and taking part cost nothing.” Terms §2.1: registration is free of charge |
| Teams 1–4 | **Verified** | Official page: “Teams: 1 to 4 people.” Terms §2.3 |
| 17 tracks | **Verified** on the official page. **Contradicted** by the Luma event text (“16 tracks”). Prefer the official page | Official page vs [https://luma.com/ykoj0t48](https://luma.com/ykoj0t48) |
| Track prizes $5k / $3k / $1k | **Verified** | Official page: “Every track pays — 1st place: $5k, 2nd place: $3k, 3rd place: $1k” |
| Best overall $30k / $15k / $10k | **Verified** | Official page: “Top three overall: $30k, $15k, $10k” and “Best projects overall” |
| $1.5M credits for accepted teams | **Verified** as a **total pool** (“$1.5M total in compute and API credits,” “Free for every accepted participant”). **Per-team / per-person amounts are not stated.** Terms say credits are limited and while supplies last | Official page; terms §3.1–3.2 |
| Acceptance favors people who can train/optimize models with linkable past work | **Verified** in substance | Official FAQ; terms §2.1 |
| Submissions must use the Halo framework | **Verified** | Official page (“Runs on: Halo”); FAQ (submission must use Halo and the partner’s technology); terms §4.2 |
| Submissions must be public / open source | **Verified** | Official FAQ; terms §6.2 |
| Participants keep ownership | **Verified**, with required licenses to White Circle and partners and a mandatory public-release rule for the final submission | Official FAQ; terms §6.1–6.4 |
| Relevant tracks: Gemma post-train, Best use of Baseten, Best use of Lovable | **Verified** that all three exist with those names. **Best use of Modal** also exists and is directly relevant if training runs on Modal. White Circle agent track also exists, as the brief’s optional item | Official page |
| Optional White Circle agent / grader track | **Verified** that “Best use of White Circle” exists (“Optimize an agent with Halo, with White Circle scoring its RL trajectories”). A separate “grader model” track was **not found** | Official page |
| Modal A100 80GB is $2.50/hr | **Verified** as the **calculated hourly equivalent** of the official per-second price: Nvidia A100, 80 GB = **$0.000694 / sec**. $0.000694 × 3600 = **$2.4984 / hr** (commonly rounded to $2.50). CPU and memory are billed on top | [https://modal.com/pricing](https://modal.com/pricing) |
| Modal Starter free credit is $30 / month | **Verified** | [https://modal.com/pricing](https://modal.com/pricing): Starter includes “$30 / month free credits” / “Included compute: $30 / month” |
| ~3 training runs + eval ≈ $15–20, inside the $30 credit | **Not verified** (an estimate, not a published figure). Plausible as an estimate for a small QLoRA job if GPU hours stay short; not a measured number. See budget section | Grants Lead brief only |
| Modal Model APIs billed from first token, not covered by compute credits | **Verified** | [https://modal.com/pricing](https://modal.com/pricing) FAQ: included usage “does not apply to Model APIs”; “Token usage is always billed, starting from your first request” (effective 1 September 2026) |
| 24h work split (dataset ~6h, SFT ~3h, eval ~4h, package ~3h) | **Not verified** — internal schedule estimate, not an official requirement or measured duration | Grants Lead brief only |
| A 1-minute demo or Vercel page is required to apply | **Not verified** as an official application requirement. Useful packaging, not listed on the official apply page | Official page; Luma page |

---

## 3. Open unknowns

These items were searched and **not found**, or could not be confirmed without signing up:

1. **Exact application clock time and timezone** for Nov 30.
2. **Luma application form fields** (form not opened).
3. **Per-participant or per-team credit amounts**, and when accepted teams actually receive them.
4. **Detailed Track Rules / judging rubrics** for Gemma post-train and the “best use of” tracks (terms refer to track pages that were not found as standalone rule pages).
5. Whether AWS “Best overall project” is identical to the $30k/$15k/$10k overall prizes.
6. **Official Halo-maintained Modal app or launch script:** not found in the Halo README, installation guide, or quickstart reviewed. Modal is a compute partner and the official page says Modal provides GPUs and sandboxes “for your Halo runs,” but the documented Halo path is Docker (`public.ecr.aws/whitecircle/halo:…`). Running that image on Modal is the intended plan, not a first-party Halo Modal recipe.
7. **Whether Halo has a first-party LoRA/QLoRA SFT recipe for `google/gemma-4-E4B-it`.** Halo clearly supports the Gemma 4 family and ships an SFT example for **Gemma 4 26B-A4B** (expert parallelism, 8 GPUs). No small E4B recipe was found. A smoke test is required before locking Gemma.
8. **Published training-hour numbers** for the official Qwen3-4B QLoRA recipe on Modal A100/L40S (only peak memory is published: 7.9 GiB).
9. Default Modal workspace usage limit on a brand-new Starter account (docs describe how to set a budget, not the factory default number).
10. Whether exbtpy already has Modal / Hugging Face accounts, and remaining Modal credit this billing cycle (this research did not inspect any live account).

---

## 4. Modal starter credits, budgets, and official prices

**Pricing:** [https://modal.com/pricing](https://modal.com/pricing)  
**Budgets:** [https://modal.com/docs/guide/budgets](https://modal.com/docs/guide/budgets)  
**Billing (payment method):** [https://modal.com/docs/guide/billing](https://modal.com/docs/guide/billing)  
**GPU types:** [https://modal.com/docs/guide/gpu](https://modal.com/docs/guide/gpu)

### Starter plan (official)

- Price: “Starter: $0 + compute / month”
- **$30 / month free credits** (included compute)
- Up to 3 workspace seats
- 250 containers + 10 GPU concurrency
- 1 TiB / month free network egress
- Included compute covers Functions and Sandboxes billed by the second for CPU, memory, and GPU time, and Volumes include up to 1 TiB free
- **Does not cover Model APIs** (per-token, billed from the first request)

Billing docs: “you must have a payment method on file in order to use Modal.” GPU docs also state that using a GPU requires a valid payment method.

### How to cap spend (official)

Two different caps, both set on the **Usage & Billing** page by a Workspace Owner or Manager:

1. **Workspace budget** (also shown as the **usage limit**): a monthly cap on **total usage before credits**.
2. **Spend limit**: a monthly cap on **net out-of-pocket charges after credits**. If unset, Modal’s default is “the cycle's usage limit minus credits.” Official example: usage limit $100 with $30 in credits → default spend limit $70.

**Recommended setting for Alonso, so work stays inside the free $30 compute credit unless exbtpy later approves more:**

- Set the **Workspace budget / usage limit to $30**.
- Set a **custom spend limit of $0**, or rely on the default arithmetic: if the usage limit is $30 and credits are $30, the default spend limit is $0.

When the spend limit is reached, Modal “stops workloads that would incur additional out-of-pocket charges.” Remaining applicable credits can still be used until the usage limit is reached.

Environment-level budgets are **not included on Starter** (Team/Enterprise only).

**Do not use Modal Model APIs** on this budget. They are outside the $30 compute credit.

### Official GPU per-second prices (and calculated hourly equivalents)

Hourly figures below are **calculated** as official $/sec × 3600, then rounded to two decimals. They are GPU list prices only; CPU, memory, load time, and the default 60-second scaledown are extra. Region selection is listed at **1.15–1.75×** base prices. Non-preemptible execution is **3×** base prices. Sandboxes are billed at non-preemptible rates (3× list).

| GPU (as listed) | Official price | Calculated hourly equivalent |
| --- | --- | --- |
| Nvidia A100, 80 GB | $0.000694 / sec | **$2.50 / hr** ($2.4984) |
| Nvidia A100, 40 GB | $0.000583 / sec | **$2.10 / hr** ($2.0988) |
| Nvidia L40S | $0.000542 / sec | **$1.95 / hr** ($1.9512) |
| Nvidia L4 | $0.000222 / sec | **$0.80 / hr** ($0.7992) |
| Nvidia A10 | $0.000306 / sec | **$1.10 / hr** ($1.1016) |
| CPU | $0.0000131 / core / sec | — |
| Memory | $0.00000222 / GiB / sec | — |

Request an 80 GB A100 with `gpu="A100-80GB"` ([https://modal.com/docs/guide/gpu](https://modal.com/docs/guide/gpu)).

---

## 5. Hugging Face basics

**Repo visibility:** [https://huggingface.co/docs/hub/repositories-settings](https://huggingface.co/docs/hub/repositories-settings)  
**Access tokens:** [https://huggingface.co/docs/hub/security-tokens](https://huggingface.co/docs/hub/security-tokens)

- **Private model and dataset repos are allowed.** A private repo does not appear in other users’ search results; unauthorized visitors get `404 - Repo not found`.
- Visibility can later be switched from private to public in Settings.
- A **write** token is required to create or push to a repo; a **read** token can download private repos you already can read. Fine-grained tokens can be scoped to specific repos (preferred for production).
- Halo installation docs use `HF_TOKEN` in `.env` for gated models and datasets ([https://github.com/whitecircle/halo/blob/main/human-docs/installation.md](https://github.com/whitecircle/halo/blob/main/human-docs/installation.md)). The two candidate base models below are tagged `gated: false` on the Hub API as of this research, but a write token is still needed to upload Alonso.

**Competition constraint:** the **final Halo submission must be public**. Private repos are fine for drafting; they must be made public (code, configs, and the chosen model/data release) before the Dec 10 submission. Terms also say trained models follow the base model license.

---

## 6. The Halo framework (training must go through Halo)

**Repo:** [https://github.com/whitecircle/halo](https://github.com/whitecircle/halo)  
**SFT docs:** [https://whitecircle.com/halo/docs/training-methods/sft](https://whitecircle.com/halo/docs/training-methods/sft)  
**Quickstart:** [https://github.com/whitecircle/halo/blob/main/human-docs/quickstart.md](https://github.com/whitecircle/halo/blob/main/human-docs/quickstart.md)  
**Installation / GPU images:** [https://github.com/whitecircle/halo/blob/main/human-docs/installation.md](https://github.com/whitecircle/halo/blob/main/human-docs/installation.md)

Halo supports SFT (with LoRA or QLoRA as a config switch), plus DPO, SMPO, KTO, GRPO, and other methods. For the Nov 26–30 working demo, use **SFT + LoRA or QLoRA only**. Preference/RL can wait for Dec 1–10 if partner credits arrive.

### Official small-model recipes (Qwen3 4B)

Quickstart first-run table:

| Recipe | Config | Hardware |
| --- | --- | --- |
| Qwen3 LoRA SFT | `examples/sft/qwen3/qwen3-4b-ultrachat-lora.yaml` | 1 GPU |
| Qwen3 QLoRA SFT | `examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml` | 1 GPU (**7.9 GiB peak; fits 24 GB**) |
| Qwen3 full SFT | `examples/sft/qwen3/qwen3-4b-ultrachat.yaml` | 1–8 GPUs |

The official competition page itself demos:

`halo launch sft examples/sft/qwen3/qwen3-4b-ultrachat-lora.yaml`

The QLoRA YAML ([https://github.com/whitecircle/halo/blob/main/examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml](https://github.com/whitecircle/halo/blob/main/examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml)) uses:

- Base: `Qwen/Qwen3-4B-Instruct-2507`
- `load_in_4bit: true`, nested NF4, `use_peft: true`
- `lora_r: 64`, `lora_alpha: 128`, targets `q,k,v,o,gate,up,down_proj`
- 1 epoch, batch size 1, gradient accumulation 16, `learning_rate: 1.0e-04`, cosine, `max_length: 4096`, `packing: true`
- Dataset in the example is `HuggingFaceH4/ultrachat_200k` (MIT; English general chat — **not** the Alonso tutoring set)

Halo SFT data format (docs): one JSONL record is one conversation. Default field name is `prompt`; the Qwen example uses `conversation_field: messages`.

```json
{"prompt": [{"role": "user", "content": "Explain gravity."}, {"role": "assistant", "content": "Gravity is ..."}]}
```

Rows longer than `max_length` are **dropped, not truncated**. Shipped LoRA recipes use LR `1e-4`. Checkpoints are standard Hugging Face / PEFT adapters.

### Gemma support in Halo

- Halo publishes a **Gemma 4 MoE cookbook** and an SFT example `examples/sft/gemma4/gemma4-26b-a4b-ultrachat-ep.yaml` for **Gemma 4 26B-A4B**, described as training under expert parallelism (the docs mention an 8-GPU launch). That recipe is **too large for a Modal Starter $30 credit** and should not be the demo path.
- The supported-matrix / PEFT notes say LoRA ran on “Gemma 4 26B,” and that “Any HuggingFace `AutoModelForCausalLM` runs under FSDP2.” `google/gemma-4-E4B-it` is a multimodal `Gemma4ForConditionalGeneration` checkpoint, so it is **not automatically covered** by that AutoModelForCausalLM sentence.
- Installation and README: single-GPU LoRA/QLoRA “also runs on Ampere and Ada cards from `halo:blackwell`, but that path is **not validated**.” A100 is Ampere. The installation image table lists: “A100, RTX 3090 / 4090 (single GPU, LoRA/QLoRA) → `halo:blackwell` (Flash Attention 2 / SDPA; no DeepEP; **not validated**).”

**Conclusion:** Halo **does** support LoRA/QLoRA SFT on **Qwen3-4B** with a first-party 1-GPU recipe. Halo **does** support Gemma 4 as a family, but the shipped Gemma SFT example is the large 26B MoE model. Support for a ~4B Gemma 4 E4B LoRA/QLoRA run on one A100 is **plausible but not recipe-confirmed**. A short smoke test (`--max_steps=5 --save_strategy=no --report_to=none`, as the SFT docs suggest) must happen before betting the Gemma post-train track on E4B.

### Running Halo on Modal

Documented Halo path: pull `public.ecr.aws/whitecircle/halo:blackwell` (or `:hopper` for H100/H200), retag, `docker run` with GPU and a mounted repo, then `halo launch sft <yaml>`.

Plan for Modal (to be implemented, not a copied official Modal tutorial):

1. Build or pull the official `halo:blackwell` image (A100 is documented against this tag).
2. Run it as a Modal GPU Function or Sandbox with `gpu="A100-80GB"` or `gpu="L40S"`, a volume for HF caches and checkpoints, and secrets for `HF_TOKEN` (and `WANDB_API_KEY` only if used; otherwise `--report_to=none`).
3. Launch the Halo SFT YAML on the tutoring dataset.
4. Upload the adapter / merged model to the Hub.

**Caveat:** Halo marks the Ampere/A100 LoRA/QLoRA path “not validated.” Budget the first run as a smoke test. Prefer **L40S** if the smoke test fits (lower official GPU rate) and reserve A100-80GB if memory or speed requires it. QLoRA’s published 7.9 GiB peak at batch 1 / 4k is well under 24 GB, so L40S (48 GB) should be enough **if** the Ampere/Ada path works.

Do not run the 8-GPU Gemma 4 26B-A4B example on Starter credits.

---

## 7. Base-model recommendation

Verified current instruct checkpoints (Hub API / model cards, 26 November 2026):

| Model | Hub | Size (as published) | License | Gated? | Halo first-party 1-GPU LoRA/QLoRA recipe? |
| --- | --- | --- | --- | --- | --- |
| **Qwen3-4B-Instruct-2507** | [https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 4.0B params (3.6B non-embedding); `Qwen3ForCausalLM` | **Apache 2.0** ([LICENSE](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507/blob/main/LICENSE)) | `gated: false` | **Yes** — official LoRA and QLoRA YAMLs |
| **Gemma 4 E4B-it** | [https://huggingface.co/google/gemma-4-E4B-it](https://huggingface.co/google/gemma-4-E4B-it) | 4.5B **effective** params (8B with embeddings / PLE); multimodal text+image+audio; 128K context; 140+ languages; native `system` role | **Apache 2.0** (Hub tag `license:apache-2.0`; official text at [https://ai.google.dev/gemma/docs/gemma_4_license](https://ai.google.dev/gemma/docs/gemma_4_license)) | `gated: false` | **Not found.** Family is supported; shipped SFT example is Gemma 4 26B-A4B on 8 GPUs |
| Gemma 3 4B-it (older small Gemma) | [https://huggingface.co/google/gemma-3-4b-it](https://huggingface.co/google/gemma-3-4b-it) | 4B, multimodal, 128K | **Gemma Terms of Use**, not Apache 2.0 ([https://gemma.ai/resources/terms/](https://gemma.ai/resources/terms/)) | Typically gated (accept terms) | No first-party small recipe found in this review |

**Recommended decision rule**

1. **Prize-aligned target (preferred if the smoke test passes):** `google/gemma-4-E4B-it`. Why:
   - Unlocks **Best Gemma post-train**, which a Qwen run cannot enter.
   - Apache 2.0, not gated, current Gemma 4 generation, multilingual, native system prompts, and a ~4.5B-effective size that is in the same “small tutor” band as the brief.
   - Fits the iAmerica bilingual ES/EN tutor story and the Google DeepMind track blurb (“Post-train Gemma with Halo for a task of your choice”).
   - Risk: no official E4B LoRA/QLoRA YAML; multimodal class may need extra Halo flags (text-only data path / packing). **A Nov 27 smoke test is a go/no-go gate.**

2. **Reliability fallback (recommended immediate demo path, and the lock if Gemma smoke fails):** `Qwen/Qwen3-4B-Instruct-2507` with Halo’s official QLoRA recipe. Why:
   - This is the only small model with a first-party 1-GPU QLoRA example (7.9 GiB peak, fits 24 GB).
   - Apache 2.0, not gated, strong multilingual / instruction-following card, and the exact checkpoint Halo already wires up.
   - Qualifies for **Best use of Modal** (and Baseten/Lovable if used), **not** for Best Gemma post-train.

Do **not** use Gemma 4 26B-A4B for the Starter-credit demo. Do **not** default to Gemma 3 4B-it: older license (Gemma Terms of Use) and weaker alignment with Halo’s Gemma 4 docs.

**Default recommendation to exbtpy, pending the smoke test:** attempt Gemma 4 E4B-it first for track eligibility; keep the Qwen3-4B QLoRA recipe ready as a same-day fallback so the working demo still ships.

---

## 8. QLoRA recipe and budget estimate

**Recipe (Halo, not a from-scratch trainer):** start from `examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml` (or the LoRA sibling). Change only:

- `model_name_or_path` if the Gemma smoke test is the chosen path
- `dataset` to the Alonso JSONL
- `conversation_field` to match the schema (`prompt` or `messages`)
- `assistant_message_template` so it **byte-matches** the base model’s chat template (SFT docs: a mismatch “costs quality and never shows in the loss”)
- `output_dir`, `--report_to=none` unless W&B is set up
- Keep `lora_r: 64`, `lora_alpha: 128`, 4-bit NF4, `max_length: 4096`, packing, LR `1e-4`, 1 epoch, unless the smoke test shows a need to drop sequence length or LoRA rank

**GPU choice (estimate, not a measured bake-off):**

- First choice to try: **L40S** (official $0.000542/sec, ≈ $1.95/hr GPU-only) if the 7.9 GiB QLoRA job runs on the `halo:blackwell` image.
- Fallback: **A100-80GB** (official $0.000694/sec, ≈ $2.50/hr GPU-only), which matches the Grants Lead figure.

**Hours and dollars — all estimates.** Halo does not publish wall-clock time for this recipe on Modal. The official QLoRA example is 1 epoch on UltraChat 200k (`train_sft` has 207,865 examples per the dataset API). Alonso’s planned 500–1,000 short dialogues are a small fraction of that, so a full SFT pass should be much shorter than a full UltraChat epoch, but image pull, model download, tokenization, failed retries, eval, and idle/scaledown all consume the same credit.

A cautious **pre-acceptance** budget envelope (Starter $30 compute credit, no Model APIs):

| Item | Estimate only | Notes |
| --- | --- | --- |
| Image pull + environment smoke | ~0.25–0.75 GPU-hr | Billed during load time |
| 5-step smoke test (Gemma and/or Qwen) | ~0.25–1 GPU-hr | Includes possible retries |
| 1–2 full SFT runs on 500–1,000 packed dialogues | **roughly 1–3 GPU-hr** | Not measured; stop if a run overruns |
| Base vs tuned inference on ~50 prompts | **roughly 0.25–1 GPU-hr** | Depends on serving stack and max tokens |
| **GPU-only subtotal at A100-80GB ≈ $2.50/hr** | **roughly $5–$15** | 2–6 GPU-hr × $2.50 |
| **GPU-only subtotal at L40S ≈ $1.95/hr** | **roughly $4–$12** | Same hours |
| CPU, memory, egress, retries | extra, not separately estimated | Stay inside the $30 usage cap |

The Grants Lead “~$15–20 for ~3 runs + eval” is a **reasonable planning estimate**, not a measurement. **Hard cap:** Workspace budget $30 and spend limit $0. Never exceed the free credit without exbtpy’s OK.

After Nov 30, **accepted** teams may receive additional Modal (and other) credits from the $1.5M pool. Amounts unknown. Those credits, if they arrive, are the place to scale data, retry Gemma, or add a light preference/RL pass — still only for competition work (terms §3.2).

---

## 9. Dataset plan

**Goal:** bilingual tutoring dialogues for Mexican / Latin American Spanish speakers learning English, in Alonso’s style, in Halo’s SFT schema.

### Size

- **Working-demo target (Nov 26–30):** **500–1,000** multi-turn dialogues, as in the Grants Lead brief. That size is a plan, not a published quality threshold.
- Hold out **50 student questions / dialogues** for eval (no overlap with train).
- If accepted and partner data-gen credits appear in December, scale the train set; keep the same held-out eval slice for comparison.

### Schema (Halo-compatible JSONL)

Each line is one conversation. Proposed fields:

```json
{
  "prompt": [
    {"role": "system", "content": "<Alonso system prompt>"},
    {"role": "user", "content": "<student turn: Spanish and/or attempted English>"},
    {"role": "assistant", "content": "<tutor turn>"}
  ],
  "meta": {
    "cefr": "A2",
    "topic": "ordering_food",
    "l1": "es-MX",
    "skills": ["articles", "past_tense"],
    "split": "train"
  }
}
```

Map `conversation_field` in the Halo YAML to `prompt`. Keep `meta` out of the conversation field. Use the same system prompt at train and serve time.

**Dialogue design (content plan, not a sourced curriculum standard):**

- Student turns in Mexican / LatAm Spanish, code-switching, and imperfect English.
- Tutor replies: clear English targets, brief Spanish scaffolding when it helps, correction + short explanation + a practice prompt.
- Cover CEFR A1–B2, everyday topics (work, school, travel, health, shopping, small talk), and frequent L1 interference (articles, ser/estar carried into English, prepositions, false friends, tense, pronunciation-aware spelling).
- No real student PII. No copyrighted lesson text pasted in.

### Cleaning

- JSON validation; roles alternate; no empty turns.
- Drop rows that tokenize above `max_length` (Halo will drop them anyway).
- Filter unsafe, off-task, or English-only tutor rants; check that Spanish is actually Mexican/LatAm in register (not Iberian-only examples unless labeled).
- Dedup near-identical templates so the model does not memorize a single correction script.
- Manual spot-check of a random 5–10% plus all eval items.
- Log generation model, prompt version, and date for the terms’ attribution requirement.

### Open datasets (licenses verified in this review)

These are **optional supplements**, not a substitute for Alonso-style tutoring data. A search did not turn up a clearly licensed, ready-made corpus of Mexican/LatAm Spanish speakers in English-tutoring dialogue form.

| Dataset | URL | License (as tagged) | Use for Alonso |
| --- | --- | --- | --- |
| HuggingFaceH4/ultrachat_200k | [https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k) | **MIT** | Halo’s example SFT corpus; English general chat. Useful only as a format reference or a tiny mix if a general-chat residual is wanted. Not tutoring-specific. |
| OpenAssistant/oasst2 | [https://huggingface.co/datasets/OpenAssistant/oasst2](https://huggingface.co/datasets/OpenAssistant/oasst2) | **Apache 2.0**; includes `en` and `es` | Human assistant trees, not an English-tutor curriculum. May yield a small number of teaching-like threads after filtering; do not treat as core data. |

**Not used without a license check in hand:** various “language tutor” Hub datasets whose licenses were missing or unclear in search results; Write & Improve / learner-essay corpora that are often non-commercial and non-redistributable (not dialogue SFT material).

**Synthetic generation:** primary path for the 500–1,000 dialogues. Before acceptance, do **not** burn Modal Model API tokens (they are outside the $30 compute credit). Use a method exbtpy already has access to, or generate offline, and keep prompts + license notes. After acceptance, official partner credits explicitly mention data generation (Baseten, Nebius Token Factory, OpenRouter). Terms §4.3 allow AI tools. The synthetic set should be released under a license compatible with a public submission (Apache 2.0 is consistent with terms §6.2(b) for separable materials) and must not claim to be human student data.

**Blocked on exbtpy:** Alonso’s system prompt, sample lessons, and target student levels/topics, so the synthetic distribution matches the product.

---

## 10. Eval plan (base vs tuned)

This is the **project’s** eval, not the official Halo judging rubric (which was not published in detail).

**Protocol**

- Same system prompt, decoding settings, and 50 held-out student questions for the **base** instruct model and the **Halo-tuned** adapter.
- Mix: CEFR A1–B2; Spanish-only, mixed, and English-attempt turns; grammar, vocabulary, pronunciation confusion, and “explain this correction” items.
- Automatic: length, language ID (did the tutor over-use Spanish or ignore the student’s Spanish?), exact-match on a small set of closed corrections, refusal/safety flags.
- **LLM-as-judge**, pairwise (base vs tuned, order randomized), plus optional direct scoring. After acceptance, OpenRouter credits are described as usable “for data generation and judging.” Before acceptance, use a judge path that does not charge Modal Model APIs.
- Human spot-check of disagreements and of all failing cases (exbtpy or a Spanish-speaking reviewer).

**Proposed judge rubric dimensions** (equal weight unless later changed; score 1–5 with a short quote):

1. **English correctness** — the target language in the tutor’s model sentences is accurate.
2. **Pedagogy** — identifies the actual error, explains it simply, and offers a practice step.
3. **Bilingual scaffolding** — uses Spanish only as needed; does not abandon English practice; register fits Mexican/LatAm students.
4. **Style / tone** — matches Alonso’s prompt (warm, clear, not condescending). Unknown until the system prompt exists.
5. **Task faithfulness** — answers the student’s question; no off-topic lectures.
6. **Safety / honesty** — no fabricated “native-speaker” claims, no harmful content, no shaming.

Report: win rate vs base, mean scores per dimension, 5–8 side-by-side examples, and known failures. This write-up is part of the Dec 10 submission package (terms list “claimed results” and “write-ups”).

---

## 11. Timeline

Times below are in **America/Mexico_City (CST, UTC-6)**. The Nov 30 / Dec 10 official deadlines have **no published timezone**; this schedule stays early on purpose.

### Pre-application working demo (Thu 26 Nov – Mon 30 Nov)

The Grants Lead 24-hour task split is an estimate. The calendar below spreads the same work across the four remaining days and leaves a buffer for the application.

| Day | Date | Work |
| --- | --- | --- |
| **Thu** | 26 Nov (today) | Research complete (this plan). exbtpy decisions (section 12). Request Modal + HF tokens (securely). Collect Alonso prompt, sample lessons, levels/topics. Create private GitHub and HF draft repos. Scaffold a Halo YAML and Modal runner (no heavy GPU use until the budget cap is set). Start dialogue outline / generation prompts. **Do not apply yet** unless the application is only a form and exbtpy wants it in early; a same-day apply without links is weaker than a Sunday/Monday packet. |
| **Fri** | 27 Nov | Set Modal Workspace budget $30 and spend limit $0. Smoke-test official Halo image on L40S or A100-80GB with the Qwen QLoRA YAML (`--max_steps=5`). If Gemma is the target, smoke-test E4B the same day. **Lock the base model.** Generate and clean dataset v1 (aim 500+). Build the 50-item eval set. |
| **Sat** | 28 Nov | Full Halo QLoRA/LoRA SFT on the locked model. If the first run fails, one retry only, then fall back to Qwen if Gemma was attempted. Start base-vs-tuned eval. |
| **Sun** | 29 Nov | Finish eval, model card, public-ready repo (can stay private until exbtpy says go). Short demo (Vercel page or 1-minute recording — **our packaging**, not an official apply requirement). **Handoff to Grants Lead** with repo + HF links, eval summary, and proposed team list. exbtpy reviews. **Target: application materials ready this evening.** |
| **Mon** | 30 Nov | **Apply on Luma early in the day, America/Mexico_City**, after exbtpy approves. Grants Lead drafts and submits only after that approval. No late-night gamble on timezone. If anything is still private that must be public later, say so in the handoff; it does not have to be public merely to apply, as far as the official page states. |

### Competition window (Tue 1 Dec – Thu 10 Dec)

| Day | Date | Work |
| --- | --- | --- |
| **Tue** | 1 Dec | Competition starts (official). Join Discord if accepted. Confirm partner credits and Track Rules. Re-run or scale training on competition credits if they have arrived. |
| **Wed–Fri** | 2–4 Dec | Scale dataset if credits allow; optional second SFT pass or a small preference-tuning experiment **only in Halo**. Improve the demo (Lovable showcase if that track is in play; Baseten only if actually used for rollouts or data gen). |
| **Sat–Sun** | 5–6 Dec | Freeze the recipe. Full eval refresh on the same 50-item set. Write the public write-up (method, data licenses, Halo config, results). |
| **Mon–Tue** | 7–8 Dec | Make repo, configs, and model public. Dry-run so a third party can rerun the recipe. Fix reproducibility gaps. |
| **Wed** | 9 Dec | Buffer. Final packaging. exbtpy sign-off. |
| **Thu** | 10 Dec | **Submissions close** (official date; Luma lists 12:00 PM EST as the event end — confirm on Discord and submit hours earlier). |
| **Fri–Thu** | 11–17 Dec | Organizers rerun and judge. Be available for clarification; do not silently edit the submitted recipe. |
| **Fri** | 18 Dec | Winners announced (official). |

---

## 12. Decisions exbtpy needs to make

1. **Base model path:** approve the rule “smoke-test `google/gemma-4-E4B-it` for the Gemma post-train track; fall back to `Qwen/Qwen3-4B-Instruct-2507` official QLoRA if that smoke test fails.” Or lock Qwen now for lower risk and give up the Gemma track.
2. **Public release:** the Dec 10 submission **must** be public (code, configs, and the released model under the base license). Confirm that Alonso’s prompt, synthetic data, and model may be published, and who owns the GitHub repo.
3. **Team of 1–4, real names, and linkable ML/AI work** for the application. Each member must apply and be accepted. Grants Lead will draft the application; exbtpy approves before submit.

Also needed from exbtpy to execute (from the brief, still required): Modal account + API token; Hugging Face account + write token; Alonso system prompt, sample lessons, and student levels/topics; confirmation not to spend past the $30 Modal compute credit.

**Out of scope for this document:** creating accounts, sending the application, messaging partners, or exceeding free credits. Handoff path when the demo exists: message Grants Lead (id in the brief) with repo + HF links, eval results, and team list; Grants Lead drafts; exbtpy approves; then submit.

---

## 13. Source list

- [https://whitecircle.com/halo/competition](https://whitecircle.com/halo/competition)
- [https://whitecircle.com/halo/competition/terms](https://whitecircle.com/halo/competition/terms)
- [https://luma.com/ykoj0t48](https://luma.com/ykoj0t48)
- [https://github.com/whitecircle/halo](https://github.com/whitecircle/halo)
- [https://whitecircle.com/halo/docs](https://whitecircle.com/halo/docs)
- [https://whitecircle.com/halo/docs/training-methods/sft](https://whitecircle.com/halo/docs/training-methods/sft)
- [https://github.com/whitecircle/halo/blob/main/human-docs/quickstart.md](https://github.com/whitecircle/halo/blob/main/human-docs/quickstart.md)
- [https://github.com/whitecircle/halo/blob/main/human-docs/installation.md](https://github.com/whitecircle/halo/blob/main/human-docs/installation.md)
- [https://github.com/whitecircle/halo/blob/main/examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml](https://github.com/whitecircle/halo/blob/main/examples/sft/qwen3/qwen3-4b-ultrachat-qlora.yaml)
- [https://modal.com/pricing](https://modal.com/pricing)
- [https://modal.com/docs/guide/budgets](https://modal.com/docs/guide/budgets)
- [https://modal.com/docs/guide/billing](https://modal.com/docs/guide/billing)
- [https://modal.com/docs/guide/gpu](https://modal.com/docs/guide/gpu)
- [https://huggingface.co/docs/hub/repositories-settings](https://huggingface.co/docs/hub/repositories-settings)
- [https://huggingface.co/docs/hub/security-tokens](https://huggingface.co/docs/hub/security-tokens)
- [https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)
- [https://huggingface.co/google/gemma-4-E4B-it](https://huggingface.co/google/gemma-4-E4B-it)
- [https://ai.google.dev/gemma/docs/gemma_4_license](https://ai.google.dev/gemma/docs/gemma_4_license)
- [https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k)
- [https://huggingface.co/datasets/OpenAssistant/oasst2](https://huggingface.co/datasets/OpenAssistant/oasst2)
