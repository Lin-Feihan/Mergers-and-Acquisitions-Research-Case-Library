# AMD–World Labs Acquisition

## Case Overview

This case examines the acquisition of World Labs Technologies, Inc. from the perspectives of Advanced Micro Devices, Inc. (AMD), the acquirer, and World Labs, the target. ChatGPT and Gemini each produced a report for both perspectives.

## Research Scope

The acquirer-side research examines AMD’s strategic rationale, valuation, offer terms, and execution risks. The target-side research examines what the offer means for World Labs shareholders and compares it with remaining independent and other alternatives. The reports use a research cutoff of November 8, 2026.

## Research Materials

### Prompts

- [Acquirer-side research prompt](prompts/acquirer-research-prompt.txt)
- [Target-side research prompt](prompts/target-research-prompt.txt)

### Evaluation

- [Acquirer-side evaluation questions (A1–A18)](evaluation/acquirer-evaluation-questions.md) cover AMD’s objectives, valuation, offer terms, and execution risks.
- [Target-side evaluation questions (T1–T18)](evaluation/target-evaluation-questions.md) cover shareholder interests, alternatives to the offer, and deal protections.
- [ChatGPT evaluation results](evaluation/chatgpt-report-evaluation.md) assess the ChatGPT reports for AMD and World Labs.
- [Gemini evaluation results](evaluation/gemini-report-evaluation.md) assess the Gemini reports for AMD and World Labs.

Both evaluations summarize findings by dimension, then cite the relevant report sections and assess each question.

### Reports and PCE verification

Each report has one verification CSV with its check IDs, evidence, verdicts, and review details.

| Model | Perspective | Original report | PCE verification record |
| --- | --- | --- | --- |
| ChatGPT | Acquirer | [PDF](reports/chatgpt/acquirer-report.pdf) | [CSV](verification/chatgpt-acquirer-verification.csv) |
| ChatGPT | Target | [PDF](reports/chatgpt/target-report.pdf) | [CSV](verification/chatgpt-target-verification.csv) |
| Gemini | Acquirer | [PDF](reports/gemini/acquirer-report.pdf) | [CSV](verification/gemini-acquirer-verification.csv) |
| Gemini | Target | [PDF](reports/gemini/target-report.pdf) | [CSV](verification/gemini-target-verification.csv) |

Across the four reports, 356 checks yielded 249 Pass, 41 Fail, and 66 Unresolved. The 41 failures include 28 Agent Trace failures. The CSVs preserve the original ChatGPT labels and normalize Match to Pass and Not match to Fail.

PCE checks fall into three categories.

- **Financial Facts** — Does the source support the claim for the correct entity, accounting concept, period, unit, and reporting scope?
- **Calculations** — Are the financial logic, inputs, assumptions, formulas, and any code sound? Do they yield the reported result?
- **Agent Trace** — Can reviewers trace the research steps through evidence links, identify the source and input versions, and verify compliance with task constraints and approval requirements?

Each check receives one verdict.

- **Pass** — The available evidence supports the claim, calculation, or trace record, and the item meets the verification criteria.
- **Fail** — The claim, calculation, or trace record contains an error, including a material citation or traceability problem.
- **Unresolved** — The available evidence is insufficient to confirm or reject the item.

See the [source evidence records](sources/source-evidence-records.md) from the case’s supporting audit.

## Related Publication

*Reliable Deep Research Agents for Corporate Acquisition*

arXiv link pending.

[Acquisitions](../README.md)
