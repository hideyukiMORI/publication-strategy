# 2026 Publication Schedule

Last updated: 2026-06-11  
Owner: hideyukiMORI · Strategy repo: [publication-strategy](https://github.com/hideyukimori/publication-strategy)

## Amendment 2026-06-11

Portfolio grew from three runtimes to **15+ shipped products**. Publication lanes now follow
[Decision 0007](../decisions/0007-publication-lane-by-product-domain.md):

- **Next domestic article:** **nene-invoice** (EXP-011) — Invoice chosen over Vault (more complete, LP ready).
- **EXP-003–007 deferred** — weekly DEV port cadence replaced by product-led posts; profile README covers ecosystem.
- **EXP-003** (NENE2 DEV) moves to **2026-07-08** after EXP-011 and EXP-012 (Records DEV).
- **nene-invoice v1.0.0** product release — **July 2026** (paired with EXP-011; [nene-invoice #425](https://github.com/hideyukiMORI/nene-invoice/issues/425)).
- **Cadence:** aggressive — article draft/ship within days; no multi-week gaps between domestic post and July release.

## Strategy (locked)

Two lanes, one product per article:

| Lane | Language | Channels | Products |
| --- | --- | --- | --- |
| **Domestic** | Japanese | Zenn, Qiita | NeNe (done); **nene-invoice** (next); Vault/Clear/Profile later |
| **International** | English | DEV Community first; Reddit/HN last | nene-records, NENE2; **not** Invoice/Vault as lead |

**North star:** GitHub recognition (stars, traffic, referrers, inbound Issues).  
**Rule:** Do not mix products in a single first-impression post.  
**CTA pattern:** repo → demo/quick start → release → sibling footer link.

**Field trials in articles:** Do not lead English posts with FT methodology or FT counts.  
**Japan-domain products:** Zenn/Qiita only — English UI is for in-Japan operators, not DEV lead (Decision 0007).  
**Sibling port DEV articles (EXP-004–007):** deferred — profile README covers ecosystem.

## Cadence

| Ritual | When | Action |
| --- | --- | --- |
| **Metrics snapshot** | Every **Wednesday** (JST) | Record stars + GitHub traffic referrers for pinned repos; update active `EXP-*` |
| **Article publish** | **Tuesday 09:00 JST** (Qiita/Zenn) · **Tuesday 14:00 UTC** (DEV) | Prefer Tue; avoid weekend drops |
| **Experiment review** | **2–4 weeks** after each publish | Close or extend `EXP-*`; decide next channel |

## Repos in scope

| Repo | Role | Primary audience |
| --- | --- | --- |
| NeNe | Legacy PHP runtime | Japan (Zenn/Qiita) |
| NENE2 | PHP canonical · OpenAPI author | Global (DEV) |
| nene2-python | Python port | Global (DEV) |
| nene2-node | Node port | Global (DEV) |
| nene2-js | Typed HTTP client | Global (DEV) |
| nene-mcp | stdio MCP bridge | Global (DEV / AI tooling) |
| publication-strategy | Logs & decisions | Internal |
| hideyukiMORI | Profile hub | All |

---

## Timeline

### Wave 0 — Foundation (May 2026)

| Week of | Deliverable | Owner / repo | Status |
| --- | --- | --- | --- |
| May 19 | Profile README (hub, runtimes + ecosystem) | hideyukiMORI | Done (#9) |
| May 19–25 | Qiita draft (NeNe hands-on, Zenn as prereq) | NeNe #178 | Done |
| May 26 | Qiita final pass + EXP-002 baseline stars | NeNe / publication-strategy | Done |
| **May 27 Tue 09:00 JST** | **Publish Qiita** (NeNe) | NeNe | Done → EXP-002 |
| May 26–31 | nene2.dev Phase 0: HTTPS, landing, `/problems/*` | NENE2 or infra Issue | In progress |
| May 27–28 | NENE2 GitHub About: topics, homepage → nene2.dev | NENE2 | Done (2026-06-02) |
| **May 28 Wed** | First weekly metrics snapshot (all pinned repos) | publication-strategy | Done |
| **Jun 2** | Profile README refresh — Japan SMB stack + release tags | hideyukiMORI | Done ([ed2b035](https://github.com/hideyukiMORI/hideyukiMORI/commit/ed2b035)) |
| **Jun 2** | EXP-003 experiment doc + messaging alignment | publication-strategy #21 | Done |

### Wave 1 — Japan PHP lane (May–Jun 2026)

| Target date | Experiment | Channel | Product | Asset focus |
| --- | --- | --- | --- | --- |
| Done | EXP-001 | Zenn | NeNe | Renovation story (#177) |
| **2026-05-27** | **EXP-002** | **Qiita** | **NeNe** | Fixed page + REST hands-on (#178) |
| 2026-06-24 review | EXP-002 close | — | NeNe | 4-week metrics vs EXP-001 |

EXP-002 review remains **2026-06-24**. Next Japanese article is **EXP-011 (Invoice)**, not gated on NeNe metrics.

### Wave 1b — Japan product lane (Jun–Jul 2026)

| Target date | Experiment | Channel | Product | Asset focus |
| --- | --- | --- | --- | --- |
| **2026-06-17** | **EXP-011** | **Qiita** (preferred) or Zenn | **nene-invoice** | Self-hosted 適格請求書 · Docker hands-on · [#424](https://github.com/hideyukiMORI/nene-invoice/issues/424) |
| **2026-07-01 – 07-15** | **Release** | GitHub + LP | **nene-invoice** | **v1.0.0** product launch · [#425](https://github.com/hideyukiMORI/nene-invoice/issues/425) |
| 2026-07-15 review | EXP-011 close | — | nene-invoice | Stars + referrer:qiita/zenn |
| Jul–Aug 2026 | TBD | Zenn/Qiita | nene-vault | 電子帳簿保存法 — after EXP-011 + v1.0 metrics |

Asset: [`docs/experiments/EXP-011-nene-invoice-japan-lane.md`](../experiments/EXP-011-nene-invoice-japan-lane.md).

### Wave 2 — English product + framework (Jul–Aug 2026) — revised

Monthly cadence (not weekly). Sibling port articles (old EXP-004–007) **deferred**.

| Target date | Experiment | Channel | Product | Working title (EN) |
| --- | --- | --- | --- | --- |
| **2026-06-24** | **EXP-012** (new) | **DEV** | **nene-records** | Headless CMS with OpenAPI + MCP on NENE2 |
| **2026-07-08** | **EXP-003** (deferred) | **DEV** | **NENE2** | OpenAPI-first JSON APIs — Invoice v1.0 proof in footer |
| 2026-08-22 | Portfolio review | — | All | Revisit positioning matrix |
| Sep 2026+ | EXP-008 | DEV | NeNe | English renovation — only if global lane shows traction |
| Sep 2026+ | EXP-009 | Reddit r/PHP | NeNe | Only if metrics justify (#180) |
| Sep 2026+ | EXP-010 | Hacker News | NENE2 or NeNe | Last (#180) |

**EXP-004–007 (nene2-js / python / node / mcp weekly DEV):** deferred — profile README covers ecosystem ([Decision 0007](../decisions/0007-publication-lane-by-product-domain.md)).

### Wave 2 (original Jun 2026) — superseded

| Was | Status |
| --- | --- |
| EXP-003 @ 2026-06-03 | Deferred → 2026-07-22 |
| EXP-004–007 weekly DEV | Deferred indefinitely |

---

## Experiment index (planned)

| ID | Product | Channel | Publish target | Product Issue |
| --- | --- | --- | --- | --- |
| EXP-001 | NeNe | Zenn | shipped | NeNe #177 |
| EXP-002 | NeNe | Qiita | 2026-05-27 | NeNe #178 |
| EXP-003 | NENE2 | DEV | **2026-07-08** | [`EXP-003`](../experiments/EXP-003-nene2-dev-openapi-mcp.md) · [NENE2 #1372](https://github.com/hideyukiMORI/NENE2/issues/1372) |
| EXP-004–007 | siblings | DEV | **deferred** | Profile README — [Decision 0007](../decisions/0007-publication-lane-by-product-domain.md) |
| EXP-008 | NeNe | DEV | Aug 2026+ | NeNe #179 |
| EXP-011 | nene-invoice | Qiita/Zenn | **2026-06-17** | [`EXP-011`](../experiments/EXP-011-nene-invoice-japan-lane.md) · [nene-invoice #424](https://github.com/hideyukiMORI/nene-invoice/issues/424) |
| — | nene-invoice | Release | **2026-07** | v1.0.0 · [nene-invoice #425](https://github.com/hideyukiMORI/nene-invoice/issues/425) |
| EXP-012 | nene-records | DEV | **2026-06-24** | TBD (nene-records) |

Create `docs/experiments/EXP-NNN-*.md` from `_template.md` when work starts on each wave.

---

## Dependencies

```text
EXP-001 (Zenn) ──► EXP-002 (Qiita) ──► EXP-011 (Invoice JA)
                                              │
EXP-012 (Records DEV) ◄───────────────────────┤ (after EXP-011 draft shipped)
        │
        └──► EXP-003 (NENE2 DEV, deferred)

EXP-004–007 (sibling ports) ──► deferred (profile README)

EXP-011/012 metrics ──► EXP-008 (NeNe DEV) ──► EXP-009/010 (Reddit/HN)
```

---

## Non-goals (this quarter)

- Kotlin / Go ports or articles
- Combined “seven repos” launch post
- Maximizing likes without GitHub Insights follow-through
- Japanese articles for nene2-python / nene2-node (English-first for those products)

---

## Review dates

| Date | Action |
| --- | --- |
| 2026-06-24 | EXP-002 review; adjust Wave 3 pacing if Qiita weak |
| 2026-08-22 | Full portfolio weapon priority review (`positioning-matrix.md`) |
| 2026-09-30 | Decide Reddit/HN go/no-go from EXP-003–008 metrics |
