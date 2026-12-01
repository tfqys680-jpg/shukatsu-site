# 未公開記事の実装確認記録

判定：新規下書きとして実装済み、確認待ち。公開操作・コミット操作は未実施。

## 起点・重複判定

- 専用checkout：`/workspace/scratch/8eab40573142/shukatsu-site`。base main：`45bd01dce285c51d29c0a63be11f30850c236df9`。初期git statusはclean。他checkoutを変更せず保護。
- AGENTS.md、CLAUDE.md、README、共通ハーネス、SEO戦略・ルーチン、source-policy・公開管理台帳と既存記事を確認。
- package.json・ロックファイルは存在せず。HTML直書き・GitHub Pagesルート配信、ビルド工程なし。専用build/lint/型チェック設定なしのためnpmコマンドは実行対象なし。
- 同テーマのopen PR検索（dementia research）は0件。既存記事の研究/SGLT2/認知症記述、inventory・keyword-mapを照合。介護会話記事は「初めて話す準備」、ACP記事は「医療・ケアの希望共有」、共倒れ防止draftは「介護分担と支援」。本稿は「研究の根拠段階と実際の治療の違い」が主意図で独立性あり。既存記事の統合・削除なし。

## 本文とSEO

- 添付article-draft.txtのSEOタイトル・description・導入・H2/H3・本文・FAQ3件・チェック5項目・CTA・出典を保持。文中の出典を参照アンカー化。編集指示の文、末尾のClaude用プロンプト、news-brief.txtを本文に含めていない。
- 公開抄録のみ確認・全文未確認を明記。発表2026-11-18と論文2026-10-30を区別。患者への効果・安全性は未確定、自己判断での投薬変更を促さず医療者へ。架空の医師監修なし。
- 既存の共通CSS・ヘッダー・フッター・目次・FAQ/details・js/main.js・計測方式を使用。
- title/description/canonical/OGP/Twitter、Article/ImageObject、BreadcrumbList、FAQPage設定。FAQ表示とJSON-LD一致はcheck-siteで確認。著者は既存運営者名で医療監修を表示しない。
- `drafts/dementia-research-news-family-checklist/index.html`、noindex、sitemap非掲載、公開導線なし。公開予定canonical/og:url/mainEntityOfPageは既存draft仕様と同じ`/column/dementia-research-news-family-checklist/`。canonicalは現時点で公開ページが存在するという意味ではない。
- 公開日・最終公開更新日は未定、ArticleのdatePublished/dateModifiedは未設定。2026-12-01は原稿・下書き内容の更新日としてのみ表示。公開時は実際の初回公開日・実質更新日を本文/Article/台帳に設定する。
- inventory/keyword-mapは予定URLを「下書き」と明記する既存規則に準拠。公開URLのsitemapには登録しない。終活ノート(article02)・介護会話記事・30項目に実在リンクを設定。

## 画像

- 添付の生成済みPNGをそのまま使用、新規生成・外部取得なし。目視で人物・タブレット・ノート・文字/ロゴ/透かしのない場面を確認。指定altとAI生成架空人物の表示あり。
- 既存記事と同じPillowによるWebP方式、quality82、method6。AVIFは既存方式にないため追加せず。本文は原比率、width1672/height941・width100%/height:autoで枠を確保。640/960/1672のsrcset、sizesは760pxまで100vw-36px、それ以降724px（共通article-containerの内幅）に対応。
- ファーストビューのLCP候補としてloading=eager/fetchpriority=high/decoding=async、遅延読込なし。
- OGPは1200×630。人物・手を切らず全体を収め、背景同系色の余白を左右に付けるcontain方式。OGPを目視確認、顔・手・タブレット・ノートが保持される。各SNS側での追加トリミング・キャッシュは未検証。

| ファイル | 実寸 | bytes |
|---|---|---:|
| dementia-research-news-family-hero-1672.webp | 1672×941 | 78304 |
| dementia-research-news-family-hero-640.webp | 640×360 | 19864 |
| dementia-research-news-family-hero-960.webp | 960×540 | 37008 |
| dementia-research-news-family-hero.png | 1672×941 | 1948037 |
| dementia-research-news-family-ogp.webp | 1200×630 | 53868 |

## 検証と制約

| 実行コマンド/検査 | 結果 |
|---|---|
| `node tools/check-site.js` | 成功（HTML68、内部リンク2307）。タグ/アンカー/内部リンク/JSON-LD/FAQ・パンくずDOM一致/title/H1/sitemap/draft noindex |
| `node tools/check-click-tracking.js` | 成功。初回にgtag定義欠落を検出し、既存計測コードを戻して再実行で成功 |
| `python3 tools/agent-harness/run.py --output /workspace/scratch/8eab40573142/harness-final` | 各3チェック成功。総合blocked（未コミット差分）。ユーザーのコミット禁止のためコミット済みSHAでの最終合格とは扱わない |
| CUA Chromium：320/375/390px iframe | 画像欠落0・横はみ出しなし。表示スクリーンショットを目視、375pxでメニューとFAQ開閉を確認 |
| buffered layout-shift observer | 初回読み込みCLS0（3サイズ、通常速度、iframe内）。実利用データやiPhone実機の成績を保証しない |
| 画像 | PNGとWebP実寸検査・hero/OGP目視、ブラウザー内srcset選択とロード確認 |
| 外部出典 | 研究機関本文取得成功。出版社DOIページ取得不可。PubMed公開抄録と日付は検索取得経由で照合、直接openでは抄録が返らず。全文未確認 |

専用build/lint/型チェック設定なし。iPhone Safari実機、低速回線・低速CPU、SNSカード実配信は未検証。ブラウザー検証用HTMLはサイトソースに残さずscratchへ退避。検証用プレビューのみ起動し、本番へ送信していない。

`git diff --check`成功。追加の静的照合で原稿の導入/H2/H3/全本文段落の保持、FAQ3件、公開日未設定、sitemap非掲載、column未作成を確認。

## 公開前の確認事項

- 医学：研究方法・人の脳データと投薬試験の違い、患者への効果・安全性が証明されたと誤読させない説明を医療知識のある担当者が確認。独立した医学的評価・論文全文確認・専門家レビューは未実施。承認・適応を追記する場合は最新公式情報を別途確認。
- 法務：実際の掲載形態の医療広告等の該当性、医薬品販売・紹介への誤認、AI画像の生成サービス利用条件・第三者権利・実在人物との類似。専門家レビュー未実施。
- 税務：本稿に税務助言なし。医療費控除・保険給付を追加する場合のみ別途確認。
- 公開時の操作：ユーザーの許可後、drafts→column・noindex解除・実公開日/実質更新日・sitemap・導線・台帳を同期し再検証。現時点では実施しない。

## 変更ファイル一覧

- `docs/seo/automation-state.json`
- `docs/seo/content-inventory.csv`
- `docs/seo/dementia-research-news-family-checklist/article-draft.txt`
- `docs/seo/dementia-research-news-family-checklist/browser-verification.json`
- `docs/seo/dementia-research-news-family-checklist/harness-report.json`
- `docs/seo/dementia-research-news-family-checklist/harness-summary.md`
- `docs/seo/dementia-research-news-family-checklist/image-details.txt`
- `docs/seo/dementia-research-news-family-checklist/implementation-review.md`
- `docs/seo/editorial-calendar.csv`
- `docs/seo/internal-link-map.csv`
- `docs/seo/keyword-map.csv`
- `docs/seo/run-log.md`
- `docs/seo/source-policy.md`
- `docs/seo/ymyl-review-queue.md`
- `drafts/dementia-research-news-family-checklist/index.html`
- `public/images/shukatsu/dementia-research-news-family-hero-1672.webp`
- `public/images/shukatsu/dementia-research-news-family-hero-640.webp`
- `public/images/shukatsu/dementia-research-news-family-hero-960.webp`
- `public/images/shukatsu/dementia-research-news-family-hero.png`
- `public/images/shukatsu/dementia-research-news-family-ogp.webp`
