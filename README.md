<div align="center">

# DayCover+ (SIH 2026 Team FIN-2) — Parametric FinTech / InsurTech Pilot

**Grand Finale InsurTech pilot architecture developed by Team FIN-2 for the Singapore–India Hackathon 2026 (SMU).**

<p>
  <img src="https://img.shields.io/badge/Status-SIH_2026_Grand_Finale_%28SMU_Singapore%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `sih2026-fin2`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `sih2026-fin2-core`.

## Overview

DayCover+ (SIH 2026 Team FIN-2): parametric FinTech/InsurTech pilot architecture and interactive checkout/claim simulation built for Singapore-India Hackathon 2026. Public case study & docs.

## Key Capabilities

- **Grand Finale Selection**: Built for the Singapore–India Hackathon 2026 FinTech/InsurTech track at Singapore Management University (SMU).
- **End-to-End Pilot Architecture**: Combines dynamic premium accrual, checkout simulation, and automated parametric trigger verification.
- **Reproducible Demo Sandbox**: Clean port-aware sandbox and verified pitch/judge Q&A architecture.

## High-Level Architecture

```mermaid
flowchart LR
  Checkout["Dynamic Premium Checkout"] --> Engine["Parametric Accrual & Trigger Engine"]
  Engine --> Payout["Automated Claim Verification & Pilot Pricing"]
```

## Technology Stack

| Component / Technology |
|---|
| `TypeScript` |
| `Next.js / Web Sandbox` |
| `Parametric Telemetry & Accrual Scripts` |
| `Pilot Pricing Engine` |

## Latest Updates

### SIH 2026 Grand Finale Build (2026-11-16)
- Finalized reproducible clean-install sandbox, DayCover+ checkout simulation, and pilot pricing model.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
