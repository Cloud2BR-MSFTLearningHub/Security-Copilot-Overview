# Licensing and Capacity Models

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

<details markdown>
<summary>References</summary>

- [Security Copilot inclusion for Microsoft 365 E5 (Enterprise 5) and E7 (Enterprise 7)](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion)
- [Security compute units and capacity](https://learn.microsoft.com/en-us/copilot/security/security-compute-units-capacity)
- [Manage usage](https://learn.microsoft.com/en-us/copilot/security/manage-usage)

</details>

## Objective

Choose the correct onboarding and cost model before scaling Security Copilot use.

## Capacity concepts

A SCU (Security Compute Unit) is the capacity measure used
for Security Copilot workloads.

| Customer model | Capacity behavior |
| --- | --- |
| Eligible, enabled Microsoft 365 E5 or E7 customer | Monthly inclusion allocation shared across tenant users and experiences; no hourly charge for the default inclusion capacity. |
| Customer without inclusion | Purchased provisioned capacity with optional paid overage. |

Microsoft documents 400 included SCUs per month per 1,000 paid qualifying
licenses, scaled proportionally and capped at 10,000 SCUs per month. Unused
included units reset monthly and don't roll over. Confirm eligibility and rollout
in the [current inclusion guidance](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion).
Don't delete existing provisioned capacity solely because a tenant qualifies;
review Microsoft's guidance and the organization's continuity and cost needs.

## Provisioned and overage model

- Purchased provisioned capacity supports expected steady usage.
- Optional paid overage can absorb spikes; set a limit according to budget.
- Provisioned units are billed by hourly capacity blocks.
- Overage units are billed by consumed usage.

## Planning checklist

- [ ] Determine whether your tenant is in the inclusion model.
- [ ] Estimate expected prompt, promptbook, and agent usage.
- [ ] Define monthly budget guardrails and overage strategy.
- [ ] Assign ownership for monitoring and capacity adjustments.