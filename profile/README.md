# Re:Turn (`return-sfc`) — Campus Reusable Container O2O System

**Re:Turn** is a campus O2O reusable food & beverage container circulation system (LINE LIFF + Raspberry Pi NFC Return Stations + UHF RFID Stocktaking + Serverless Backend).

> **System Overview**: https://return.x-hr.net

---

## System Architecture

```mermaid
flowchart LR
  subgraph Users["Student Touchpoints (LINE LIFF)"]
    Borrow["Borrow LIFF\nreturn-borrow.x-hr.net"]
    Dash["Dashboard LIFF\nreturn-dash.x-hr.net"]
  end

  subgraph Edge["Campus Hardware & Ops"]
    Raspi["Raspi NFC Station\n(return_system / Python)"]
    RFID["RFID Stocktaking App\n(rfid-inventory / Android)"]
    Admin["Admin Reminder Portal\nreturn-admin.x-hr.net"]
  end

  subgraph Cloud["Serverless Backend & Data"]
    GAS["Unified GAS Backend\n(backend-gas)"]
    Sheets["Google Spreadsheets\n(Logs / Users / Mapping / Checkout)"]
    LINE["LINE Messaging API\n(Push Notifications)"]
  end

  Borrow --> GAS
  Dash --> GAS
  Raspi --> GAS
  RFID --> GAS
  Admin --> LINE
  GAS --> Sheets
  GAS --> LINE
```

---

## Repository Map

| Repository | Visibility | Hosting / Runtime | Role |
| :--- | :---: | :--- | :--- |
| [return-sfc/backend-gas](https://github.com/return-sfc/backend-gas) | Private | Google Apps Script (`clasp`) | Unified API (Borrow, Return, Dashboard, RFID Reconcile, Store Checkout) |
| [return-sfc/return-liff-frontend](https://github.com/return-sfc/return-liff-frontend) | Private | `https://return-borrow.x-hr.net` | Student Borrow LIFF App (`liff.line.me/2008626930-AddPwDy7`) |
| [return-sfc/return-incentive-collection-system](https://github.com/return-sfc/return-incentive-collection-system) | Private | `https://return-dash.x-hr.net` | Student Dashboard, Leaderboard & Return Map LIFF (`liff.line.me/2008626930-pLAvndnp`) |
| [return-sfc/return-admin](https://github.com/return-sfc/return-admin) | Private | `https://return-admin.x-hr.net` | Admin Unreturned Reminder Portal (protected via Cloudflare Access) |
| [return-sfc/return_system](https://github.com/return-sfc/return_system) | Private | Raspberry Pi (Python + Flask SSE) | Campus NFC Return Station Daemon & Kiosk UI |
| [return-sfc/rfid-inventory](https://github.com/return-sfc/rfid-inventory) | Private | Android (Kotlin + AsReader UHF RFID) | Daily RFID Reconciliation & Store Checkout App |
| [return-sfc/return-system-landscape](https://github.com/return-sfc/return-system-landscape) | Public | `https://return.x-hr.net` | Trilingual Public System Architecture & Overview Page |

---

## Intellectual Property & Copyright

**Copyright (c) 2025-2026 Kouzen Jo (Haoran Xu). All Rights Reserved.**

- **English**: All repositories and source code under `return-sfc` are proprietary intellectual property of Kouzen Jo (Haoran Xu). Unauthorized copying, modification, distribution, or commercial use is strictly prohibited without prior written permission.
- **日本語**: `return-sfc` 配下の全リポジトリおよびソースコードの知的財産権は Kouzen Jo (Haoran Xu) に帰属します。無断複製・改変・再配布・商用利用を固く禁じます。
- **中文**: `return-sfc` 组织下全部代码仓库与文档的著作权均归 Kouzen Jo (Haoran Xu) 所有，保留一切权利。未经事先书面许可严禁复制、修改、分发或商用。
