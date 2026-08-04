# Security Copilot Architecture and Experiences

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot)
- [Security Copilot experiences](https://learn.microsoft.com/en-us/copilot/security/experiences-security-copilot)

</details>

## Objective

Understand how Microsoft Security Copilot combines large language model workflows,
security data context, and plugin integrations to accelerate security operations.

![How Security Copilot works diagram from Microsoft Learn](https://learn.microsoft.com/en-us/copilot/security/media/security-copilot-diagram.png)

*Source: [What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot).* 

## Experience model

| Experience type | Description |
| --- | --- |
| Standalone experience | Dedicated Security Copilot portal workflow |
| Embedded experience | Security Copilot capabilities inside Microsoft security products |
| Developer experience | Agent and plugin extension model for custom workflows |

## Core architecture flow

1. User prompt is submitted in standalone or embedded interface.
2. Prompt is grounded using context and plugin signals.
3. Language model inference executes with security context.
4. Response is post-processed and returned with actionable guidance.

## Why this matters

The same assistant model can support incident response, threat hunting,
identity investigations, posture management, and operational troubleshooting
when integrated with the right data sources and workflows.