# 2026 Publication Schedule

Last updated: 2026-06-02  
Owner: hideyukiMORI · Strategy repo: [publication-strategy](https://github.com/hideyukimori/publication-strategy)

## Strategy (locked)

Two lanes, one product per article:

| Lane | Language | Channels | Products |
| --- | --- | --- | --- |
| **Domestic** | Japanese | Zenn, Qiita | NeNe (PHP renovation story) |
| **International** | English | DEV Community first; Reddit/HN last | NENE2, nene2-js, nene2-python, nene2-node, nene-mcp |

**North star:** GitHub recognition (stars, traffic, referrers, inbound Issues).  
**Rule:** Do not mix products in a single first-impression post.  
**CTA pattern:** repo → demo/quick start → release → sibling footer link.

**Field trials in articles:** Do not lead English posts with FT methodology or FT counts.  
**Wave 2 (NENE2):** OpenAPI + MCP wedge only — no FT section.  
**Wave 3 (siblings):** One **integration friction story** per article (a real pitfall → Issue → fix). FT report numbers optional; the concrete example matters.  
**Best FT proof article:** EXP-004 (nene2-js `verify:backends` / multi-backend smoke).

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

No further Japanese articles until EXP-002 metrics are logged (unless Qiita underperforms and a short follow-up is justified).

### Wave 2 — English primary weapon (Jun 2026)

| Target date | Experiment | Channel | Product | Working title (EN) |
| --- | --- | --- | --- | --- |
| **2026-06-03 Tue 14:00 UTC** | **EXP-003** | **DEV** | **NENE2** | OpenAPI-first JSON APIs with documented MCP boundaries |
| 2026-06-05 | Cross-link Qiita → Zenn; Zenn footer → NENE2 DEV when live | — | NeNe / NENE2 | Footer only |
| 2026-07-01 review | EXP-003 close | — | NENE2 | Stars + referrer:dev.to |

**Prerequisites before EXP-003:** nene2.dev Phase 0 live (still open); NENE2 About updated ✅; profile README refreshed ✅; OpenAPI + quick start verified (verify before publish). Asset: [`docs/experiments/EXP-003-nene2-dev-openapi-mcp.md`](../experiments/EXP-003-nene2-dev-openapi-mcp.md).

### Wave 3 — English ecosystem siblings (Jun–Jul 2026)

One DEV article per week, Tuesday 14:00 UTC. Order optimized for differentiation.

**Content rule:** Each Wave 3 article includes **one integration friction story** from field trials or parity work (e.g. path mismatch, auth boundary, catalog misconfiguration). Name the fix and link the GitHub Issue — not the FT index or marathon counts.

| Target date | Experiment | Product | Working title (EN) | Friction angle (pick one when drafting) |
| --- | --- | --- | --- | --- |
| **2026-06-10** | **EXP-004** | **nene2-js** | One TypeScript client against PHP, Python, and Node APIs | `verify:backends` / live smoke matrix catches OpenAPI drift |
| **2026-06-17** | **EXP-005** | **nene2-python** | NENE2 design in FastAPI with strict typing (without Django) | e.g. `/examples/*` path parity vs PHP canonical routes |
| **2026-06-24** | **EXP-006** | **nene2-node** | Same OpenAPI contract on Node with Hono and strict TypeScript | e.g. BOLA ownership, fixture pin vs live contract |
| **2026-07-01** | **EXP-007** | **nene-mcp** | stdio MCP for any HTTP API (Cursor setup, write fail-closed) | e.g. missing catalog path, write tool without Bearer |

Each article footer links to NENE2 + the specific repo only; mention siblings in a single “family” line.

### Wave 4 — NeNe English + broad outreach (Jul–Aug 2026)

| Target date | Experiment | Channel | Product | Notes |
| --- | --- | --- | --- | --- |
| **2026-07-08** | EXP-008 | DEV | NeNe | Renovating legacy PHP (English); NeNe #179 |
| **2026-08-22** | Portfolio review | — | All | Revisit positioning matrix weapon priority |
| Sep 2026+ | EXP-009 | Reddit r/PHP | NeNe | Only if EXP-002/008 show GitHub follow-through (#180) |
| Sep 2026+ | EXP-010 | Hacker News | NENE2 or NeNe | Last; polished demo + nene2.dev (#180) |

---

## Experiment index (planned)

| ID | Product | Channel | Publish target | Product Issue |
| --- | --- | --- | --- | --- |
| EXP-001 | NeNe | Zenn | shipped | NeNe #177 |
| EXP-002 | NeNe | Qiita | 2026-05-27 | NeNe #178 |
| EXP-003 | NENE2 | DEV | 2026-06-03 | [`EXP-003`](../experiments/EXP-003-nene2-dev-openapi-mcp.md) · [NENE2 #1372](https://github.com/hideyukiMORI/NENE2/issues/1372) |
| EXP-004 | nene2-js | DEV | 2026-06-10 | TBD (nene2-js) |
| EXP-005 | nene2-python | DEV | 2026-06-17 | TBD (nene2-python) |
| EXP-006 | nene2-node | DEV | 2026-06-24 | TBD (nene2-node) |
| EXP-007 | nene-mcp | DEV | 2026-07-01 | TBD (nene-mcp) |
| EXP-008 | NeNe | DEV | 2026-07-08 | NeNe #179 |

Create `docs/experiments/EXP-NNN-*.md` from `_template.md` when work starts on each wave.

---

## Dependencies

```text
EXP-001 (Zenn) ──► EXP-002 (Qiita)
                        │
nene2.dev Phase 0 ──► EXP-003 (NENE2 DEV)
                        │
                        ├──► EXP-004 (nene2-js) ── optional cross-links in footers
                        ├──► EXP-005 (nene2-python)
                        ├──► EXP-006 (nene2-node)
                        └──► EXP-007 (nene-mcp)

EXP-002 metrics ──► EXP-008 (NeNe DEV) ──► EXP-009/010 (Reddit/HN)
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
