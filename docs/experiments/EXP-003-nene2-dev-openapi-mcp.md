# EXP-003 — NENE2 DEV (OpenAPI + MCP wedge)

## Metadata

| Field | Value |
| --- | --- |
| **ID** | EXP-003 |
| **Product** | NENE2 |
| **Channel** | DEV Community |
| **Publish target** | ~~2026-06-03~~ **deferred → 2026-07-08** ([Decision 0007](../decisions/0007-publication-lane-by-product-domain.md)) |
| **Published** | — |
| **Status** | **Deferred** — after EXP-011 (Invoice JA) and EXP-012 (Records DEV) |
| **Public URL** | TBD |
| **Review date** | 2026-07-01 (4 weeks after publish) |
| **Strategy Issue** | publication-strategy #21 |
| **Product Issue** | [NENE2 #1372](https://github.com/hideyukiMORI/NENE2/issues/1372) |

## Hypothesis

An English DEV article that leads with **OpenAPI-first JSON APIs** and **documented MCP boundaries** (not field-trial counts) will convert global PHP/API readers into NENE2 clones, Packagist installs, and profile-hub exploration — especially when the CTA matches the refreshed [profile README](https://github.com/hideyukiMORI/hideyukiMORI).

## Asset

- **Working title (EN):** OpenAPI-first JSON APIs with documented MCP boundaries
- **Planned source path:** `NENE2/docs/articles/dev-openapi-mcp-boundaries.md` (create in NENE2 Issue)
- **Hub CTA:** [hideyukiMORI profile README](https://github.com/hideyukiMORI/hideyukiMORI) → NENE2 repo → `composer require hideyukimori/nene2` → [v1.5.329 release](https://github.com/hideyukiMORI/NENE2/releases)
- **Homepage:** [nene2.dev](https://nene2.dev) (Phase 0 still a prerequisite if not live)

## Messaging (aligned with profile README — June 2026)

Use this language in intro, headers, and footer — **do not** lead with FT methodology or FT349 counts.

| Theme | Copy direction |
| --- | --- |
| **One-liner** | Convention-visible JSON APIs for humans and AI agents |
| **Architecture** | Handler → UseCase → Repository; RFC 9457 Problem Details |
| **Contract** | OpenAPI 3.1 as source of truth; runtime contract tests |
| **MCP** | Catalog-driven tools through HTTP only — no DB bypass |
| **Proof points** | Local MCP server, `docs/mcp/tools.json`, write tools fail-closed without Bearer |
| **Sibling footer (one line)** | Same design language in [nene2-python](https://github.com/hideyukiMORI/nene2-python), [nene2-node](https://github.com/hideyukiMORI/nene2-node), [nene2-js](https://github.com/hideyukiMORI/nene2-js), [nene-mcp](https://github.com/hideyukiMORI/nene-mcp) |
| **Products (optional single line)** | Built on NENE2: [Records](https://github.com/hideyukiMORI/nene-records), [Corpus](https://github.com/hideyukiMORI/nene-corpus), [Invoice](https://github.com/hideyukiMORI/nene-invoice) — link profile README for full map |

## Article outline (draft)

1. **Problem** — Hidden framework magic blocks AI agents and brittle clients
2. **Approach** — OpenAPI-first PHP 8.4 micro-framework; explicit layers
3. **Quick start** — `docker compose up`, health, Swagger UI, one JSON endpoint
4. **Problem Details** — show 422 validation-failed shape (link `nene2.dev/problems/` when live)
5. **MCP boundary** — `tools.json` + stdio server; read tools first; write requires JWT
6. **Cursor setup** — 3-step `nene-mcp` env block (defer deep dive to EXP-007)
7. **CTA** — star NENE2, try Packagist install, explore profile hub

## Prerequisites checklist

| Prerequisite | Status (2026-06-02) | Owner |
| --- | --- | --- |
| Profile README refreshed (June 2026 portfolio) | ✅ [ed2b035](https://github.com/hideyukiMORI/hideyukiMORI/commit/ed2b035) | hideyukiMORI |
| NENE2 GitHub About — homepage `nene2.dev`, description, topics | ✅ description + topics; homepage set | NENE2 |
| NENE2 release tag cited in article | ✅ v1.5.329 | NENE2 |
| OpenAPI + quick start verified in Docker | ☐ verify before publish | NENE2 |
| nene2.dev Phase 0 live (landing + `/problems/*`) | ☐ blocks polished CTA | infra / NENE2 |
| NENE2 product Issue for article asset | ☐ create | NENE2 |
| Profile bio + pinned repos | ☐ manual — gh token lacks `user` scope / no pin API | hideyukiMORI |

### Recommended pinned repos (6-pin limit)

Replace **NENE2-examples** with **nene-invoice** to surface Japan SMB stack maturity; keep NeNe, NENE2, nene-records, nene-corpus, nene2-python. NENE2-examples remains linked from profile README.

### Recommended profile bio (≤160 chars)

```text
JSON APIs for humans & AI — NENE2 · NeNe · Records · Invoice · Python/Node ports. OpenAPI + MCP · nene2.dev
```

## Baseline (2026-06-02 — pre-EXP-003)

Portfolio stars (all **0** at snapshot time).

| Repo | Stars | Notes |
| --- | --- | --- |
| NENE2 | 0 | primary target |
| nene-records | 0 | product proof |
| nene-invoice | 0 | new pin candidate |
| nene-corpus | 0 | pinned |
| nene2-python | 0 | pinned |
| hideyukiMORI | — | profile hub |

## Weekly snapshots

### 2026-06-02 (pre-publish)

| Metric | Value | Notes |
| --- | --- | --- |
| DEV article | not published | target 2026-06-03 |
| NENE2 stars | 0 | baseline |
| referrer:dev.to | — | post-publish only |
| Inbound Issues/mentions | 0 | |

## Actions

- [x] Align publication-strategy with profile README messaging (publication-strategy #21)
- [x] Create NENE2 Issue — article asset path + review checklist → [#1372](https://github.com/hideyukiMORI/NENE2/issues/1372)
- [ ] Draft `docs/articles/dev-openapi-mcp-boundaries.md` in NENE2
- [ ] Verify Docker quick start + OpenAPI URL in draft
- [ ] Publish on DEV — paste public URL here
- [ ] Weekly metrics × 4 (Wednesdays from publish week)
- [ ] Update profile bio + pins manually on github.com/settings/profile

## Results (after review period)

Pending — review 2026-07-01.

## Next

- EXP-004 nene2-js DEV (2026-06-10) — footer links back to NENE2 only + one friction story
- EXP-002 close (2026-06-24) — independent Japan lane
