# NeNe Family — Suite / LP 用コピー（説明文のみ・日本語）

**NeNe Suite** の「NeNe Family」セクションや外部デザインツール（ClaudeDesign など）向けの短い商品説明。
**ロゴやビジュアル仕様は別ファイル**（各製品の `spec.html` など）。本文のみ。

英語版（戦略ドキュメントの正本）: [`nene-family-suite-copy.md`](./nene-family-suite-copy.md)

最終更新: 2026-06-03

---

## セクション導入（任意）

**NeNe Family** は、日本の中小企業向けにセルフホストできる NENE2 アプリの集合です。フロント（コンテンツ・コンバージョン）とバックオフィス（請求・コンプライアンス）を分担します。必要なものだけ導入し、製品間は HTTP で連携します（DB は共有しません）。

---

## 製品一覧

### NeNe Records

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-records` |
| **表示名** | NeNe Records |
| **タグライン** | 型付きフィールドの柔軟エンティティ基盤 — WordPress のメタ乱立に頼らない。 |
| **短い説明** | 管理画面でエンティティ種別とフィールドを定義し、JSON API で永続化。OpenAPI と MCP で SPA や AI に同じ契約を公開します。モノリシック CMS より軽く、マルチテナントのカタログや構造化コンテンツ向け。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-records |

---

### NeNe Corpus

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-corpus` |
| **表示名** | NeNe Corpus |
| **タグライン** | 資料を取り込み、出典付きで対話 — 自社スタックのまま。 |
| **短い説明** | PDF や CSV をアップロードして検索可能なコーパスを構築し、訪問者の質問に根拠リンク付きで回答。SaaS にデータを預けません。サイトに引用付きアシスタントを埋め込め、カタログ連携は Records が任意の上流。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-corpus |

---

### NeNe Concierge

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-concierge` |
| **表示名** | NeNe Concierge |
| **タグライン** | ビジュアルなチャットシナリオでコンバージョン — どこにでも埋め込み。 |
| **短い説明** | ビジュアルエディタで会話フローを設計し、script タグ1本で公開。各ステップからメール・Slack・Chatwork・HTTP などのアクションを実行。訪問者データは自社インフラのまま、AI は API / MCP でシナリオを作成・更新できます。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-concierge |

---

### NeNe Deal

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-deal` |
| **表示名** | NeNe Deal |
| **タグライン** | 超軽量 B2B パイプライン — カンバン、予測、請求への引き渡し。 |
| **短い説明** | 案件・ステージ・ざっくりした月次予測を、巨大 CRM なしで管理。受注時は HTTP で NeNe Invoice に下書きの取引先・見積を渡します。商談の正本のみ — 見積・税務・消込・督促は担当しません。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-deal |

---

### NeNe Invoice

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-invoice` |
| **表示名** | NeNe Invoice |
| **タグライン** | 日本の中小企業向け — 見積・請求・入金管理。 |
| **短い説明** | セルフホストの請求基盤。見積、適格請求書 PDF、入金状況、マルチテナント管理を共有ホスティングまたは Docker で運用。発行ドキュメントの正本。兄弟製品は HTTP で参照し、CMS や消込アプリに統合しません。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-invoice |

---

### NeNe Profile

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-profile` |
| **表示名** | NeNe Profile |
| **タグライン** | どの銀行 CSV でも、ひとつの標準取引形式へ。 |
| **短い説明** | 日本の銀行エクスポート列をプリセットとオペレーター定義のマッピングで整形し、StandardTransaction の JSON / CSV を Clear・Excel・スクリプト向けに出力。正規化のみ — 請求照合・督促・書類保管は行いません。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-profile |

---

### NeNe Clear

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-clear` |
| **表示名** | NeNe Clear |
| **タグライン** | 入金と売掛を突合。督促は履歴付きで。 |
| **短い説明** | 日本 SMB 向けのセルフホスト入金消込・督促。銀行データ（多くは Profile 経由）を取り込み、Invoice の売掛と人が確認しながら突合し、延滞連絡を監査可能に記録。見積・請求の発行はしません — NeNe Invoice と HTTP で併用。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-clear（公開前は private の可能性あり） |
| **注記** | リポジトリが非公開の間は、公開面の文案で「既に公開」と誤解させないこと。 |

---

### NeNe Vault

| 項目 | 文案 |
| --- | --- |
| **ID** | `nene-vault` |
| **表示名** | NeNe Vault |
| **タグライン** | 受領書類アーカイブ — 電子帳簿保存法向け、会計ソフトではない。 |
| **短い説明** | 取引先から受け取った PDF・画像を保管・検索・保存期間管理。経費承認フローや発行請求のロジックは持たない。Invoice（発行側）・Clear（入金消込）を補完し、DB は独立。 |
| **リポジトリ** | https://github.com/hideyukiMORI/nene-vault |

---

## プレーンテキスト（そのまま貼り付け用）

デザインツール向け。製品ごとに1ブロック。

**NeNe Records** — 型付きフィールドの柔軟エンティティ基盤。管理画面で種別定義、JSON API・OpenAPI・MCP で人と AI に同じ契約。

**NeNe Corpus** — 資料を取り込み、出典付きで対話。PDF/CSV コーパス、引用付き回答、埋め込みウィジェット。Records 連携は任意。

**NeNe Concierge** — ビジュアルなチャットシナリオでコンバージョン。フローエディタ、script 埋め込み、メール/Slack/Chatwork/HTTP アクション。MCP で AI がシナリオ編集。

**NeNe Deal** — 超軽量 B2B パイプライン。商談の正本、受注で Invoice に下書き取引先・見積を HTTP 連携。

**NeNe Invoice** — 見積・請求・入金管理。適格請求書 PDF、入金、マルチテナント。請求ドキュメントの正本。

**NeNe Profile** — 銀行 CSV を標準取引形式へ。列マッピングとエクスポート。消込はしない。

**NeNe Clear** — 入金消込と督促。Invoice と HTTP で併用、請求発行の代替ではない。

**NeNe Vault** — 受領書類アーカイブ（電子帳簿保存法）。取引先 PDF の保管・検索。発行請求や銀行突合はしない。

---

## ポートフォリオ層（参考）

| 層 | 製品 |
| --- | --- |
| フロントオフィス | Records, Corpus, Concierge |
| 営業パイプライン | Deal → Invoice（引き渡し） |
| バックオフィス | Profile → Clear → Invoice API、Vault（受領書類） |

戦略の詳細: [`nene-clear.md`](./nene-clear.md), [`nene-vault.md`](./nene-vault.md), [`nene-profile.md`](./nene-profile.md)（英語）
