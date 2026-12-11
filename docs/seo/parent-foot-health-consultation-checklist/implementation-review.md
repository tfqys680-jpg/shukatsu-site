# 未公開実装報告：parent-foot-health-consultation-checklist

確認日：2026-12-11（Asia/Tokyo）。状態：**ローカル下書き実装済み・ユーザー確認待ち**。公開・デプロイ・コミット・プッシュ・PR作成・マージは行っていない。

## 作業基点

- リポジトリ：`tfqys680-jpg/shukatsu-site`。main `7dc2a0ac0485a6ed739e3dc2cb8fb9d1db7652af`（#108マージ後）を新規shallow cloneで取得。開始時 `git status` はclean。
- ローカルブランチ：`claude/draft-parent-foot-health-consultation-20261211`（未コミット・未プッシュ）。
- AGENTS.md、CLAUDE.md、README、共通ハーネス、seo-strategy、SEOルーチン、source-policy、各台帳、最新記事（fraud-recovery）と既存下書き、CSS/JS、`tools/check-site.js`・`check-click-tracking.js` を確認。
- package.json・lockfile・ビルド/lint/型チェック設定は存在しない（手書き静的HTML＋GitHub Pages）。
- 同目的のリモートブランチなし。未完了PR一覧はGitHub API未接続のため取得できず（ブランチ名での確認のみ）。

## 実装内容

- 下書き：`drafts/parent-foot-health-consultation-checklist/index.html`（公開予定URL `/column/parent-foot-health-consultation-checklist/`）。
- 原稿のSEOタイトル・description・導入・H2 5件・H3 9件・本文・メモ4項目・チェックリスト6項目・FAQ3件・CTA文・出典3件を使用。調整は2か所（年の明記、H3を裏付ける1文の追加）。詳細は `source-review.md`。
- 研究は「算定状況の研究で治療効果ではない」「算定ゼロは治療ゼロではない」を維持。糖尿病情報センターの解説は既存の糖尿病一般情報として区別し、出典欄でも新研究ではないこと・足の傷がすべて糖尿病ではないことを明記。
- 冒頭に医療上の注意（診断・治療・緊急性を判断しない、医療職へ相談、算定状況は個人の医療費・保険適用を示さない、監修・レビュー未実施）と、編集提案である旨を表示。
- 著者は既存方式の「はじめての終活ガイド運営者」（about.html）。架空の著者・監修者は作っていない。
- CTAボタンは実在記事 `/column/parent-care-family-conversation/` へ。医療相談サービスは作っていない。関連記事5本（すべて実在）。

## SEO・構造化データ・公開管理

- `robots`：`noindex, follow`。canonical・og:url・mainEntityOfPage・BreadcrumbListは公開予定URLで統一（既存下書き方式）。
- title：`親の足の傷が気になったら｜変化の記録と受診相談の準備｜はじめての終活ガイド`。H1・og:title・twitter:title・headline・パンくずは同一文言。description は原稿どおりで meta/og/twitter/Article で一致。
- Article（headline、description、author、publisher、image、mainEntityOfPage）、BreadcrumbList、FAQPage（表示FAQ3件と一致、check-siteで機械照合）。FAQの検索結果表示は保証しない。
- **datePublished / dateModified は未設定**。画面は「公開日：未定（下書き・公開前確認中）／出典確認日：2026年12月11日」。2026-12-11（作成日）・12-10（研究発表日）・12-03（論文掲載日）を記事日付に流用していない。
- sitemap.xml・トップ・ハブ・既存記事は無変更。公開ページから下書きへのリンクなし。check-siteで下書きのsitemap非混入を確認。

## 画像

同梱PNGを既存方式の `public/images/shukatsu/` に取り込み（ユーザー指定の予備パス `public/images/articles/` は既存構成にないため不使用）。

| ファイル | 実寸 | 容量 |
|---|---:|---:|
| `parent-foot-health-consultation-hero.png`（原画・ZIPとバイト一致） | 1672×941 | 2,152,410 bytes |
| `parent-foot-health-consultation-hero-800.webp` | 800×450 | 40,574 bytes |
| `parent-foot-health-consultation-hero-1600.webp` | 1600×900 | 108,972 bytes |
| `parent-foot-health-consultation-ogp.webp` | 1200×630 | 79,284 bytes |

- 原画SHA-256：`9786d74507c42b9946c775a7c979ce4374eac9749184705f7b26710169c7ff3b`。新規生成・外部取得なし。
- AVIFは既存方式にないため作成していない（`<picture>` 等の新パターンを追加しない）。
- `width="1600" height="900"`＋CSS `aspect-ratio:16 / 9`、`srcset` 800w/1600w、`sizes="(max-width: 760px) calc(100vw - 36px), 724px"`（既存記事コンテナーと同じ）。
- ファーストビューのLCP候補のため `loading="eager" fetchpriority="high" decoding="async"`。画面外の追加画像はない。
- alt：`自宅で娘と受診時に聞きたいことをノートに整理する高齢の男性`。図キャプションでAI生成の架空人物・場面であること、実在の患者写真や医療機関の推薦でないことを表示。
- OGPは横幅を保持し縦を上寄せでトリミング。両人の顔・手・ノートが残ることを目視確認。og/twitter/Articleは同一の絶対URL `https://shukatsu-guide.jp/public/images/shukatsu/parent-foot-health-consultation-ogp.webp`（公開・デプロイ後に有効）。

## 検証コマンドと結果

| コマンド / 確認 | 結果 |
|---|---|
| `node tools/check-site.js` | 成功。HTML 71、内部リンク2,418。リンク/アンカー、タグ整合、JSON-LD構文、FAQ/パンくずDOM一致、title重複、H1数、sitemap/台帳整合、下書きnoindex |
| `node tools/check-click-tracking.js` | 成功（public HTML 67 / affiliate 38 / CTAs 13 / products 12）。data-cta計測対象は増やしていない |
| `python3 tools/agent-harness/test_runner.py` | 成功（4 tests OK） |
| `git diff --check`（既存ファイル）・新規テキストの空白検査 | 既存差分は問題なし。`image-details.txt` は添付原本をバイト一致で保存したため末尾の空行1件が検出される（原本保持を優先し未修正） |
| `python3 tools/agent-harness/run.py --output <リポジトリ外>` | **総合blocked（終了コード1）**。3チェックはpassed、`dirty_before/after=true` が理由。コミット禁止の指示により未コミットのまま |
| build / lint / 型チェック | **設定が存在しないため未実行**。成功とは扱わない |
| ヘッドレスChrome（Playwright、ローカルHTTP配信） | 320/375/390px・PC1280pxで横はみ出しなし（scrollWidth=clientWidth）、画像16:9表示・切れなし、CLS 0（初回・全スクロール後）、LCP要素は本文画像、FAQ3件の開閉、375/390/320pxのメニュー開閉、自サイト内のHTTP 4xx/5xxなし。外部のGoogleタグはこの環境の通信制限で読み込めず（コンソールエラー1件、ページ機能とは無関係） |
| iPhone Safari等の実機、SNSでのOGPカード表示、本番配信後の画像URL | **未実施**。Xの大きな画像カードの切り抜き、WebP OGPの各SNS対応は未確認 |

補足：本文の各要素にはサイト共通のスクロール表示演出（opacityの変化）がかかる。transformのみでCLSは0だったが、LCPの時刻に影響し得る。全記事共通の仕様のため今回は変更していない。

## 公開時に必要な作業（未実施）

ユーザーの別途指示後に：実公開日の確定、`column/` への移動、noindex解除、Articleの datePublished/dateModified と画面の日付設定、sitemap（lastmod）・トップ新着/全記事一覧・ハブ導線・各台帳の同期、論文本文と研究発表ページ（編集用表示）の再確認、医療表現の人による確認、実機・OGP確認。
