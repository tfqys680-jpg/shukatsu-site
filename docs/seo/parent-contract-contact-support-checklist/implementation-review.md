# 実装・検証報告（2026-12-12 / Asia/Tokyo）

指定ZIPの記事を既存の静的HTML方式でローカル下書きとして実装。確認待ち。公開・デプロイ・コミット・プッシュ・PR作成・マージはすべて未実施。

## 作業場所と基準

- リポジトリ：`/workspace/scratch/e0c85dc17895/shukatsu-site`
- 既存リポジトリのクリーンなコピーをこの作業場所へ複製し、origin/mainをfetch。既存の他作業場所（未コミット変更ありを含む）は変更していない。新規サイトは作成していない。
- 基準SHA：`8d28d79595dd2d457122877a693499b4cb7f207c`
- ローカルブランチ：`codex/parent-contract-contact-support-20261212`
- AGENTS.md、CLAUDE.md、README.md、ハーネス説明、SEO戦略、出典方針、台帳、検証設定を確認。package.json・lockfileは存在しない。手書きHTML・GitHub Pagesの既存構成。

## 記事

- 実パス：`drafts/parent-contract-contact-support-checklist/index.html`
- SEOタイトル：親の契約トラブルに気づいたら｜電話・アプリで困ったときの確認メモ
- 下書き作成日：2026-12-12 JST。公開日は未定。
- canonical・OGP URL・ArticleのmainEntityOfPageは既存draft方式どおり将来の正式URL `https://shukatsu-guide.jp/column/parent-contract-contact-support-checklist/`。まだ正式ルートのファイルは作っていない。
- `noindex`。公開記事一覧・新着・親の終活ハブ・sitemapは変更せず、未公開記事への公開元リンクなし。台帳に下書きとして登録。
- Article・BreadcrumbList・FAQPageを既存方式で設定。FAQは原稿の3件と可視DOMが一致。FAQ見出しは既存デザインのsummaryへ移した。架空著者・監修者・レビュー実績なし。著者は既存どおりサイト運営者。
- ArticleのdatePublished・dateModifiedは未設定。公開承認後に実際の公開日/更新日を設定する手順をHTMLコメントに記載。
- 原稿の本文・H2/H3・チェックリスト・FAQ3件・CTA・出典を保持。相談期間に2026年を補った。編集指示を読者向け本文に混入させず、CTAの内部リンクは実在記事に置換。一般情報・編集提案・法務レビュー未実施の注意を補足。
- 今回のZIPの02/04を原本として保持。01-news-briefの5ニュース、過去の介護事故・年金給付金の本文は使用していない。
- 検索意図は電話/アプリで連絡が進まない親への家族支援。強い重複なしと判断。比較対象と出典照合・人の確認事項はsource-review.md参照。

## 画像

既存方式を優先し `public/images/shukatsu/` へ配置。Sharp（利用可能な画像変換ツール）で変換。元PNGはZIPとバイト一致。別画像生成・外部画像取得なし。

| 実パス（リポジトリ相対） | 形式 | 寸法px | 容量bytes |
|---|---|---|---:|
| public/images/shukatsu/parent-contract-contact-support-hero.png | PNG原本 | 1672×941 | 2,127,235 |
| public/images/shukatsu/parent-contract-contact-support-hero-640.webp | WebP | 640×360 | 25,674 |
| public/images/shukatsu/parent-contract-contact-support-hero-960.webp | WebP | 960×540 | 48,478 |
| public/images/shukatsu/parent-contract-contact-support-hero-1600.webp | WebP | 1600×900 | 104,078 |
| public/images/shukatsu/parent-contract-contact-support-ogp.webp | WebP | 1200×630 | 71,522 |

本文は16:9へのごく小さい中央調整。OGPは切り抜きなしのcontain・左右に背景余白、元画像全体を保持。原本と変換OGPを画像ビューアで目視し、顔・手元の欠落なし。ページ上の実描画は未確認。

imgは960×540の実寸属性とaspect-ratio 16/9、width:100%/height:autoで領域確保。srcsetは640/960/1600w、sizesは既存コンテナに合う `(max-width: 760px) calc(100vw - 36px), 724px`。ファーストビューのLCP候補のためeager・fetchpriority=high・decoding=async。srcset選択を優先して重複preloadは追加せず。指定altをそのまま使用しAI生成をキャプション表示。CLSを軽減する設定だが測定済みとは扱わない。

## 検証

| コマンド/確認 | 結果 |
|---|---|
| node tools/check-site.js（実装前） | 成功：HTML71、内部リンク2430 |
| node tools/check-site.js（最終ハーネス内） | 成功：HTML72、内部リンク2467。内部リンク/アンカー/タグ、JSON-LD、FAQ/パンくずDOM一致、title重複、H1、sitemap/draftの検査 |
| python3 tools/agent-harness/test_runner.py（最終ハーネス内） | 成功 |
| node tools/check-click-tracking.js（最終ハーネス内） | 成功。既存計測の回帰なし |
| python3 tools/agent-harness/run.py --output ../parent-contract-harness-final | 終了コード1・総合blocked。構成3検査は全て成功。ユーザー指定で未コミット変更を維持しているためdirty_before/after=true、ハーネス仕様どおり非合格。対象SHAは基準SHA、作業ツリーを検査。結果のコピーはharness-report.json/summary.md |
| git diff --check | 追加CSVのCRLFを修正後に成功 |
| 静的追加確認 | 成功。原稿本文保持、指定PNG一致、画像5件の実寸、noindex、日付未設定、canonical、FAQ3、公開一覧/sitemap非掲載等。static-verification.json参照 |
| ビルド・lint・型チェック | 専用設定なし（package.json/lockfile/型定義のあるアプリ構成なし）。上記既存サイト検査を実施 |
| デスクトップ/320/375/390px実描画・CLS | 未完了。/usr/bin/chromiumの参照先に実行本体なし。Playwright公式ChromiumダウンロードはHTTP 403で失敗。代替クラウドブラウザもローカル8765へERR_CONNECTION_REFUSED。表示成功・CLS=0とは報告しない |
| 外部出典 | [1]〜[3]公式HTML取得成功。本文の使用事項を確認。source-review.md参照 |

画像の元/OGP目視と、ページの画面幅ごとの目視は別の検証。ブラウザ不足による表示・CLS未検証と、人の法務・人物表現確認を残して確認待ち。

## 変更ファイル一覧

既存ファイルの更新：

- docs/seo/content-inventory.csv
- docs/seo/keyword-map.csv
- docs/seo/internal-link-map.csv
- docs/seo/source-policy.md
- docs/seo/ymyl-review-queue.md
- docs/seo/run-log.md

新規ファイル：

- drafts/parent-contract-contact-support-checklist/index.html
- public/images/shukatsu/parent-contract-contact-support-hero.png
- public/images/shukatsu/parent-contract-contact-support-hero-640.webp
- public/images/shukatsu/parent-contract-contact-support-hero-960.webp
- public/images/shukatsu/parent-contract-contact-support-hero-1600.webp
- public/images/shukatsu/parent-contract-contact-support-ogp.webp
- docs/seo/parent-contract-contact-support-checklist/02-lp-article.txt
- docs/seo/parent-contract-contact-support-checklist/04-image-and-review.txt
- docs/seo/parent-contract-contact-support-checklist/source-review.md
- docs/seo/parent-contract-contact-support-checklist/static-verification.json
- docs/seo/parent-contract-contact-support-checklist/harness-report.json
- docs/seo/parent-contract-contact-support-checklist/harness-summary.md
- docs/seo/parent-contract-contact-support-checklist/implementation-review.md

公開時は正式ルートへの移動、noindex解除、公開日設定、記事一覧・sitemap・台帳同期と再検証が必要。今回その操作は実行していない。
