# Channel Playbook

Cross-project rules. Product-specific outlines and **outward article source files** remain in each product repo (e.g. NeNe `docs/publication-strategy.md`, NeNe `docs/articles/` for Zenn).

**Lane routing:** [Decision 0007](decisions/0007-publication-lane-by-product-domain.md) — Japan-domain products vs global-domain products.

## Product lane routing (Decision 0007)

Route articles by **product domain**, not by whether the app has an English UI locale.

| Domain | Example products | Channels | Do not use |
| --- | --- | --- | --- |
| **Japan-domain** | Invoice, Vault, Clear, Profile, Field, Deal | Zenn, Qiita (JA body) | DEV, Reddit, HN as **lead** posts |
| **Global-domain** | NENE2, nene2-python, nene2-node, nene2-js, nene-mcp, NeNe (EN) | DEV first; Reddit/HN last | Zenn/Qiita unless a deliberate Japan angle exists |
| **Global platform** | Records, Corpus, Concierge | DEV (primary) | — |

**NeNe Invoice English locale:** for operators **in Japan** who prefer English admin UI.
Statutory qualified-invoice PDFs stay Japanese. In Japanese articles, describe `en` in one
paragraph; do **not** treat English UI as a reason to publish Invoice on DEV.

**Ecosystem ports** (`nene2-js`, `nene2-node`, `nene-mcp`): documented on profile README;
standalone DEV articles are deprioritized until a global product or NENE2 post shows a gap.

## Language and Asset Placement

| Content | Language | Repository |
| --- | --- | --- |
| Strategy, experiments, decisions, Issues, PRs | English | `publication-strategy` |
| Zenn / Qiita article source (body, frontmatter) | Japanese (JA channels) | Product repo (e.g. NeNe) |
| DEV / Reddit / HN article source | English | Product repo |
| Experiment log referencing a JA article | English (quote title only) | `publication-strategy` |

Do not copy Japanese article body text into `publication-strategy`. Link to the product-repo path instead.

## Channel Roles

| Channel | Best for | Article language | Article location | Products (initial) |
|---|---|---|---|---|
| **Zenn** | Philosophy, renovation story, maintainer voice | JA | Product repo | NeNe (done); Invoice/Vault (Japan-domain) |
| **Qiita** | Hands-on tutorial, clone → first feature | JA | Product repo | NeNe (done); **Invoice next (EXP-011)** |
| **DEV Community** | English API/product story | EN | Product repo | Records, NENE2; **not** Invoice/Vault lead |
| **Hashnode / blog** | Long-form follow-up | EN | Product repo | Optional |
| **Reddit r/PHP** | Technical feedback, not launch hype | EN | Product repo | After README + one article (#180) |
| **Hacker News** | Show HN when entry is polished | EN | Product repo | Last (#180) |
| **GitHub Profile README** | Portfolio hub linking all three | EN (or bilingual hub text) | Profile / product README | All |

## Preparation Order (portfolio level)

1. GitHub repository face (About, topics, homepage, license) — per product
2. Profile README as portfolio entry
3. One strong article per product before broad outreach
4. Reference implementation or demo that article can point to
5. English channel only after Japanese feedback pass (for NeNe sequence)

## Messaging (consistent)

Use across channels:

- Renovation vs rewrite (NeNe) / API-first minimal framework (NENE2)
- Review-friendly, visible conventions, AI-readable without magic claims
- Not a Laravel/Symfony replacement

Avoid:

- Attacking other frameworks or patterns
- Overstating production readiness
- Mixing three products in one first-impression post

## CTA Pattern

Every outward asset should end with the same GitHub-first path:

1. Link to the **specific repo**
2. Link to **demo or Quick Start** if it exists
3. Link to **latest Release**
4. Optional: link to sibling products only in footer or profile

## Experiment Discipline

Before starting a new channel:

1. Copy `docs/experiments/_template.md` to `EXP-NNN-{slug}.md`
2. State hypothesis and metric to watch
3. After 2–4 weeks, record result and next action in the same file
