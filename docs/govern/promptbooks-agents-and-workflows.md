# Promptbooks, Agents, and Workflow Design

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Get started with Security Copilot](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot)
- [Security Copilot documentation hub](https://learn.microsoft.com/en-us/copilot/security/)

</details>

## Objective

Design repeatable analyst workflows that balance prompt flexibility with
standardized execution quality.

## Workflow model

| Pattern | Best use |
| --- | --- |
| Ad-hoc prompt | Rapid investigation and exploratory analysis |
| Promptbook | Repeatable multi-step response workflow |
| Agent | Structured and autonomous task execution |

## Design principles

1. Start with analyst-critical scenarios and high repetition tasks.
2. Codify successful prompts into promptbooks.
3. Evaluate agents separately for suitable tasks, permissions, approval boundaries, and supported capabilities; a promptbook doesn't automatically become an agent.
4. Measure quality and tune outputs with real-case feedback.

## Controls and quality

- Require content owner for each promptbook and agent.
- Version workflow logic and retain change notes.
- Validate before enabling broad analyst usage.
- Review generated findings and proposed actions against source evidence; keep human approval for consequential actions.
- Decommission stale workflows to reduce noise.