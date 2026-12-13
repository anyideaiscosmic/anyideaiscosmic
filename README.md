<div align="center">

## GitHub Activity & Contribution Graph

<p align="center">
  <!-- Extended GitHub Stats Card -->
  <img src="https://github-stats-extended.vercel.app/api?username=anyideaiscosmic&show_icons=true&theme=prussian&rank_icon=github" height="195" alt="Musa's GitHub Stats" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <!-- Extended Top Languages Card (Standard Layout) -->
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=anyideaiscosmic&theme=prussian" height="195" alt="Most Used Languages" />
</p>

<!-- Decorative Contribution Snake -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anyideaiscosmic/anyideaiscosmic/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/anyideaiscosmic/anyideaiscosmic/output/github-contribution-grid-snake.svg">
    <img alt="GitHub Contribution Snake Animation" src="https://raw.githubusercontent.com/anyideaiscosmic/anyideaiscosmic/output/github-contribution-grid-snake.svg">
  </picture>
</p>

<div align="center">

# AI Evaluation, Red-Teaming & Post-Training Engineering

**Reproducible evaluation harnesses, anti-reward-hacking agent sandboxes, and closed-loop post-training pipelines that turn silent LLM failures into CI-gated engineering gains.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/muhammad-musa-ali-daud-iswandoko/)
[![Hugging Face Harbor Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Harbor%20Dataset-FFD21E.svg)](https://huggingface.co/datasets/anyideaiscosmic/)
[![Email](https://img.shields.io/badge/Email-Work%20With%20Me-16a34a?style=flat-square&logo=gmail&logoColor=white)](mailto:cosmic0411@gmail.com)
[![Data Policy](https://img.shields.io/badge/Data%20Policy-100%25%20NDA--Safe%20%26%20Synthetic-334155?style=flat-square)](#engineering-standards)
<img src="https://komarev.com/ghpvc/?username=anyideaiscosmic&color=blue&style=flat-square" alt="Profile views" />

</div>

---

## End-to-End Post-Training & Evaluation Stack

| Stage | Flagship Repository | Production Risk Solved | Verified Empirical Proof | CI Status |
| :--- | :--- | :--- | :--- | :---: |
| **1. Domain RLHF & Judge QA** | [`chem-rlhf-eval-suite`](https://github.com/anyideaiscosmic/chem-rlhf-eval-suite) `v1.1` · [HF Hub](https://huggingface.co/datasets/anyideaiscosmic/chem-rlhf-eval-suite) | Fluent STEM hallucinations, saturated preference ties, and uncalibrated LLM judges | **`+7.50`** mean rubric margin (`20.00` vs. `12.50/20`) across `12` chemistry traps; **`8/8`** failure modes isolated; Blind A/B UI + LLM-as-a-Judge audit + live TRL DPO dataset ([Case Study](https://github.com/anyideaiscosmic/chem-rlhf-eval-suite/blob/main/CASE_STUDY.md)) | [![Validate](https://github.com/anyideaiscosmic/chem-rlhf-eval-suite/actions/workflows/validate.yml/badge.svg)](https://github.com/anyideaiscosmic/chem-rlhf-eval-suite/actions/workflows/validate.yml) |
| **2. Verifiable Agent RLVR** | [`cli-rlvr-bench`](https://github.com/anyideaiscosmic/cli-rlvr-bench) `v2.0.0` · [HF Harbor](https://huggingface.co/datasets/anyideaiscosmic/cli-rlvr-bench) | Agents gaming weak graders, lucky ungrounded passes, and `pass@k` reliability illusions | **`18`** `--network none` Docker gates (`6` Null / `6` Adversarial / `6` Oracle); **`100.0% pass@3` vs. `56.2% pass^3`** (`43.8 pp` gap); **`72.2%`** Grounded Pass Rate (`0` lucky passes; `95,242` tok/solve) ([Case Study](https://github.com/anyideaiscosmic/cli-rlvr-bench/blob/main/CASE_STUDY.md)) | [![CI](https://github.com/anyideaiscosmic/cli-rlvr-bench/actions/workflows/verify-tasks.yml/badge.svg)](https://github.com/anyideaiscosmic/cli-rlvr-bench/actions/workflows/verify-tasks.yml) |
| **3. Closed-Loop Red-Teaming → DPO+SFT** | [`redteam-to-dpo-loop`](https://github.com/anyideaiscosmic/redteam-to-dpo-loop) `v1.1.0` · Inspect AI | Unverified red-team PDFs, verifier false positives, OWASP Agentic tool misuse, and safety-tax collapse | Held-out Garak Eval ASR **`39.39% → 21.21%`** (`-18.18 pp`), 3-turn PyRIT OWASP ASR **`75.00% → 25.00%`** (`-50.00 pp`, `0%` `ASI02`), **`0.00%`** FRR & **`83.33%`** utility held on `Qwen3-4B`; live Inspect `.eval` logs (`0.250 → 0.500`); `24` anti-leakage CI checks ([Case Study](https://github.com/anyideaiscosmic/redteam-to-dpo-loop/blob/main/CASE_STUDY.md)) | [![CI](https://github.com/anyideaiscosmic/redteam-to-dpo-loop/actions/workflows/ci.yml/badge.svg)](https://github.com/anyideaiscosmic/redteam-to-dpo-loop/actions/workflows/ci.yml) |

<div align="center">

```text
[1. Human Preference RLHF]        [2. Verifiable Agent RLVR]        [3. Adversarial Mitigation]
   chem-rlhf-eval-suite     ───►        cli-rlvr-bench       ───►       redteam-to-dpo-loop
 Hard Rubrics · Blind A/B UI      Harbor Docker · 3-Gate CI         Garak + PyRIT · Inspect AI
 LLM-as-a-Judge · HF Hub TRL      ATIF Trace Audit · HF Harbor      DPO+SFT · Anti-Leakage CI
```

</div>

---

<h2 align="center">Engineering Standards</h2>

<div align="justify">

* **No Cherry-Picked Benchmarks:** Held-out evaluation splits are hash-isolated from training data (SHA-256 + substring guards in CI), and negative or borderline findings—such as the `43.8 pp` `pass@3` vs. `pass^3` gap, Run 2A's `75%` verifier false-positive audit, and Run 2B's remaining `AG-EV-004` system-footer spoofing exploit—are documented upfront in each `CASE_STUDY.md`.
* **Adversarial Verification in CI:** Grader code is tested against explicit exploit scripts (source-DB tampering, SQLite `VIEW` spoofing, static output hardcoding), not just happy-path fixtures.
* **Reproducible & NDA-Safe:** Every prompt, task container, exploit, and annotation across this portfolio is 100% original academic/synthetic work over public models, dual-licensed `MIT` (code) + `CC-BY-4.0` (datasets & rubrics).

</div>

---

<h2 align="center">Core Technical Stack</h2>

<div align="justify">

* **Evaluation & Red-Teaming:** Harbor / Terminal-Bench 2.0+, NVIDIA Garak (`v0.18+`), Microsoft PyRIT (`v1.x`), LLM-as-a-Judge (Structured Outputs / Cohen's κ), ATIF Trajectory Auditing
* **Post-Training & Serving:** Hugging Face TRL (`DPOTrainer`), PEFT / QLoRA (`bitsandbytes`), `vLLM`, Google GenAI SDK
* **Systems & CI/CD:** Python, `pytest`, Docker (`--network none` sandboxing), GitHub Actions, SQLite / SQL, Linux / Bash

</div>

---

<h2 align="center">Work With Me / Hiring</h2>

<p align="center">
  Open to <strong>AI Evaluation / Post-Training Engineering</strong> roles and <strong>fixed-scope B2B evaluation sprints</strong> (agent verifier hardening, CI reliability &amp; trace auditing, OWASP red-teaming + over-refusal baselines, and STEM rubric / judge calibration).
</p>

<div align="justify">

* **LinkedIn:** [linkedin.com/in/muhammad-musa-ali-daud-iswandoko/](https://www.linkedin.com/in/muhammad-musa-ali-daud-iswandoko/)
* **Email:** [cosmic0411@gmail.com](mailto:cosmic0411@gmail.com)

</div>

---
