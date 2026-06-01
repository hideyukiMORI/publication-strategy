# Current TODO

Cross-project promotion work. **GitHub Issues in this repository are the source of truth** for actionable work here.

Schedule: [`docs/schedules/2026-publication-schedule.md`](../schedules/2026-publication-schedule.md)

Product implementation Issues stay in NeNe / NENE2 / nene2-python / nene2-node / nene2-js / nene-mcp.

---

## This week (2026-06-02 → 2026-06-08)

### Must do

- [ ] **EXP-003** — Publish NENE2 DEV article (2026-06-03 Tue 14:00 UTC). Asset: [`EXP-003`](../experiments/EXP-003-nene2-dev-openapi-mcp.md).
- [ ] **NENE2 #1372** — draft `docs/articles/dev-openapi-mcp-boundaries.md` for EXP-003.
- [ ] Verify NENE2 Docker quick start + OpenAPI before publish.

### Should do

- [ ] **nene2.dev Phase 0** — HTTPS + minimal landing + `/problems/*` (polished CTA in EXP-003).
- [ ] **Profile bio + pins** — manual on GitHub (recommended copy in EXP-003); gh CLI needs `user` scope for bio; pin API not available on current token.
- [ ] **2026-06-04 Wed** — Weekly metrics snapshot (include nene-invoice, nene-vault if traffic visible).

### Nice to have

- [ ] nene2-node / nene2-js / nene-mcp GitHub About (homepage + topics) — lower priority than NENE2.

---

## Active experiments

| ID | Product | Channel | Publish | Status |
| --- | --- | --- | --- | --- |
| EXP-001 | NeNe | Zenn | [2026-05-09](https://zenn.dev/xioncc/articles/a2709df3e0de3b) | Metrics — weekly snapshots |
| EXP-002 | NeNe | Qiita | [2026-05-26](https://qiita.com/xioncc/items/bc18adedd8c5f5a84336) | Published — review 2026-06-24 |
| EXP-003 | NENE2 | DEV | **2026-06-03** | Drafting — [`EXP-003`](../experiments/EXP-003-nene2-dev-openapi-mcp.md) |

---

## Next queue (in order)

| # | When | Task | Repo |
| --- | --- | --- | --- |
| 1 | Jun 3 | EXP-003 — NENE2 DEV (OpenAPI + MCP wedge) | NENE2 + publication-strategy |
| 2 | Jun 10 | EXP-004 — nene2-js DEV (multi-backend client) | nene2-js |
| 3 | Jun 17 | EXP-005 — nene2-python DEV | nene2-python |
| 4 | Jun 24 | EXP-006 — nene2-node DEV | nene2-node |
| 5 | Jul 1 | EXP-007 — nene-mcp DEV | nene-mcp |
| 6 | Jul 8 | EXP-008 — NeNe DEV English (#179) | NeNe |
| 7 | Aug 22 | Portfolio weapon review | publication-strategy |
| 8 | Sep+ | Reddit / HN (#180) — only if metrics justify | NeNe or NENE2 |

---

## Recurring (every Wednesday)

**Metrics snapshot checklist** — last: 2026-05-28 (week 1). Next: **2026-06-04**.

| Repo | Stars (2026-05-28) | Traffic (unique : views) | Notes |
| --- | --- | --- | --- |
| NeNe | 0 | 5 : 39 | referrer qiita.com 3 |
| NENE2 | 0 | 8 : 82 | |
| nene-records | 0 | 2 : 54 | |
| nene-corpus | 0 | 2 : 11 | |
| nene2-python | 0 | 5 : 37 | |
| nene2-node | 0 | 1 : 16 | |
| nene2-js | 0 | 1 : 20 | |
| nene-mcp | 0 | 1 : 17 | |

Articles: Zenn **96** views / 1 like · Qiita **239** views / 0 likes

---

## Infrastructure backlog

- [ ] nene2.dev Phase 0 (landing + Problem Details pages)
- [x] NENE2 GitHub About / topics / homepage → nene2.dev (2026-06-02)
- [x] Key product repo descriptions updated (records, invoice, corpus, concierge, vault, nene2-js, nene-mcp) (2026-06-02)
- [ ] Create product Issues for EXP-003–007 article drafts (one Issue per repo)
- [ ] EXP-001 — weekly snapshots × 4 (from 2026-05-28 Wed)

---

## Product Issues (linked)

| Issue | Repo | Summary | Schedule |
| --- | --- | --- | --- |
| #177 | NeNe | Zenn article | Done → EXP-001 |
| #178 | NeNe | Qiita hands-on | Done → EXP-002 |
| #179 | NeNe | DEV English | 2026-07-08 → EXP-008 |
| #180 | NeNe | Reddit/HN | Sep 2026+ |
| #21 | publication-strategy | EXP-003 + profile promotion alignment | 2026-06-02 |
| TBD | NENE2 | First DEV article | 2026-06-03 → EXP-003 · [#1372](https://github.com/hideyukiMORI/NENE2/issues/1372) |
| TBD | nene2-js | DEV multi-backend | 2026-06-10 → EXP-004 |
| TBD | nene2-python | DEV port story | 2026-06-17 → EXP-005 |
| TBD | nene2-node | DEV port story | 2026-06-24 → EXP-006 |
| TBD | nene-mcp | DEV MCP bridge | 2026-07-01 → EXP-007 |

---

## Recently completed

- Profile README June 2026 refresh — Japan SMB stack, release tags, product map ([hideyukiMORI/hideyukiMORI ed2b035](https://github.com/hideyukiMORI/hideyukiMORI/commit/ed2b035)) (2026-06-02).
- NENE2 GitHub About — description, homepage nene2.dev, topics (2026-06-02).
- Product repo About lines — records, invoice, corpus, concierge, vault, nene2-js, nene-mcp (2026-06-02).
- Profile README updated — runtimes + NENE2 ecosystem ([hideyukiMORI/hideyukiMORI](https://github.com/hideyukiMORI/hideyukiMORI)) (#9).
- NeNe #177 — Zenn renovation story (EXP-001).
- NeNe #178 — Qiita hands-on (EXP-002).
