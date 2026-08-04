# Security-Copilot-Overview

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-08-04

----------

This repository publishes a Microsoft Security Copilot setup and overview
documentation hub for practical implementation, governance, and operations.

## Scope

The hub is structured for teams that need:

- Service architecture and experience model context
- Included versus manual onboarding guidance
- Capacity and SCU (Security Compute Unit)
  management practices
- Plugin and workflow governance standards
- Support and incident operating model guidance

## Information architecture

- Home
- Overview
- Foundation
- Implementation
- Governance
- Operations

## Local validation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs build --strict
```

## Local preview

```powershell
mkdocs serve
```

## Publish model

Pushes to `main` trigger the GitHub Actions workflow and publish to GitHub Pages.

## Primary references

- [Security Copilot documentation hub](https://learn.microsoft.com/en-us/copilot/security/)
- [What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot)
- [Get started with Security Copilot](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot)
