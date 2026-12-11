# 未公開実装報告：fraud-recovery-contract-checklist

確認日：2026-12-07（Asia/Tokyo）。状態：**ローカル下書き実装済み・ユーザー確認待ち**。

実装と静的検証は完了。**モバイル/PCの実描画・CLS・LCPは未検証**。公開・デプロイ・コミット・プッシュ・PR作成・マージは行っていない。

## 作業基点と既存差分の保護

- リポジトリ：`tfqys680-jpg/shukatsu-site`。
- 最新main：`e8d08e88a6cb1c36123a18900b640311637ed602`（GitHub APIとGitで一致を確認）。
- 作業コピー：`/workspace/scratch/c4c1fe6f80d9/shukatsu-site`。
- ローカルブランチ：`codex/draft-fraud-recovery-20261207`。
- この作業のために独立cloneを作成し、開始時の `git status --porcelain=v1` が空であることと全既存ファイルのSHA-256を記録。別の作業コピーや未コミット差分には触れていない。
- 同目的の未完了PRなし。確認時の未完了PR #105は別のSEO週次作業で、変更していない。
- AGENTS、CLAUDE、README、共通ハーネス、SEO戦略、ルーチン仕様、出典方針、各台帳、既存下書きと最新の記事テンプレート、CSS/JS、検証実装を確認した。

## 実装内容

### 本文と検索意図

タイトル：**詐欺被害の返金を頼む前に｜老後資金を守る契約確認チェック**。

実ファイルは `drafts/fraud-recovery-contract-checklist/index.html`。既存の海産物勧誘、無料相談準備、悩み別相談先、緊急修理、身元保証の記事と比較した。被害後に回復を依頼する「追加契約」の確認を主目的とする既存ページはなく、新規下書きを採用。統合・削除・既存本文の改変は行わない。

添付原稿のSEO、導入、H2 4件、H3 7件、本文10段落、チェックリスト6項目、FAQ3件、CTA、出典を保持。原稿原本もバイト一致で保存した。`news-brief.txt`、原稿に含まれる実装プロンプト、人による確認メモは本文に含めない。

「この発表は高齢者に限定した統計ではありません。」のみ、**「この発表は、高齢者に限らない消費者への注意喚起です。」**へ調整。主資料が相談事例と助言であることを正確に伝えるため。国民生活センターの公式HTML、PDF全5頁、全国の相談先案内を2026-12-07に実際に読んで照合した。

三つの質問、五欄メモ、家族の声かけ等は編集提案と明示。回収保証・専門家監修・架空の著者を追加していない。既存の実在する関連記事4本へリンクし、CTAは国民生活センター公式案内を使用。受付方法・条件・時間を転載せず公式確認へ誘導する。

### SEO・日付・公開管理

- `robots` は `noindex, follow` を1件設定。
- canonical / og:url / Article mainEntityOfPage / BreadcrumbListは、既存下書き方式の公開予定URL `https://shukatsu-guide.jp/column/fraud-recovery-contract-checklist/` で統一。正式なcolumn側のページは作成していない。
- title、description、OGP、Twitter Card、Article、BreadcrumbList、FAQPageを実装。FAQ3件のDOMとJSON-LDは同一。検索結果でのFAQ表示は保証しない。
- Articleの `datePublished` / `dateModified` は未設定。画面とSEO台帳は「未定」。12/1の資料公表日と12/7の制作・確認日から記事日付を作っていない。
- `sitemap.xml` は既存内容とバイト一致で、新下書きは非掲載。公開ページからの導線を追加していない。
- inventory / keyword-map / editorial-calendar / internal-link-mapを下書きとして追加。automation-stateはpending_review_tasksに1件追加し、公開実績や週次実行履歴は変更しない。

## 画像

指定PNGを既存方式の `public/images/shukatsu/` に取り込み、本文用WebP3点とOGP1点を作成。本文が実際にWebPを参照する。

| ファイル（同ディレクトリ） | 実寸 | 形式 | 容量 |
|---|---:|---|---:|
| `fraud-recovery-contract-hero.png` | 1672×941 | PNG | 1,989,653 bytes（約1.90 MiB） |
| `fraud-recovery-contract-hero-640.webp` | 640×360 | WebP | 24,898 bytes（約24.3 KiB） |
| `fraud-recovery-contract-hero-960.webp` | 960×540 | WebP | 42,520 bytes（約41.5 KiB） |
| `fraud-recovery-contract-hero-1600.webp` | 1600×900 | WebP | 85,068 bytes（約83.1 KiB） |
| `fraud-recovery-contract-ogp.webp` | 1200×630 | WebP | 64,700 bytes（約63.2 KiB） |

- 原本SHA-256：`afb2c720d22a2e6434f05fbf8c20ba10f6bdf2d8448964698e50be29e236b246`。ZIP内の元画像と保存PNGはバイト一致。
- PillowのImageOps.fit / LANCZOSで変換。本文は16:9へ統一し、原本の上下を各0.25px相当だけ調整。全サイズで同じ構図を使い、縦横を引き伸ばしていない。
- OGPは縦方向の上寄せ（centering 0.25）で1200×630へトリミング。両人の顔・手・資料が残ることを派生画像の目視で確認。原本・640px版も目視した。新規生成や外部画像取得はしていない。
- alt：`自宅で家族と一緒に相談用の資料を確認するシニア女性`。
- `width="1600" height="900"`、CSS `aspect-ratio:16 / 9`、`width:100%; height:auto` で画像領域を確保。
- `srcset` は640w/960w/1600w。`sizes="(max-width: 760px) calc(100vw - 36px), 724px"` は共通記事コンテナーの幅と余白に対応する。
- `loading="eager" fetchpriority="high" decoding="async"`。このページは本文冒頭の画像1点で、下方の追加画像はない。
- OGP / Twitter / Article ImageObjectは同じ1200×630派生を参照。
- スマホだけの追加切り抜き指定はないことをCSSで確認。**スマホの実描画、実際のsrcset選択、CLS、SNS側のOGP取得は未確認**。

## 検証コマンドと結果

専用の `package.json`、lockfile、ビルドツール、lint設定、TypeScript設定は存在しない。既存構成は手書き静的HTMLで、READMEが指定する `node tools/check-site.js` がサイト検証の入口。

| コマンド / 確認 | 結果 |
|---|---|
| `node tools/check-site.js` | 成功。HTML 70、内部リンク2,377。内部リンク/アンカー、主要タグ、JSON-LD構文、FAQ/パンくずDOM整合、sitemap/台帳整合、下書きnoindex等を検証 |
| `node tools/check-click-tracking.js` | 成功。出力：public HTML 66 / affiliate links 38 / CTAs 13 / products 12 |
| `python3 tools/agent-harness/test_runner.py` | 共通ハーネス内で成功。4 tests / OK |
| `git diff --check` | 成功。差分の空白エラーなし |
| `python /workspace/scratch/c4c1fe6f80d9/evidence/check_draft.py` | 成功。39アサーション。原稿保持、画像実寸とハッシュ、未公開設定、台帳、既存資産の保護、HEAD維持等 |
| `python3 tools/agent-harness/run.py --output /workspace/scratch/c4c1fe6f80d9/evidence/harness` | **総合blocked（終了コード1）**。harness-regression / site / click-tracking の3項目はpassed。dirty_before/after=trueが総合非合格の理由。ユーザーのコミット禁止を守るため未コミットのまま保持 |
| build / lint / 型チェック | **未定義・未実行**。成功とは扱わない。検証だけのために新しい依存や設定を追加していない |
| Playwrightのローカルブラウザー起動 | 失敗。`/usr/bin/chromium`の起動スクリプトは存在するが、ブラウザー実体`/usr/lib/chromium/chromium`がない |
| `python -m playwright install chromium --only-shell` | 失敗。公式配布先の取得がHTTP 403（実行環境の通信制限） |
| 接続ブラウザー / 代替ブラウザー | 接続元ブラウザーが利用不可。代替ブラウザーはローカル検証サーバーへ接続できず、エラーページの操作もURLポリシーで拒否。回避操作は行わない |
| 320 / 375 / 390px、PC実描画、メニュー/FAQ操作、CLS/LCP実測 | **未実行・未確認**。上記ブラウザー環境不足。合格値や速度を推定しない |
| iPhone Safari実機・SNSでのOGP表示 | **未実行・未確認**。実機・配信先確認を行っていない |

共通ハーネスの `report.json` と `summary.md` を確認済み。対象SHAは作業基点のmain、`release_ready=false`。未コミット変更のSHA-256と検証結果を `verification.json` に記録した。独立レビューでも原稿保持・下書き・画像・SEOの重大指摘なし。

### 既存ページへの回帰

開始時の全既存ファイルのハッシュと照合し、変更対象以外に差分がないことを確認。既存公開HTML（エラーページを含む）64ファイル、共通CSS/JS、既存画像、sitemapはすべて元のまま。公開ページから本下書きへのリンクは0件。既存ページの実描画回帰はブラウザー制約により未実行。

## 変更ファイル一覧と理由

既存8ファイルへの追記と新規11ファイル。既存記事・共通デザイン・ルーティング・画像は変更しない。

| ファイル | 変更理由 |
|---|---|
| `drafts/fraud-recovery-contract-checklist/index.html` | 未公開記事、指定画像、関連リンク、SEO/構造化データ |
| `public/images/shukatsu/fraud-recovery-contract-hero.png` | 指定原本のバイト一致保存 |
| `public/images/shukatsu/fraud-recovery-contract-hero-640.webp` | 本文用640×360配信画像 |
| `public/images/shukatsu/fraud-recovery-contract-hero-960.webp` | 本文用960×540・src既定画像 |
| `public/images/shukatsu/fraud-recovery-contract-hero-1600.webp` | 本文用1600×900配信画像 |
| `public/images/shukatsu/fraud-recovery-contract-ogp.webp` | 同一画像からのOGP1200×630 |
| `docs/seo/content-inventory.csv` | 未公開・日付未定の1行追加 |
| `docs/seo/keyword-map.csv` | 追加契約確認に特化した検索意図と未公開状態の1行追加 |
| `docs/seo/internal-link-map.csv` | 下書きから実在する4記事への関連記事リンクを記録 |
| `docs/seo/editorial-calendar.csv` | 公開日を決めず、確認待ちの作業として登録 |
| `docs/seo/automation-state.json` | pending_review_tasksのみ1件追加 |
| `docs/seo/source-policy.md` | 公式資料の照合と編集提案の区別を追記 |
| `docs/seo/ymyl-review-queue.md` | 人手確認事項・専門家未確認・未公開状態を追記 |
| `docs/seo/run-log.md` | 作業範囲・検証結果・未実施項目を記録 |
| `docs/seo/fraud-recovery-contract-checklist/article-draft.txt` | 添付原稿原本の保存 |
| `docs/seo/fraud-recovery-contract-checklist/image-manifest.json` | 実寸・形式・容量・SHA-256・変換条件 |
| `docs/seo/fraud-recovery-contract-checklist/source-review.md` | 出典確認・重複判定・内部リンク・人手確認事項 |
| `docs/seo/fraud-recovery-contract-checklist/verification.json` | 実行した検証結果と変更ファイルのハッシュ |
| `docs/seo/fraud-recovery-contract-checklist/implementation-review.md` | 本報告 |

## 法務・医療・税務の人手確認

- **法務**：専門家の業務範囲、取消し・解約・費用返還・回収可能性の表現、特定事業者の違法性を示唆していないかを確認。結果保証を加えない。受付方法・条件は公式リンクを確認する。
- **医療**：認知症や判断能力低下を被害原因と決め付けない。現在の原稿は診断・治療を扱わないが、追記時は医療職に確認する。
- **税務**：被害金・費用の控除を保証しない。現在の原稿は税務判断を扱わない。追記時は税理士等に確認する。
- **編集・画像**：生成画像の細部・利用条件・第三者類似と、本人を責めない表現を運営者が最終確認する。専門家レビューは未実施。

今回の未公開状態はユーザーの明示指定による。専門家レビュー未実施だけを新しい公開禁止ルールとはしていない。公開を進める場合の作業は、ユーザーの別途指示後に、実公開日の確定、columnへの配置、noindex解除、公開導線・sitemap・台帳・Article日付の同期、ブラウザー実描画と公式リンクの再確認を行うこと。現時点では進めず、確認待ちで停止する。
