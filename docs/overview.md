# Overview

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot)
- [Get started with Security Copilot](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot)
- [Security Copilot inclusion for Microsoft 365 E5 (Enterprise 5) and E7 (Enterprise 7)](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion)
- [Manual onboarding](https://learn.microsoft.com/en-us/copilot/security/manual-onboarding)
- [Security compute units and capacity](https://learn.microsoft.com/en-us/copilot/security/security-compute-units-capacity)
- [Manage usage](https://learn.microsoft.com/en-us/copilot/security/manage-usage)
- [Manage plugins](https://learn.microsoft.com/en-us/copilot/security/manage-plugins)
- [Security Copilot experiences](https://learn.microsoft.com/en-us/copilot/security/experiences-security-copilot)
- [Contact support](https://learn.microsoft.com/en-us/copilot/security/support)

</details>

Microsoft Security Copilot is an artificial intelligence powered security
assistant designed to speed up investigations, triage, and response workflows
through natural language and integrated product context.

## Why it matters

Security teams face high alert volume, fragmented telemetry, and increasingly
complex investigation paths. Security Copilot helps reduce analyst toil by
combining guided workflows, product context, and repeatable automation.

## How it works

Security Copilot implementation in this hub is organized into four tracks:

1. Foundation: architecture, roles, licensing, and capacity model.
2. Implementation: onboarding path, workspace setup, and product integration.
3. Governance: plugin policy, promptbook standards, and workflow controls.
4. Operations: SCU (Security Compute Unit) monitoring,
   support, and incident response.

## Setup across scenarios

| Scenario | Setup emphasis |
| --- | --- |
| Eligible Microsoft 365 E5 or E7 tenant notified of inclusion | Validate auto-provisioning, default settings, owners, and monthly included capacity |
| Tenant without inclusion | Provision paid capacity manually and configure an overage strategy |
| Defender-heavy security operations center | Prioritize embedded incident and threat triage workflows |
| Multi-product security platform | Govern plugin scope and role boundaries across products |

## Get started

1. Identify licensing and onboarding path for your tenant.
2. Configure baseline workspace, ownership, and capacity settings.
3. Pilot high-value workflows with selected analyst groups.
4. Expand with governance controls and measurable usage outcomes.

## Business example

> A security operations center uses Security Copilot in Microsoft Defender for
> rapid incident summarization, while identity and endpoint teams use embedded
> experiences in Microsoft Entra and Microsoft Intune. Capacity, plugin access,
> and workflow quality are governed centrally. The team measures whether these
> workflows improve response time and consistency.
