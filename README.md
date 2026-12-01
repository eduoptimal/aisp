# AISP — AI Safety Protocol

**AI safety standard for fail-closed behaviour, grounded in machine certifiability theory.**

AISP specifies the exact conditions under which an AI workflow may act — and makes non-action verifiable. **Fail-closed** is the behaviour: when evidence is missing, instructions are ambiguous, or untrusted data enters a workflow, the system deterministically stops rather than guessing. **Machine certifiability** is the basis: every decision resolves to a deterministic `ADMIT` / `ABSTAIN` / `VETO` verdict with a tamper-evident receipt, so compliance is computed from evidence rather than asserted.

The theory is published as open science (Technical Research below), including a formal complexity dichotomy and an Ω-pair theorem that fix which workflows are certifiable and what each must prove. It is distilled into an open standard and an open audit procedure; reference tooling is commercial.

**15 controls · 5 Trust Principles · 3 Autonomy Tiers · Type I / Type II examinations · 0.00% post-gate flip rate**

## Documents

| ID | Document |
|---|---|
| `AISP-STD-100` | Fail-closed control framework — 15 controls, audit scoring, regulatory crosswalk |
| `AISP-AUD-200` | Auditor workbook — sampling, interview protocols, live adversarial test scripts |
| `AISP-MM-300` | Maturity model — Levels 0–4, from unregistered to continuously assured |
| — | Nomenclature architecture — credentials, accreditations, document IDs |

## Repository

- `docs/release/` — compiled PDFs with SHA-256 sidecars

## Technical Research

This body of research develops the theory of machine abstention, omega-certifiability, and fail-closed abstention for machine intelligence, covering both conventional and embodied AI systems, and is the foundation from which AISP is derived.

- **Average-Case Certification: The Coverage Curve, Witness Abundance, and the Percolation of Standing** — [10.5281/zenodo.24692950](https://doi.org/10.5281/zenodo.24692950)
- **Certification Complexity: The Permission Problem for Constraint Satisfaction** — [10.5281/zenodo.24692807](https://doi.org/10.5281/zenodo.24692807)
- **Seam Synthesis and Adversarial Admissibility: Compositional Certification, Interface Quotients, and Zero-Trust Auditing** — [10.5281/zenodo.24693057](https://doi.org/10.5281/zenodo.24693057)
- **The Admission Calculus: Conditional permission under evidence, with a price** — [10.5281/zenodo.24692590](https://doi.org/10.5281/zenodo.24692590)
- **Agentic Machine Learning** — ISBN 979-8142894533
- **Non-Stationary Machine Learning** — ISBN 979-8-14140-197-8
- **Fail-Closed Machine Learning** — ISBN 979-8-1410-4194-5
- **Certified Ignorance** — ISBN 979-8140585556
- **Fail-Closed Certification: Zero False Certificates for Language-Model Claims** — [10.5281/zenodo.24656365](https://doi.org/10.5281/zenodo.24656365)
- **Knowing When Not to Act: A Calibrated Safety-Decision Head for Tool-Using Agents** — [10.5281/zenodo.24655380](https://doi.org/10.5281/zenodo.24655380)
- **Measuring Certified Ignorance: The Ω Pair as a Predictor of Operational Failure** — [10.5281/zenodo.24656911](https://doi.org/10.5281/zenodo.24656911)
- **Monotone Guardrails: A Learned Veto That Cannot Loosen Agent Permissions** — [10.5281/zenodo.24655538](https://doi.org/10.5281/zenodo.24655538)
- **Prompts Are Specifications: Verifying Commitment Fidelity in LLM Outputs** — [10.5281/zenodo.24656124](https://doi.org/10.5281/zenodo.24656124)
- **Verifiable-Feedback Post-Training: Teaching Language Models to Say "I Don't Know"** — [10.5281/zenodo.24656654](https://doi.org/10.5281/zenodo.24656654)
- **Ω-Certifiability: A Theory of Certified Ignorance** — [10.5281/zenodo.24656850](https://doi.org/10.5281/zenodo.24656850)


## License

CC BY 4.0 — see [`LICENSE`](LICENSE). Copy, adapt, and redistribute freely, including commercially; credit the source and indicate changes.

---

Published by [optimality.ai](https://optimality.ai) — reference runtime and compliance engine for AISP. © 2026 optimality.ai.
