# Embedded Experiences Across Products

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Security Copilot experiences](https://learn.microsoft.com/en-us/copilot/security/experiences-security-copilot)

</details>

## Objective

Deploy Security Copilot where analysts already work, while preserving consistent
governance and usage controls across embedded experiences.

## Embedded integration map

| Product area | Example value |
| --- | --- |
| Microsoft Defender XDR (Extended Detection and Response) | Incident and threat triage acceleration |
| Microsoft Sentinel | Incident summarization and investigation support |
| Microsoft Entra | Identity risk and lifecycle investigation workflows |
| Microsoft Intune | Endpoint policy and troubleshooting support |
| Microsoft Purview | Data security and compliance investigation support |

## Deployment guidance

1. Prioritize embedded experiences in highest-volume analyst workflows.
2. Align plugin and role controls before enabling broader access.
3. Validate that sidecar behavior and usage expectations are understood.
4. Document product-specific runbooks for each embedded flow.

## Operational caution

Restricting required plugins can degrade embedded experiences even when users
have access to the parent security product.