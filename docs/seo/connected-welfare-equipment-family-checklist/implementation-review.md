# ローカル下書き実装・検証報告（2026-12-15 JST）

**判定：下書き実装済み・確認待ち。公開承認なし。** 公開／デプロイ／コミット／プッシュ／PR作成／マージは実施していない。

## 作業場所と対象
- 既存GitHubリポジトリ tfqys680-jpg/shukatsu-site の最新mainを新しいローカルコピーへ取得。他に見つかった作業コピー（未コミット変更ありを含む）は未変更。
- 作業場所：`/workspace/scratch/748d21b26fb5/shukatsu-site`、基準SHA `56af77e5cf4b3b5f3b9c6a0953b88ea6e936936e`、ローカルブランチ `codex/connected-welfare-equipment-20261215`。
- AGENTS.md・CLAUDE.md・README.md、SEO戦略、出典/レビュー方針、記事テンプレートとCSS/JS、GitHub Pages構成、台帳・sitemap・CI/共通ハーネスを確認。package.json/ロックファイルなし。新規サイトを作成していない。
- 指定ZIPの02/04/manifest/画像を照合。検索意図・原文照合・人の確認はsource-review.mdを参照。
- ページ：`drafts/connected-welfare-equipment-family-checklist/index.html`、H1/SEOタイトル「通信機能付き福祉用具は介護保険の対象？費用・同意の確認ポイント」。公開日未定。既存下書き方式に従い、noindex、将来の正式URLをcanonical・OG URL・Article/BreadcrumbListへ指定。公開ルート未作成、sitemap/公開一覧は変えない。記事のdatePublished/dateModifiedは未設定。
- 既存の一般的な見守り記事とは目的が異なると判断。福祉用具レンタル価格専用記事は最新mainからは見つからなかった。実際の検索クエリの重複は未検証。
- 原稿の導入・見出し・本文・チェックリスト5件・FAQ3件・CTA・出典を実装。問9（汎用端末のみ）、問19/20（給付部分の契約・初期費用）、問21/25（位置情報通知への駆けつけ）を補足し、関連箇所とFAQの出典を明確化。編集上の提案と公式Q&Aの内容を区別した。別ニュースは未使用。
- 既存の運営者情報、Article、BreadcrumbList、FAQPage、本文のFAQとの一致、OGP/Twitter、既存ページへのリンクを維持。架空の著者や監修・資格・レビューを追加しない。FAQのリッチ表示保証なし。

## 画像
既存のpublic/images/shukatsu/を使用。元のPNGはZIPとSHA-256一致（9168a5cd18a0bdfa485eda7cf084b23bc2b3eccca93f72dbc4c9793637849a70）。
| ファイル接尾辞（共通名 connected-welfare-equipment-family-checklist） | 実測(px) | 容量(bytes) |
|---|---:|---:|
| -hero.png | 1672×941 | 2,069,592 |
| -hero-640.webp | 640×360 | 26,232 |
| -hero-960.webp | 960×540 | 48,458 |
| -hero-1600.webp | 1600×900 | 99,142 |
| -ogp.webp | 1200×630 | 58,694 |

Pillowを使用、変形せずリサンプリング。本文16:9、OGPは全体を保持して左右に背景色の余白を付けた。1600px版とOGPの画像単体を目視確認し、人物の顔や機器に不自然な切れなし。本文のimgに960×540の幅高さ、16:9のaspect-ratio、640/960/1600wのsrcsetとsizes、eager、fetchpriority=high、decoding=async、指定altを設定。重複preloadは設けず。架空の生成イメージで機器の保険適用を示さない旨をキャプションで明示。画像原本は保持。別画像生成/外部取得なし。

## 検証
| コマンド・検証 | 結果 |
|---|---|
| node tools/check-site.js（実装前） | 成功：72 HTML・2472内部リンク |
| node tools/check-site.js（実装後） | 成功：73 HTML・2508内部リンク。JSON-LD、FAQ/パンくずDOM照合、リンク/アンカー、タイトル重複、H1、sitemap/draft混入等。 |
| python3 tools/agent-harness/test_runner.py（ハーネス内） | 成功、4テスト |
| node tools/check-click-tracking.js（ハーネス内） | 成功、アフィリエイト38、CTA13、商品12 |
| python3 tools/agent-harness/run.py --output ../connected-equipment-harness | 3検査passed、総合blocked（終了コード1）。dirty_before/after=true。コミット禁止の指定を守り、未コミット変更を維持した。対象SHAは基準SHA、作業ツリーのチェック。release_ready=false。 |
| git diff --check | 成功 |
| 追加静的確認（Python、Pillow、HTMLParser） | 成功。原本ハッシュ、画像サイズ、日付未設定、noindex、canonical・OGPの整合、FAQ3件、台帳下書き状態、公開一覧/sitemap非掲載を確認。 |
| ローカルHTTP | Python一時HTTPサーバーで下書き・画像5件・CSS/JS・関連記事等14リソースが200。サーバー停止済み。 |
| 外部一次資料 | S1 PDF（15ページ）・S2 HTML取得成功。参照箇所照合済み。 |
| ビルド／lint／型チェック | 専用コマンド未定義。手書き静的HTMLサイトのため既存検査を使用。 |
| モバイル320/375/390px、デスクトップ実描画、CLS、実際のLCP、印刷 | 未確認。Chromiumの実行本体欠落でPlaywrightが起動できず、公式ブラウザダウンロードはHTTP403の後タイムアウト。画像の領域予約とレスポンシブ属性は検証済みだが実測値はなし。 |

証拠：static-verification.json、harness-report.json、harness-summary.md。公開コンテンツおよび共有CSS/JSは変更していない。実際のフィールドデータや検索エンジン上の影響は未測定。

## 変更ファイル
- drafts/connected-welfare-equipment-family-checklist/index.html（新規）
- public/images/shukatsu/connected-welfare-equipment-family-checklist-hero.png（新規・元画像）
- public/images/shukatsu/connected-welfare-equipment-family-checklist-hero-640.webp（新規）
- public/images/shukatsu/connected-welfare-equipment-family-checklist-hero-960.webp（新規）
- public/images/shukatsu/connected-welfare-equipment-family-checklist-hero-1600.webp（新規）
- public/images/shukatsu/connected-welfare-equipment-family-checklist-ogp.webp（新規）
- docs/seo/content-inventory.csv（追記）
- docs/seo/keyword-map.csv（追記）
- docs/seo/internal-link-map.csv（追記）
- docs/seo/source-policy.md（追記）
- docs/seo/ymyl-review-queue.md（追記）
- docs/seo/run-log.md（追記）
- docs/seo/connected-welfare-equipment-family-checklist/ 以下（新規）：02-lp-article.txt、04-image-and-review.txt、manifest.json、source-review.md、static-verification.json、harness-report.json、harness-summary.md、implementation-review.md

## ローカルで確認する手順
リポジトリルートで `python3 -m http.server 8765 --bind 127.0.0.1` を実行し、そのPCのブラウザから `http://127.0.0.1:8765/drafts/connected-welfare-equipment-family-checklist/` を開く。終了はCtrl+C。公開操作ではない。公開承認までは正式URLへの移動・noindex解除・sitemap登録をしない。

## 残課題
実ブラウザで320/375/390px・PC・印刷、CLS/LCP、OGP表示（画像自体は目視済み）を確認。法務・医療/介護・税務の人による確認事項はsource-review.mdに記録。公開承認後のみ正式ルートへの移動、noindex解除、実公開日と実質更新日のArticle/本文/sitemap/台帳同期、トップ新着/全記事・ハブの内部リンク追加を行って再検証する。
