<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/return-sfc/.github/main/profile/assets/re-turn-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/return-sfc/.github/main/profile/assets/re-turn-logo-light.svg">
  <img alt="Re:Turn System" src="https://raw.githubusercontent.com/return-sfc/.github/main/profile/assets/re-turn-logo-light.svg" width="340">
</picture>

<br/>

**Universal O2O Infrastructure for Closed-Loop Returnable Assets** 

循環型アセット向け・ゼロフリクション O2O 追跡・運用インフラ | 面向闭环可循环物理资产的 O2O 全链路追踪与运营基础设施 

[![System Landscape](https://img.shields.io/badge/Live_Overview-return.x--hr.net-06C755?style=for-the-badge)](https://return.x-hr.net)
[![Campus Pilot](https://img.shields.io/badge/Live_Pilot-Keio_SFC_%C2%B7_6_Merchants-1A1D20?style=for-the-badge)](https://return.x-hr.net)
[![Full Stack](https://img.shields.io/badge/Auto--ID-QR_%C2%B7_NFC_%C2%B7_UHF_RFID-2563EB?style=for-the-badge)](#core-engineering-pillars)
[![License](https://img.shields.io/badge/License-Proprietary_%C2%B7_All_Rights_Reserved-DC2626?style=for-the-badge)](#intellectual-property--licensing)

[🌐 System Landscape](https://return.x-hr.net) &nbsp;·&nbsp; [🏗️ Architecture](#system-architecture) &nbsp;·&nbsp; [📦 Repositories](#repository-map) &nbsp;·&nbsp; [🤝 Licensing & Partnership](#intellectual-property--licensing)

</div>

---

## What is Re:Turn?

**Re:Turn** is a full-stack hardware + software O2O operating system designed to track, incentivize, and reconcile **any reusable or returnable physical asset** across closed-loop environments.

Rather than building a single-purpose "cup app," Re:Turn abstracts physical circulation into a universal state machine:

> **`Physical Asset (QR / NFC / UHF RFID)`** ↔ **`User Identity (LINE)`** ↔ **`Touchpoints (Stores / Kiosks)`** ↔ **`Lifecycle (Checkout → Borrow → Return → Reconcile)`**

Validated in live production at **Keio University SFC** across **6 campus merchants** and **300+ real circulations**, Re:Turn proves that circular infrastructure can be deployed at a fraction of traditional hardware and cloud costs.

### Universal Application Scenarios

| Domain | Tracked Returnable Assets | How Re:Turn Adapts |
| :--- | :--- | :--- |
| **Circular F&B** *(Live Pilot)* | Reusable cups, bento boxes, office mugs | QR borrow via LINE LIFF + NFC self-return kiosks + UHF RFID merchant billing |
| **Campus & Venue Sharing** | Shared umbrellas, lab/library gear, power banks | Zero-app-install borrowing + automated overdue LINE reminders |
| **Events & Festivals** | Stadium cups, staff badges, rental devices | Gamified return screens (`<200ms` feedback) + CO₂ impact leaderboards |
| **B2B Circular Logistics (RTI)** | Returnable transport crates (通い箱), delivery bags | Bulk UHF RFID stocktaking & daily reconciliation (`reconcileReturn`) |

---

## Core Engineering Pillars

- **Triple-Modality Auto-ID (`QR` + `HF NFC` + `UHF RFID`)**
  Combines **QR + LINE LIFF** (zero app install, zero registration friction for consumers), **Raspberry Pi RC522 NFC kiosks** (instant `<200ms` Flask SSE visual/audio feedback for returns), and **Android UHF RFID bulk scanning** (AsReader SDK for end-of-day inventory reconciliation & B2B store checkout).
- **1/20th Hardware BOM & Near-Zero Serverless TCO**
  Replaces ¥300,000+ proprietary smart return bins with commodity Raspberry Pi NFC kiosks, backed by Cloudflare Pages (`*.x-hr.net`) and CI/CD-deployed serverless APIs.
- **Field-Hardened Reliability**
  Built from real campus deployment edge cases: self-healing RC522 SPI hardware watchdog, distributed concurrency locks (`ScriptLock`), 5-minute multi-kiosk deduplication, ghost-borrow auto-closing (`ERROR_CLOSED`), and RFID audit timestamps.
- **Built-in Behavioral Incentives**
  Real-time campus leaderboard, Megloo LCA-backed CO₂ & plastic waste reduction visualization, and automated bilingual (JP/EN) LINE push notifications.

---

## System Architecture

```mermaid
flowchart LR
  subgraph C["Consumer Layer (Zero-Install LINE LIFF)"]
    Borrow["Borrow LIFF\nreturn-borrow.x-hr.net"]
    Dash["Dashboard & Ranking LIFF\nreturn-dash.x-hr.net"]
  end

  subgraph Edge["Edge Hardware & B2B Operations"]
    Raspi["NFC Return Kiosks\nRaspberry Pi · RC522 Watchdog · Flask SSE"]
    RFID["RFID Stocktaking & Checkout\nAndroid Kotlin · AsReader UHF RFID"]
    Admin["Admin Reminder Portal\nreturn-admin.x-hr.net"]
  end

  subgraph Cloud["Cloud & Automation Layer"]
    Backend["Unified Serverless API\nbackend-gas · GitHub Actions CI/CD"]
    Data["Operational Data Store\nLogs · Users · Mapping · Stores · Checkout"]
    LINE["LINE Messaging API\nJP/EN Push Engine"]
  end

  Borrow --> Backend
  Dash --> Backend
  Raspi --> Backend
  RFID --> Backend
  Admin --> LINE
  Backend --> Data
  Backend --> LINE
```

---

## Repository Map

| Repository | Access | Live Endpoint / Runtime | Responsibility |
| :--- | :---: | :--- | :--- |
| [`return-system-landscape`](https://github.com/return-sfc/return-system-landscape) | Public | [`return.x-hr.net`](https://return.x-hr.net) | Trilingual interactive system overview & architecture showcase |
| [`backend-gas`](https://github.com/return-sfc/backend-gas) | Private | Serverless Web App (`clasp` CI/CD) | Unified API (Borrow, Return, Dashboard, RFID Reconcile, Store Checkout) |
| [`return-liff-frontend`](https://github.com/return-sfc/return-liff-frontend) | Private | `return-borrow.x-hr.net` | Student Borrow LIFF & live leaderboard |
| [`return-incentive-collection-system`](https://github.com/return-sfc/return-incentive-collection-system) | Private | `return-dash.x-hr.net` | User Dashboard, LCA Eco-Impact & Return Spot Map LIFF |
| [`return-admin`](https://github.com/return-sfc/return-admin) | Private | `return-admin.x-hr.net` | Operations reminder portal (JP/EN LINE push) |
| [`return_system`](https://github.com/return-sfc/return_system) | Private | Raspberry Pi (Python + Flask SSE) | Self-healing RC522 NFC station daemon & kiosk display |
| [`rfid-inventory`](https://github.com/return-sfc/rfid-inventory) | Private | Android (Kotlin + AsReader SDK) | Daily UHF RFID reconciliation & B2B store checkout app |

---

## Intellectual Property & Licensing

> **Architected & Engineered End-to-End (Hardware · Mobile · Web · Cloud) by Xu Haoran (Kouzen Jo)**
> **Copyright © 2025–2026 Xu Haoran (Kouzen Jo). All Rights Reserved.**

All source code, hardware integration scripts, UI assets, and documentation under `return-sfc` are proprietary intellectual property. Unauthorized copying, modification, distribution, or commercial use is strictly prohibited without prior written permission. Pilot deployments, academic collaborations, and commercial licensing inquiries are welcome.

`return-sfc` 配下の全ソースコード、ハードウェア連携スクリプト、UIアセットおよびドキュメントの著作権・知的財産権は Xu Haoran (Kouzen Jo) に帰属します。無断複製・改変・再配布・商用利用を固く禁じます。導入実証・共同研究・商用ライセンスのご相談は著作権者までお問い合わせください。

`return-sfc` 组织下全部源代码、硬件集成脚本、界面资源与文档的著作权及知识产权归 Xu Haoran (Kouzen Jo) 所有，保留一切权利。未经事先书面许可严禁复制、修改、分发或商用。欢迎校园/活动试点导入、学术合作及商业授权洽谈。
