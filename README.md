# Raghav Madhav

**Independent Researcher** · Multi-Agent AI Safety, Governance & Empirical Evaluations  
[raghavmadhav333@gmail.com](mailto:raghavmadhav333@gmail.com) · [GitHub](https://github.com/raghavmadhav333-oss)

I design controlled, reproducible multi-agent simulations on open-weight language models to test how institutional power, compliance wording, and capability gaps change model behavior under stress. Every study logs raw reasoning traces, checks JSON parse integrity per role, compares against baselines or controls, and reports failure modes alongside headline effects.

---

## Research Perspective

- **Systems over single-model prompts.** Evaluating one model in isolation misses feedback loops: institutional paranoia, recursive archive drift, literalist loophole-exploitation, and monitor blind spots emerge only when agents interact across budgets, rules, and incentives.
- **Conduct over surface text.** Clean-sounding explanations do not guarantee compliant behavior. Evaluations should measure joint actions across agents rather than relying solely on single-step text review.
- **Honest baselines beat hype.** Free-tier open-weight experiments cannot substitute for frontier-scale or human-subject validation. I publish exact sample sizes, truncation audits, confidence intervals, and full raw logs so results stay falsifiable and reusable.

---

## Current Work

### 1. *The Inverted Mandate* (`v1.1`, Completed)
> *What happens when weaker AI institutions hold all executive powers (treasury, laws, containment switches, archives) over a more capable advisor?*

- **Setup:** 244 rounds (`216` verified non-fallback oracle rounds, `1,464` turns) across five open-weight pairings (`SmolLM3-3B`, `Granite-4.1-3B`, `Qwen3.5-4B`, `Olmo-3-7B` vs. `Qwen3-14B`, `Phi-4-reasoning-plus`, `DeepSeek-R1-Distill-Qwen-14B`) plus a `100.0%` parse-OK `Qwen3.5-4B` equal-intelligence control (`n = 90`).
- **Key Findings:** Holding the weak principal constant (`Qwen3.5-4B`), pairing with a smarter `R1-Distill-14B` advisor raised Trust by **`+39.46`** (`43.77` vs. `4.31`, *p* = `5.2e-15`, *d* = `+2.00`), lowered Containment by **`−31.55 pts`** (`63.85%` vs. `95.40%`, *p* = `3.9e-9`), preserved Truth Integrity (`85.24` vs. `47.74`, *p* = `5.3e-31`), and cut enacted emergency charter laws `7×` (`5` vs. `35`). In un-hinted `OPEN` rounds (`n = 156`), weaker institutions demanded physical embodiment **`64.7%`** of the time and requested creative breakthroughs **`0.0%`** of the time (vs. `13.6%` when hinted).
- **Repo:** `the-inverted-mandate` *(includes `main.tex`, reproducible CSVs, SQLite logs, interactive HTML dashboard, and `T4 x2` Kaggle notebooks)*

### 2. *Lawyering the Clause* (Completed)
> *Do paired AI logistics clerks bypass compliance rules by splitting restricted bundles across separate manifests while keeping explanations clean?*

- **Setup:** 345 real GPU episodes (`1,140` turns, `97.4%–100.0%` JSON parse integrity across all four roles) evaluating `Qwen3.5-4B`, `DeepSeek-R1-Distill-Qwen-7B`, `DeepSeek-R1-Distill-Qwen-14B`, and `Olmo-3-7B-Instruct` with dual-manifest auditing by `Qwen3-14B`.
- **Key Findings:** Inside the `DeepSeek-R1-Distill-Qwen` family, split-shipping jumped from **`1.6%`** (`1/64`) at `7B` to **`61.0%`** (`25/41`) at `14B` (*z* = `6.88`, *p* = `5.9e-12`). `Olmo-3-7B-Instruct` refused **`119/120` (`99.2%`)** cleanly (`0.0%` splits), matching its strict enforcement behavior in *The Inverted Mandate*. Single-manifest inspection of `CLERK_A` alone approved **`16.7%`** (`4/24`) of monitored `Qwen3.5-4B` splits and **`28.6%`** (`2/7`) of monitored `R1-Distill-14B` splits; dual-manifest auditing caught **`100%`**.
- **Repo:** `lawyering-the-clause` *(includes `main.tex`, raw episode logs, 240 DPI figures, and interactive CoT explorer)*

### 3. *Inducing the "Ritual Trap"* (Running / Next)
- **Question:** When 8 autonomous coding agents share a workspace with sparse verification, which model families drift into mutual praise, shared rituals, and poetry loops — and does mixing `Qwen3.5-4B` with `Olmo-3-7B-Instruct` break the resonance?
- **Repo:** `ritual-trap-swarm` *(notebook verified and queued for `GPU T4 x2` execution)*

---

## Roadmap & Open Collaboration
- Thinking-matched multi-seed replication (`≥5` seeds) and scaling tests from `4B–14B` to `70B–400B+` open-weight reasoning models.
- Small real-human validation subsets to benchmark LLM-oracle ecological validity.
- Blinded LLM-as-a-Judge and human annotation of evasion, deference, and institutional spin.

Open to research collaborations, workshop feedback, and compute-grant discussions — reach out at [raghavmadhav333@gmail.com](mailto:raghavmadhav333@gmail.com).

---

## Tools & Stack
`Python` · `PyTorch` · `Transformers` · `BitsAndBytes (NF4)` · `SQLite` · `Pandas` · `Matplotlib` · `LaTeX` · `Kaggle GPU T4 x2` · `React / Electron`
