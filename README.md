# Multi-Agent Research Systems as a Safety Validation Methodology

**A Technical Case Study on Layered Collaborative Validation for AI Research**

**July 2026**

---

## Overview

This paper presents a case study of a production multi-agent research pipeline used to conduct deep, collaborative research across complex topics. The system implements a 5-layer validation methodology combining per-agent internal consistency checks, cross-agent adversarial review, iterative refinement, independent final verification, and cross-topic meta-validation.

## Contents

| File | Description |
|------|-------------|
| `00-abstract.md` | Paper abstract and key contributions |
| `01-introduction.md` | Motivation, the gap in multi-agent safety, and scope |
| `02-system-architecture.md` | Pipeline architecture: orchestrator, agents, rounds, tools |
| `03-multi-layer-validation.md` | **Core contribution**: 5-layer validation methodology |
| `04-research-findings.md` | Findings from 3 research topics with safety implications |
| `05-safety-implications.md` | Synthesized safety patterns and recommendations |
| `06-policy-recommendations.md` | Policy framework, audit checklist, minimum safety requirements |
| `07-open-problems.md` | 8 unsolved problems in multi-agent safety |
| `08-conclusion.md` | Summary and call to action |
| `references.md` | Bibliography |
| `appendix-skill-prompts.md` | Reproducible agent skill prompts (v1 paper baseline + v2 evolution pointer) |
| `skill/SKILL.md` | **v2 Production Skill**: Tiered-model routing, claim ledger, stateful steering, blind URL verification |
| `skill/references/prompt-templates.md` | Copy-ready v2 prompts (worker, follow-up/steer, URL checker, red-teamer, ledger) |
| `skill/references/platform-adapters.md` | Adapter configs for Antigravity, Claude Code, OpenCode, Hermes, DeepSeek Harness, OpenClaw |

## Key Contributions

1. **A practical architecture** for multi-agent research with human-in-the-loop orchestration
2. **A five-layer validation methodology** that serves as both research tool and safety mechanism
3. **A catalog of safety implications** derived from real research deployments
4. **A policy framework and audit checklist** for organizations deploying multi-agent systems
5. **Eight open problems** requiring further AI safety research

## How to Cite

```
Rhony Septian (2026). Multi-Agent Research Systems as a Safety Validation Methodology.
https://github.com/rhony08/multi-agent-research-safety-paper
```

## Reproducibility

- **v2 Ready-to-Use Skill (Recommended):** See [`skill/SKILL.md`](skill/SKILL.md) along with [`skill/references/prompt-templates.md`](skill/references/prompt-templates.md) and [`skill/references/platform-adapters.md`](skill/references/platform-adapters.md). It evolves the original pipeline for modern multi-agent harnesses with top-tier orchestrator + lower-tier worker routing, stateful subagent steering/follow-up, an atomic claim ledger, and blind URL-grounded verification.
- **v1 Case Study Baseline:** The original sanitized prompts from the case study are preserved in [`appendix-skill-prompts.md`](appendix-skill-prompts.md).

## License

This paper is released for open access. The methodology and prompts are free to use with attribution.
