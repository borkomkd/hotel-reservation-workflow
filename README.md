# 🏨 Hotel Group Reservation Approval Workflow

> A fully documented, automation-ready group reservation approval system for hotels — built with Make (formerly Integromat), Google Forms, Gmail, and Google Sheets.

---

## What this is

This repository contains everything needed to understand, implement, and operate a structured group reservation approval workflow for a hotel reservations department. It covers the full lifecycle of a group booking request — from the moment a guest or travel agent submits a form, through automated routing and multi-tier approval, to a confirmed booking email sent from the hotel's reservations inbox.

The system was designed to replace an informal, email-based process that had no routing logic, no audit trail, no SLA enforcement, and no rejection path. Every gap was identified, documented, and fixed before the automation was built.

---

## Repository structure

```
hotel-group-reservation-workflow/
│
├── README.md                                        ← you are here
│
├── docs/
│   ├── SOP_Group_Reservation_Approval.docx          ← full SOP (v1.1, audit-ready)
│   └── SOP_Audit_Report.html                        ← 13-issue audit of the SOP
│
├── make/
│   ├── scenario1_intake_routing.md                  ← Make prompt: Scenario 1
│   ├── scenario2_approval_decisions.md              ← Make prompt: Scenario 2
│   ├── make_blueprint.html                          ← visual module reference
│   ├── blueprint_scenario1.json                     ← exportable Make blueprint (add after build)
│   └── blueprint_scenario2.json                     ← exportable Make blueprint (add after build)
│
├── sheets/
│   └── Hotel_Group_Reservations_Master_Log.xlsx     ← Google Sheets master log + config
│
└── diagrams/
    └── workflow_diagrams.html                       ← full workflow visual (all branches)
```

---

## How the system works

### Input
Guests or travel agents submit a structured booking request through one of two channels:

- **Google Forms** — linked directly to Make via the Watch Responses module
- **Webhook / Typeform** — external booking widget or agency portal posts a JSON payload to Make

Both channels produce identical structured data. The key field is **Number of Guests** — a numeric value that drives all routing logic downstream.

### Routing
Make reads the guest count and routes the request to one of five approval branches automatically. No human intervention is required at the routing step.

| Branch | Guest Count | Approver | Max Discount | Supporting Roles |
|--------|-------------|----------|-------------|-----------------|
| A | 1–5 | Reservation Clerk | 5% | None |
| B | 6–10 | Chief of Reservations | 10% | None |
| C | 11–30 | Chief of Reservations | 20% | Housekeeping Chief ✓ + Bar & Restaurant Manager ✓ |
| D | 31–50 | Assistant Hotel Manager | 25% | Housekeeping, Bar & Restaurant, Travel Agent (notified) |
| E | 51+ | General Manager | 30% | Escalates to Asst. Manager after 24hrs if no response |

### Approval
Each approver receives an email with the full booking brief and three action buttons embedded as Make webhook links:

- **Approve** → redirects to a discount entry form → triggers confirmation flow
- **Reject** → redirects to a reason code form → triggers decline email with optional alternative dates
- **Request Info** → redirects to a question form → sends guest a 48-hour reply window → auto-closes if no reply

### Confirmation
All approved bookings converge at a single confirmation step. Make auto-fills a standard email template with all booking fields. The Reservation Clerk reviews the draft and releases it. The email is sent from `reservations@hotel.com`. The Google Sheets log is updated to `Confirmed`.

### Audit trail
Every action — submission, routing, approval, rejection, confirmation, SLA breach, escalation — is written to the master Google Sheet by Make. No manual logging required.

---

## SLAs enforced by Make

| Step | SLA | If breached |
|------|-----|-------------|
| Dept. confirmations (Branch C) | 4 business hours | Reminder sent; Chief of Reservations alerted if still no reply |
| Dept. acknowledgements (Branch D) | 4 business hours | Reminder sent; logged as unacknowledged; booking proceeds |
| GM response (Branch E) | 24 hours | Auto-escalated to Assistant Hotel Manager |
| Guest reply to info request | 48 business hours | Request auto-closed with RC-04; decline email sent |
| Confirmation email sent | 2 business hours after approval | Chief of Reservations alerted |
| Decline email sent | 2 business hours after rejection | Chief of Reservations alerted |

---

## Files in this repository

### `docs/SOP_Group_Reservation_Approval.docx`
The Standard Operating Procedure — version 1.1, written for use during audits. Covers purpose and scope, roles and responsibilities, step-by-step procedure with decision rules, SLAs, cover arrangements for absent staff, audit trail requirements, and document control. Approved by the General Manager. Reviewed annually.

Key additions in v1.1:
- **Section 2.2** — Absence Notification Protocol: who updates Make availability, by when, and how the daily 08:00 digest and stale-request alert work
- **Step 3f** — Request More Information sub-process: full lifecycle of an info request from approver click to auto-closure

### `docs/SOP_Audit_Report.html`
A 13-issue audit of the original SOP v1.0, structured across four criteria:
1. Steps with no clear owner
2. Steps that depend on someone remembering to act
3. Information passed informally when it should be recorded
4. What a new team member would not know

Each issue is rated High / Medium / Low with a specific single-sentence fix. Two High-priority operational gaps were resolved in SOP v1.1 before the automation was built.

### `make/scenario1_intake_routing.md`
The exact prompt to paste into Make's AI scenario builder for **Scenario 1: GRP-RES-01 — Group Reservation Intake & Routing**. Covers the trigger (Google Forms or Webhook), variable normalisation, the first Google Sheets log entry, and all five router branches with their email modules, parallel notifications, SLA sleep modules, and escalation paths.

> ⚠️ Build Scenario 2 before Scenario 1. Scenario 1 reads webhook URLs from the Config tab that Scenario 2 generates.

### `make/scenario2_approval_decisions.md`
The exact prompt for **Scenario 2: GRP-RES-02 — Group Reservation Approval Decisions**. Covers all four webhook endpoints (approve, reject, info, dept-response), the approver redirect forms, Google Sheets row updates, confirmation draft creation, decline email logic with RC-01/RC-02 alternative date lookup, the Request Info 48-hour loop, and department ACK logging.

### `make/make_blueprint.html`
A visual reference guide showing every module in the full scenario, colour-coded by type (trigger, router, action, notification, logger, terminal), with field mapping tables for every key module and six implementation tips. Open in any browser — no dependencies.

### `make/blueprint_scenario1.json` and `make/blueprint_scenario2.json`
Make Blueprint JSON exports. After building and testing both scenarios in Make, export them via Scenario → More → Export Blueprint and commit the JSON files here. Anyone with a Make account can import these directly to get a working copy of the scenarios with their own connections.

> These files are empty placeholders until you complete the Make build and export.

### `sheets/Hotel_Group_Reservations_Master_Log.xlsx`
The master Google Sheet file with three tabs:

**Bookings** — the live operational log. One row per reservation request. Columns cover guest data, workflow status, approval decision, timestamps, department confirmations and acknowledgements, and the info request lifecycle. Dropdowns pre-configured on Status, Decision, Reason Code, and Approval Branch columns. Five sample rows included across all five branches.

**Config** — the single reference tab that Scenario 1 reads in its Set Variables step. Contains role email addresses, webhook URLs (placeholder — fill after building Scenario 2), Google Sheet settings, SLA values in hours, discount ceilings per branch, form URLs, and hotel policy hardcodes. Updating a value here updates the entire automation — no Make scenario editing required.

**Availability** — optional tab used by Scenario 2 when a booking is rejected with RC-01 (fully booked) or RC-02 (dates unavailable). Make searches this tab for open date ranges to include as alternatives in the decline email.

### `diagrams/workflow_diagrams.html`
Interactive workflow diagrams covering the full end-to-end flow, the five approval branches in detail, and each gap-fix implemented during the audit phase. Open in any browser.

---

## Build order — follow this exactly

```
Step 1 — Prepare
  □ Create Google Form with required fields (Number of Guests must be numeric)
  □ Upload Hotel_Group_Reservations_Master_Log.xlsx to Google Drive
  □ Connect Gmail account to Make (Connections → Google)
  □ Connect Google Sheets account to Make (same Google account)

Step 2 — Build Scenario 2 first (GRP-RES-02)
  □ Paste make/scenario2_approval_decisions.md into Make AI builder
  □ Copy the 5 webhook URLs Make generates
  □ Paste them into the red cells in the Config tab (Webhook URLs section)

Step 3 — Build Scenario 1 (GRP-RES-01)
  □ Paste make/scenario1_intake_routing.md into Make AI builder
  □ Connect Google Forms or Webhook trigger
  □ Connect Google Sheets to the Master Log file
  □ Verify Set Variables module reads from Config tab correctly

Step 4 — Test each branch
  □ Submit test form: guestCount = 3  → verify Branch A end-to-end
  □ Submit test form: guestCount = 8  → verify Branch B end-to-end
  □ Submit test form: guestCount = 20 → verify Branch C + dept confirmations
  □ Submit test form: guestCount = 40 → verify Branch D + dept ACKs
  □ Submit test form: guestCount = 60 → verify Branch E + 24hr escalation

Step 5 — Go live
  □ Replace all test email addresses with real staff emails in Config tab
  □ Share the Google Form link on your hotel website or send to travel agents
  □ Activate both scenarios in Make
  □ Confirm the 08:00 daily digest scheduled scenario is running

Step 6 — Commit to GitHub
  □ Export Make blueprints (Scenario → More → Export Blueprint)
  □ Add blueprint JSON files to make/ folder
  □ Commit all files with message: "v1.0 — initial build complete"
```

---

## Roles and approval authority

| Role | Approves | Max Discount | Fallback for |
|------|----------|-------------|--------------|
| Reservation Clerk | 1–5 guests | 5% | — |
| Chief of Reservations | 6–30 guests | 10% / 20% | Clerk (for small groups if absent) |
| Assistant Hotel Manager | 31–50 guests | 25% | Chief of Reservations; GM (for 51+ escalations) |
| General Manager | 51+ guests | 30% | — |
| Housekeeping Chief | Supporting (confirm / notify) | — | Deputy HK Supervisor |
| Bar & Restaurant Manager | Supporting (confirm / notify) | — | Deputy F&B Supervisor |
| Hotel Travel Agent | Supporting (notify only) | — | — |

---

## Rejection reason codes

| Code | Reason | Alternative dates offered? |
|------|--------|---------------------------|
| RC-01 | Fully booked | Yes — if available in Availability tab |
| RC-02 | Dates unavailable | Yes — if available in Availability tab |
| RC-03 | Discount request exceeds authority | No |
| RC-04 | Incomplete information | No — guest invited to resubmit |
| RC-05 | Other (free text required) | No |

---

## Technology stack

| Component | Tool |
|-----------|------|
| Automation platform | [Make (Integromat)](https://make.com) |
| Form trigger (option A) | Google Forms |
| Form trigger (option B) | Typeform + Make Webhook |
| Email | Gmail / Google Workspace |
| Data log | Google Sheets |
| SOP document | Microsoft Word (.docx) |
| Audit report | HTML |
| Diagrams | SVG / HTML (no dependencies) |
| Spreadsheet | Microsoft Excel (.xlsx) — uploaded to Google Drive |

---

## Document versions

| Document | Version | Date | Summary |
|----------|---------|------|---------|
| SOP — Group Reservation Approval | v1.0 | 30 May 2026 | Initial version — 6 gap resolutions |
| SOP — Group Reservation Approval | v1.1 | 30 May 2026 | Added §2.2 Absence Protocol + Step 3f Request Info |
| SOP Audit Report | v1.0 | 30 May 2026 | 13 issues identified — 4 High, 6 Medium, 3 Low |
| Master Log Spreadsheet | v1.0 | 30 May 2026 | Initial build — 3 tabs, 5 sample rows, Config populated |
| Make Blueprint | — | pending | Export after Make build is complete and tested |

---

## Limitations and known gaps (remaining from audit)

The following issues were identified in the SOP audit but not yet resolved. They are documented in `docs/SOP_Audit_Report.html` and are planned for SOP v1.2:

- **A3** — SLA breach notification path for confirmation / decline emails needs fuller definition
- **C2** — Raw email redirect from staff to guests is not yet logged automatically
- **C3** — Notes column correction format is not yet enforced
- **D1** — Room availability check process (which PMS system, how to navigate) not yet documented
- **D2** — Total rate calculation formula and deposit deadline policy not yet added to SOP
- **D3** — Glossary for non-technical staff not yet written

---

## Contributing

If you adapt this workflow for your property:

1. Fork the repository
2. Update the Config tab with your real values
3. Update the SOP with your hotel name, cancellation policy, and any different discount authorities
4. Submit a pull request with a note on what you changed and why

If you find a gap or a Make module that has changed since this was written, open an issue.

---

## Licence

This workflow, documentation, and all associated files are shared for educational and operational use. You are free to adapt them for your own hotel or hospitality operation. Attribution appreciated but not required.

---

*Built as part of a hotel operations automation project. SOP owner: Chief of Reservations. Technical implementation: Make (Integromat). Last updated: 30 May 2026.*
