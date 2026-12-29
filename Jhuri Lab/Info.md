# Jhuri Lab (Beta)

**Unified Local-First GRC Operations, Audit & VAPT Workspace**
*Developed by **FATIH DYNAMICS***

---

## Overview

**Jhuri Lab** is a unified, browser-based, local-first cybersecurity operations workspace built by **FATIH DYNAMICS**. It brings **Governance, Risk & Compliance (GRC) Operations & Audit** together with **Vulnerability Assessment, Penetration Testing (VAPT) & Security Research** inside a single interface—allowing practitioners, auditors, and researchers to track controls, risks, evidence, engagements, findings, and notes without mandatory cloud dependency.

| Attribute | Details |
| :--- | :--- |
| **Product** | Jhuri Lab |
| **Stage** | Beta |
| **Organization** | FATIH DYNAMICS |
| **Architecture** | Local-first (browser storage with manual backup & export workflows) |
| **Core Domains** | GRC Operations & Audit · VAPT & Research |
| **Theme Support** | Light Mode & Dark Mode |

---

## Core Workspaces

### 1. Home — Workspace Hub

The central landing view providing a quick operational snapshot across both primary workspaces:

- **Workspace Switcher (`GRC · Audit` | `VAPT`):** Toggle cleanly between the GRC and VAPT summary cards.
- **Built-in Session Timer:** Track active audit or testing sessions directly from the header (`00:00` with start/pause controls).
- **GRC Operations & Audit Summary Card:**
  - Operating controls progress bar (`{operating} / {total}`) with top-right readiness pill (`{pct}% operating` or `No controls yet`).
  - Status breakdown legend: **Operating**, **With issues**, **Not started**.
  - At-a-glance stat tiles: **Active frameworks**, **Open risks**, **Audit findings & NCs**.
  - Direct navigation button: **Open GRC Operations →**.
- **VAPT & Research Summary Card:**
  - Active engagement badge and **Findings remediated** progress bar (`{resolved} / {total}`).
  - Severity breakdown legend: **Critical**, **High**, **Medium**, **Low**.
  - At-a-glance stat tiles: **Active engagements**, **Overdue remediation**, **Research notes**.
  - Direct navigation button: **Open VAPT & Research →**.
- **Recent Activity Table:** Unified log tracking recent workspace updates with columns for **Item**, **Module**, **Status**, and **Updated**.

---

### 2. GRC Operations & Audit

A structured workspace for managing governance, risk, compliance testing, and audit readiness.

#### GRC Dashboard Highlights
- Prominent **Audit Pack Export** action for packaging audit deliverables.
- Four matched KPI summary cards:
  - **Open Risks** (linked visually to *Risk Register*)
  - **Controls / Items** (linked visually to *Controls & Testing*)
  - **Evidence Items** (linked visually to *Evidence Lifecycle*)
  - **Open POA&M** (linked visually to *Corrective Actions*)

#### GRC Modules

| Module | Purpose |
| :--- | :--- |
| **Dashboard** | Executive overview, key KPI counts, and Audit Pack Export |
| **Risk Register** | Record, track, and monitor organizational risks |
| **Controls & Testing** | Manage control inventory and track operational testing status |
| **SoA & Testing Matrix** | Statement of Applicability and testing alignment matrix |
| **Audits** | Plan and manage internal or external audit activities |
| **Audit Findings & NC** | Log audit findings and non-conformities |
| **Policies** | Maintain governance and security policy records |
| **Evidence Lifecycle** | Collect, organize, and track supporting audit evidence |
| **Assets** | Maintain asset inventory records relevant to security & compliance |
| **Vendors** | Track third-party vendors and associated oversight items |
| **Incidents** | Document and manage security incidents |
| **Corrective Actions** | Track remediation actions and Plan of Action & Milestones (POA&M) |

---

### 3. VAPT & Research

A dedicated workspace for offensive security engagements and ongoing research tracking:

- Engagement status overview and **Active engagements** count
- Remediation progress tracking (**Findings remediated**)
- Severity classification across **Critical**, **High**, **Medium**, and **Low**
- **Overdue remediation** visibility to surface lagging fixes
- Integrated **Research notes** tracking for technical observations and testing notes

---

## Reference & Supporting Modules

Accessible directly from the left navigation sidebar across the entire workspace:

- **Explore Features** — Feature discovery and overview hub
- **Guides & Playbooks** — Operational references and workflow guidance
- **Workflow Guide** — Step-by-step usage flow across modules
- **Standards & Frameworks** — Reference library for compliance standards and frameworks
- **Regulatory Sources** — Curated regulatory source entries (with live entry counter)
- **Sticky Notes** — Quick persistent scratchpad notes inside the workspace
- **About & Privacy** — Product information and local-first privacy details

---

## Platform Utilities & Navigation

- **Global Search (`Ctrl+K`):** Search across workspace items, findings, controls, CVEs, and notes from one unified bar.
- **Quick Add (`+ Quick Add`):** Fast entry shortcut to add new workspace records without digging through nested menus.
- **Profile & Breadcrumb Header:** Displays the active workspace profile (e.g., `Default`) alongside current page context and user initials avatar.
- **Status Bar Indicators:**
  - **Saved locally** pill confirming local-first persistence
  - **Backup due** reminder pill (amber) when a backup is recommended
  - **PC Sync** connection indicator (e.g., `Not linked`)
  - **Lock status** indicator (padlock toggle, e.g., `Off`)

---

## Local-First Data Safety & Backup Policy

Because Jhuri Lab stores workspace data locally in the browser, data protection relies on proactive, non-intrusive backup visibility:

- **Live Backup Tracking:** Records the timestamp of the last backup/export and tracks the number of meaningful data changes made since that backup.
- **Hover Tooltip Visibility:** Hovering the `Saved locally` indicator reveals last backup timing and pending change counts.
- **Smart `Backup due` Reminder:** A separate amber pill appears next to `Saved locally` when any of the following conditions are met:
  1. **3+ days (72 hours)** have elapsed since the last backup, **OR**
  2. **10+ changes** have been made since the last backup, **OR**
  3. **No backup exists yet** and the workspace contains user data.
- **Backup & Export Flows:** Supports full bundle backups, encrypted backups, profile JSON exports, and Audit Pack exports.

---

## UI & Experience Principles

- **Consistent Iconography:** Shared icon language between sidebar navigation items and corresponding dashboard/summary cards.
- **Cross-Display Readability:** Clean spacing, `tabular-nums` alignment on counters, and balanced typography optimized for both high-DPI laptops and standard PC monitors.
- **Fluid Stat Tiles:** Summary tiles are structured to accommodate large numeric counts gracefully without clipping labels.
- **Theme Parity:** Native Light and Dark mode styling using shared semantic design tokens.

---

## Roadmap & Future Direction

- **Docker / Self-Hosted Enterprise Edition:** Planning a containerized enterprise deployment path alongside the local-first Beta.
- **Enhanced Onboarding & Empty States:** Guided action prompts inside empty modules (e.g., risks, audits, evidence, findings, and recent activity).
- **Broader Cross-Browser Export Validation:** Ongoing export testing and reliability verification across Chromium, Firefox, and Safari.
- **Accessibility & Keyboard Polish:** Continued refinement of modal focus management, keyboard navigation, and Dark Mode contrast auditing.

---

## Credits

Designed and developed by **FATIH DYNAMICS**.
*For local-first privacy details and product status, see the **About & Privacy** section inside Jhuri Lab.*
