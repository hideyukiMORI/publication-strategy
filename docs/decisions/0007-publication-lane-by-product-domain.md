# Decision 0007: Publication Lane by Product Domain

Date: 2026-06-11

## Status

Accepted

## Context

When the 2026 publication schedule was drafted (May 2026), the portfolio presented
three **runtime** weapons (NeNe, NENE2, nene2-python) and a planned English lane
of weekly DEV articles for framework ports and MCP tooling.

By June 2026 the public portfolio had grown to **29 repositories**, including
shipped Japan SMB products (Invoice, Vault, Clear, Profile, Suite) and platform
products (Records, Corpus, Concierge). The profile README and pin set now lead
with **products**, not runtimes alone.

Maintainer clarification on **NeNe Invoice**:

- Primary audience is **Japan domestic SMB** (finance/ops staff, not global developers).
- **ja + en UI** supports non-Japanese operators **doing business inside Japan**
  under Japanese invoice/tax rules — not internationalization for a global market.
- Qualified-invoice PDF statutory content stays **Japanese** (ADR 0005 in `nene-invoice`).
- A Japanese LP brief exists; Invoice is the most publication-ready Japan-domain product.

Articles must route to the channel that matches **product domain**, not the mere
presence of an English locale catalog.

## Decision

### Lane routing (binding)

| Domain class | Products | Publication channels | Article language |
| --- | --- | --- | --- |
| **Japan-domain** | `nene-invoice`, `nene-vault`, `nene-clear`, `nene-profile`, `nene-field`, `nene-deal` | **Zenn, Qiita** (domestic lane only) | Japanese article body |
| **Global-domain** | `NENE2`, `nene2-python`, `nene2-node`, `nene2-js`, `nene-mcp`, `NeNe` (English story) | **DEV Community** first; Reddit/HN last | English article body |
| **Global platform** | `nene-records`, `nene-corpus`, `nene-concierge` | DEV (primary); optional Japan follow-up if a domestic angle exists | English first for DEV |
| **Hub / internal** | `hideyukiMORI`, `publication-strategy`, `nene-suite` | Profile README; strategy logs | English in strategy repo |

### Rules

1. **Do not lead DEV with Japan-domain products** (Invoice, Vault, Clear, Profile, Field).
   Japanese tax, qualified invoice, or 電子帳簿保存法 explainers belong on Zenn/Qiita.
2. **English UI locale ≠ English channel.** Invoice `en` is for in-Japan operators; cite it
   in Japanese articles as a feature for foreign founders/staff in Japan — not as a reason
   to publish on DEV.
3. **One article = one product** (unchanged). Profile README covers the full catalog;
   articles drive to **one repo + LP/quick start + release**.
4. **Sibling port articles** (`nene2-js`, `nene2-node`, `nene-mcp` as standalone DEV posts)
   are **deprioritized** while the profile hub documents the ecosystem. Revisit only if
   metrics show a gap after a global product or NENE2 post.
5. **Weapon priority (2026-06-11):** shipped **products** with proof (tests, audit, compliance)
   before runtime port stories; **NENE2** as framework proof article after at least one
   global product post.

### Next domestic article

**NeNe Invoice** — chosen over Vault because Invoice is more complete and has LP assets.
Experiment: **EXP-011** (see `docs/experiments/EXP-011-nene-invoice-japan-lane.md`).

### Deferred (not cancelled)

- **EXP-003** (NENE2 DEV OpenAPI wedge) — defer until after EXP-011 and first global product DEV post.
- **EXP-004–007** (weekly sibling port DEV) — defer; profile README is sufficient for discovery.

## Alternatives Considered

| Alternative | Why not |
| --- | --- |
| EXP-003 NENE2 DEV as immediate next post | Portfolio proof is now product-led; framework wedge alone duplicates profile README |
| nene-invoice on DEV (English) | Audience mismatch; English locale is in-Japan operators, not global DEV readers |
| Vault before Invoice (domestic) | Vault is strong but less publication-ready; Invoice has LP + Phase 1–3 + pentest story |
| Combined “NeNe Family” launch post | Violates one-product-per-article rule; hub already exists on profile README |

## Consequences

- Update `docs/channel-playbook.md`, `docs/positioning-matrix.md`, and
  `docs/schedules/2026-publication-schedule.md` (Amendment 2026-06-11).
- Create product Issue in `nene-invoice` for article asset when drafting starts.
- EXP-002 review (2026-06-24) still applies to NeNe Qiita; EXP-011 metrics tracked separately.

## References

- NeNe Invoice product vision: `nene-invoice` `docs/explanation/product-vision.md`
- NeNe Invoice bilingual scope: `nene-invoice` ADR 0005
- LP brief: `nene-invoice` `docs/marketing/nene-invoice-lp-brief.md`
- Hosted trial domain: [Decision 0006](./0006-hosted-demo-via-nenesuite-domain.md)
- Prior schedule: `docs/schedules/2026-publication-schedule.md`

## Review

2026-08-22 — together with positioning matrix weapon review.
