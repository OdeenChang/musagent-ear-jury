# MusAgent v2.0 — Ear Jury: Genre-Conditioned Deterministic Audio Verification

> **Interactive Static Showcase (GitHub Pages):** Open [`index.html`](./index.html) (zero external dependencies, includes live Before/After audio A/B clips).
> **Technical Paper (PDF):** [Ear Jury: Genre-Conditioned Deterministic Audio Verification for Self-Refining Music-Generation Agents](./paper/Ear_Jury_Paper.pdf)

---

## Overview

**MusAgent v2.0** is an LLM-orchestrated 95-second full-song instrumental generation system running on a single **8 GB consumer GPU** (DiffRhythm v1.2 + ACE-Step). Instead of trusting ungrounded LLM self-refinement or neural scores alone, every generated candidate passes through **Ear Jury**—a human-calibrated, genre-conditioned deterministic DSP verification suite paired with localized DSP tail surgery (*Surgery Before Redraw*).

### Headline Verified Results

| Metric | Same-Theme Naive Baseline | MusAgent Pipeline | Statistical Significance |
|---|---:|---:|---|
| **Calibrated 3-Gate Pass Rate** ($N=20$) | 10/20 (50%) | **20/20 (100%)** | Exact McNemar **$p = 0.0020$** |
| **Dead Silent Tail Rate** (`tail_dead`) | 5/20 (25%) | **0/20 (0%)** | **-100% elimination** |
| **Mechanical Loop Violations** (`copy% > 0.45`, Non-Elec) | 4/16 (25%) | **0/16 (0%)** | **-100% elimination** |
| **Non-Electronic Mean `copy%`** | 0.3464 | **0.2059 (-40.6%)** | Wilcoxon $p = 0.0507$ |
| **Ear Jury v2 Score Separation** (`c7` Rock, $N=23$) | Rejected: 80.88 | **Passed: 84.20** | Mann-Whitney **$p = 0.00195$** |
| **Same-Theme Blind Human Preference** (5 raters $\times$ 20) | 17/100 (17%) | **83/100 (83.0%)** | Exact Binomial **$p = 1.31 \times 10^{-11}$** |

### Key Contributions

1. **Masterpiece Falsification of Universal Audio Thresholds:** All **6/6** canonical Disco classics (*Stayin' Alive*, *Get Lucky*, *One More Time*, *I Feel Love*, *September*, *Le Freak*) violate universal repetition (`copy% > 0.45`), and *One More Time* violates acoustic high-frequency harshness (`0.142 > 0.10`), proving verification gates must be **genre-conditioned**.
2. **Solving the Slow-Solo False Positive (`thin_texture v2`):** Adding a **350–4,000 Hz Mid-Band Harmonic Energy Share (`<12%`)** guard separates genuine hollowing/pumping drop-outs (`3.4%–6.8%`) from legitimate slow melodic guitar solos (`22.7%–32.4%`) by a **4.3x–6.8x margin** with zero overlap.
3. **Full Decision Traceability & Two-Layer Originality:** Every session logs prompt compilation, DSP readings, and gate interceptions to `decision_log.jsonl`; all 20 finals pass Chromaprint sliding BER (`0.435–0.478` vs. `0.35` copy threshold) and CLAP audio-cosine checks (`19/20` below inter-masterpiece mean `0.594`).
