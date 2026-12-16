<div align="center">

# DayCover+ — Automatic Parametric Income Cover for Singapore Hawkers

**Singapore–India Hackathon 2026 (SMU · Income Insurance Track · Team FIN-2)**

[![SGIH 2026](https://img.shields.io/badge/SGIH%202026-SMU%20Singapore-ec4899?style=for-the-badge)](https://github.com/harsh-pandhe/sih2026-fin2)
[![Stack](https://img.shields.io/badge/Stack-FastAPI%20%C2%B7%20PostGIS%20%C2%B7%20React%20%C2%B7%20Flutter-blue?style=for-the-badge)]()

<img src="docs/assets/hero_bento.png" alt="DayCover+ Bento Showcase" width="100%" />

</div>

---

## Overview
Built at **Singapore Management University (SMU)** during the **Singapore–India Hackathon 2026** for Income Insurance's climate-risk challenge. **DayCover+** automatically pays out micro-insurance to hawkers when NEA haze (PM2.5) or extreme rainfall thresholds cross published triggers—with **zero claim forms**.

## Architecture & Back-Test Findings
```mermaid
flowchart LR
  NEA["11 Years NEA Weather & 123 Hawker Centres"] --> ENG["Deterministic Trigger Engine (FastAPI + PostGIS)"]
  ENG --> UW["Underwriter Risk Dashboard (React)"]
  ENG --> APP["4-Language Hawker Mobile App (Flutter)"]
```
- **Correlated Tail Risk Discovery:** Replaying `11` years of NEA data across `123` hawker centres revealed `144%` (2015 haze) and `109%` (2019 haze) correlated loss ratios at an assumed `S$2/week` premium—pinpointing the exact reinsurance pricing boundary.

---
Built by **Harsh Pandhe** & Team FIN-2 · [Portfolio](https://harshpandhe.com) · [LinkedIn](https://www.linkedin.com/in/harshpandhe/)
