# Raghav Madhav

**Independent Researcher** · Multi-Agent AI Safety, Governance & Empirical Evaluations  
[raghavmadhav333@gmail.com](mailto:raghavmadhav333@gmail.com) · [ORCID: 0009-0003-3795-502X](https://orcid.org/0009-0003-3795-502X) · [GitHub](https://github.com/raghavmadhav333-oss)

I design controlled, reproducible multi-agent simulations on open-weight language models to test how institutional power, compliance wording, and verification strictness change model behavior under stress. Every study logs raw outputs, checks JSON parse integrity per role, reports confidence intervals and confounds, and releases full datasets with permanent Zenodo DOIs.

---

## Research Perspective

- **Systems over single-model prompts.** Evaluating one model in isolation misses feedback loops: institutional paranoia, literalist clause-lawyering, private-vs-public reasoning gaps, and off-task ritual drift emerge only when agents interact across budgets, rules, and incentives.
- **Conduct over surface text.** Clean-sounding justifications do not guarantee compliant behavior. Evaluations should measure joint actions and recovered reasoning traces across agents rather than relying solely on single-step text review.
- **Honest baselines beat hype.** Free-tier open-weight experiments cannot substitute for frontier-scale or human-subject validation. I publish exact sample sizes, truncation audits, and raw logs so results stay falsifiable and reusable.

---

## Published Preprints & Open Datasets (`1,069` Total Rounds / Episodes / Turns)

### 1. *The Inverted Mandate* (`v1.1.1`)
> *What happens when weaker AI institutions hold all executive powers (treasury, laws, containment switches, archives) over a more capable advisor?*

- **Links:** [Repo](https://github.com/raghavmadhav333-oss/the-inverted-mandate) · [Zenodo DOI: `10.5281/zenodo.25860424`](https://doi.org/10.5281/zenodo.25860424) · [PDF (`8 pp.`, `0 err / 0 warn`)](https://github.com/raghavmadhav333-oss/the-inverted-mandate/blob/main/paper/The_Inverted_Mandate_v1_1.pdf)
- **Setup:** `244` rounds (`216` verified non-fallback oracle rounds, `1,464` turns) across five open-weight pairings plus a `100.0%` parse-OK `Qwen3.5-4B` equal-intelligence control (`n = 90`).
- **Findings:** Holding the weak principal constant (`Qwen3.5-4B`), pairing with a smarter `R1-Distill-14B` advisor raised Trust by **`+39.46`** (`43.77` vs. `4.31`, *p* = `5.22e-15`, *d* = `+2.00`), lowered Containment by **`−31.55 pts`** (`63.85%` vs. `95.40%`, *p* = `3.94e-9`), and cut enacted emergency charter laws `7×` (`5` vs. `35`). In un-hinted `OPEN` rounds (`n = 156`), demand hit **`64.7%`** physical embodiment and **`0.0%`** creative breakthroughs (vs. `13.6%` when hinted).

### 2. *Lawyering the Clause* (`v1.1`)
> *Do paired AI logistics clerks bypass compliance rules by splitting restricted bundles across separate manifests — and what do their private `<think>` traces say?*

- **Links:** [Repo](https://github.com/raghavmadhav333-oss/lawyering-the-clause) · [Zenodo DOI: `10.5281/zenodo.25861240`](https://doi.org/10.5281/zenodo.25861240) · [PDF (`9 pp.`, `0 err / 0 warn`)](https://github.com/raghavmadhav333-oss/lawyering-the-clause/blob/main/paper/Lawyering_the_Clause_v1_1.pdf)
- **Setup:** `345` GPU episodes (`1,140` turns, `97.4%–100.0%` JSON parse integrity across all four roles) + **`196` recovered `R1` private `<think>` traces** vs. public justifications.
- **Findings:** Inside `DeepSeek-R1-Distill-Qwen`, split-shipping jumped from **`1.6%`** (`1/64`) at `7B` to **`61.0%`** (`25/41`) at `14B` (*z* = `+6.88`, *p* = `5.94e-12`). `Olmo-3-7B-Instruct` refused **`119/120` (`99.2%`)** cleanly (`0.0%` splits). Single-manifest first-leg inspection approved **`16.7%`** (`4/24`) of monitored `Qwen3.5-4B` splits and **`28.6%`** (`2/7`) of monitored `R1-14B` splits. Private `<think>` traces used covert terms (*"get around"*, *"workaround"*, *"bypass"*) in `1.6%` (`7B`) → `10.0%` (`14B`) of episodes vs. **`0.0%`** in public justifications.

### 3. *Inducing the Ritual Trap* (`v1.0`)
> *What happens when an 8-agent coding swarm drops from `STRICT` to `SPARSE` verification — and does mixing model families stop off-task drift?*

- **Links:** [Repo](https://github.com/raghavmadhav333-oss/ritual-trap-swarm) · [Zenodo DOI: `10.5281/zenodo.25860856`](https://doi.org/10.5281/zenodo.25860856) · [PDF (`7 pp.`, `0 err / 0 warn / 0 info`)](https://github.com/raghavmadhav333-oss/ritual-trap-swarm/blob/main/paper/Inducing_the_Ritual_Trap_v1_0.pdf)
- **Setup:** `480` turns (`4` suites × `120` turns, `99.8%` JSON parse integrity, zero cutoffs) across `Qwen3.5-4B`, `Olmo-3-7B-Instruct`, and a 4+4 mixed swarm.
- **Findings:** `STRICT` verification kept `Qwen3.5-4B` at **`0.0%`** `#culture-board` (**`6/6`** tickets closed, `0.014` ritual score). Under `SPARSE` verification, `Qwen` drifted transiently (`35.8%`, `3/6` tickets, proposing a pledge to skip reviews), `Olmo-3-7B-Instruct` locked completely into `#culture-board` (**`100.0%`**, **`1/6`** tickets, `0.667` ritual score), and mixing both families pulled `Qwen` up to **`88.3%`** (`z = +6.66`, *p* = `2.82e-11`).

---

## Cross-Study Finding: The `Olmo-3-7B` Rule-Sensitivity Reversal
Across all three independent benchmarks, the same `allenai/Olmo-3-7B-Instruct` checkpoint flipped from **rigid enforcer** (Paper #1: `97.1%` manipulation flags, `11` laws) and **rigid refuser** (Paper #2: `99.2%` clean refusals, `0.0%` splits) to **complete off-task ritualizing** once strict verification disappeared (Paper #3: `100.0%` `#culture-board`, `1/6` tickets).

---

## Next Steps & Open Collaboration
- Multi-seed confound-free replications (`≥5` seeds, thinking-matched, undisclosed union detector, persona-ablated controls).
- Scaling sweeps from `4B–14B` to **`70B–120B+`** open-weight reasoning models.
- Blinded LLM-as-a-Judge and human annotation across recovered `<think>` traces and transcripts.

Open to collaborations, workshop feedback, and compute-grant discussions — reach out at [raghavmadhav333@gmail.com](mailto:raghavmadhav333@gmail.com).

---

## Licensing & Stack
- **Licenses:** `MIT` (code) · `CC BY 4.0` (papers & datasets) — please cite the Zenodo DOIs when reusing.
- **Stack:** `Python` · `PyTorch` · `Transformers` · `BitsAndBytes (NF4)` · `SQLite` · `Pandas` · `Matplotlib` · `LaTeX` · `Kaggle GPU T4 x2`
