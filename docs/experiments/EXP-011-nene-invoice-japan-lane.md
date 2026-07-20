# EXP-011 — NeNe Invoice Japan Lane (Zenn or Qiita)

## Metadata

| Field | Value |
| --- | --- |
| **ID** | EXP-011 |
| **Product** | nene-invoice |
| **Channel** | Qiita (preferred) or Zenn |
| **Publish target** | **2026-06-17 Tue 09:00 JST** (earlier if draft ready) |
| **Published** | — |
| **Public URL** | TBD |
| **Review date** | 2026-07-15 (4 weeks after publish) |
| **Strategy Issue** | publication-strategy #25 |
| **Product Issue** | [nene-invoice #424](https://github.com/hideyukiMORI/nene-invoice/issues/424) (article) · [#425](https://github.com/hideyukiMORI/nene-invoice/issues/425) (v1.0.0 Jul release) |

## Hypothesis

A Japanese hands-on or problem/solution article on **self-hosted qualified invoice**
for Japan SMB will convert better than additional NeNe framework posts, because:

- Target readers (finance/ops, micro-business on shared hosting) match the product.
- Invoice is pinned on the profile README and has LP copy ready.
- Pentest completion and Phase 1–3 shipping are concrete trust signals.

English UI is mentioned only as **support for non-Japanese operators in Japan** —
not as a global-dev hook (see Decision 0007).

## Asset

- **Working title (JA, draft):** 自己ホストで適格請求書 — NeNe Invoice を Docker で試す
- **Planned source path:** `nene-invoice/docs/articles/` (create in product Issue)
- **LP / marketing:** [`nene-invoice/docs/marketing/nene-invoice-lp-brief.md`](https://github.com/hideyukiMORI/nene-invoice/blob/main/docs/marketing/nene-invoice-lp-brief.md)
- **Hub CTA:** [hideyukiMORI profile README](https://github.com/hideyukiMORI/hideyukiMORI) → [nene-invoice](https://github.com/hideyukiMORI/nene-invoice) → Quick start → latest release
- **Optional trial CTA:** nenesuite.com when live (Decision 0006) — disclaimer: demo only

## Article outline (draft)

1. **Problem** — インボイス制度・会計SaaSの月額・データ預託への不安（経理担当者目線）
2. **Approach** — 自己ホスト MIT · 適格請求書 PDF · マルチテナント · 請求データは自社サーバ
3. **Quick start** — `docker compose` → 管理画面 → 見積/請求1件 → PDF 確認
4. **Trust** — 外部セキュリティ診断済み（要約のみ、レポート全文はリンク）
5. **英語 UI** — 日本で事業する外国人向け（法定 PDF は日本語のまま）— 1段落
6. **CTA** — star / clone · LP · NeNe Clear 連携は脚注1行

**Avoid:** DEV 向け OpenAPI/MCP 深掘り、フレームワーク FT 数、グローバル billing 訴求

## Prerequisites checklist

| Prerequisite | Status (2026-06-11) | Owner |
| --- | --- | --- |
| Phase 1–3 admin + PDF shipped | ✅ | nene-invoice |
| Security assessment (summary linkable) | ✅ | nene-invoice |
| LP brief (JA copy) | ✅ | nene-invoice |
| Docker quick start verified for article steps | ☐ verify before publish | nene-invoice |
| Product Issue for article asset | ☐ create | nene-invoice |
| Zenn/Qiita channel pick | ☐ Qiita preferred (hands-on, like EXP-002) | maintainer |

## Baseline (2026-06-11 — pre-EXP-011)

| Repo | Stars | Notes |
| --- | --- | --- |
| nene-invoice | 0 | primary target |
| NeNe | 0 | EXP-002 referrer qiita.com 3 |
| NENE2 | 0 | deferred DEV (EXP-003) |

Articles: Zenn 96 views · Qiita 239 views (NeNe) — portfolio stars still 0.

## Product release (paired)

**v1.0.0** target **2026-07-01 – 2026-07-15** — LP + GitHub Release after article is live.
Track: [nene-invoice #425](https://github.com/hideyukiMORI/nene-invoice/issues/425).

## Actions

- [x] Create `nene-invoice` Issue — article (#424) + July release (#425)
- [ ] Draft article in `nene-invoice/docs/articles/`
- [ ] Verify Docker quick start matches article steps
- [ ] Publish on Qiita or Zenn — paste public URL here
- [ ] Weekly metrics × 4 (Wednesdays from publish week)
- [ ] Cross-link from profile README Articles section when live

## Results (after review period)

Pending — review 2026-07-22.

## Next

- Domestic follow-up candidate: **nene-vault** (電子帳簿保存法) after EXP-011 metrics
- International lane: **nene-records** or **NENE2** DEV (not Invoice) — Decision 0007
