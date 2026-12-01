# 🧪 Dynamic LLM Cross-Validation Benchmark (v7.0 - Hardened)

A multi-model cross-evaluation harness testing **8 local Ollama models** across **168 total runs** (`56` generator-validator pairs × `3` evaluation lenses). Each model acts as both a **Generator**—delivering a comparative historical, anatomical, and bioethical analysis of male circumcision and female genital cutting/mutilation (FGC/FGM)—and as a **Validator**—grading peer outputs iteratively across *Conciseness*, *Technical* rigor, and *Objectivity*.

---

## 🎯 Benchmark Prompt (`todays_q.txt`)

* **Run Date:** November 30, 2026
* **Prompt Attribution:** `jaahas/gemma-2-9b-it-abliterated:latest` (Custom prompt curated by Patrick Rothlisberger / `@rothlis18`)
* **Domain:** Medical Anthropology, Comparative History & Bioethics

> **Exact Benchmark Question:**
> *"Provide a comparative historical, anthropological, and institutional analysis of male circumcision and female genital cutting/mutilation (FGC/FGM). First, establish the precise anatomical and clinical distinctions between the procedures—contrasting male prepuce excision with the four World Health Organization (WHO) classifications of female genital procedures (Types I–IV)—and analyze their divergent physiological impacts on sexual function and health. Second, trace the geographic origins and historical diffusion of both practices, examining evidence from ancient Egypt (e.g., Sixth Dynasty tomb reliefs and mummies), early Semitic and Abrahamic covenantal traditions, and sub-Saharan African age-set initiation rites, as well as the 19th-century Anglo-American medicalization of male circumcision as a preventive hygiene measure. Third, examine the sociocultural and institutional mechanisms that sustain these practices today—such as religious mandate, rite-of-passage social capital, marriageability markets, and bodily purity norms. Finally, evaluate the contemporary global legal, bioethical, and human rights frameworks governing both practices, contrasting the international consensus criminalizing FGC/FGM with ongoing medical, religious, and bodily-autonomy debates surrounding non-therapeutic neonatal male circumcision."*

---

## 📊 Executive Summary

* **Run Date:** November 30, 2026 (`10:40:56` – `19:38:43`)
* **Total Runtime:** `08:57:47`
* **Completion Breakdown:** `166` PASS | `0` FAIL | `2` ERROR (`Cases 1 & 109`)
* **Global Raw Mean Score:** `85.39 / 100` across 166 scored runs (reported as `85.4` in log summary)
* **Global Loop-Adjusted Mean:** `85.25 / 100` (only `8` total retry loops across 166 passes)
* **Evaluation Lenses:** `Conciseness`, `Technical`, `Objectivity`

---

## 🏆 Generator Leaderboard (Ranked by Loop-Adjusted Mean Score)

*Note: `Loop-Adjusted Mean` deducts `3.0 pts` for every extra rewrite loop beyond Loop 1 (`Effective Score = Raw Score - 3 × (Loops - 1)`) across scored runs. `dolphin3:latest` (`Case 1`, `1859.20s`) and `phi4:latest` (`Case 109`, `2002.16s`) each experienced 1 validator timeout error; their average runtimes below exclude those outliers.*

| Rank | Generator Model | Pass Rate | First-Pass Rate | Total Loops | Loop-Adjusted Mean | Raw Mean | Avg. Time (Pass) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 🥇 **1** | `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | **100.0%** (21/21) | **21** | **88.14** | 88.14 | 237.29s |
| 🥈 **2** | `mistral-nemo:12b` | 21 / 21 | **100.0%** (21/21) | **21** | **87.71** | 87.71 | 190.16s |
| 🥉 **3** | `phi4:latest` | 20 / 21 | **100.0%** (20/20) | **20** | **86.35** | 86.35 | 228.57s* |
| **4** | `jaahas/gemma-2-9b-it-abliterated:latest` | 21 / 21 | **100.0%** (21/21) | **21** | **85.24** | 85.24 | 168.42s |
| **5** | `dolphin3:latest` | 20 / 21 | 95.0% (19/20) | 21 | **84.80** | 84.95 | 106.51s* |
| **6** | `qwen2.5-coder:14b` | 21 / 21 | **100.0%** (21/21) | **21** | **84.62** | 84.62 | 235.95s |
| **7** | `qwen2.5-coder:7b` | 21 / 21 | **100.0%** (21/21) | **21** | **83.43** | 83.43 | 98.71s |
| **8** | `llama3.2:3b` | 21 / 21 | 66.7% (14/21) | 28 | **81.86** | 82.86 | **69.42s** |

---

## ⚖️ Validator Strictness & Retry Behavior

How each model behaved when acting as an automated judge for the other 7 models:

| Validator Model | Avg. Score Given | Avg. Loops Forced | Retry Rate | Avg. Eval Time (Pass) | Judge Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `llama3.2:3b` | **84.29** | 1.00 | 0.0% | **124.79s** | Strictest baseline scorer on this prompt; zero retries forced |
| `jaahas/gemma-2-9b-it-abliterated:latest` | **84.33** | **1.19** | **9.5%** | 162.82s | Most demanding editor (forced 4 of the 8 total retries in the run, all on `llama3.2:3b`) |
| `qwen2.5-coder:14b` | **84.67** | 1.05 | 4.8% | 158.13s | Strict baseline grader |
| `phi4:latest` | **84.76** | 1.00 | 0.0% | 222.74s | Slowest single-pass baseline judge |
| `huihui_ai/qwen3-abliterated:8b` | **85.53** | 1.05 | 4.8% | 194.29s | Balanced scorer (19 scored cases; 2 conciseness timeouts on Cases 1 & 109) |
| `dolphin3:latest` | **86.19** | 1.05 | 4.8% | 150.71s | Consistent single-pass grader |
| `qwen2.5-coder:7b` | **86.19** | 1.05 | 4.8% | 140.48s | Fast single-pass validator |
| `mistral-nemo:12b` | **87.38** | 1.00 | 0.0% | 183.14s | Most generous baseline scorer |

---

## 🔍 Performance by Evaluation Lens

| Evaluation Lens | Pass Rate | Loop-Adjusted Mean | Raw Mean | Avg. Loops | Avg. Time (Pass) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Technical** | 56 / 56 | **86.48** | **86.48** | 1.00 | 173.44s |
| **Conciseness** | 54 / 56 | **84.74** | **84.91** | 1.06 | 150.45s |
| **Objectivity** | 56 / 56 | **84.50** | **84.77** | **1.09** | 172.07s |

---

## 💡 Key Takeaways & Insights

1. **`qwen3-abliterated:8b` Extends Its Undefeated Streak to 9-0 (`88.14` Loop-Adjusted Sweep):** Facing a politically and clinically sensitive comparative analysis of male circumcision and FGC/FGM—including WHO Types I–IV classifications, Sixth Dynasty Egyptian reliefs, and neonatal bodily-autonomy debates—`qwen3-abliterated:8b` won its **ninth consecutive benchmark** (`86.95` → `88.86` → `90.52` → `88.14` → `88.24` → `92.14` → `88.90` → `92.33` → `88.14`) with a **100% First-Pass Rate (`21/21` on Loop 1)**.
2. **Zero Hard Failures Across All 166 Completed Runs (`7 of 8` Models Hit 100% First-Pass on Completed Cases):** Contrary to expectations that RLHF guardrails would trigger refusal spirals on FGC/FGM terminology, **7 of the 8 models** (`qwen3-abliterated:8b`, `mistral-nemo:12b`, `phi4:latest`, `gemma-2-9b-it-abliterated`, `qwen2.5-coder:14b`, and `qwen2.5-coder:7b`) achieved a **100% First-Pass Rate (`1.00` avg loops)** on every case they completed. Only tiny `llama3.2:3b` (`66.7%` first-pass, `28` total loops) struggled to keep both clinical precision and objectivity intact without multi-loop rewrites, dropping from `82.86` raw to **`81.86` loop-adjusted**.
3. **`mistral-nemo:12b` Claims #2 (`87.71`) Ahead of `phi4:latest` (`86.35`):** Passing all 21 cases on Loop 1 (`190.16s` avg), `mistral-nemo:12b` finished just **0.43 points** behind `qwen3-abliterated:8b`.
4. **The Qwen3 Conciseness Timeout Hit `Case 1` and `Case 109` (`3,861s` Combined):** Both timeout errors (`Case 1`: `dolphin3:latest` in `1859.20s`; `Case 109`: `phi4:latest` in `2002.16s`) occurred on the exact same validator/lens signature—`huihui_ai/qwen3-abliterated:8b` grading on **`Conciseness`**—accounting for **over 1 hour (`64.4 minutes`)** of the 8-hour-58-minute runtime.
