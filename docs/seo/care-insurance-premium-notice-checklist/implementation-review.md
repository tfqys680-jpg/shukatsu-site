# 介護保険料の通知書確認記事・実装報告

確認日：2026年11月30日（日本時間）。状態：ローカル下書き・確認待ち。

## 実装と範囲

- 記事：`drafts/care-insurance-premium-notice-checklist/index.html`。
- 公開予定URL：`https://shukatsu-guide.jp/column/care-insurance-premium-notice-checklist/`。現在このURLへ公開していない。
- `AGENTS.md`→`CLAUDE.md`、README、SEO戦略、定期運用手順、出典ポリシー、レビュー台帳、共通ハーネスの指示と既存実装を確認。package.json・lockfileは存在せず、ビルドを必要としない手書き静的HTMLサイト。
- 最新main `bfc6f1777e6b78860c0fa399392c52f36cafcb83`を取得。着手時のgit statusはクリーン。既存記事・デザイン・共通CSS/JS・sitemapを変更していない。記事名・slugの未完了PR検索はいずれも該当なし。
- 本文・SEOタイトル・description・FAQ3件・チェックリスト・CTA・出典は添付原稿から実装。原稿末尾のClaude Code用プロンプト、編集用指示、news-brief.txtは本文に混入させていない。原稿と画像情報を原本のまま保全。
- 共通ヘッダー・パンくず・目次・本文・FAQ開閉・CTA・関連記事・フッターは既存記事に合わせた。新記事のヘッダーは専門家監修と誤認させず「終活カウンセラー1級が運営」と表示。
- noindex、sitemap非掲載、既存公開ページからの導線なし。canonical/og:url/mainEntityOfPageは既存draft方式に従い公開予定URL。公開日・最終公開更新日は「未定」、ArticleのdatePublished/dateModifiedを設定しない。原稿作成日を公開日に転用しない。公開前に実際の初回公開日・実質更新日を設定し、column移動・noindex解除・sitemap・導線・台帳を同期する必要がある。

## 重複と内部リンク

保険料通知書の5項目確認と第1号保険料の見直し報道の区別は、終活ノートの書き方、終活全般の費用整理、介護施設の食費・居住費の申請準備とは検索意図が異なるため独立記事とした。介護保険料とサービス利用時の費用・軽減認定を混同しない。

内部リンクは実在する以下4件。独立した老後資金計画記事は台帳上見当たらず、費用整理の既存記事を案内。未公開の共倒れ防止下書きや存在しない老後資金URLは使わない。

| URL | 用途 |
|---|---|
| `/articles/article02.html` | 終活ノートの記録方法・CTA |
| `/cost/` | 費用の整理 |
| `/column/care-facility-food-housing-cost-application-checklist/` | 介護施設費用の確認 |
| `/where-to-ask/` | 相談先 |

## 制度・一次資料

一次資料の原文を2026年11月30日に照合。出典番号は本文から各出典へリンク。

| 出典 | 確認結果 |
|---|---|
| 厚労省 `https://www.mhlw.go.jp/content/001772546.pdf` | Vol.1553・2026-11-26・第10期2027〜2029年度に向けた第1号保険料の検討。標準段階等の方向性は議論継続であり、個人の保険料決定ではない。通知の別項目に確定事項があるため、通知全体がすべて未決定とは書かない。 |
| 新宿区 `https://www.city.shinjuku.lg.jp/fukushi/file07_02_00006.html` | 正式名「介護保険料の決まり方」、2026-03-25更新。3年ごとの見直し・所得段階。出典名を実ページに合わせた。 |
| 新宿区 `https://www.city.shinjuku.lg.jp/fukushi/kaigo02_002038.html` | 2026-07-05更新。2025年中所得と原則2026-04-01の世帯状況、年度途中資格取得者は取得日の状況。新宿区の地域例として扱う。 |

制度の事実・一般説明と、手順・家族での整理・チェックリストという編集提案を本文で区別。一般情報・地域差・本人同意・個別の制度/税務判断の確認先・専門家レビュー未実施を明示。

未確認事項：公開時点の法令・自治体案内の変更、個人の所得/住民税課税状況と保険料段階の判定、地域ごとの減免/猶予・期限、代理相談や委任の条件。これらの適用や軽減効果は保証しない。制度・税務の専門家レビューは未実施。治療・受診の助言は含まない。

## 画像・SEO・CLS対策

- 添付の実際のPNGを指定パスへ配置。SHA-256で原本とのバイト一致を確認。別画像の生成・取得なし。
- PNG実寸1672×941、2,162,821 bytes。PNGとOGPを目視確認。読める個人情報・ロゴは見当たらず。AI生成の架空人物と本文に明記。
- 既存方式と同じWebPを作成：640×360（28,404 bytes）、960×540（50,830 bytes）、1672×941（113,020 bytes）。微小な整数丸め以外は原比率、人物・手を切り抜かない。AVIFは既存記事の方式ではないため追加していない。
- `srcset` 640w/960w/1672w、`sizes="(max-width: 760px) calc(100vw - 36px), 724px"`。既存article-containerの最大760px・左右18pxに対応。
- `width="1672" height="941"` と幅100%・height:autoにより読み込み前に領域を確保。ファーストビューのLCP候補のため `loading="eager" fetchpriority="high" decoding="async"`、遅延読み込みなし。
- OGPは1200×630（74,926 bytes）。全体を収めて左右に各約40pxの余白を置き、人物・手・書類を切らない。OGP画像そのものは目視確認済み、SNSサービス上のカード表示は未確認。
- 指定alt、title/description/canonical/OGP/Twitterカード、Article/ImageObject、BreadcrumbList、FAQPageを実装。FAQの画面本文とJSON-LDは機械照合済み。FAQ検索表示は保証しない。
- ブラウザー描画でのCLS実測・スマホ320/375/390pxおよびPCの表示、画像の実読み込み、文字あふれ、FAQ/メニュー操作は未検証。レスポンシブ画像とCLS予約領域のコード検査を、実画面合格と扱わない。

## 実行コマンドと結果

以下はリポジトリルートを起点。検証対象は未コミットの作業ツリー。

| コマンド/確認 | 結果 |
|---|---|
| `git status --short`（着手時） | クリーン |
| `node tools/check-site.js` | 成功。HTML67件・内部リンク2273件。リンク/アンカー、タグ、JSON-LD、FAQ/パンくず表示一致、サイトマップ・台帳整合を検査。 |
| `node tools/check-click-tracking.js` | 成功。共通main.jsに必要な既存gtag初期化を維持。初回に初期化不足で失敗し修正後通過。 |
| `python3 tools/agent-harness/test_runner.py` | 4テスト成功。 |
| `python3 tools/agent-harness/run.py --output /workspace/scratch/7c0ebe842623/care-premium-harness` | 内部チェック3件passed。全体blocked・dirty_before=true。ユーザーのコミット禁止を守ったため。成功/公開可能とは報告しない。 |
| `git diff --check` | 成功。 |
| Pillow画像寸法・SHA-256・JSON-LD・noindex・日付未設定の静的検査 | 成功。`static-verification.json`参照。 |
| `node /workspace/scratch/7c0ebe842623/browser-check.cjs`（Playwright） | 失敗。`/usr/lib/chromium/chromium`が存在せず起動不可。実画面検証結果なし。 |
| `node "$CODEX_PRIMARY_RUNTIME_NODE_MODULES/playwright/cli.js" install chromium` | 失敗。配布サーバーHTTP403。ブラウザーを追加できず。 |
| build・lint・型チェック | package.json・lockfile・ビルド/リンター/型チェック設定が存在しないため該当コマンドなし。既存の静的サイト検査を実行。 |

ハーネスの`summary.md`と`report.json`を確認し、本フォルダーに`harness-summary.md`・`harness-report.json`として保全。記録SHAは取得した既存HEADを示し、今回の変更に対応するコミットは存在しない。

## 変更ファイル一覧

既存ファイルへの追記は4件。無関係な本文、共通CSS/JS、公開導線、sitemapは変更なし。

- `docs/seo/care-insurance-premium-notice-checklist/article-draft.txt`
- `docs/seo/care-insurance-premium-notice-checklist/harness-report.json`
- `docs/seo/care-insurance-premium-notice-checklist/harness-summary.md`
- `docs/seo/care-insurance-premium-notice-checklist/image-details.txt`
- `docs/seo/care-insurance-premium-notice-checklist/implementation-review.md`
- `docs/seo/care-insurance-premium-notice-checklist/static-verification.json`
- `docs/seo/content-inventory.csv`
- `docs/seo/keyword-map.csv`
- `docs/seo/source-policy.md`
- `docs/seo/ymyl-review-queue.md`
- `drafts/care-insurance-premium-notice-checklist/index.html`
- `public/images/shukatsu/care-insurance-premium-notice-hero-1672.webp`
- `public/images/shukatsu/care-insurance-premium-notice-hero-640.webp`
- `public/images/shukatsu/care-insurance-premium-notice-hero-960.webp`
- `public/images/shukatsu/care-insurance-premium-notice-hero.png`
- `public/images/shukatsu/care-insurance-premium-notice-ogp.webp`

公開・デプロイ・コミット・プッシュ・PR作成・マージは一切実施せず、確認待ちで停止。
