# GrokiPedia Security Auditor

A defensive security portfolio project by [Tony Anglin](https://github.com/GmMars1), a Python-focused developer and Lake Michigan College student. This repository demonstrates SHA-256 integrity verification for a Git working tree and documents a proposed review workflow for AI-generated, citation-heavy content.

## Why this project exists

A citation gives a reviewer somewhere to look. The reviewer still needs to check whether the cited passage supports the claim, whether it is current enough for the question, and whether independent sources agree. If an AI system reads external content, that content is also an untrusted input. A review workflow needs to preserve the evidence for human inspection and validate any report before downstream systems consume it.

This repository starts with a smaller, reproducible question. Do the tracked files match a known checksum manifest?

## Proof of work

| Artifact | What it demonstrates |
| --- | --- |
| [`verify.sh`](verify.sh) and [`checksums.txt`](checksums.txt) | SHA-256 comparison for tracked files, with checks for missing or duplicate entries and a failing exit status when verification fails. |
| [GitHub Actions integrity workflow](.github/workflows/verify-integrity.yml) | Runs verification on pull requests targeting `main` and pushes to `main`. |
| [Domain review configuration](config/domains-trust-v2.4.yaml) and [main configuration](config.yaml) | Draft source categories and scoring criteria. Domain labels are starting points for review. Evaluate the cited passage and source context before drawing conclusions. |
| [Framework configuration](config/framework-v2.3.1.yaml) | Proposed checks for Python, React, and Solidity. Scanner execution, scoring, and report generation are design work. |

## Reproduce the integrity check

Use a Bash terminal with Git and either `sha256sum` or `shasum`.

```bash
git clone https://github.com/GmMars1/grokipedia-security-auditor.git
cd grokipedia-security-auditor
bash verify.sh
```

A successful run prints the verified file count and exits with status 0. Compare against a manifest obtained through a trusted channel. The unsigned manifest can establish byte-level consistency with that baseline. Verifying publisher identity or whether a citation supports a claim requires separate evidence.

In a disposable clone, append a blank line to `README.md` and rerun the checker. It should report a checksum mismatch and return a nonzero exit status.

## Security references

Reviewed December 6, 2026. These references inform the proposed citation workflow.

| Reference | Why it matters here |
| --- | --- |
| [OWASP LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) | Treat retrieved pages as evidence inputs and keep authorization decisions outside the model. |
| [OWASP LLM07:2026 Misinformation](https://genai.owasp.org/top-10-for-llm-applications-2026/) | Record the claim, supporting passage, and reviewer decision so someone else can check the conclusion. |
| [OWASP LLM10:2026 Improper Output Handling](https://genai.owasp.org/llm2026/llm102026-improper-output-handling/) | Validate structured report fields before rendering, exporting, or passing them to another system. |
| [NIST AI 600-1, Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) | Use its voluntary risk-management guidance to define what evidence to retain and which review decisions need documentation. |

The project is independent of Grokipedia. Its public proof of work is the repository integrity check and the review design described here.

Open to Python project work and collaboration on defensive AI, evidence verification, and secure workflows. [Security reporting](SECURITY.md).
