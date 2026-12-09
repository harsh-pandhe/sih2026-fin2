<div align="center">

# DayCover+ (SIH 2026 Team FIN-2) — Parametric FinTech / InsurTech Pilot

**Grand Finale InsurTech pilot architecture developed by Team FIN-2 for the Singapore–India Hackathon 2026 (SMU).**

<p>
  <img src="https://img.shields.io/badge/Domain-Singapore%E2%80%93India_Hackathon_2026-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-SIH_2026_Grand_Finale_%28SMU_Singapore%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `sih2026-fin2`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `sih2026-fin2-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Outdoor street hawkers lose daily income during extreme heat, heavy rain, or transboundary haze—yet traditional indemnity insurance requires costly manual claims assessment that makes micro-policies unviable.

### The Solution
**DayCover+** (built by Team FIN-2 at **SMU Singapore** for the Income Insurance challenge) is a parametric weather-triggered income cover architecture for hawkers—replaying **11 years of NEA weather data across 123 hawker centres**, alongside a dynamic premium checkout simulator and honest correlated-haze risk findings.

### Key Capabilities
- **Grand Finale Selection**: Built for the Singapore–India Hackathon 2026 FinTech/InsurTech track at Singapore Management University (SMU).
- **End-to-End Pilot Architecture**: Combines dynamic premium accrual, checkout simulation, and automated parametric trigger verification.
- **Reproducible Demo Sandbox**: Clean port-aware sandbox and verified pitch/judge Q&A architecture.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Hackathon Selection** | `SIH 2026 (SMU Singapore)` | One of 60 Indian delegates; FinTech/InsurTech track for Income Insurance |
| **Historical Backtest** | `11 yrs NEA × 123 centres` | Quantified correlated payout clustering during 2015 & 2019 haze events |
| **Prototype Artifacts** | `Checkout + Accrual Sim` | Clean reproducible sandbox with pilot pricing model and judge Q&A |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Checkout["Dynamic Premium Checkout"] --> Engine["Parametric Accrual & Trigger Engine"]
  Engine --> Payout["Automated Claim Verification & Pilot Pricing"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Hawker as Hawker (Checkout Sandbox)
  participant Accrual as Premium & Pricing Engine
  participant NEA as NEA Weather/PSI Oracle
  participant Payout as Parametric Claim Engine
  Hawker->>Accrual: Select centre & daily DayCover+ policy
  NEA->>Payout: Publish verified weather/haze breach
  Payout-->>Hawker: Trigger automated parametric micro-payout
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Covered: DayCover+ Active for Hawker Centre
  Covered --> TriggerBreached: NEA Threshold Exceeded
  Covered --> Expired: Normal Weather Day
  TriggerBreached --> AutoPaid: Parametric Payout Settled
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Parametric Trigger Engine** | NEA Weather Feeds | Evaluates objective rainfall/heat/PSI thresholds across 123 hawker locations. |
| **Dynamic Checkout Sandbox** | Phase 2 Simulation | Interactive premium calculation, accrual scripts, and automated payout flow. |
| **Actuarial Backtest** | 11-Year Risk Study | Surfaces tail-correlation risk (2015/2019 haze) for honest reinsurance pricing. |

### Technology Stack
`TypeScript` `Next.js / Web Sandbox` `Parametric Telemetry & Accrual Scripts` `Pilot Pricing Engine`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **SMU Grand Finale & 11-Year NEA Backtest** | `Completed` | Delivered pilot architecture, pricing model, checkout sim, and actuarial findings. |

### Recent Release Notes

### Public Case Study Portal (2026-12-09)
- Published public architecture overview and hackathon showcase; team workspace internals remain private in `sih2026-fin2-core`.

### SIH 2026 Grand Finale Build (2026-11-16)
- Finalized reproducible clean-install sandbox, DayCover+ checkout simulation, and pilot pricing model.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>What did the 11-year NEA backtest reveal?</strong></summary>

In severe transboundary haze years (2015 and 2019), every hawker stall triggers simultaneously—a critical insight for parametric pool sizing.

</details>

<details>
<summary><strong>Where is the private workspace?</strong></summary>

Maintained privately in `sih2026-fin2-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

