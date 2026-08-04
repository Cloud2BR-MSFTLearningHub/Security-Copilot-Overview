# Roles and Access Model

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Manual onboarding](https://learn.microsoft.com/en-us/copilot/security/manual-onboarding)
- [Contact support](https://learn.microsoft.com/en-us/copilot/security/support)

</details>

## Objective

Define role ownership and least-privilege access boundaries before broad adoption.

## Security Copilot role model

| Role | Typical responsibility |
| --- | --- |
| Owner | Capacity, plugin controls, environment-level governance |
| Contributor | Operational use, content execution, and approved configuration tasks |
| Analyst | Daily investigations, prompts, and workflow execution |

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