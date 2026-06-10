# Positioning Matrix

Last updated: 2026-06-11 (Amendment — [Decision 0007](decisions/0007-publication-lane-by-product-domain.md))

## Portfolio Goal

Increase **GitHub recognition** for the maintainer's OSS portfolio. Products are weapons toward that goal; priority may shift if one shows clearly stronger traction.

## Weapon tiers (2026-06-11)

The portfolio is no longer three runtimes only. Publication priority follows **domain** and **readiness**.

| Tier | Role | Examples | Primary channels |
| --- | --- | --- | --- |
| **1 — Japan products (shipped)** | Domestic SMB proof; compliance/audit hooks | **nene-invoice** (next), nene-vault, nene-clear, nene-profile | Zenn, Qiita |
| **2 — Global platform products** | Tangible demos for international devs | nene-records, nene-corpus, nene-concierge | DEV |
| **3 — Runtimes** | Framework design proof after product hook | NENE2, nene2-python, NeNe | DEV (EN); Zenn/Qiita (NeNe story) |
| **4 — Ecosystem packages** | Discovery via profile README | nene2-js, nene2-node, nene-mcp | No standalone article queue |

## Runtime comparison (unchanged reference)

| | NeNe | NENE2 | nene2-python |
|---|---|---|---|
| **One-line** | Tiny renovated legacy PHP for reviewable small services | Modern PHP 8.4 JSON API framework | NENE2 philosophy in Python (FastAPI) |
| **Best audience** | Developers comfortable with old URL-segment MVC | Teams shipping JSON APIs with OpenAPI/MCP | Python backend developers |
| **GitHub hook** | Renovation story, demo at nene-php.com | Packagist, OpenAPI, howto library, field trials | Strict typing, MCP, large FT coverage |
| **Install path** | `git clone` (small-service base) | `git clone` or `composer require` | `pip` / `uv add` |
| **Current release** | v0.3.0 | v1.5.x | v1.8.x |
| **Publication state** | Zenn + Qiita done (EXP-001/002) | DEV deferred (EXP-003) | DEV deferred (was EXP-005) |

## Japan-domain products (publication)

| Product | One-line | Best channel | Notes |
| --- | --- | --- | --- |
| **nene-invoice** | Self-hosted quote/invoice + 適格請求書 | **Qiita/Zenn next (EXP-011)** | ja/en UI for in-Japan operators only; LP ready |
| nene-vault | Received-document archive (電子帳簿保存法) | Zenn/Qiita after Invoice | CPA sign-off |
| nene-clear | Reconciliation & dunning | Zenn/Qiita | Consumes Invoice API |
| nene-profile | Bank CSV normalization | Zenn/Qiita | Upstream to Clear |

**Do not** lead DEV with these products (Decision 0007).

## Hypothesis (revised 2026-06-11)

**Domestic lane:** **nene-invoice** is the next weapon — more complete than Vault, LP assets exist, pinned on profile.

**International lane:** **nene-records** or **NENE2** (with product proof), not weekly sibling port articles.

**NeNe** remains narrative entry for Japan PHP developers; additional NeNe articles are deprioritized until EXP-002 review (2026-06-24).

**Review date:** 2026-08-22 (revisit after EXP-011 + first global DEV post).

## Do Not Mix (initial rule)

- One article = one product story until baseline metrics exist.
- Cross-links in profile README and article footers are OK; combined "family launch" posts are not.
- English UI locale on a Japan-domain product does not justify a DEV article.

## Success Signals (GitHub-focused)

Track weekly in experiment logs:

- Stars delta per repo
- GitHub traffic / referrer (Insights)
- Clone counts if visible
- Inbound Issues or Discussions mentioning discovery channel

Non-goals for this phase: maximizing social likes without GitHub follow-through.
