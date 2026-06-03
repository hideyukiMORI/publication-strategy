# NeNe Family — Suite / LP copy (descriptions only)

Short product blurbs for **NeNe Suite** “NeNe Family” sections and external design tools (e.g. ClaudeDesign).
**Logos and visual spec live elsewhere** (e.g. product `spec.html`); this file is text only.

Japanese LP copy: [`nene-family-suite-copy.ja.md`](./nene-family-suite-copy.ja.md)

Last updated: 2026-06-03

---

## Section intro (optional)

**NeNe Family** is a set of self-hosted NENE2 apps for Japan SMB: front-office content and conversion, plus back-office billing and compliance. Install only what you need; siblings talk over HTTP, not shared databases.

---

## Products

### NeNe Records

| Field | Copy |
| --- | --- |
| **ID** | `nene-records` |
| **Display name** | NeNe Records |
| **Tagline** | Flexible entity platform — typed fields, not WordPress meta chaos. |
| **Short description** | Define entity types and fields in admin, persist through a JSON API, and expose the same contract to SPAs and AI via OpenAPI and MCP. Lighter than a monolithic CMS, built for multi-tenant catalogs and structured content. |
| **Repository** | https://github.com/hideyukiMORI/nene-records |

---

### NeNe Corpus

| Field | Copy |
| --- | --- |
| **ID** | `nene-corpus` |
| **Display name** | NeNe Corpus |
| **Tagline** | Ingest documents. Chat with citations. On your stack. |
| **Short description** | Upload PDFs and CSVs, build a searchable corpus, and answer visitor questions with linked sources — no SaaS data custody. Embed a cited assistant on your site; optional upstream to Records for catalog content. |
| **Repository** | https://github.com/hideyukiMORI/nene-corpus |

---

### NeNe Concierge

| Field | Copy |
| --- | --- |
| **ID** | `nene-concierge` |
| **Display name** | NeNe Concierge |
| **Tagline** | Visual chat scenarios that convert — embed anywhere. |
| **Short description** | Design guided conversation flows in a visual editor, deploy with one script tag, and trigger actions (email, Slack, Chatwork, HTTP) from each step. AI agents can author scenarios via API and MCP while visitors stay on your infrastructure. |
| **Repository** | https://github.com/hideyukiMORI/nene-concierge |

---

### NeNe Deal

| Field | Copy |
| --- | --- |
| **ID** | `nene-deal` |
| **Display name** | NeNe Deal |
| **Tagline** | Ultra-light B2B pipeline — kanban, forecast, handoff to billing. |
| **Short description** | Track deals, stages, and rough monthly forecast without enterprise CRM weight. When a deal is won, push a draft client and quote to NeNe Invoice over HTTP. Pipeline SSOT only — not quotes, tax, reconciliation, or dunning. |
| **Repository** | https://github.com/hideyukiMORI/nene-deal |

---

### NeNe Invoice

| Field | Copy |
| --- | --- |
| **ID** | `nene-invoice` |
| **Display name** | NeNe Invoice |
| **Tagline** | Quote, invoice, and payment tracking for Japan SMB. |
| **Short description** | Self-hosted billing: estimates, qualified invoice (適格請求書) PDFs, payment status, and multi-tenant admin — on shared hosting or Docker. Billing document SSOT; siblings consume it via HTTP, never merged into CMS or reconciliation apps. |
| **Repository** | https://github.com/hideyukiMORI/nene-invoice |

---

### NeNe Profile

| Field | Copy |
| --- | --- |
| **ID** | `nene-profile` |
| **Display name** | NeNe Profile |
| **Tagline** | Any bank CSV → one standard transaction format. |
| **Short description** | Map Japanese bank export columns with presets and operator-defined rules, then export StandardTransaction JSON or CSV for Clear, Excel, or scripts. Normalization only — no invoice matching, dunning, or document archive. |
| **Repository** | https://github.com/hideyukiMORI/nene-profile |

---

### NeNe Clear

| Field | Copy |
| --- | --- |
| **ID** | `nene-clear` |
| **Display name** | NeNe Clear |
| **Tagline** | Match bank deposits to receivables. Log overdue reminders. |
| **Short description** | Self-hosted payment reconciliation and dunning for Japan SMB: import bank data (often via Profile), human-confirmed matching against Invoice receivables, and audited overdue outreach. Does not issue quotes or invoices — pairs with NeNe Invoice over HTTP. |
| **Repository** | https://github.com/hideyukiMORI/nene-clear (private until launch) |
| **Note** | Repo may be private; use copy on public surfaces without implying public availability until launch. |

---

### NeNe Vault

| Field | Copy |
| --- | --- |
| **ID** | `nene-vault` |
| **Display name** | NeNe Vault |
| **Tagline** | Received-document archive for 電子帳簿保存法 — not full accounting. |
| **Short description** | Store, search, and preserve vendor PDFs and images with retention and audit structure — without expense approval workflows or issued-invoice logic. Complements Invoice (outbound billing) and Clear (cash application); separate database. |
| **Repository** | https://github.com/hideyukiMORI/nene-vault |

---

## Plain-text blocks (paste-friendly)

Use as-is for design tools that want one block per product.

**NeNe Records** — Flexible entity platform — typed fields, not WordPress meta chaos. Define entity types in admin, JSON API + OpenAPI + MCP for humans and AI.

**NeNe Corpus** — Ingest documents. Chat with citations. On your stack. PDF/CSV corpus, cited answers, embed widget; optional Records upstream.

**NeNe Concierge** — Visual chat scenarios that convert — embed anywhere. Flow editor, script embed, actions to email/Slack/Chatwork/HTTP; AI can edit scenarios via MCP.

**NeNe Deal** — Ultra-light B2B pipeline — kanban, forecast, handoff to billing. Opportunity SSOT; won deals push draft client/quote to Invoice over HTTP.

**NeNe Invoice** — Quote, invoice, and payment tracking for Japan SMB. 適格請求書 PDFs, payments, multi-tenant; billing SSOT for siblings.

**NeNe Profile** — Any bank CSV → one standard transaction format. Column mapping and export for Clear or spreadsheets; no reconciliation.

**NeNe Clear** — Match bank deposits to receivables. Log overdue reminders. Reconciliation + dunning; pairs with Invoice via HTTP, not a replacement.

**NeNe Vault** — Received-document archive for 電子帳簿保存法 — not full accounting. Vendor PDF archive with search and retention; not issued invoices or bank matching.

---

## Portfolio layering (reference)

| Layer | Products |
| --- | --- |
| Front office | Records, Corpus, Concierge |
| Sales pipeline | Deal → Invoice (handoff) |
| Back office | Profile → Clear → Invoice API; Vault (received docs) |

Strategy detail: [`nene-clear.md`](./nene-clear.md), [`nene-vault.md`](./nene-vault.md), [`nene-profile.md`](./nene-profile.md).
