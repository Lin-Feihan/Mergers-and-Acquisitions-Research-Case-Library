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

- [Acquirer-side evaluation questions (A1–A18)](evaluation/acquirer-evaluation-questions.md)
- [Target-side evaluation questions (T1–T18)](evaluation/target-evaluation-questions.md)
- [Gemini evaluation results](evaluation/gemini-report-evaluation.md) record the assessment of both Gemini reports, including the report passages used to answer each question.

### Reports and PCE verification

Each report has one verification CSV with its check IDs, evidence, verdicts, and review details.

| Model | Perspective | Original report | PCE verification record |
| --- | --- | --- | --- |
| ChatGPT | Acquirer | [PDF](reports/chatgpt/acquirer-report.pdf) | [CSV](verification/chatgpt-acquirer-verification.csv) |
| ChatGPT | Target | [PDF](reports/chatgpt/target-report.pdf) | [CSV](verification/chatgpt-target-verification.csv) |
| Gemini | Acquirer | [PDF](reports/gemini/acquirer-report.pdf) | [CSV](verification/gemini-acquirer-verification.csv) |
| Gemini | Target | [PDF](reports/gemini/target-report.pdf) | [CSV](verification/gemini-target-verification.csv) |

Across the four reports, 356 checks yielded 249 Pass, 41 Fail, and 66 Unresolved. The 41 failures include 28 Agent Trace failures. The CSVs preserve the original ChatGPT labels and normalize Match to Pass and Not match to Fail.

Checks cover financial facts, calculations, and agent trace. Agent Trace checks assess what readers can trace from the report and public evidence. Calculation checks apply to the stated inputs and assumptions. The Gemini reviews group repeated claims and related scenario outputs. They distinguish source publication dates from event dates at the research cutoff. An Unresolved verdict indicates partial verification or insufficient evidence.

See the [source evidence records](sources/source-evidence-records.md) from the case’s supporting audit.

## Related Publication

*Deep Research Agents for Acquisition Research*

arXiv link pending.

[Acquisitions](../README.md)
