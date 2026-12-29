<div align="center">

# DEC-Bench
### Benchmarking the Decision Value of Probability Calibration

[![Project Page](https://img.shields.io/badge/Project%20Page-DEC--Bench-2A4660?style=for-the-badge)](https://absolute-tensor-field-lab.github.io/DEC-Bench/)
[![Models](https://img.shields.io/badge/Models-20%20across%2018%20Providers-3E7558?style=for-the-badge)](#20-model-leaderboard)
[![Cases](https://img.shields.io/badge/Cases-5%2C200%20Exact--Posterior-C48329?style=for-the-badge)](#benchmark-overview)
[![License](https://img.shields.io/badge/Data-100%25%20Synthetic-525B66?style=for-the-badge)](#citation)

**Songqi Kong**<sup>1</sup>, **Chenzhao Wang**<sup>2</sup>, **Qing Cai**<sup>3,\*</sup>

<sup>1</sup>Ocean University of China &nbsp;·&nbsp; <sup>2</sup>Independent Researcher &nbsp;·&nbsp; <sup>3</sup>Hefei University of Technology  
<sub><sup>\*</sup>Corresponding author · Released under [Absolute Tensor Field Lab](https://github.com/Absolute-Tensor-Field-Lab)</sub>

[Project Website](https://absolute-tensor-field-lab.github.io/DEC-Bench/) · [中文主页](https://absolute-tensor-field-lab.github.io/DEC-Bench/zh/) · [中文 README](README_zh.md) · [Key Findings](#key-findings) · [20-Model Leaderboard](#20-model-leaderboard) · [Citation](#citation)

</div>

---

<p align="center">
  <img src="docs/assets/fig1_overview.png" alt="DEC-Bench Overview" width="100%" />
</p>

## Overview

When a screening policy escalates cases using a single cost-determined probability threshold, does better probability calibration actually improve decisions?

**DEC-Bench** (**D**ecision-**E**xact **C**alibration Benchmark) is a synthetic rule-based benchmark of **5,200 cases across six programmatic task families** designed to measure probability error and expected decision cost on the exact same cases. Every uncertain task specifies ten indexed weighted candidate worlds (`W01`–`W10`) drawn exclusively by integer weight summing to 100%, giving an exact rational posterior $q \in \mathbb{Q}$ and exact expected action costs before any outcome is sampled.

## Key Findings

Across **20 models from 17 providers** (15 hosted typed decision models across 14 providers and 5 open-weight instruction-tuned LLMs adding 3 providers via exact first-token `Yes`/`No` log-probabilities; **44,000 paired test evaluations**, or **52,000 E2 evaluations including dev**, zero missingness) at a 10:1 miss-to-false-alarm cost ratio ($t = 1/11 \approx 9.1\%$):

1. **Fitted Overconfidence & Always-Escalate Saturation ($\pi = 50\%$)**
   - On the symmetric 20-point grid at $\pi = 50\%$ and $t = 1/11$, the constant always-escalate policy incurs exact regret $R_{10} = 0.1125$. After temperature scaling, **16 of 20 models saturate at 100% escalation** ($\mathrm{Cal}\,R_{10} = 0.1125$), so severe-regime ($T > 5$, 10 models) savings (`2,627` fixes saving `15,141` units vs. `1,172` mistakes costing `551` units, **27×**) largely reflect pulling under-escalating raw policies onto the safe always-escalate baseline.
   - On aggregate across the **8 moderately calibrated typed models ($T \le 3.5$)**, **95.1%** of decisions never change yet account for **97.4% of the net Brier reduction**, while changed actions break `397` cases against `226` fixes and produce a nominal per-model joint reversal on **SubQ-Snap** ($\Delta B_{\mathrm{ex}} = -0.0118$, $\Delta R_{10} = +0.0175$, 97.5% CI `[+0.0003, +0.0315]`, one-sided $p = 0.0116$, 20-model Holm $p = 0.231$).

2. **The In-Distribution $p = 0.5$ Anchor Trap ($\pi = 5\%$–$10\%$)**
   - Single-parameter temperature scaling $\sigma(\mathrm{logit}(p)/T)$ pins its fixed point at $p = 0.5$, pulling overconfident low probabilities upward across $t = 9.1\%$ and flooding low cutoffs with false alarms (where always-escalate is costly at $R_{10} = 0.5178$ vs. $0.0678$ for never-escalate).
   - Even when refitted **strictly in-distribution with zero prior shift** at $\pi = 5\%$, temperature scaling triggers a statistically significant 20-model macro reversal ($\Delta B_{\mathrm{ex}} = -0.0352$, $\Delta R_{10} = +0.0457$, **14/20 models individually hurt**; and **10/20 hurt** at $\pi = 10\%$).
   - Two-parameter **Platt scaling** $\sigma(a\,\mathrm{logit}(p) + b)$ ($a \ge 0$) unpins the midpoint anchor, cutting $\pi = 5\%$ reversals from **14/20 → 0/20** and reducing 20-model macro regret to **$-0.3331$** (with **6/20** remaining at $\pi = 10\%$ and **4/20** at $\pi \ge 20\%$). An intercept-only ablation ($a \equiv 1$) already removes all $\pi = 5\%$ reversals (`0/20`, $-0.2694$), confirming the midpoint-anchor mechanism.

3. **Held-Out Transfer & Option-Order Diagnostics**
   - Across 40 unseen held-out model–family transfer cells (`Booking Feasibility` and `Ledger Reconciliation`, $n = 300$ each), exactly **20/40 (50%)** experience zero action flips despite significant Brier shifts.
   - Reversing `[Yes, No]` to `[No, Yes]` on 320 deterministic E1 cases flips $\le 2.5\%$ of decisions on 4 of 5 typed decision models, compared to **7.8%–72.8%** across all 5 open-weight LLMs.

---

## 20-Model Leaderboard

Regular test split ($n = 1{,}600$, fitted on $n_{\text{dev}} = 400$, $r = 10$, $t = 1/11$). Intervals are two-sided 97.5% paired bootstrap CIs over 10,000 family-stratified resamples. Interactive sortable version available on the [DEC-Bench Project Page](https://absolute-tensor-field-lab.github.io/DEC-Bench/#leaderboard).

| Model | Group | $T$ | Unch. | $\Delta B_{\mathrm{ex}}$ | $\Delta R_{10}$ (97.5% CI) | Fix / Brk | Save / Cost |
| :--- | :---: | ---: | ---: | ---: | :---: | ---: | ---: |
| `MS-Dec-1.1` | Typed | 1.00 | 99.9% | $+0.0000$ | $-0.0056$ `[-.016, +.000]` | 2 / 0 | 9 / 0 |
| `Jev-1.16` | Typed | 1.32 | 94.8% | $-0.0032$ | $-0.0086$ `[-.020, +.001]` | 36 / 47 | 30 / 16 |
| `Gemini-Dec-2` | Typed | 1.68 | 85.7% | $-0.0126$ | $+0.0117$ `[-.007, +.028]` | 66 / 163 | 55 / 74 |
| `Liquid-d1.3` | Typed | 2.46 | 96.1% | $-0.0180$ | $-0.1013$ `[-.154, -.055]` | 38 / 25 | 177 / 15 |
| **`SubQ-Snap`** *(nom. rev.)* | Typed | **2.55** | 94.2% | $-0.0118$ | **`+0.0175 [+.0003, +.0315]`** | **19 / 73** | **21 / 49** |
| `Liquid-Ultra` | Typed | 2.59 | 94.3% | $-0.0155$ | $-0.1314$ `[-.188, -.081]` | 53 / 38 | 231 / 21 |
| `pplx-Decider` | Typed | 3.10 | 97.0% | $-0.0276$ | $+0.0048$ `[-.017, +.021]` | 7 / 41 | 23 / 30 |
| `GPT-6-Luna` | Typed | 3.37 | 99.1% | $-0.0104$ | $-0.0104$ `[-.030, +.004]` | 5 / 10 | 25 / 8 |
| **Moderate $T \le 3.5$ Subtotal** | 8 Typed | 1.0–3.4 | **95.1%** | $-0.0124$ | $-0.0279$ `[-.040, -.016]` | **226 / 397** | 570 / 213 |
| `Morph-Reflex` | Typed | 3.99 | 90.2% | $-0.0368$ | $-0.3295$ `[-.425, -.243]` | 95 / 62 | 561 / 34 |
| `Elephant-1` | Typed | 5.22 | 95.8% | $-0.0436$ | $-0.1104$ `[-.166, -.062]` | 36 / 31 | 193 / 17 |
| `Celeris-1.1` | Typed | 6.09 | 88.6% | $-0.0716$ | $-0.3788$ `[-.473, -.292]` | 116 / 67 | 641 / 35 |
| `Clef-Flash` | Typed | 7.75 | 60.1% | $-0.0765$ | $-1.3744$ `[-1.54, -1.21]` | 408 / 231 | 2,309 / 110 |
| `Span-02` | Typed | 11.99 | 61.9% | $-0.1027$ | $-1.4540$ `[-1.61, -1.30]` | 424 / 186 | 2,415 / 89 |
| `Nemotron-8B` | Typed | 12.70 | 87.8% | $-0.1055$ | $-0.5785$ `[-.684, -.477]` | 152 / 43 | 944 / 19 |
| `Solar-Decide` | Typed | 14.59 | 68.6% | $-0.1098$ | $-1.2399$ `[-1.40, -1.09]` | 361 / 141 | 2,050 / 66 |
| `Mistral-NeMo` | Open | 4.42 | 99.6% | $-0.0159$ | $-0.0032$ `[-.012, +.002]` | 3 / 3 | 7 / 2 |
| `Qwen3-80B` | Open | 7.53 | 64.1% | $-0.0987$ | $-1.2871$ `[-1.46, -1.13]` | 376 / 198 | 2,153 / 94 |
| `Mistral-24B` | Open | 17.36 | 93.4% | $-0.0687$ | $-0.2574$ `[-.339, -.181]` | 75 / 30 | 426 / 15 |
| `Gemma-3-27B` | Open | 20.00 | 42.6% | $-0.1857$ | **`-2.4266`** `[-2.63, -2.22]` | 674 / 245 | 3,990 / 107 |
| `Llama-3.1-8B` | Open | 20.00 | 99.7% | $-0.0550$ | $-0.0117$ `[-.026, -.0004]` | 5 / 0 | 19 / 0 |
| **Severe $T > 5$ Subtotal** | 10 Models | 5.2–20.0 | 76.3% | $-0.0918$ | **`-0.9119`** `[-.980, -.844]` | **2,627 / 1,172** | **15,141 / 551** |
| **All 20 Models Macro** | 32k pairs | 1.0–20.0 | **85.7%** | **$-0.0535$** | **`-0.4837 [-.519, -.448]`** | **2,951 / 1,634** | **16,279 / 799** |

---

## The $p = 0.5$ Anchor Trap

Importance-reweighted test sets across positive base rates $\pi$ ($r = 10$, 10,000 weighted paired bootstrap resamples). Both in-distribution methods are fitted on dev weighted to the exact same $\pi$ (zero prior shift).

| Base Rate $\pi$ | ESS | Method | $\Delta B_{\mathrm{ex}}$ (20) | Typed $\Delta R_{10}$ | Open $\Delta R_{10}$ | All 20 $\Delta R_{10}$ (97.5% CI) | Reversals |
| :---: | ---: | :--- | ---: | ---: | ---: | :---: | :---: |
| **5%** | 430 | Temp (balanced dev) | $-0.0122$ | `+0.1048` | `+0.1103` | **`+0.1062 [+.092, +.120]`** | 12 / 20 |
| **5%** | 430 | Temp (in-dist. dev) | $-0.0352$ | **`+0.0471`** | **`+0.0417`** | **`+0.0457 [+.037, +.054]`** | **14 / 20** |
| **5%** | 430 | **Platt (in-dist. dev)** | $-0.1845$ | **`-0.3309`** | **`-0.3397`** | **`-0.3331 [-.366, -.297]`** | **0 / 20** |
| **10%** | 645 | Temp (in-dist. dev) | $-0.0382$ | **`+0.0217`** | $-0.0087$ | **`+0.0141 [+.002, +.026]`** | **10 / 20** |
| **10%** | 645 | **Platt (in-dist. dev)** | $-0.1570$ | $-0.0153$ | $-0.0110$ | **`-0.0142 [-.022, -.006]`** | 6 / 20 |
| **50%** | 1,600 | Temp (in-dist. dev) | $-0.0535$ | $-0.3793$ | $-0.7972$ | $-0.4837$ `[-.519, -.448]` | 3 / 20 |

---

## Deploying the Project Page on GitHub Pages

This repository includes the static project site in [`docs/`](docs/):

```text
DEC-Bench/
├── README.md
└── docs/
    ├── index.html                  # Self-contained interactive project website
    ├── assets/
    │   ├── fig1_overview.png
    │   ├── fig2_sharpness_divide.png
    │   ├── fig3_anchor_trap.png
    │   └── fig4_transfer_order.png
    └── data/
        └── leaderboard.json        # Verified 20-model metrics JSON
```

To publish the site at `https://absolute-tensor-field-lab.github.io/DEC-Bench/`:
1. Push this directory to `https://github.com/Absolute-Tensor-Field-Lab/DEC-Bench`.
2. Open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**, choose branch `main` and folder `/docs`, and click **Save**.

## Citation

```bibtex
@misc{kong2026decbench,
  title        = {{DEC-Bench}: Benchmarking the Decision Value of Probability Calibration},
  author       = {Kong, Songqi and Wang, Chenzhao and Cai, Qing},
  year         = {2026},
  howpublished = {\url{https://github.com/Absolute-Tensor-Field-Lab/DEC-Bench}}
}
```
