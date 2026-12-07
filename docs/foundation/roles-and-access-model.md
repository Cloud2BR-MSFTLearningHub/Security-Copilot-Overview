# Roles and Access Model

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Manual onboarding](https://learn.microsoft.com/en-us/copilot/security/manual-onboarding)
- [Security Copilot authentication and roles](https://learn.microsoft.com/en-us/copilot/security/authentication)
- [Contact support](https://learn.microsoft.com/en-us/copilot/security/support)

</details>

## Objective

Define role ownership and least-privilege access boundaries before broad adoption.

## Security Copilot role model

| Role | Typical responsibility |
| --- | --- |
| Security Copilot owner | Capacity, plugin controls, and workspace governance |
| Security Copilot contributor | Operational use, prompts, and approved tasks |

Analyst is a job responsibility, not a third Security Copilot role. Platform
access alone does not grant access to security data: users also need the
appropriate source-product roles and licenses.

## Access governance priorities

1. Ensure at least two owners for continuity.
2. Separate capacity administration from day-to-day analysis roles.
3. Document emergency escalation roles for service-impacting issues.
4. Align support-case permissions with operational responsibilities.

## Required controls

- Periodic role review.
- Privileged action logging.
- Plugin publishing restrictions.
- Support escalation runbook ownership.