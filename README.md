<a id="readme-top"></a>

<div align="center">

<img src="docs/assets/banner.svg" alt="MIMO — self-service cloud printing for campuses" width="100%">

<br>

### Upload on your phone &nbsp;→&nbsp; pay with UPI &nbsp;→&nbsp; type a 4-digit code &nbsp;→&nbsp; collect your printout

**No USB drives. No queues. No staff.**<br>
A cloud-connected kiosk platform — from React front-ends and a serverless backend all the way down to the Raspberry&nbsp;Pi that drives the printer.

<br>

<a href="https://printmimo.tech"><img alt="Live at printmimo.tech" src="https://img.shields.io/badge/LIVE-printmimo.tech-b25a1e?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
<img alt="3 kiosks on campus" src="https://img.shields.io/badge/KIOSKS-3_on_campus-1d1d1f?style=for-the-badge&logo=raspberrypi&logoColor=white">
<img alt="UPI and card payments" src="https://img.shields.io/badge/PAYMENTS-UPI_%C2%B7_cards-1f8a4c?style=for-the-badge&logo=googlepay&logoColor=white">
<img alt="Order via web, WhatsApp or Telegram" src="https://img.shields.io/badge/ORDER_VIA-Web_%C2%B7_WhatsApp_%C2%B7_Telegram-2f5bb7?style=for-the-badge">

<br><br>

<img alt="Node.js 22" src="https://img.shields.io/badge/Node.js-22-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
<img alt="Express 5" src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white">
<img alt="Firebase Functions v2" src="https://img.shields.io/badge/Firebase-Functions_v2-FFCA28?style=flat-square&logo=firebase&logoColor=black">
<img alt="React 18 and 19" src="https://img.shields.io/badge/React-18_%7C_19-20232A?style=flat-square&logo=react&logoColor=61DAFB">
<img alt="Vite 6 and 8" src="https://img.shields.io/badge/Vite-6_%7C_8-646CFF?style=flat-square&logo=vite&logoColor=white">
<img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white">
<img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Android_shell-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
<img alt="Raspberry Pi and CUPS" src="https://img.shields.io/badge/Raspberry_Pi-CUPS-A22846?style=flat-square&logo=raspberrypi&logoColor=white">
<img alt="Cloud Run" src="https://img.shields.io/badge/Cloud_Run-LibreOffice-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
<img alt="Vercel" src="https://img.shields.io/badge/Vercel-hosting-000000?style=flat-square&logo=vercel&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img alt="WhatsApp Flows" src="https://img.shields.io/badge/WhatsApp-Flows-25D366?style=flat-square&logo=whatsapp&logoColor=white">
<img alt="Telegram Mini App" src="https://img.shields.io/badge/Telegram-Mini_App-26A5E4?style=flat-square&logo=telegram&logoColor=white">
<img alt="Cashfree payments" src="https://img.shields.io/badge/Cashfree-payments-6C3CE9?style=flat-square">

<br><br>

[Overview](#overview) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [How it works](#how-it-works) &nbsp;·&nbsp; [Architecture](#architecture) &nbsp;·&nbsp; [Features](#features) &nbsp;·&nbsp; [Tech stack](#tech-stack) &nbsp;·&nbsp; [Getting started](#getting-started) &nbsp;·&nbsp; [Deployment](#deployment) &nbsp;·&nbsp; [Security](#security) &nbsp;·&nbsp; [Roadmap](#roadmap)

</div>

<br>

<a id="overview"></a>

## ✨ Overview

**MIMO** (project codename **Printosk**) is a self-service printing network for campuses. A student uploads a document from any phone, pays with UPI and receives a **4-digit pickup code**. At a MIMO kiosk they type the code and the document prints — no USB drive, no queue, no shopkeeper, and the files are deleted right after printing.

> *Built by students, for students.* Live at **REVA University, Bengaluru**, with three machines on campus and a stack that carries every print from a phone screen to a sheet of paper without a human in the loop.

| 🖨️ **3 kiosks** | ☁️ **~150 endpoints** | ⚡ **9 triggers** | 💬 **3 channels** | 🧪 **90+ test files** |
|:---:|:---:|:---:|:---:|:---:|
| B&W and colour,<br>live on campus | one Cloud Function,<br>Express 5 | refunds · cleanup ·<br>timeouts · alerts | web · WhatsApp ·<br>Telegram | money · refunds ·<br>kiosk contract · more |

### Meet the machines

| Machine | ID | Where | Printers | Colour |
|---|---|---|---|:---:|
| **MIMO 1.0** | `CV-001` | CV Raman Block — 1st floor, entrance | Brother HL-L5210DN | — |
| **MIMO 2.0** | `SV-002` | Central Library — entrance, left side | Brother HL-L2440DW + Epson L3250 | ✅ |
| **MIMO 3.0** | `SV-003` | Central Library — beside MIMO 2.0 | Brother HL-L2440DW + Epson L3350 | ✅ |

Every machine is an **Android tablet** running the kiosk UI plus a **Raspberry Pi** that drives the printers through CUPS.

<br>

<a id="screenshots"></a>

## 📸 Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-landing-hero.png" alt="MIMO landing page: 'Print. Made simple.' with the kiosk and live pickup-code, UPI-payment and print-ready chips" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Print. Made simple.</b> — the landing page hero: sign in, start printing or find a kiosk. The floating chips preview the real flow: pickup code → UPI payment → print ready.</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/02-how-it-works.png" alt="How it works: upload from any phone, then choose how it prints — colour or B&W, sides and copies" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Four steps, no app to install.</b> — upload from any phone, then choose how it prints: colour or B&amp;W, one side or both, copies — with the page count and price updating live.</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/03-bring-any-file.png" alt="Bring any file: PDF, Word, PowerPoint, Excel, photos, text, graph paper and blank A4" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Bring any file.</b> — PDF, Word, PowerPoint, Excel, photos, text, graph paper and blank A4. Office files are converted to PDF for you.</td>
  </tr>
</table>

<br>

<a id="how-it-works"></a>

## 🧭 How it works

| ① Upload | ② Choose | ③ Pay | ④ Get a code | ⑤ Print |
|:---:|:---:|:---:|:---:|:---:|
| PDF, Word, PowerPoint, Excel, photos, text — or scan a page with the camera | Colour or B&W · one or both sides · copies · page ranges · target machine | UPI, cards or net banking through Cashfree — or free with a coupon | A random 4-digit code, valid for 24 hours | Type it at a compatible kiosk; the Pi prints and the screen shows live progress |

**Order and pay** — everything the student does on their phone:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "actorMargin": 18, "width": 100, "height": 40, "messageMargin": 24, "boxMargin": 6, "noteMargin": 6, "actorFontSize": 14, "messageFontSize": 13, "noteFontSize": 13}}}%%
sequenceDiagram
  autonumber
  actor S as Student
  participant W as Web app
  participant A as Cloud API
  participant D as Firestore / Storage
  participant C as Cashfree

  S->>W: Pick files +<br/>print options
  W->>D: Upload to<br/>Cloud Storage
  W->>A: POST<br/>/finalize-upload
  A->>D: Validate, convert,<br/>job = pending
  S->>W: Review price,<br/>coupon, coins
  W->>A: POST /create-order
  A->>C: Payment session<br/>(skipped if free)
  S->>C: Pay with UPI / card
  C-->>A: Signed webhook<br/>+ verify
  A->>D: Order PAID, job paid,<br/>4-digit code issued
  A-->>S: Pickup code<br/>(valid 24 h)
```

**Collect at the kiosk** — the cloud never talks to the Pi; the Pi reacts to Firestore:

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "actorMargin": 18, "width": 100, "height": 40, "messageMargin": 24, "boxMargin": 6, "noteMargin": 6, "actorFontSize": 14, "messageFontSize": 13, "noteFontSize": 13}}}%%
sequenceDiagram
  autonumber
  actor S as Student
  participant K as Kiosk UI
  participant A as Cloud API
  participant D as Firestore
  participant P as Raspberry Pi

  S->>K: Types the<br/>4-digit code
  K->>A: POST<br/>/get-documents-by-code
  A-->>K: Documents<br/>(rules checked)
  K->>A: POST /kiosk/print
  A->>D: job = printing,<br/>kioskId = this kiosk
  D-->>P: on_snapshot
  P->>P: Download, validate,<br/>prepare, print (CUPS)
  loop until the job finishes
    P->>D: sheetsCompleted
    K->>A: GET /kiosk/job-status
    A-->>K: Live progress
  end
  P->>D: completed<br/>(or failed + reason)
  K-->>S: Summary screen
```

<br>

<a id="architecture"></a>

## 🏗️ Architecture

MIMO is a **serverless core with a physical edge**. Static front-ends on Vercel talk to a single Express API on Firebase; Firestore is the one source of truth; and a Raspberry Pi in every kiosk watches Firestore and drives the printers.

> 📚 **Deep dives:** [`architecture.md`](architecture.md) · [`design.md`](design.md) · [`docs/`](docs/) — and most folders have their own README.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 40, "padding": 8}}}%%
flowchart TB
  classDef people fill:#e7f0ff,stroke:#2f5bb7,color:#0b2a66,stroke-width:1.5px,font-size:13px
  classDef ui fill:#fff1e5,stroke:#b25a1e,color:#4a2305,stroke-width:1.5px,font-size:13px
  classDef core fill:#fff7d6,stroke:#d19a00,color:#4a3600,stroke-width:1.5px,font-size:13px
  classDef data fill:#ffe9a8,stroke:#d19a00,color:#4a3600,stroke-width:1.5px,font-size:13px
  classDef ext fill:#f1f3f5,stroke:#868e96,color:#212529,stroke-width:1.5px,font-size:13px
  classDef edge fill:#e3f6ea,stroke:#1f8a4c,color:#0b3d22,stroke-width:1.5px,font-size:13px

  STU["🎓 Students<br/>web · WhatsApp · Telegram"]:::people
  TAB["📟 Kiosk tablet"]:::people
  STF["🧑‍💼 Staff"]:::people

  subgraph UI["Front-ends · Vercel"]
    WEB["Customer web app"]:::ui
    KUI["Kiosk UI"]:::ui
    ADM["Staff portals"]:::ui
  end

  subgraph FB["Firebase · Google Cloud"]
    API["⚙️ api<br/>Express 5"]:::core
    TRG["⚡ 9 triggers"]:::core
    FS[("🗄️ Firestore")]:::data
    ST[("📦 Storage")]:::data
  end

  CF["💳 Cashfree"]:::ext
  CV["📄 Converter<br/>Cloud Run"]:::ext

  subgraph EDGE["Kiosk edge"]
    PI["🍓 Raspberry Pi<br/>listener · Guardian"]:::edge
    PRN["🖨️ Printers"]:::edge
  end

  STU --> WEB
  TAB --> KUI
  STF --> ADM
  STU -. chat .-> API
  WEB --> API
  KUI --> API
  ADM --> API
  WEB -. upload .-> ST
  API <--> FS
  API <--> ST
  TRG <--> FS
  API --> CF
  API --> CV
  TRG --> CF
  FS <-->|listen| PI
  ST -. files .-> PI
  PI --> PRN
```

### Design principles

| | Principle | In practice |
|:---:|---|---|
| 🗄️ | **One source of truth** | A print job is a single Firestore document. The API, kiosk, Pi and dashboards all read it and advance its `status` — nobody keeps a private copy of the state. |
| 🔄 | **Pull, don't push** | The cloud never connects to a Pi. The API changes a document and the Pi that owns that kiosk reacts: no tunnels, no inbound firewall rules, and prints survive reboots. |
| 🪶 | **Thin clients, server-side rules** | Pricing, colour rules, refunds, analytics and state transitions live in `functions/`. The UIs render what the API returns. |
| 🛟 | **Fail safe for the customer** | Failed or stuck prints are refunded automatically, rate limiters fail open, and every kiosk screen has a way back home. |
| 📜 | **Explicit contracts** | The kiosk ⇄ API ⇄ Pi protocol is a validated contract with a guarded status state machine — terminal states never regress. |
| 🧰 | **Operable without a cloud console** | Index-free Firestore queries, secrets in Secret Manager, deploys through GitHub Actions — nothing needs a manual dashboard click. |

### Components

| Component | Path | Stack | Responsibility |
|---|---|---|---|
| ⚙️ **Backend API + triggers** | `functions/` | Node 22 · Express 5 · Firebase Functions v2 | Auth, uploads, pricing, payments, print codes, kiosk contract, refunds, analytics, WhatsApp, Telegram, e-mail |
| 🌐 **Customer web app** | `mimo-website/` | React 18 · Vite 6 · Tailwind 4 | Login, upload, options, payment, print code, scanner, find-a-machine — and the static marketing site |
| 📊 **Staff portals** | `mimo-website/mimo-admin-dashboard/` | React 18 · Vite 6 · Recharts | Admin, Finance and Marketing in one bundle, with role-separated tokens |
| 📟 **Kiosk UI** | `mimo-frontend-web-app/mimo-frontend/` | React 19 · Vite 8 · TypeScript | Code entry, live progress, summary, screensaver, three machine skins |
| 🤖 **Kiosk shell** | `LENOVO TABLET APP/` | Kotlin · WebView | Locks the tablet to the kiosk page (Device Owner / Lock Task) |
| 🍓 **Print listener** | `pi_scripts/` | Python · firebase-admin · CUPS | Runs prints, verifies sheets, reports progress, heartbeat, remote commands |
| 🛡️ **Edge Guardian** | `pi-guardian/` | Python (standard library) | Read-only network, service and resource diagnosis with signed telemetry |
| 📄 **Converter** | `converter/` | Node 20 · LibreOffice · Cloud Run | Office → PDF; private, protected by IAM and a shared secret |
| 🔥 **Rules and CI/CD** | `firebase/`, `.github/` | Firestore rules · GitHub Actions | Security rules, pipelines, deployment gate, secret scanner |

### Job lifecycle

The state machine is enforced on the kiosk routes (`validators/kioskContract.js`); terminal states never regress, only one kiosk can take a job, and colour jobs are accepted only by colour-capable machines.

```mermaid
stateDiagram-v2
  [*] --> pending: upload finalised
  pending --> paid: payment confirmed
  pending --> abandoned: never paid
  paid --> printing: code entered
  printing --> completed: Pi reports done
  printing --> failed: error or timeout
  failed --> refunded: refund recorded
  completed --> [*]
  refunded --> [*]
  abandoned --> [*]
```

- A job reaching **`failed`** fires `autoRefundJob`, which refunds the whole order through Cashfree and records it on the order. The trigger, the admin refund and the kiosk failure report share an **atomic claim**, so an order is never refunded twice.
- A scheduler sweeps jobs stuck in **`printing`** every two minutes and fails them, so a crashed kiosk or Pi can never strand a customer's money.
- Finished jobs have their files deleted; an hourly retention sweep removes anything older than 24 hours.

### Backend layering

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 24, "rankSpacing": 34, "padding": 10}}}%%
flowchart LR
  classDef box fill:#fff1e5,stroke:#b25a1e,color:#4a2305,stroke-width:1.5px,font-size:13px
  classDef store fill:#ffe9a8,stroke:#d19a00,color:#4a3600,stroke-width:1.5px,font-size:13px
  classDef alt fill:#e7f0ff,stroke:#2f5bb7,color:#0b2a66,stroke-width:1.5px,font-size:13px

  REQ(["HTTP request"]):::alt --> MW["middleware"]:::box --> RT["routes"]:::box --> CT["controllers"]:::box --> SV["services"]:::box --> DB[("Firestore<br/>+ Storage")]:::store
  TRG["triggers"]:::alt --> SV
  VAL["validators"]:::alt -.-> CT
```

| Layer | Holds |
|---|---|
| `middleware/` | Customer, admin, finance and marketing auth · Firestore-backed rate limiters · admin origin guard · production-write blocker |
| `routes/` | URL → handler wiring and nothing else |
| `controllers/` | HTTP in and out, one file per area |
| `services/` | Pricing, refunds, print codes, analytics, converter client, e-mail, storage, machine registry |
| `triggers/` | Firestore and scheduler functions |
| `validators/` | Kiosk request/response contract and the job state machine |

A route file never holds logic, a controller never builds analytics, a service never touches `req`/`res`, and environment variables are read in one place. Besides the layers above, `functions/src/` has self-contained modules for the **WhatsApp Flows** data-exchange endpoint (encryption, idempotency, durable jobs), the **document scanner** (scan sessions → A4 PDF) and **Edge Guardian** ingestion.

### Raspberry Pi runtime

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 26, "rankSpacing": 38, "padding": 10}}}%%
flowchart TB
  classDef fs fill:#ffe9a8,stroke:#d19a00,color:#4a3600,stroke-width:1.5px,font-size:13px
  classDef step fill:#e3f6ea,stroke:#1f8a4c,color:#0b3d22,stroke-width:1.5px,font-size:13px
  classDef aux fill:#f1f3f5,stroke:#868e96,color:#212529,stroke-width:1.5px,font-size:13px

  FS[("Firestore<br/>print_jobs · kiosk_commands")]:::fs -->|"printing + my kioskId"| JOB["process_job"]:::step
  FS -->|"paid · pending"| PRE["prefetch cache"]:::aux
  PRE -.-> JOB
  JOB --> VAL["validate<br/>sniff type · strict PDF check"]:::step
  VAL --> PREP["prepare<br/>Office to PDF · HEIC · page ranges<br/>N-up · merge"]:::step
  PREP --> CUPS["print through CUPS<br/>Brother B&W · Epson colour"]:::step
  CUPS --> VER["verify sheets<br/>lpstat · PJL page counter"]:::step
  VER -->|"progress · completed / failed"| FS
  HB["heartbeat<br/>status · Wi-Fi · supplies"]:::aux --> FS
  WD["watchdog<br/>auto-heal · USB reset"]:::aux -.-> CUPS
  CMD["remote commands<br/>restart · clean · reset"]:::aux --> JOB
```

- **Remote commands** use the same pull model: an admin writes `kiosk_commands/{kioskId}`, the Pi waits until the printer is idle, runs the command and reports back (`pending → waiting_idle → … → done | failed | expired`).
- The listener **refuses to start** unless `KIOSK_ID` is one of the known machines, and it rejects printer queues that belong to a different machine model, so a mis-configured Pi fails loudly instead of printing on the wrong hardware.
- A failure is reported to the API, which refunds — the Pi never decides pricing or refunds.

### Edge Guardian

A read-only diagnosis agent that sits beside the print listener and **can never be required for printing to work**. It probes link, IP, route, DNS, TLS, CUPS, the listener unit, disk, memory and temperature, then classifies *root cause versus cascade* (lowest failed layer wins) and reports a compact snapshot.

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "actorMargin": 20, "width": 104, "height": 40, "messageMargin": 24, "boxMargin": 6, "noteMargin": 6, "actorFontSize": 14, "messageFontSize": 13, "noteFontSize": 13}}}%%
sequenceDiagram
  autonumber
  participant G as Guardian (Pi)
  participant A as Cloud API
  participant D as Firestore
  participant U as Admin UI

  G->>G: Read-only probes,<br/>classify, snapshot
  G->>A: POST /kiosk/guardian/health<br/>(HMAC-signed)
  A->>A: Rate-limit,<br/>verify signature
  A->>D: Transaction: ACTIVE?<br/>key ok? replay?
  D-->>A: accepted / duplicate /<br/>rejected
  U->>A: GET /admin/guardian/health
  A-->>U: Latest verified<br/>snapshots
```

Keys are derived per kiosk from one master secret (the master lives only in Secret Manager and never reaches a kiosk), requests carry stream / boot / sequence / timestamp for **replay protection**, and kiosks can be revoked or key-rotated without touching the print path. *Status: the agent and the ingestion backend are implemented and unit-tested; rollout to the real machines is the next step.*

### Data model

```mermaid
%%{init: {"er": {"minEntityWidth": 80, "minEntityHeight": 40, "entityPadding": 8, "fontSize": 12}}}%%
erDiagram
  USERS ||--o{ ORDERS : places
  ORDERS ||--o{ PRINT_JOBS : groups
  ORDERS ||--o| PAYMENT_TRANSACTIONS : "paid by"
  ORDERS ||--o{ REFUNDS : "may have"
  MACHINES ||--o{ PRINT_JOBS : prints
  USERS {
    string uid PK
    map mimo_coins
  }
  ORDERS {
    string orderId PK
    number amount
    string status
    string refundStatus
  }
  PRINT_JOBS {
    string id PK
    string status
    string printCode
    string kioskId FK
    map printOptions
    int sheetsCompleted
  }
  MACHINES {
    string kioskId PK
    string status
  }
  PAYMENT_TRANSACTIONS {
    string orderId FK
    string status
  }
  REFUNDS {
    string orderId FK
    number amount
  }
```

<details>
<summary><b>All Firestore collections, by domain</b></summary>

<br>

| Domain | Collections |
|---|---|
| Customers | `users` (incl. `mimo_coins`), `login_events` |
| Printing | `print_jobs`, `print_code_claims`, `scanner_sessions`, `kiosk_commands` |
| Money | `orders`, `payment_transactions`, `refunds`, `refund_requests`, `coupons`, `cashfree_settlements`, `expense_ledger`, `financial_audit_logs`, `webhook_events` |
| Machines | `machines`, `machine_templates`, `locations`, `campuses`, `system_status`, `hardware`, `printer_maintenance`, `printer_usage`, `maintenance_tickets`, `kiosk_screensavers` |
| Edge Guardian | `guardian_kiosks`, `guardian_health_latest` |
| Messaging | `whatsapp_sessions`, `whatsapp_msg_ids`, `telegram_chats`, `email_notifications` |
| Platform | `mimo_settings` (pricing · outages · screensaver), `rate_limits`, `activity_log`, `customer_website_incidents` |
| Staff | `marketing_team`, `marketing_tasks`, `role_profiles`, `team_chat` |

</details>

<details>
<summary><b>The 9 triggers</b></summary>

<br>

| Function | Fires on | Does |
|---|---|---|
| `autoRefundJob` | `print_jobs` → `failed` | Refunds the whole order through Cashfree |
| `autoCleanupStorageJob` | `print_jobs` → `completed` | Deletes the uploaded files |
| `sendFailureNotification` | `print_jobs` → `failed` | Alert e-mail |
| `colourPaperUsageNotification` | `print_jobs` → `completed` | Colour paper usage e-mail |
| `printerHardwareNotification` | `hardware/printers` updated | E-mail when a printer reports a problem |
| `scheduledPrintTimeoutSweep` | every 2 minutes | Fails jobs stuck in `printing` (which triggers the refund) |
| `scheduledWhatsappFlowWorkerSweep` | every 2 minutes | Runs queued WhatsApp Flow document jobs with lease-based idempotency |
| `scheduledFileRetentionCleanup` | hourly | Removes files older than 24 hours |
| `scheduledOrphanStorageCleanup` | hourly | Finds uploads that never became a job and deletes them 24 h after upload (dry run unless enabled) |

</details>

<br>

<a id="features"></a>

## 🚀 Features

<table>
  <tr>
    <td width="50%" valign="top">

**🎓 For students** &nbsp;<sub>web app · Telegram · WhatsApp</sub>

- Sign in with e-mail or Google — or continue as a guest
- Upload PDF, Word, PowerPoint, Excel, photos and text; Office files become PDFs server-side
- **Scan paper in the browser** (OpenCV auto-capture → A4 PDF), write a note in the built-in text editor, or order graph paper and blank A4
- Colour or B&W · one or both sides · copies · portrait or landscape · page ranges per file · multi-photo layouts
- Live price with coupons and **MIMO coins** (1 coin = ₹0.50)
- *Find a kiosk*: live availability, distance from you, walking directions, outage banners
- Order from **WhatsApp** (Flows) or the **Telegram** bot and Mini App

</td>
    <td width="50%" valign="top">

**📟 At the kiosk** &nbsp;<sub>React 19 touch UI in a locked-down Android shell</sub>

- Keypad code entry, live print progress that never goes backwards, a clear summary screen
- Three skins — MIMO 1.0, 2.0 (white lily) and 3.0 — plus remotely switchable festive themes
- Idle screensaver and admin-managed ads
- Error and maintenance screens that always count back to home
- Survives reloads: an in-flight print is resumed on screen
- Silent auto-updates through `version.json`; outage banners polled every 30 s
- Admin "refresh all machines" only fires while a kiosk is idle

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

**🍓 On the Raspberry Pi** &nbsp;<sub>Python listener + CUPS</sub>

- Watches Firestore for jobs assigned to *its* kiosk — nothing ever connects to the Pi
- Strict input validation; Office and HEIC conversion; page-range slicing; N-up imposition; PDF merging
- Prints through CUPS and **verifies sheets** against the printer's own page counter (PJL / `lpstat`)
- Detects paper-out, tracks toner and drum levels, auto-heals CUPS queues, resets the USB link
- Prefetches paid jobs into an edge cache so printing doesn't wait on a download
- Heartbeat with Wi-Fi quality; remote restart, colour-head cleaning and toner / drum reset commands

</td>
    <td width="50%" valign="top">

**🧑‍💼 For staff** &nbsp;<sub>Admin · Finance · Marketing portals</sub>

- Live, date-ranged dashboards: revenue, net, pages, success rate, peak hours, demand heatmap
- Kiosk network: heartbeat, paper and toner, queue, restock, remote commands, outage controls
- Incident inbox: offline machines, low supplies, failed prints, refund requests
- Finance: transactions, single and bulk refunds, pricing and coupons, wallet, settlement reconciliation, expense ledger, audit log
- Content: ads, screensavers, kiosk themes, machine directory
- **Edge Guardian** page with verified kiosk health and a customer-website probe
- Team workspace: marketing tasks, staff profiles, chat

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

**💳 Payments and money**

- Prices are computed **server-side** from an admin-editable settings document — never trusted from the client
- Cashfree checkout (UPI, cards, net banking) with server-to-server verification and a signed, idempotent webhook
- Coupons, MIMO coins, and free orders that skip the gateway entirely
- **Automatic refunds** when a print fails or times out — one refund per order
- Settlement sync and reconciliation for finance

</td>
    <td width="50%" valign="top">

**🛡️ Reliability and operations**

- A scheduler fails and refunds jobs stuck in `printing`
- Hourly retention and orphan-file cleanup; files removed after completion
- Firestore-backed rate limiters that **fail open**, so a database hiccup can't lock every kiosk
- CI security gate blocks deploys with missing or weak secrets; a secret scanner runs on every push
- The local dev server refuses to touch production data without an explicit opt-in

</td>
  </tr>
</table>

<br>

<a id="tech-stack"></a>

## 🧱 Tech stack

| Layer | Technology |
|---|---|
| **Backend** | Node.js 22 · Express 5 · Firebase Functions v2 · Firestore · Cloud Storage · Secret Manager |
| **Payments and messaging** | Cashfree (UPI, cards, refunds, settlements) · WhatsApp Cloud API and Flows · Telegram Bot API and Mini App · Gmail (Nodemailer) · Google Sheets (finance import) |
| **Customer web app** | React 18 · Vite 6 · TypeScript · Tailwind CSS 4 · Radix UI · MUI · React Router 7 · Axios · Firebase Web SDK · OpenCV.js · Google Sign-In |
| **Staff portals** | React 18 · Vite 6 · Tailwind CSS 4 · Recharts · lucide-react |
| **Kiosk UI** | React 19 · Vite 8 · TypeScript · Tailwind CSS 4 · Motion · Phosphor icons · model-viewer |
| **Kiosk shell** | Kotlin · Android WebView · Lock Task / Device Owner |
| **Edge** | Python 3.11 · firebase-admin · CUPS · Pillow (+ HEIF) · systemd · Tailscale |
| **Documents** | LibreOffice on Cloud Run (Node 20) · pdf-lib · pdfkit |
| **CI/CD and hosting** | GitHub Actions · Vercel · Firebase CLI · Cloud Build · Cloud Run |
| **Quality** | `node:test` + c8 coverage gates · Firestore-emulator tests · Python `unittest` · secret scanner |

<br>

<a id="repository-structure"></a>

## 🗂️ Repository structure

```text
Printosk/
├── functions/                      Serverless backend: Express 5 on Firebase Functions v2 + 9 triggers
│   ├── index.js                      exports `api` and the triggers (names are deployment contracts)
│   ├── src/
│   │   ├── routes/ controllers/ services/ middleware/ validators/
│   │   ├── triggers/                 auto-refund · storage cleanup · timeout sweep · alerts
│   │   ├── whatsapp-flow/            Meta Flows data exchange: encryption, idempotency, durable jobs
│   │   ├── document-scanner/         scan sessions → A4 PDF
│   │   └── guardian/                 signed health ingestion: HKDF, HMAC, replay protection
│   └── __tests__/                    90+ node:test files, incl. emulator and integration tests
├── mimo-website/                   Customer web app, marketing site (landing, blog, legal), Telegram Mini App
│   └── mimo-admin-dashboard/         Admin, Finance and Marketing portals, built into the site
├── mimo-frontend-web-app/
│   └── mimo-frontend/              Kiosk touchscreen UI (React 19): MIMO 1.0 / 2.0 / 3.0 skins
├── LENOVO TABLET APP/              Kotlin Android shell (WebView + Lock Task) and ADB helpers
├── pi_scripts/                     Raspberry Pi print listener (Python, CUPS) with unit tests
├── pi-guardian/                    Edge Guardian: read-only health agent for kiosks
├── converter/                      Office → PDF microservice (LibreOffice on Cloud Run)
├── scripts/                        Pi operations tooling (SSH, deploy, diagnostics) and test fixtures
├── firebase/                       Firestore and Storage rules, indexes
├── docs/                           Architecture notes, schema design, deployment guides
├── architecture.md · design.md     Long-form system architecture and design conventions
├── .github/                        CI/CD workflows, deployment gate, secret scanner (see WORKFLOWS.md)
├── .claude/ · graphify-out/        AI-assistant skills and the generated code knowledge graph
└── firebase.json · .firebaserc     Firebase wiring
```

<br>

<a id="getting-started"></a>

## 🛠️ Getting started

**Prerequisites** — Git · Node.js 22 (20 also builds the front-ends) and npm · *optional:* Firebase CLI (`npm i -g firebase-tools`) and a JDK for the Firestore emulator · Python 3.9+ for the Pi tools.

```bash
git clone https://github.com/snowjug/Printosk.git
cd Printosk
```

| I want to work on… | Run | Opens |
|---|---|---|
| **Backend** (against the Firestore emulator) | `cd functions && npm install && npm run dev:emulator` | http://localhost:3000 |
| **Customer web app** | `cd mimo-website && npm install && npm run dev` | http://localhost:5173 |
| **Staff portals** | `cd mimo-website/mimo-admin-dashboard && npm install && npm run dev` | http://localhost:5174 |
| **Kiosk UI** | `cd mimo-frontend-web-app/mimo-frontend && npm install && npm run dev` | http://localhost:5173/?kioskId=SV-002 (Vite picks the next free port) |

> [!IMPORTANT]
> `npm run dev` in `functions/` **refuses to start** without `FIRESTORE_EMULATOR_HOST`, so a local server can never quietly read or write production data. Use `npm run dev:emulator`; reaching production needs an explicit `ALLOW_PROD=1`.

> [!WARNING]
> The kiosk UI has the production API address compiled in. When testing it locally, never enter a real customer's print code — it would start a real print job.

Create `functions/.env.local` (git-ignored, and never bundled into a deploy):

```env
JWT_SECRET=<a random string of at least 32 characters>
ADMIN_EMAIL=you@example.com
ADMIN_PASSWORD=<a strong local password>

# Optional integrations — features that need them simply stay off when unset
CASHFREE_ENV=sandbox
CASHFREE_APP_ID=<your sandbox app id>
CASHFREE_SECRET_KEY=<your sandbox secret>
```

<details>
<summary><b>Every backend environment variable</b> (names only — values live in Secret Manager)</summary>

<br>

| Variable | Used for |
|---|---|
| `JWT_SECRET` | Signs customer and staff tokens (**required, at least 32 characters**) |
| `ADMIN_EMAIL` · `ADMIN_PASSWORD` | Admin and finance login; login is disabled when unset |
| `FINANCE_EMAIL` · `FINANCE_PASSWORD` | Finance-role login |
| `GOOGLE_CLIENT_ID` | Google sign-in audience |
| `CASHFREE_ENV` · `CASHFREE_APP_ID` · `CASHFREE_SECRET_KEY` | Payments (`production` or `sandbox`) |
| `CONVERTER_SERVICE_URL` · `INTERNAL_CONVERTER_SECRET` | Private Office → PDF converter |
| `INTERNAL_WEBHOOK_SECRET` | Shared secret for the Pi → API failure report |
| `WA_PHONE_NUMBER_ID` · `WA_ACCESS_TOKEN` · `WA_VERIFY_TOKEN` · `WA_APP_SECRET` | WhatsApp Cloud API |
| `FLOW_PRIVATE_KEY_PEM` · `FLOW_APP_SECRET` · `FLOW_ID` | WhatsApp Flows data exchange |
| `TELEGRAM_BOT_TOKEN` | Telegram bot and Mini App |
| `GMAIL_APP_PASSWORD` | Alert e-mails |
| `GUARDIAN_MASTER_KEY` | Edge Guardian per-kiosk key derivation |
| `VITE_API_URL` (dev only) · `VITE_KIOSK_ID` | Front-ends |

</details>

<details>
<summary><b>Running a Raspberry Pi listener</b></summary>

<br>

The listener runs as the `mimo-listener` systemd service on each Pi, with a Firebase service-account key beside it (**never commit it**).

| Variable | Meaning |
|---|---|
| `KIOSK_ID` | `CV-001`, `SV-002` or `SV-003` — the listener refuses to start with anything else |
| `BW_PRINTER_NAME` · `COLOR_PRINTER_NAME` | CUPS queue names (sensible per-machine defaults exist) |
| `IS_MONOCHROME_ONLY` | `true` on the B&W-only machine |
| `BACKEND_URL` · `INTERNAL_WEBHOOK_SECRET` | API base URL and the shared secret for failure reports |

Remote operations tooling lives in `scripts/pi-ops/` and reads hosts and credentials from environment variables only.

</details>

<details>
<summary><b>Try the Edge Guardian offline</b> (no kiosk, no network, no credentials)</summary>

<br>

```bash
cd pi-guardian
python -m guardian --config tests/fixtures/config_test.json --scenario tests/fixtures/scenarios/healthy.json --once --pretty
```

</details>

### Testing

```bash
(cd functions && npm test)                       # node:test suites (88 test files)
(cd functions && npm run test:coverage)          # per-file coverage gates for money, refunds, print codes, analytics
(cd functions && npm run test:emulator)          # Firestore-emulator tests (needs Firebase CLI + JDK)
node --test .github/scripts/__tests__/*.test.js  # deployment gate and secret scanner
(cd pi-guardian && python -m unittest discover -s tests -t .)
python scripts/pi-ops/tests/test_pi_ops.py       # Pi tooling, offline
(cd mimo-website && npm run build)               # customer site + staff portals
(cd mimo-frontend-web-app/mimo-frontend && npm run build)   # kiosk UI type-check + build
```

<br>

<a id="deployment"></a>

## 📦 Deployment

Pushes are checked by `ci.yml` (only the folders a change touches); `main` deploys the parts that changed.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 24, "rankSpacing": 38, "padding": 10}}}%%
flowchart LR
  classDef a fill:#e7f0ff,stroke:#2f5bb7,color:#0b2a66,stroke-width:1.5px,font-size:13px
  classDef b fill:#fff1e5,stroke:#b25a1e,color:#4a2305,stroke-width:1.5px,font-size:13px
  classDef c fill:#e3f6ea,stroke:#1f8a4c,color:#0b3d22,stroke-width:1.5px,font-size:13px

  PUSH(["push or pull request"]):::a --> CI["ci.yml<br/>changed-folder checks<br/>lint · secret scan"]:::a
  PUSH -->|"main · functions/**"| DF["deploy-functions<br/>tests · env · security gate<br/>deploy · smoke test"]:::b
  PUSH -->|"main · converter/**"| DC["deploy-converter<br/>Cloud Build · Cloud Run<br/>private health check"]:::b
  PUSH -->|"any push"| VC["Vercel<br/>web apps · kiosk UI"]:::b
  VC --> PS["post-deploy-smoke<br/>checks public sites"]:::c
```

| Part | Where | How |
|---|---|---|
| **API** (`api`) | Firebase Functions v2, `us-central1` | `deploy-functions.yml` on pushes to `main` touching `functions/**`: tests → environment built from the live function → **security gate** → deploy → smoke test. Rollback = re-run the workflow with an older `ref`. |
| **Triggers** | Firebase Functions (`us-central1`, plus `asia-south1` for the e-mail triggers) | Same workflow, when trigger code changes (or on demand) |
| **Firestore and Storage rules** | Firebase | The workflow's `rules` job |
| **Customer site and staff portals** | Vercel → `printmimo.tech` | Vercel's Git integration; `vercel.json` routes the staff paths (`/admin`, `/finance`, `/marketing`, …) to the staff bundle, `/tg` to the Telegram Mini App and everything else to the SPA |
| **Kiosk UI** | Vercel (separate deployments for the kiosks) | Vercel's Git integration; tablets load the deployment URL |
| **Converter** | Cloud Run, private | `deploy-converter.yml`; the health check must see **401/403** from the public URL — it must stay private |
| **Raspberry Pis and tablets** | On site | Manual: SSH tooling in `scripts/pi-ops/`, ADB for the Android shell |

> [!NOTE]
> **Deployment names are contracts.** Exported function names, URLs, folder names and environment-variable names are wired into dashboards outside this repository (Vercel, Firebase, Cloud Run). Treat them as public API.

<br>

<a id="security"></a>

## 🔐 Security

| Area | What protects it |
|---|---|
| **Print codes** | Allocated atomically (`crypto.randomInt` plus claim documents), unique among active jobs, valid for 24 h. Failed lookups are counted per client by a Firestore-backed limiter (5 per minute, 20 per hour). |
| **Sessions and roles** | JWTs with sliding renewal for customers, plus separate middleware and tokens for the customer, admin, finance and marketing roles. The admin API rejects browsers calling from other origins. |
| **Payments** | Prices computed server-side. The Cashfree webhook is verified by HMAC over the raw body and processed idempotently; one refund per order through an atomic claim. |
| **Webhooks and bots** | Meta `X-Hub-Signature-256`, Telegram secret-token header, and RSA/AES-encrypted, signed WhatsApp Flows exchanges. |
| **Secrets** | Bound from Secret Manager at runtime. The deploy gate blocks missing, default or weak values, and a scanner fails any push that adds a secret-looking line. |
| **Edge** | Edge Guardian telemetry is HMAC-signed with per-kiosk HKDF keys, replay-protected, revocable and rotation-ready. The converter is private behind IAM plus a shared secret. |
| **Data** | Firestore rules are default-deny and customers can only read their own documents. Uploads are deleted after printing, with hourly retention sweeps as a backstop. |
| **Dev safety** | The local server refuses to run against production without an explicit opt-in, and a production write-blocker exists for read-only checks. |

<br>

<a id="roadmap"></a>

## 🧭 Roadmap

- [x] Self-service ordering from the web, WhatsApp and Telegram with UPI payments
- [x] Three live kiosks with remote operations and live staff dashboards
- [x] Automatic refunds, print-timeout sweeps and retention cleanup
- [x] Edge Guardian backend: signed ingestion, replay protection, key rotation
- [ ] Roll Edge Guardian out to the real kiosks, one machine at a time
- [ ] Per-user staff accounts with fine-grained permissions
- [ ] BigQuery export for long-term analytics
- [ ] More campuses — *"Guess the next MIMO"*
- [ ] Beyond printing: more everyday campus services

## 🤝 Contributing

Work on a branch, run the tests for the area you touched, and open a pull request. A merge to `main` that touches `functions/**` **deploys the API**, so never push to `main` directly. Keep secrets out of git — `.env` files and service-account keys are ignored on purpose.

<br>

<div align="center">

**Printing, finally fixed.**

<sub>Built by students, for students · Bengaluru</sub>

<br>

<a href="#readme-top">⬆&nbsp;Back to top</a>

</div>
