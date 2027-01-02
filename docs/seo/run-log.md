# 実行ログ（run-log）

## 2026-12-29 福祉用具レンタル料金の確認（公開承認済み）

- 運営者指定の原稿と画像を照合し、/column/welfare-equipment-rental-price-checklist/ を公開用に実装。商品コードと利用月をそろえ、貸与価格・全国平均・上限・自己負担を区別する。通信機能付き用具の給付条件や介護費用の分担とは検索意図を分けた。
- Vol.1566と12月28日更新の価格表、テクノエイド協会の2027年1月1日時点のコード一覧を再取得。2027年4月貸与分から適用予定。専門家レビュー未実施。詳細は source-policy.md、ymyl-review-queue.md に記録。
- トップ新着・全記事、親の終活ハブ、通信機能付き福祉用具の関連記事とsitemap・台帳を同期。既存記事はリンク追加のみで実質更新日は維持。検証結果は公開PRと共通ハーネスの実行記録を参照。

## 2026-12-28 死亡後の手続き2記事・SEO/AEOの承認待ちローカル修正

- 最新main `65276fc76cdb57a02861d5391e4e5b315c4a70bf` を独立cloneで取得。開始時clean、ローカルブランチ `codex/seo-death-procedures-local-20261228`。指定2記事のBlob一致。未完了PR #112（head `e2fb3c1e9b96b8b6865da8b4ff03facc1388e0d7`）は対象HTMLとの重複なし、共有台帳の差分も非重複。他作業の既存差分は変更していない。
- `articles/article15.html` は期限別の総合ガイド、`column/bereavement-procedures-family-checklist/index.html` は最初の確認・窓口・分担に役割を整理。title/H1/description、冒頭、本文、目次、相互リンク、Article・BreadcrumbList・既存FAQPageを整合。2026-12-14〜20の4/3表示・各0クリックという少数データから、効果・競合は判定しない。
- 公式資料の本文と検索結果を再照合。法務省2主資料は直接取得HTTP 403、公式検索結果と他の公的情報で照合し注意を記録。京都市の別発表と死亡届案内を直接確認、国税庁令和8年分申告案内はHTTPS 200。詳細はsource-policy。法務・税務等の専門家レビューは未実施。
- 既存公開URL・公開日・index状態を維持。2026-12-28は実質編集日としてdateModified・sitemapの既存2行・台帳へローカル候補値を反映。実際の公開時に再確認。automation-state・編集カレンダー・他記事HTML・共通CSS/JS・画像・PDFは変更なし。
- check-site（79 HTML・2,768内部リンク、変更前2,759）、check-click-tracking（75公開HTML・38 affiliate・13 CTA・12 products）、ハーネス回帰4件、メタデータ/FAQ/目次/既存部品/sitemap 73 URL整合、git diff --check成功。ハーネス個別3チェックpassed、未コミットなので総合blocked（release_ready=false）。build/lint/型チェックは設定なし。
- localhostのChromiumで320/375/390/1360px×2ページの描画・ナビ/目次/ページ先頭/相互リンク、BのFAQと表の横スクロールを検証。画像・ページ横幅異常、ローカルHTTP/JSエラーなし。外部通信を遮断。スマホ実機・本番GA配信・検索表示・SNS OGPは未確認。
- 公開・デプロイ・コミット・プッシュ・PR作成/更新・マージ・Search Console変更は未実施。承認待ちで停止。トップ・親の終活ハブの旧タイトルの導線は候補として報告のみ。

### 2026-12-28 公開承認反映・PR前の再検証

- 運営者による「法務省の公式資料の再確認とスマートフォンでの最終表示確認を行い、問題がなければコミット、プッシュ、PR作成、マージ、本番公開」の明示承認。対象2記事のみ、ブランチ＋PR・CIを経て公開する。
- 法務省HTML直接取得は再度403。法務省掲載PDF本文3点、e-Gov戸籍法・不動産登記法のAPI原文（HTTP 200）、公式検索結果と京都市本文で再照合。相続人申告登記の注意とPDFリンクを補足。専門家レビューは未実施、既存注意事項維持。更新日2026-12-28を最終確認。
- 最終ローカル実描画で320px幅の目次移動先が固定ヘッダーに隠れる既存問題を発見。対象2記事だけに374px以下のscroll-padding-top補正を追加し、320/375/390/1360px×2記事で再検証、8/8合格。見出しが隠れないことを追加検査。共通CSS/JS・他記事は無変更。スマホ実機ではなくビューポート検証、GA4外部送信は遮断。
- check-site（79 HTML、2768内部リンク）・check-click-tracking・構造化データ/OGP/既存機能・diff check合格。開始時点の最新mainとPR #112に対象記事の競合なし。コミット後の共通ハーネス・PR CIと公開確認は別途実行する。

## 2026-12-11 親の足の傷と受診相談の準備・未公開ローカル実装

- 最新main `7dc2a0ac0485a6ed739e3dc2cb8fb9d1db7652af` を新規cloneで取得し、開始時clean。ローカルブランチ `claude/draft-parent-foot-health-consultation-20261211`。同目的のリモートブランチなし（未完了PR一覧はAPI未接続で未取得）。
- `drafts/parent-foot-health-consultation-checklist/index.html` を新規実装。検索意図の強い重複なし（認知症研究ニュース・介護の話し始め方とは目的が異なる）。原稿を保持し、年の明記とH3を裏付ける1文の追加のみ調整。
- 指定PNG原本を保持し、WebP800/1600とOGP1200×630に実使用。noindex・日付未定・sitemap非掲載・公開側の導線なし。公開HTML・共通CSS/JS・既存画像・sitemapは無変更。
- 研究発表ページ・論文の抄録/書誌・糖尿病情報センター・フットケア外来を確認。論文本文は未確認、研究発表ページの編集用表示は公開前に再確認。専門家レビュー未実施を本文に明記。
- check-site（HTML71・内部リンク2418）、check-click-tracking、回帰4 tests成功。共通ハーネス3チェックpassed、未コミット差分により総合blocked/終了1。ヘッドレスChromeで320/375/390/1280pxの横はみ出しなし・CLS0・画像404なし。build/lint/型チェックは設定なしで未実行、実機・SNSのOGPは未確認。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージ未実施。確認待ちで停止。詳細は `parent-foot-health-consultation-checklist/implementation-review.md` と `source-review.md`。

### 2026-12-11 親の足の傷の記事・公開操作の承認反映

ユーザーが公開・コミット・PRを明示指示。push権限付きの新規clone（main `7dc2a0a`）でブランチ `claude/parent-foot-health-consultation-20261211` を作成し、下書きを `column/` へ移動、noindex解除、公開日・更新日2026-12-11、sitemap・台帳・トップ新着（最新3本を維持し認知症研究ニュース記事は全記事一覧に残す）・全記事一覧・親の終活ハブを同期。本文・画像は下書きから不変。検証結果・PR・マージは `parent-foot-health-consultation-checklist/publication-review.md` とPR本文に記録。

## 2026-12-07 被害回復の追加契約確認・未公開ローカル実装

- 最新main `e8d08e88a6cb1c36123a18900b640311637ed602` を専用cloneへ取得し、開始時clean。ローカルブランチ `codex/draft-fraud-recovery-20261207`。同目的の未完了PRなし。別作業の未コミット差分は無変更。
- `drafts/fraud-recovery-contract-checklist/index.html` を新規実装。検索意図の強い重複なし。原稿の導入・見出し・本文・6チェック・FAQ3・CTA・出典を保持し、全世代向け注意喚起の表現を1か所精度調整。news-briefは本文に不使用。
- 指定PNG原本を保持し、WebP640/960/1600pxとOGP1200×630に実使用。noindex・日付未定・sitemap非掲載・公開側の導線なし。公開HTML・共通CSS/JS・既存画像・sitemapは無変更。
- 公式HTML/PDF5頁/相談先案内の本文照合。専門家レビュー未実施と編集提案を明示。国民生活センターの資料公表日を記事公開日に流用しない。
- check-site（HTML70・内部リンク2377）、check-click-tracking、回帰4 tests、下書き受入39アサーション、git diff --check成功。共通ハーネス3チェックはpassed、未コミット差分により総合blocked/終了1。ユーザーのコミット禁止を優先。
- build/lint/型チェックは設定未定義。ブラウザー実体不足・公式配布先HTTP403・代替ブラウザーのローカル接続不可により、モバイル/PC実描画・CLS/LCP・実機確認は未実施。成功とは記載しない。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージ未実施。確認待ちで停止。全変更ファイル、画像の実寸/容量、証跡、人手確認事項は `fraud-recovery-contract-checklist/implementation-review.md` と同フォルダーの資料を参照。

## 2026-09-21（週次・定期実行・隔週大幅更新）

- 実行日時: 2026-09-21 09:07 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-09-21（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（69aa145）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認
  - オープンPR #43（`codex/draft-mimoto-hosho-keiyaku-checklist`、2026-09-19作成、ドラフト）: 身元保証サービスの契約前チェックリスト下書きで、本セッションの対象（article11の大幅更新）とは扱う記事・範囲とも重複しないことを確認。重複作業なし
  - `claude/seo-weekly-*` の自動運用ブランチはリモートに残っておらず（過去分はマージ・クローズ済み）、新規ブランチ名の衝突なし
- 判定: 編集カレンダーの次回未着手タスクは2026-09-28〜10-02（article06のデジタル終活チェックリスト化）で今週は対象外。サイト全体の障害・リンク切れ・誤ったnoindex・ビルド失敗（優先順位1）、重大な誤解を招くYMYL情報の放置（優先順位2）はいずれも確認されず。前回大幅更新（2026-08-10 article05）から本日で42日経過し、隔週の大幅更新基準（14日）を大幅に超過していたため、本プロンプト5章の優先順位1位「終活チェックリスト」（article11）の大幅更新に今回着手した（2026-08-24・2026-09-07の両実行で「次回最優先」として見送られていた分）
- 実施した作業（`articles/article11.html` を大幅改修）:
  1. **一次情報の追加**: STEP1「借金・ローン・保証の有無」の項目に、article15で確認済み・司法書士/税理士レビュー待ちとして登録済みの一次情報（裁判所「相続の放棄の申述」、相続放棄・限定承認は原則3か月以内）を同一内容のまま転記し、記事内から直接一次情報URLへリンクできるようにした
  2. **会話例の新設（必須要素の充足）**: 「家族と共有する方法」章に会話例3パターン（書き始めを伝えるとき／年1回の見直しを誘うとき／親に自分のチェックリストを見せて誘うとき）を追加。実在の相談事例・体験談としてではなく、一般的な言い回しの例として記載（架空の実体験・相談事例の禁止に抵触しないよう、Q&A形式の会話例に留めた）
  3. **内部リンクの是正**: article11は柱記事だが、公開時期の違いにより/parent-shukatsu/siblings/・/parent-shukatsu/living-alone/・/cost/・/where-to-ask/（いずれも2026-08〜09公開、article11からは未リンク。4記事側は既にarticle11へリンク済みで片方向だった）への内部リンクが欠けていたため、状況別セクション（親の終活を進めたい方→siblings・living-alone／おひとりさまの方→where-to-ask）・専門家へ相談すべきケース（→where-to-ask）・関連記事欄（4記事すべて）へ追加し相互リンク化した
  4. **FAQの追加**: Q5「何をどこに相談すればいいか分からない場合はどうすればいいですか？」を新設（4問→5問）。/where-to-ask/への導線と、本記事内の専門家相談セクションへの参照を回答に含めた。FAQPage JSON-LDも同期
  5. `dateModified`・記事内の最終更新日表示を2026-09-21へ更新（本文構成を伴う実質更新のため）。sitemap.xmlのarticle11 lastmodも同期
- 変更したURL: `https://shukatsu-guide.jp/articles/article11.html`（本文複数箇所・FAQ・構造化データ）。他ページの本文変更なし
- 検索意図: 変更なし（「終活 チェックリスト」「終活 何から」等の既存クエリのまま。新規セクション・内部リンクは既存の検索意図を補強する追加）
- 内部リンク: 上記「実施した作業」3参照。`internal-link-map.csv`に新規行を追加（article11→siblings/living-alone/cost/where-to-ask）
- 技術変更: FAQPage JSON-LDに質問1件を追加（DOM↔JSON-LD一致は`node tools/check-site.js`で確認）。BreadcrumbList・Article JSON-LDの構造変更なし
- PDF、DOCX変更: なし（`downloads/shukatsu-checklist.pdf`は既存のまま。本文の項目数・番号は変更していないため、PDFとの整合に影響なし）
- 参考情報: 新規の法制度・統計・固有名詞の追加なし。article15で既に確認済み・レビュー待ち登録済みの一次情報（裁判所「相続の放棄の申述」）を同一内容のまま転記したのみ。転記に伴い`source-policy.md`の該当行に article11 を追記し、`ymyl-review-queue.md`にもarticle15と同様の未レビュー事項として新規登録した
- テスト結果: `node tools/check-site.js` → **ALL CHECKS PASSED**（HTML files: 39、internal links checked: 1212）／`node tools/check-click-tracking.js` → **PASSED**（public HTML: 35、affiliate links: 34、CTAs: 13、products: 12）／`git diff --check` → PASS。Playwright（このセッションではグローバルインストール済みのパッケージをNODE_PATH経由で参照。ローカルnode_modulesには存在せず）でmodule解決を確認したうえで、article11.htmlをモバイル(390px)・デスクトップ(1280px)でDOM計測（scrollWidth<=clientWidth）し横スクロールなしを確認。FAQ（5問に増加）のDOM開閉動作もPlaywrightで確認。孤立ページの機械的全件走査（tools/pdf/*.html・404.htmlを除外）で新たな孤立ページがないことを確認。downloads/配下5ファイルの実在、robots.txt・sitemap.xmlの内容も個別確認
- Search Console分析: `docs/seo/sc-data/`が引き続き未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
- 季節需要（6〜10週間後＝2026-11-02頃〜11-30頃）確認: 該当する時期の年末年始・帰省は編集カレンダー2026-11後半・12月前半に既に計画済みで、この時間軸に新規性の高い季節記事の追加着手は今回不要と判断
- 編集カレンダー確認: 次回未着手タスクは2026-09-28〜10-02（article06のデジタル終活チェックリスト化、大幅更新）。過去の未完了タスクの新たな遅延なし
- YMYLレビュー待ち: `ymyl-review-queue.md`にarticle11の相続放棄・限定承認の期限記述（article15と同一の一次情報URLを転記）を新規追加（既存項目は継続）
- 阻害要因: なし
- 次回予定: 編集カレンダー2026-09-28〜10-02週（article06のデジタル終活チェックリスト化）に着手予定。あわせて2026年10月が四半期ごとのエンディングノート比較記事（article08）の商品確認時期にあたるため、次回以降のいずれかの実行で対応を検討する
- PR: ドラフトPRを作成

## 2026-09-28（週次・定期実行・隔週大幅更新・9月分月次レビューcatch-up）

- 実行日時: 2026-09-28 09:09 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-09-28（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（69aa145）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認
  - オープンPR #43（`codex/draft-mimoto-hosho-keiyaku-checklist`、身元保証サービスの契約前チェックリスト下書き）: 対象記事が異なり、本セッションのタスク（article06）と重複なし
  - オープンPR #44（`claude/seo-weekly-2026-09-21`、前回2026-09-21実行分。article11の隔週大幅更新。base=main最新でmergeable_state=clean・本セッション時点で未マージ）: 前回実行が編集カレンダーの次回未着手タスク（本タスク=article06）を「今週は対象外」として見送り、優先順位1位のarticle11を先に大幅更新したもの。今回の編集カレンダータスク（article06）とは対象記事が重複しないため、重複作業とはみなさず、mainを起点に新規ブランチで独立して着手した
  - `claude/seo-weekly-*` の自動運用ブランチはPR #44分（`claude/seo-weekly-2026-09-21`）のみ残存。新規ブランチ名`claude/seo-weekly-2026-09-28`との衝突なし
- 判定: 編集カレンダーの2026-09-28〜10-02週タスクは「article06をデジタル終活チェックリストへ改修（大幅更新、印刷用一覧表追加）」の1タスク。優先順位（本プロンプト3章）に照らし、サイト全体の障害・重大なYMYL情報の放置は確認されず、公開予定どおりの週のため今回実施。あわせて、9月分の月次レビュー（本プロンプト6章）が9月最初の週次実行(2026-09-07)以降、2026-09-14・2026-09-21（PR #44）のいずれの実行でも未実施だったことを確認したため、今回catch-upで実施した
- 実施した作業:
  1. **`articles/article06.html` を全面改修**: タイトルを「デジタル遺品も忘れずに｜パスワード・サブスクの整理方法」から「デジタル終活チェックリスト｜パスワード・サブスク・スマホの整理手順」へ変更し、meta description・OGP・H1・パンくず（DOM・JSON-LD）・Article JSON-LDのheadline/descriptionを新表題へ統一
     - 既存の4分類（お金/契約/思い出/人間関係）を`<ul class="checklist">`の優先順位付きチェックリストへ再構成（最優先＝お金、次点＝契約、時間があるとき＝思い出・人間関係）
     - 印刷用デジタル終活チェックシート（`table.cmp`、分類/確認項目/内容・保管場所/確認日の4列・9行）を新設し、編集カレンダー備考の「印刷用一覧表追加」に対応。ヘッダー・フッター・パンくずを非表示にする`@media print`をページ専用styleへ追加（living-alone/article14と同じ実装パターン）
     - 既存の「今日からできる整理の5ステップ」「パスワードの安全な残し方」は内容を保持しつつ再配置
     - 本プロンプト11章の必須要素のうち不足していた「会話例」「失敗例」「状況別のケース」「専門家へ相談すべきケース」を新設。会話例・失敗例はいずれも一般的な言い回しの例であり、実在の相談事例・体験談として記載していない
     - FAQを2問→5問に拡充（デジタル終活の始め方／パスワードの書き方／サブスク解約忘れ／親のデジタル終活／暗号資産・ネット証券の扱い）し、FAQPage JSON-LDをDOMと同期
     - `dateModified`・記事内表示を2026-09-28へ更新（本文構成を伴う実質更新のため）
  2. **関連記事アンカーテキストの統一**: 旧タイトル「デジタル遺品も忘れずに｜パスワード・サブスクの整理方法」をそのまま引用していた6ファイル（`index.html`・`parent-shukatsu/index.html`・`articles/article02.html`・`articles/article12.html`・`articles/article15.html`・`articles/article18.html`・`column/ai-shukatsu-first-step/index.html`）のリンクテキストを新タイトルへ更新。本文中の説明的リンクテキスト「デジタル遺品の整理方法の記事」（`articles/article02.html`・`articles/article12.html`・`articles/article18.html`×2・`column/ai-shukatsu-first-step/index.html`・`column/obon-family-planning-talk/index.html`）も「デジタル終活チェックリストの記事」へ更新（URL・リンク先は変更なし）
  3. **一次情報の再利用**: Apple「故人アカウント管理連絡先」（https://support.apple.com/ja-jp/102631 ）・Google「アカウント無効化管理ツール」（https://support.google.com/accounts/answer/3036546?hl=ja ）は、article18で2026-08-04に検索経由で確認済み・`source-policy.md`台帳に記載済みの同一URLを再利用した。support.apple.com・support.google.comへの直接WebFetchは今回もブロックされたため（`EGRESS_BLOCKED`）、新規の検証は行わず既存の確認記録を踏襲し、`source-policy.md`に本日分の記録を追記した
  4. **9月分月次レビューのcatch-up**（本プロンプト6章）:
     - 全39ページの機械的孤立ページ走査を実施し、新たな孤立ページがないことを確認（`tools/pdf/*.html`・`404.html`・`drafts/`を除く）
     - title・meta description重複チェック（機械比較）: 重複なし
     - 親の終活クラスタのハブ導線・記事からの戻りリンクを確認: 2026-09-14週の内部リンク整備で是正済みのため、今回の追加是正なし
     - カニバリゼーション確認: article06の検索意図を「整理方法」から「チェックリスト」へ寄せたが、article18（デジタル資産の相続準備）・article11（終活全体のチェックリスト）とは対象範囲が異なり重複なしを`keyword-map.csv`で確認
     - Search Consoleデータ分析: `docs/seo/sc-data/`が引き続き未配置のため、表示回数・CTR・掲載順位・11〜30位クエリ・前月比較のいずれも「データ不足」として記録し、数値の推測は行っていない
  5. **季節需要確認**（6〜10週間後＝2026-11-09頃〜12-07頃）: 年末年始・帰省需要は編集カレンダー2026-11後半・12月前半に既に計画済みで、この時間軸に新規性の高い季節記事の追加着手は不要と判断
- 変更したURL: `https://shukatsu-guide.jp/articles/article06.html`（title・meta description・本文・FAQ・構造化データを全面改修）。他ページは関連記事リンクのアンカーテキストのみ変更（本文・title・meta descriptionの変更なし）
- 検索意図: article06は「デジタル遺品 整理」中心から「デジタル終活 チェックリスト」中心へ再定義。既存のarticle18（資産の相続準備）・article11（終活全体）とは検索意図が分離しており、カニバリゼーションなし
- 内部リンク: 上記2参照。加えてarticle06の本文（状況別ケース・専門家へ相談すべきケース・関連記事欄）から`/parent-shukatsu/living-alone/`・`/where-to-ask/`・`article05.html`・`article15.html`への新規リンクを追加し、`internal-link-map.csv`に行を追加
- 技術変更: FAQPage JSON-LDを2問→5問に拡充（DOM↔JSON-LD一致を`node tools/check-site.js`で確認）。印刷用チェックシート用に`@media print`をページ専用styleへ追加。BreadcrumbList・Article JSON-LDの構造自体は変更なし（headline/description/dateModifiedのみ更新）
- PDF、DOCX変更: なし（編集カレンダー備考は「印刷用一覧表追加」のみでPDF化の指定はないため、ページ内の印刷用テーブルに留めた。既存の`downloads/`配下5ファイルは今回変更していない）
- 参考情報: 新規の法制度・統計・固有名詞の追加なし。既存article18で確認済みのApple/Google公式機能の説明を同一内容で転記（`source-policy.md`参照）
- テスト結果: `node tools/check-site.js` → **ALL CHECKS PASSED**（HTML files: 39、internal links checked: 1218）／`node tools/check-click-tracking.js` → **PASSED**（public HTML: 35、affiliate links: 34、CTAs: 13、products: 12）／`git diff --check` → PASS。Playwright（グローバルインストール済みパッケージをNODE_PATH経由で参照）でarticle06.htmlをモバイル(390px)・デスクトップ(1280px)で確認し横スクロールなし、FAQ（5問）のDOM開閉動作、印刷用テーブル（9行）の表示を確認。孤立ページの機械的全件走査で新たな孤立ページなし。title・meta description重複なし（機械比較）
- Search Console分析: `docs/seo/sc-data/`が引き続き未配置のためデータなし。9月分の月次レビュー項目（表示回数があるのにクリックされない記事、11〜30位クエリ、前月比較）はいずれも「データ不足」として記録
- YMYLレビュー待ち: 変更なし（article06は既存のYMYL区分「中・将来推奨」を維持。新規の法的・金融的な数値主張は追加していない）
- 阻害要因: なし。PR #44（article11の隔週大幅更新）は本セッション終了時点で未マージのため、`docs/seo/automation-state.json`の`last_major_update`はmainを起点とするこのPRの内容（article06）のみを反映しており、PR #44がマージされた際は改めて統合確認が必要
- 次回予定: 編集カレンダーの次回未着手タスクは2026-10前半（実家の片付けを親と喧嘩せず進める手順、新規、URL未定）。あわせてPR #43・#44のマージ状況次第で、mainへの追従・管理ファイルの統合確認が必要になる可能性がある。2026年10月は四半期ごとのエンディングノート比較記事（article08）の商品確認時期にあたるため、次回以降のいずれかの実行で対応を検討する
- PR: ドラフトPR #45を作成

### 2026-10-03 追記: PR #45のマージコンフリクト解消

- PR #45監視中に、運営者が別経路でmainへ直接コミット（`135dd21` 2026-10-03 10:07 JST「content: reflect official guidance updates」。article12/article15/ending-note/family-story/living-alone/where-to-askの公式情報反映、sitemap・source-policy・content-inventory同期）をプッシュしたことを検出し、PR #45がmergeable_state=dirty（コンフリクト）に変化
- `origin/main`を`claude/seo-weekly-2026-09-28`へマージして解消。コンフリクトは`docs/seo/source-policy.md`の1箇所（2026-09-28セクションと2026-10-02セクションの隣接追記）のみで、両セクションをそのまま日付順に保持。article12/article15/content-inventory.csv/sitemap.xmlは自動マージで解決、article06関連の変更内容に競合・欠落なし
- `node tools/check-site.js`（HTML39件・内部リンク1220件）・`node tools/check-click-tracking.js`（affiliate 34・CTA 13・products 12）とも全通過を確認のうえマージコミットをプッシュ
- 同時にPR #43・#44も同じmainコミットによりmergeable_state=dirtyへ変化していることを確認（いずれも運営者所有のPRのため、本セッションでは解消せず監視を継続）

### 2026-10-06 追記: PR #45の2回目のマージコンフリクト解消

- PR #45監視中に、運営者がPR #49（`codex/pre-need-grave-guide-2026-10-06`、生前墓の選び方記事`/column/pre-need-grave-guide/`の新規公開）をmainへマージ（main=`c2cd9e5`）したことを検出し、PR #45が再びmergeable_state=dirtyに変化
- `origin/main`を`claude/seo-weekly-2026-09-28`へマージして解消。コンフリクトは`docs/seo/automation-state.json`の1箇所のみ（`last_run`/`last_new_article`/`last_major_update`/`last_monthly_review`のヘッダー値と、`completed_tasks`末尾の隣接追記）。mainのPR #49側は古いベース（article06/article11未反映のmain）から直接コミットされていたため`last_major_update`・`last_monthly_review`が2026-08-10時点の値に後退していた。解消方針: `last_major_update`・`last_monthly_review`は本ブランチ（2026-09-28時点の値）を優先して保持し、`last_new_article`・`last_run`はPR #49側のより新しい値（2026-10-06 /column/pre-need-grave-guide/）を採用。`completed_tasks`は両ブランチのエントリを日付順（2026-09-28→2026-10-06）で両方保持し、`pending_review_tasks`の配列自体は自動マージで両エントリとも保持されていることを確認。article14/index.html/sitemap.xml/各CSVは自動マージで解決、article06関連の変更内容に競合・欠落なし
- `node tools/check-site.js`（HTML40件・内部リンク1256件）・`node tools/check-click-tracking.js`（public HTML 36・affiliate 34・CTA 13・products 12）とも全通過を確認のうえマージコミットをプッシュ

## 2026-09-14（週次・定期実行）

- 実行日時: 2026-09-14 09:07 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-09-14（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（f63e5bf）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認
  - オープンPR #40（`codex/fix-pr39-review-followup`）: PR #39マージ後の記録同期のみで、本セッションの対象と重複なし
  - オープンPR #41（`claude/seo-weekly-2026-09-07`）: 前々週タスク（費用記事PR #36）のmain統合と、`/where-to-ask/`がトップ・親の終活ハブいずれからもリンクされていない孤立ページである点の是正に対応中（本セッション終了時点で未マージ）。同PR本文に「次回実行では編集カレンダー2026-09-14〜18週も対象とする」と記載があったが、実際の差分は費用記事の統合と孤立ページ是正のみで、本タスク（親の終活記事群の内部リンク・title・導入文の一斉調整）そのものには未着手であることを確認したため、重複作業とはみなさず本セッションで実施した。ただし`/where-to-ask/`への内部リンク追加はPR #41の対応範囲と完全に重複するため、本セッションでは行わなかった
- ドリフト確認: 2026-09-05のPR #38（相続・遺言の出典を2026年版へ更新）、2026-09-06のPR #39（`/where-to-ask/`新設）がいずれも本自動運用のrun-log/automation-state.jsonへの記録なし、または一部のみの記録でmainへ反映されていたことを確認。PR #38は当該PR内で管理ファイルも同期済みだったため実害なし。PR #39は`content-inventory.csv`・`keyword-map.csv`の状態欄が「Draft PR #39（未公開）」のまま更新されておらず、実際は公開済みという記載ズレがあったため今回是正した（詳細は「管理ファイル更新」参照）
- 判定: 編集カレンダー2026-09-14〜18週分は「親の終活記事群の内部リンク・title・導入文・関連記事の一斉調整」（整備、新規記事なし週）。新規記事・大幅更新は対象外。優先順位（本プロンプト3章）に照らし、まず1番の「サイト全体の障害・孤立ページ」を機械的に再点検した上で、本来のタスクである内部リンク・関連記事の調整に着手した
- 実施した作業:
  - **title・meta description・canonical・重複チェック**: 全38ページのtitle/description/canonicalを機械比較し、重複なしを確認（現状維持のため変更なし）。`node tools/check-site.js`のtitle重複・H1欠落/重複チェックもあわせて全通過
  - **孤立ページの再点検**: 全HTMLのhrefを機械的に集計し、内部リンクの入次数を確認。`tools/pdf/*.html`（PDF生成用ソース、意図的に非公開）・`404.html`（意図的に非リンク）・`drafts/parent-care-without-burnout/`（下書き・noindex）を除くと、`/where-to-ask/`のみが孤立ページであることを確認。この是正はPR #41が対応中のため、重複を避けて本セッションでは対応しなかった
  - **親の終活クラスタの内部リンク・関連記事を監査し、公開時期の違いで生じていた相互参照の欠落6件を是正**（本文の主旨・検索意図・見出し構成は変更せず、リンク追加のみ）:
    1. `parent-shukatsu/index.html`（ハブ）のFAQ Q3で「兄弟姉妹での役割分担の記事」という文言がリンクになっていなかった誤りを`siblings/`へのリンクに修正
    2. `parent-shukatsu/questions/index.html`（30項目、2026-07-11公開＝siblings/living-alone公開より前）の本文（兄弟姉妹との共有）と関連記事欄に、`siblings/`・`living-alone/`への内部リンクを新規追加
    3. `parent-shukatsu/siblings/index.html`と`parent-shukatsu/living-alone/index.html`（ともに2026年8月公開、相互参照なし）を関連記事欄で相互リンク化。あわせてliving-alone側の「よくある失敗パターン」（兄弟姉妹間で情報共有していない）からsiblingsへ、FAQ Q3（切り出し方の会話例）からarticle05へ、それぞれ本文中に直接リンクを追加
    4. `articles/article16.html`（親の運転免許返納）と`parent-shukatsu/living-alone/index.html`を相互リンク化。「いきなりの運転中止がかえって外出機会・孤立を招きうる」という両記事共通の論点を本文に1文追加したうえでリンクした
  - いずれも軽微なリンク追加であり本文の実質的な内容・検索意図は変更していないため、各記事のdateModified・最終実質更新日は据え置いた（2026-08-17実行時と同じ方針）
  - **管理ファイルの是正**:
    - `content-inventory.csv`・`keyword-map.csv`の`/where-to-ask/`の状態欄「Draft PR #39（未公開）」を「公開」へ修正（PR #39は2026-09-06にmain統合済み）。あわせて孤立ページである旨とPR #41で是正中である旨を注記
    - `content-inventory.csv`・`keyword-map.csv`・`internal-link-map.csv`・`sitemap.xml`の末尾に混入していた、改行ではなく文字列リテラル`\n`が残っていた誤字を実改行へ修正（`git show`で確認したところ、いずれも本来の改行ではなくバックスラッシュ+nの2文字が実際に書き込まれていた）。PR #41が`sitemap.xml`等について同種の修正を別ブランチで進めているため、マージ順序によっては軽微な再コンフリクトが起こり得る旨をPR本文に記載した
    - `internal-link-map.csv`・`keyword-map.csv`に、上記4件の新規内部リンクと、ハブが従来から`siblings/`・`living-alone/`・article14/16/17/18へリンクしていたにもかかわらず反映されていなかった記載漏れをあわせて追加・是正
    - `editorial-calendar.csv`の2026-09-14〜18週分を完了に更新
- 変更したURL: `https://shukatsu-guide.jp/parent-shukatsu/`（FAQ Q3のリンク修正）／`https://shukatsu-guide.jp/parent-shukatsu/questions/`（本文・関連記事欄へのリンク追加）／`https://shukatsu-guide.jp/parent-shukatsu/siblings/`（関連記事欄へのリンク追加）／`https://shukatsu-guide.jp/parent-shukatsu/living-alone/`（本文2箇所・関連記事欄へのリンク追加）／`https://shukatsu-guide.jp/articles/article16.html`（本文1箇所・関連記事欄へのリンク追加）。いずれもtitle・meta description・検索意図・URLの変更はなし
- 検索意図: 変更なし（内部リンク整備のみ）
- 内部リンク: 上記「実施した作業」参照
- 技術変更: なし（構造化データの追加・変更はなし。FAQ本文へのリンク追加箇所は、対応するFAQPage JSON-LDの`text`と表示テキストが完全一致する形で追加し、DOM↔JSON-LD不一致が生じないことを`node tools/check-site.js`で確認）
- PDF、DOCX変更: なし。既存のPDF/DOCXリンク5件（`downloads/`配下）はすべて実在することを個別確認
- 参考情報: 新規の法制度・統計・固有名詞の追加なし（既存記事間の内部リンク整備のみのため、source-policy.mdへの新規追加なし）
- テスト結果: `node tools/check-site.js` → **ALL CHECKS PASSED**（HTML files: 38、internal links checked: 1161）／`node tools/check-click-tracking.js` → **PASSED**（public HTML: 34、affiliate links: 34、CTAs: 13、products: 12）／画像alt欠落なし・PDF/DOCXリンク切れなし・canonical/meta description重複なし・robots.txt正常・drafts以外へのnoindex混入なしを個別確認。孤立ページの機械的全件走査で新たな孤立ページがないことを確認（`/where-to-ask/`のみ既知・PR #41対応中）
- Search Console分析: `docs/seo/sc-data/`が引き続き未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
- 季節需要（6〜10週間後＝2026-10-26頃〜2026-11-23頃）確認: 該当する強い季節需要イベントは年末年始・帰省（editorial-calendar.csv上、2026-11前半・12月前半に既に計画済み）程度で、この時間軸に新規性の高い季節記事の追加着手は今回不要と判断
- 編集カレンダー確認: 次回未着手タスクは2026-09-28〜10-02（article06をデジタル終活チェックリストへ改修、大幅更新）。前回大幅更新（2026-08-10 article05）から35日経過し隔週の大幅更新基準を超過しているため、次回実行では優先順位1位のarticle11（終活チェックリスト完全版、直近の大幅更新は2026-08-10）の大幅更新に最優先で着手することを推奨する
- YMYLレビュー待ち: 既存項目（article18/15/07/10/17/30項目記事延命治療項目/医療系分野未公開）に加え、`/where-to-ask/`（相談窓口・制度案内の専門家レビュー未実施）をpending_review_tasksへ追加
- 阻害要因: なし。PR #41が未マージのため`/where-to-ask/`の孤立ページ状態は本PRの範囲では未解消（重複を避けるため意図的に対象外とした）。運営者にはPR #41を先にご確認・マージいただくことを推奨する
- 次回予定: 編集カレンダー2026-09-28〜10-02週（article06のデジタル終活チェックリスト化）に着手予定。あわせて隔週大幅更新が大きく超過しているarticle11の改修を優先度高く検討する。PR #40・#41のマージ状況次第で、mainへの追従・コンフリクト解消が必要になる可能性がある
- PR: ドラフトPRを作成


## 2026-09-07（週次・定期実行）

- 実行日時: 2026-09-07 09:08 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-09-07（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（f63e5bf）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認
- **判定**: 編集カレンダーの2026-09-07〜11週分（終活の相談先比較）は、本ルーチンとは別のセッション（GitHub上は`codex/seo-weekly-2026-09-07`ブランチ）が実装し、PR #39として2026-09-06にmainへ既にマージ済み（`/where-to-ask/`公開、main=f63e5bf）であることを確認した。重複作業・重複PR作成は行っていない。PR #39のフォローアップとしてPR #40（記録同期・sitemap不備の修正）が別セッションにより既にオープン・クリーン状態で存在していたため、これも重複させず対象外とした
- **今回の主要対応（優先順位4「公開予定を過ぎている記事」に該当）**: 前々回タスク（2026-08-31〜09-04週「終活にかかる費用」）のドラフトPR #36が、mainがPR #38・#39で先に進んだ結果`mergeable_state=dirty`（マージ不可）のまま約1週間停滞していたことを検出。`/cost/`はmain未反映のままだったため、最新main（f63e5bf）から本ブランチを作成し、PR #36の3コミット（記事本体・run-log記録・重複防止確認）をマージして`/cost/`をmainへ統合。衝突した6ファイル（editorial-calendar.csv／internal-link-map.csv／keyword-map.csv／source-policy.md／ymyl-review-queue.md／sitemap.xml）は、両ブランチの記録を両方保持する形で解消した（PR #36は本ブランチへ統合した旨をコメントしクローズ予定）
- **孤立ページの検出と是正（本プロンプト4章の週次確認項目）**: 統合作業の過程で、PR #39でmainへマージ済みの`/where-to-ask/`が、トップページ・親の終活ハブのどこからもリンクされていない孤立ページ（sitemap経由でのみ到達可能）であることを検出した。是正内容:
  - トップページ「新着記事」（最新3本を公開日順に`where-to-ask`→`cost`→`living-alone`へ更新し、`siblings`を繰り下げ）・「全記事一覧」に`/where-to-ask/`を追加
  - 親の終活ハブに新規ケースカード「相談先に迷う場合」を追加し`/where-to-ask/`へリンク、記事一覧にも追加
  - `/where-to-ask/`の本文（sec5。当初「公開後の費用整理の記事を参照できるよう、別途の内部リンク追加を予定しています」という記事自身のプレースホルダー文だった箇所）を`/cost/`への実リンクに置き換え、関連記事欄にも`/cost/`を追加
  - `/cost/`の関連記事欄に`/where-to-ask/`への逆リンクを追加し、両記事を相互リンク化
  - sitemap.xmlの`/`・`/parent-shukatsu/`のlastmodを2026-09-07へ更新
  - 手動での孤立ページ全件走査（全HTMLファイルのhrefを集計し、参照ゼロのページを検出するNodeスクリプト）を実施し、`tools/pdf/*.html`（PDF生成用ソースで意図的に非公開）・`404.html`（意図的に非リンク）以外に新たな孤立ページがないことを確認
- **管理ファイルの誤字も検出・修正**: PR #36・PR #39の双方に、ファイル末尾で改行ではなく文字列リテラル`\n`（バックスラッシュ+n）が混入していた箇所を、`internal-link-map.csv`・`content-inventory.csv`・`sitemap.xml`の計3ファイルで発見し実改行に修正した（PR #40が`sitemap.xml`の同種の不備を別途修正中だが、コンフリクトを避けるため対象ファイルを分けて対応。`docs/seo/source-policy.md`のテーブル構造も、コンフリクト解消時に/cost/分の出典行を正しい表内の位置へ整理した）
- 管理ファイル更新: `content-inventory.csv`（`/where-to-ask/`を「公開」へ、`/`・`/parent-shukatsu/`・`/cost/`の最終実質更新日を同期）、`keyword-map.csv`（`/where-to-ask/`・`/cost/`の内部リンク元/先を実態に合わせて更新）、`internal-link-map.csv`（トップ・ハブ→`/where-to-ask/`、`/cost/`⇄`/where-to-ask/`の行を追加）、`editorial-calendar.csv`（2026-08-31〜09-04週・2026-09-07〜11週を完了に更新）、`ymyl-review-queue.md`（`/where-to-ask/`を公開済みとして記録）、`source-policy.md`（/cost/の出典2件を表内の正しい位置へ）
- 変更したURL: `https://shukatsu-guide.jp/`（新着記事・全記事一覧）／`https://shukatsu-guide.jp/parent-shukatsu/`（状況別ケース・記事一覧）／`https://shukatsu-guide.jp/cost/`（関連記事欄に1件追加。本文・title・descriptionは変更なし）／`https://shukatsu-guide.jp/where-to-ask/`（本文1文の置き換え・関連記事欄に1件追加）
- 検索意図: 変更なし（内部リンク整備のみ。新規記事なし）
- 技術変更: なし（構造化データの変更なし）
- PDF/DOCX変更: なし
- テスト結果: `node tools/check-site.js` → **ALL CHECKS PASSED**（HTML files: 39、internal links checked: 1191）／`node tools/check-click-tracking.js` → **PASSED**（public HTML: 35、affiliate links: 34、CTAs: 13、products: 12）／robots.txt・noindex（drafts/以外に混入なし）・PDF/DOCXリンク（downloads/配下5件すべて実在）を個別確認
- Search Console分析: `docs/seo/sc-data/` が引き続き未配置のためデータなし
- 季節需要（6〜10週間後＝2026-10-19頃〜2026-11-16頃）確認: 該当する新規性の高い季節イベントなし。この期間の編集カレンダータスク（2026-10前半・10後半）は既に計画済み
- 編集カレンダー確認: 次回未着手タスクは2026-09-14〜18（親の終活記事群の内部リンク/title/導入一斉調整。新規記事なし週）
- YMYLレビュー待ち: 変更なし（`/where-to-ask/`は公開済み・専門家レビュー未実施として登録済み。既存項目は継続）
- 阻害要因: なし
- 見送った項目: 隔週の大幅更新（前回2026-08-10 article05から28日経過し、優先順位1位のarticle11＝終活チェックリスト完全版が対象）は、本ブランチだけで複数ファイルにまたがる統合・孤立ページ是正を行ったため、同一実行でさらに大幅更新まで行うと品質検証が手薄になると判断し見送った。次回実行で最優先として着手する
- 次回予定: article11（終活チェックリスト完全版）の隔週大幅更新に最優先で着手。あわせて編集カレンダー2026-09-14〜18週（親の終活記事群の内部リンク・title・導入文の一斉調整）も対象
- PR: ドラフトPRを作成（PR #36は本ブランチへ統合済みのためクローズ予定）

## 2026-08-31（週次・定期実行の再発火・重複防止確認）

- 起動時確認で、本日の編集カレンダー該当タスク「終活にかかる費用」は既にドラフトPR #36（branch: `claude/seo-weekly-2026-08-31`、直下の「2026-08-31（週次・終活にかかる費用）」エントリ）で実装・記録済みであることを確認した。PR #36 のbaseは現在のmain（`a24e8f9`）と一致しており（mergeable_state: clean）、rebaseの必要なし
- 本プロンプト14章「既存の作業中PRと同じ内容を扱わない」に従い、重複するブランチ・PRは作成せず、新規記事・大幅更新・内部リンク変更は行っていない
- 再検証として、PR #36のブランチ上で以下を再実行し、いずれも初回実施時と同じ結果で通過を確認した
  - `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 37、internal links checked: 1115）
  - `node tools/check-click-tracking.js` → PASSED（public HTML: 33、affiliate links: 34、CTAs: 13、products: 12）
  - `git diff --check` → PASS
- あわせてmain上でも `node tools/check-site.js` を実行し、PR #36マージ前の本番相当コード（HTML 36件・内部リンク1080件）が健全であることを確認した
- 季節需要（6〜10週間後 = 2026-10-12〜2026-11-09）を確認したが、該当する季節イベントなし（敬老の日・秋のお彼岸は既に終了、年末年始は10週間超先）。追加対応なし
- 編集カレンダーの次回未着手タスクは2026-09-07〜11週「終活の相談先比較」（未到来）。過去の遅延タスクなし
- Search Consoleデータ: `docs/seo/sc-data/` にCSV未配置のため引き続きデータ不足。数値の推測は行っていない
- 判定: 今回変更すべきものなし（PR #36が既に本タスクを充足しているため）。管理ファイルへのこの再検証記録のみを本ブランチへ追記
- ブランチ: `claude/seo-weekly-2026-08-31`（PR #36を更新。新規ブランチ・新規PRは作成せず）
- 次回予定: 2026-09-07〜11週「終活の相談先比較」。隔週の大幅更新候補article11は、PR #36のレビュー・公開判断後に優先して検討する

## 2026-08-31（週次・終活にかかる費用）

- ブランチ: claude/seo-weekly-2026-08-31
- 判定: 編集カレンダー2026-08-31〜09-04週の未着手タスク「終活にかかる費用」を実施。既存の葬儀・お墓・遺言記事とは検索意図を分離し、「終活の費用を総額で決めつけず、項目・優先順位・見積もりをどう整理するか」を入口とした
- 実施: /cost/ を新設。費用を葬儀・供養、書類・専門家、住まい・持ち物、暮らしの備え、予備費・立替の5分類で整理し、優先順位、見積もりチェックリスト、印刷用の費用整理シート、失敗例、専門家への相談の境界線、FAQを追加。葬儀・供養・遺言などの深い論点は既存記事へリンクして重複を避けた
- 出典・YMYL対応: 総額・民間相場は掲載せず、法務省の自筆証書遺言書保管申請1通3,900円のみを確認日付きで記載。国民生活センターの葬儀サービス注意喚起と日本公証人連合会の手数料案内へリンク。相続・税務・契約の個別判断は扱わず専門家へ誘導し、ymyl-review-queue.mdに将来推奨として登録
- 導線・管理: トップの新着記事・全記事一覧、親の終活ハブの状況別カード・記事一覧、sitemap、content-inventory、keyword-map、internal-link-map、editorial-calendar、automation-state、source-policyを更新。更新したトップ・ハブの最終実質更新日とsitemapのlastmodも2026-08-31へ同期
- Search Consoleデータ分析: docs/seo/sc-data/ にCSVがなく、表示回数・CTR・順位の数値分析はデータ不足として未実施
- テスト結果: node tools/check-site.js → ALL CHECKS PASSED（HTML files: 37、internal links checked: 1115）／node tools/check-click-tracking.js → PASSED（public HTML: 33、affiliate links: 34、CTAs: 13、products: 12）／git diff --check → PASS
- 次回予定: 2026-09-07〜11週「終活の相談先比較」。隔週の大幅更新候補であるarticle11は、本PRのレビュー・公開判断後に優先して検討する


## 2026-08-25（更新日メタデータの同期・PR #34のレビュー指摘対応）

- PR #34 は 2026-08-25T07:13:57Z にマージ済み（main=`8e58ad9`）。**無出典の法的断定は本番から解消された**（living-alone・questions とも0件を確認）
- ただしマージ直後（07:16:26Z）に自動レビューからP2指摘が1件入った。**PR #33のときと同じく、マージ後に届いたためそのPRでは対応できない**
- **指摘内容（妥当）**: `keyword-map.csv` では living-alone の最終実質更新日を 2026-08-25 に更新したのに、`parent-shukatsu/living-alone/index.html` の `dateModified`・`sitemap.xml` の lastmod・`content-inventory.csv` は 2026-08-24 のままで、**更新日メタデータが4か所で食い違っていた**。法的記述の訂正という実質的な内容更新を行ったのに、クローラーと他の管理台帳には旧版の日付を伝え続ける状態だった
- 対応（本PR）:
  - `living-alone`: `dateModified` 2026-08-24→2026-08-25、表示を「公開日：2026年8月24日／最終更新日：2026年8月25日」へ、sitemap lastmod と content-inventory の最終実質更新日も 2026-08-25 へ。あわせて content-inventory の状態が「公開(PR中)」のままだったため「公開」へ是正
  - `questions`: 同じ法的記述の訂正を行ったにもかかわらず日付が2026-07-11のままだったため、`dateModified`・表示・sitemap・content-inventory・keyword-map をすべて 2026-08-25 へ統一
  - いずれも**本文を伴う実質更新に対する日付更新**であり、「本文を変えず更新日だけを変える」行為には該当しない
- **運用上の反省（2件連続で同じ事象）**: PR #33・#34 ともに、レビュー指摘がマージ直後に届き、そのPRでは対応できなかった。ドラフトPRを作成してから自動レビューが走るまでに数分のラグがあるため、**マージ前にレビューコメントの有無を確認する余地があるかどうか、運営者と運用を相談したい**（自動運用側からマージ時期は制御できないため）
- テスト結果: 後述（コミット時に記載）

## 2026-08-25（PR #33マージ後の取りこぼし対応・別PRで再提出）

- **経緯（重要）**: PR #33 は 2026-08-25T03:54:02Z に head `38b5b02` の状態でマージされた（main=`7eb1911`）。しかしその直後に本セッションが同ブランチへ push した2コミット（`3ea4c03` 記録復元／`a2ef80c` レビュー指摘対応）は**マージに含まれず、mainへ反映されないまま PR #33 がクローズされた**
- **その結果、次の状態が本番に残っていた**:
  - `/parent-shukatsu/living-alone/`（3か所）と `/parent-shukatsu/questions/`（1か所）に、**無出典の断定的な法的記述**「財産管理の制度（任意後見など）は本人に判断能力があるうちにしか契約できません」が公開されたまま
  - `keyword-map.csv` の living-alone のYMYL区分が「低・レビュー不要」のまま（認知機能低下・介護・後見制度に言及するページとして不適切）
  - `ymyl-review-queue.md` に living-alone の登録がないまま
  - `automation-state.json` の completed_tasks から 2026-08-24 週次分の記録が欠落したまま
- **反省点**: PR #33 のレビュースレッドへ「修正しました（a2ef80c）」と返信したが、その時点で**PRは既にマージ済みであり、当該コミットは本番に反映されていなかった**。ブランチへのpush＝反映と即断せず、マージ状態を確認したうえで返信すべきだった
- 対応: マージ済みPRへ追加コミットすることはできないため、**最新mainから新ブランチ `claude/seo-followup-2026-08-25` を作成し、失われた2コミットをcherry-pickして別PRとして再提出**した（PR #33 の再オープンや同一変更の重複PR作成はしていない）
- 変更内容は下記「2026-08-25（PR #33のレビュー指摘対応）」および「PR #32マージ・PR #33統合の記録」の各セクションのとおりで、内容自体に変更はない
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 36件・内部リンク1080件）／`node tools/check-click-tracking.js` → PASSED（affiliate 34・CTA 13・products 12）。サイト内に当該断定表現が残っていないことも全文検索で確認
- 未解決事項: 本PRのマージは本番公開に直結するため運営者のご判断待ち。**未マージの間は上記の法的断定が本番に残る**点にご留意ください
- 次回予定: 2026-08-31〜09-04週（終活にかかる費用）。週次ルーチンは 2026-08-31T00:05Z に発火予定

## 2026-08-25（PR #33のレビュー指摘対応）

- PR #33 に自動レビュー（chatgpt-codex-connector）からP2指摘が2件。うち1件を対応し、1件は運営者の判断を仰ぐため保留
- **対応した指摘（P2: 無出典の法的断定）**: `/parent-shukatsu/living-alone/` の「財産管理の制度（任意後見など）は**本人に判断能力があるうちにしか契約できません**」という記述が、一次情報の裏付けなしに法制度の絶対的ルールを断定しており、かつkeyword-map.csv上は「低YMYL・レビュー不要」に分類されていたため、source-policy／ymyl-review-queueの管理を素通りしていた
  - 本文（sec8）・FAQ Q5・FAQPage JSON-LD の3か所を「任意後見などの財産管理の制度は、利用できる時期や条件が定められています。気になる変化があれば先延ばしにせず、利用の可否や手続きを公的窓口・専門家にご確認ください」へ修正。**読者にとって実務上重要な「先延ばしにしない」という要点は保持しつつ、当サイトが法的ルールを断定する形をやめた**
  - keyword-map.csv のYMYL区分を「低・不要」→「**中（認知機能低下・介護・後見制度に言及）・将来推奨**」へ是正
  - ymyl-review-queue.md に本ページの行を新規追加（司法書士／介護実務者によるレビュー対象として登録）
- **スコープ外だが同一の欠陥を既存の公開ページでも修正**: `/parent-shukatsu/questions/`（2026-07-11公開・main反映済み）の sec10 に**まったく同じ断定表現**が残っていたため、あわせて同じ文言へ修正した。PR #33（2026-08-24週タスク）の本来のスコープ外だが、同一の欠陥を新規ページだけ直して公開済みページに残すのは不適切と判断。**この1行のみスコープ外のため、不要であれば本コミットから外していただいて差し支えない**
- **保留した指摘（P2: 「執筆・監修」表記）**: 「認知機能低下・介護・後見制度に触れるページで `執筆・監修：終活カウンセラー1級` と表示するのは、医療・法務部分について専門家の監修を受けたと誤認させる」という指摘。**この表記はサイト全ページ共通の定型であり、`tools/check-site.js` も `articles/` 配下では必須項目として検査している**。1ページだけ変更すると表記が不統一になり、サイト全体で変更するかどうかは運営者ご自身の資格表示に関わる判断のため、自動運用側では変更せず運営者へ確認することとした
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 36件・内部リンク1080件）／`node tools/check-click-tracking.js` → PASSED（affiliate 34・CTA 13・products 12）。FAQのDOM↔JSON-LD一致もチェッカーで確認済み

## 2026-08-25（PR #32マージ・PR #33統合の記録）

- 運営者がPR #32（2026-08-17週＝兄弟姉妹の役割分担）をmainへスカッシュマージ（main=`fd82784`）。PR #33（2026-08-24週）はmain起点で分岐していたため8ファイルが衝突したが、**運営者自身がmainを取り込んで解消済み**（`38b5b02`）。新着記事は公開日順の最新3本（living-alone 8/24／siblings 8/17／obon 8/13）へ再構成され、PR #32側のドリフト是正も保持されていることを確認
- 本セッションでの追加対応: 上記マージの際に`automation-state.json`の`completed_tasks`から**2026-08-24分の記録が欠落**していたため復元した（`run-log.md`側には残っていた）
- **運営者がPR #32のマージ前にsiblings記事へ加えた修正（今後の執筆方針として重要）**:
  1. **親の自己決定を起点にする** — 「進め方の大原則」1番目を「きょうだい間で足並みをそろえる」から「**親本人の希望と、話してよい範囲を最初に確かめる**」へ差し替え
  2. **断定的な効果表現を避ける** — 「揉めごとの多くは防げます」→「記録だけで行き違いをなくせるとは限りません」、「トラブルをほぼ防げます」→「後から確認しやすくなります」
  3. **運営者の相談経験に帰属する記述を書かない** — 「終活カウンセラーとして相談を受けてきた経験からまとめました」「運営者が相談を受けてきた中でも、費用トラブルの多くは…」を削除し「一般的な情報としてまとめます」へ。**これは自動運用側が書くべきでなかった記述であり、本プロンプト12章の「架空の実体験・架空の相談事例」の禁止に抵触しうる。今後、運営者の実体験・相談実績に帰属させる表現は、運営者から明示的に提供された事実の範囲でのみ使用する**
  4. **個人情報の取り扱い** — 暗証番号・パスワード・本人確認情報をグループチャットや共有表に残さない。情報の種類ごとに共有範囲・保管場所・更新の伝え方を決める（`#info-management`）。親の同意なく配偶者等へ共有を広げない
  5. **代理権の限界** — 家族内で担当を決めても医療同意・金融手続きの代理権は生じない旨を、大原則直後の注意box・失敗パターン・専門家相談の境界線の3か所へ明記
- **検証手順の是正**: `tools/check-click-tracking.js`（アフィリエイトリンク数・CTA数・商品数の回帰チェック）の存在を本セッションは見落としていた。運営者が期待値を30→34本へ更新済み。**以後、`tools/check-site.js`とあわせて必ず両方を実行する**
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 36件・内部リンク1080件）／`node tools/check-click-tracking.js` → PASSED（affiliate 34・CTA 13・products 12）
- 未解決事項: PR #33のmainへのマージは本番公開に直結するため運営者のご判断待ち
- 次回予定: 2026-08-31〜09-04週（終活にかかる費用）。あわせて隔週の大幅更新としてarticle11（終活チェックリスト完全版）の改修を最優先で検討

## 2026-08-24（週次・定期実行）

- 前週のPR #32（兄弟姉妹での役割分担）は公開済みとして、最新mainへ統合してから作業した。
- `/parent-shukatsu/living-alone/` を新設。合鍵・見守り・孤立防止の確認、時期別チェックリスト、会話例、印刷用の記入シート、状況別の考え方、FAQを追加した。
- トップの新着記事は公開日の新しい順に3件（2026-08-24／2026-08-17／2026-08-13）へ更新。親の終活ハブ・sitemap・content-inventory・keyword-map・internal-link-map・editorial-calendarも両記事を残した状態で更新した。
- 医療・法律・金融の個別判断は扱わず、必要に応じて各窓口や専門家への相談を案内した。
- 統合状態でリンク、ページ内アンカー、JSON-LD、FAQ、sitemap、クリック計測を再確認した。

## 2026-08-17（週次・定期実行）

- 実行日時: 2026-08-17 09:18 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-08-17（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（a8a92a3）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認（オープンPRなし。重複作業なし）
- **管理ファイルのドリフトを検出**: 前回記録済みの実行（2026-08-10）以降、run-log.md・automation-state.jsonに記録のないまま55件のコミットがmainへ反映されていた（配色をローズ系→ブルー系パステルへ刷新、Polletアフィリエイト（/ihin-kaitori/）の削除、カスタム404ページの追加、column/legacy-giving-basics・column/obon-family-planning-talkの新設、GA4クリック計測の共通化、17ページへのBreadcrumbList構造化データ追加、新着記事セクションの独立化など）。いずれも別セッション経由（運営者からの直接依頼、または別のチャットセッション）でのマージと推測されるが、この定期実行の管理ファイルには反映されていなかった。`node tools/check-site.js`は全通過しておりサイト自体の技術的な健全性に問題はなかったため、優先順位1（サイト全体の障害）に該当する事象はなし。ただし content-inventory.csv・internal-link-map.csv が実際の公開状態と乖離していた（削除済みの/ihin-kaitori/を「公開」と記載、legacy-giving-basics・obon-family-planning-talkの行が欠落）ため、今回あわせて是正した（下記「管理ファイル更新」参照）。run-log.mdへの過去分の遡及的な完全記録（55コミット全件）は今回の1回では対応しきれないため、次回以降の各実行時に気づいた範囲で補完する方針とする
- 判定: 編集カレンダーの2026-08-17〜21週分は「親の終活を兄弟姉妹で進める役割分担（新規）」の1タスク。優先順位（本プロンプト3章、公開予定どおりの親の終活クラスタ新規記事）に該当し、期限どおりの週のため今回実施。前回大幅更新（2026-08-10 article05）から14日未経過だが、これは新規記事であり隔週の既存記事更新枠とは別のため対象。前回新規記事（2026-08-04 article18、運営者指示の臨時追加）からは13日経過
- 実施した作業:
  - `/parent-shukatsu/siblings/index.html` を新規作成（親の終活ハブのFAQ・状況別ケースで「準備中」としていた記事）:
    - 進め方の大原則3つ（親に話す前に足並みをそろえる／情報を持つ人を先に決める／平等ではなく時間・距離・得意分野で持ち寄る）
    - 役割の決め方3パターン（距離で分ける・得意分野で分ける・当番制にする）と、役割分担の具体例一覧表（情報の一元管理係・通院同行係・お金の記録係・連絡係・遠方サポート係・緊急連絡係）
    - 立て替え費用を「言った言わない」にしないための記録表（日付・項目・金額・立て替えた人・精算状況・領収書。記入例つき、印刷・コピーして使える書式）
    - 連絡ルールの決め方（手段を1つに絞る・頻度を決める・緊急連絡網）、話し合いを切り出す会話例3パターン、よくある失敗例5つ、状況別ケース5つ（遠方のきょうだい・ワンオペ状態・疎遠な関係・配偶者の関与・きょうだいがいない場合）
    - 専門家へ相談する境界線（財産分けの話が出たらarticle07/10へ、相続手続きが必要になったらarticle15へ、対立が深刻な場合は弁護士等の第三者へ）、FAQ5問、BreadcrumbList/FAQPage/Article構造化データ
    - 低YMYL区分（家族間コミュニケーションの一般的アドバイスのみで、価格・法制度・統計の記載なし）と判断し、article05と同様に外部一次情報の付与は行っていない。実在しない相談事例・統計は記載していない
  - 内部リンク: トップページ（新着記事セクションへ追加し、最も古かったcolumn/ai-shukatsu-first-step行を運用ルールどおり削除／全記事一覧へ追加）、親の終活ハブ（状況別ケース「兄弟姉妹がいる場合」カード・記事一覧・FAQ Q3の回答を「準備中」から本記事へのリンクに更新）から新規記事へリンク。新規記事側からはハブ・30項目記事・article05・article11・article15へリンク（article05→本記事の逆方向リンクは、article05のdateModifiedを不要に更新しないため今回は見送り、次回の内部リンク整備時に検討）
  - 管理ファイル更新: content-inventory.csv（新規行追加、トップ・ハブのlastmod更新、削除済み/ihin-kaitori/行を削除、article06/12/15/18の陳腐化した「公開(PR中)」表記を「公開」へ修正）、keyword-map.csv（新規行追加、あわせてlegacy-giving-basics・obon-family-planning-talkの欠落行を追加）、internal-link-map.csv（新規記事関連の行追加、/ihin-kaitori/関連4行を削除し削除済みの旨を記載、legacy-giving-basics・obon-family-planning-talkの欠落行を追加）、editorial-calendar.csv（該当タスクを完了に更新）、sitemap.xml（新規URL追加）
- 変更したURL: https://shukatsu-guide.jp/parent-shukatsu/siblings/（新規公開）／https://shukatsu-guide.jp/（新着記事・全記事一覧更新）／https://shukatsu-guide.jp/parent-shukatsu/（状況別ケース・記事一覧・FAQ更新）
- 検索意図: 「親 終活 兄弟姉妹」「終活 役割分担」「親の介護 兄弟姉妹 分担」をカバー。既存記事との検索意図の重複なし（keyword-map.csvで確認）
- 内部リンク: 上記「実施した作業」参照
- 技術変更: BreadcrumbList・FAQPage・Article構造化データを新規追加（DOM↔JSON-LD一致を`node tools/check-site.js`で確認）
- PDF/DOCX変更: なし（費用記録表はページ内の印刷可能な表として提供。独自PDF化は今回見送り、必要性があれば次回以降検討）
- 参考情報: 新規の法制度・統計・固有名詞の追加なし（本記事はアドバイス・会話例中心のコンテンツのため、source-policy.mdへの新規追加なし）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 35, internal links checked: 1041）。canonical（全ページ固有・重複なし）、meta description重複なし、robots.txt正常、意図しないnoindexなし、sitemap.xmlに新規URL反映済み・drafts混入なし、孤立ページなし（新規記事は4か所から被リンク）を個別確認。Playwright（ヘッドレスChromium）でモバイル(390px)・デスクトップ(1280px)のDOM計測（scrollWidth<=clientWidth）により横スクロールが発生しないことを確認し、主要セクション・表のスクリーンショットで表示崩れがないことも目視確認
- Search Console分析: `docs/seo/sc-data/` が引き続き未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
- 季節需要（6〜10週間後＝2026-09-28頃〜2026-10-26頃）確認: 該当する強い季節需要イベントは秋のお彼岸（9/23、既に対応済みのarticle14の範囲）程度で、この時間軸に新規性の高い季節記事は該当なし。編集カレンダー上、この期間はarticle06のデジタル終活チェックリスト化（2026-09-28〜10-02）・実家の片付け記事（2026-10前半）が既に計画済みのため、今回の追加着手なし
- 編集カレンダー確認: 次回未着手タスクは2026-08-24〜28（一人暮らしの親の終活チェックリスト、新規、/parent-shukatsu/living-alone/）。過去の未完了タスクの新たな遅延なし
- YMYLレビュー待ち: 変更なし（本記事は低YMYL区分のため今回のレビュー対象への追加なし。既存のarticle18/15/07/10/17/30項目記事/column2件の項目は継続）
- 阻害要因: 前述のとおり、2026-08-10〜08-17の間に管理ファイルへ記録されないまま多数のサイト変更が行われていたことを確認した。実際のサイト状態と乖離していた箇所（content-inventory.csv・internal-link-map.csvの/ihin-kaitori/記載、legacy-giving-basics・obon-family-planning-talkの欠落）を是正し、**運営者のご指示により、同日中に遡及記録（上記「2026-08-10〜08-14」セクション）とsource-policy.mdのお盆記事分の台帳追記、article05→本記事の相互リンクまで実施した**。ただし遡及記録は`git log`とサイト実物から復元したものであり、各作業時点での判断根拠・検証内容までは復元できていない
- 追加実施（同日、運営者のご指示による）:
  - `articles/article05.html`: 拒否パターン5（きょうだい不一致型）の本文と関連記事欄から本記事への相互リンクを追加。**軽微なリンク追加のためdateModified・最終更新日は据え置き**（本文を変えず更新日だけを変える行為の禁止、およびその逆に軽微な変更で更新日を偽らない方針に従った）
  - `docs/seo/source-policy.md`: お盆記事の出典5件（国税庁タックスアンサー2件・法務省・民間2件）を台帳へ転記、本記事の「新規一次情報なし」を明記
  - `docs/seo/run-log.md`: 2026-08-10〜08-14の遡及記録セクションを新設
- 次回予定: 2026-08-24週の一人暮らしの親の終活チェックリスト（新規、/parent-shukatsu/living-alone/）に着手予定
- PR: ドラフトPRを作成（PR #32）

### 2026-08-19 追記（同PRへの追加コミット・運営者のご指示による）

- 未参照だった旧アイキャッチ画像 `images/column-legacy-giving-basics.webp` を削除（上記「2026-08-10〜08-14」セクションの残課題を解消）。削除前に参照が`-v2.webp`の3か所のみであることを全文検索で確認済み
- **PR #32 は2026-08-19時点で未マージ**（オープン・ドラフト・mergeable_state=clean・レビューコメントなし）。本番反映はmainへのマージ時にGitHub Pagesが自動デプロイするため、マージの実行は運営者のご判断に委ねている（定期実行プロンプトでも「デフォルトブランチへ直接マージしない」と定めているため、自動運用側からは実行しない）

## 2026-08-10〜08-14（遡及記録：定期実行の記録外で反映された変更のまとめ）

- 記録日: 2026-08-17（週次定期実行時に検出し、事後的に整理したもの）
- 経緯: 2026-08-10の週次実行以降、この定期実行の管理ファイルに記録されないまま、別セッション（運営者からの直接依頼と推測）で **55コミット（マージ含む／実質24コミット）** がmainへ反映されていた。以下は`git log`とサイト実物から復元した内容であり、**各作業時点での判断根拠・検証内容までは復元できていない**（当時のセッションでしか分からないため）。今後の齟齬を防ぐための記録として残す
- 反映されていた変更（テーマ別）:
  - **新規記事3本（すべて`/column/`配下）**: `will-for-ordinary-families`（遺言書はお金持ちだけのもの？／2026-08-10）、`ai-shukatsu-first-step`（AIで終活を始める方法／2026-08-11）、`legacy-giving-basics`（遺贈寄付とは？／2026-08-12）、`obon-family-planning-talk`（お盆に家族で終活の話を始める方法／2026-08-13）※計4本
  - **法務コピーの是正**: 「エンディングノートに法的効力はない」等の断定表現を「それだけでは通常、財産を移す法的効力は生じません」「生前贈与、死因贈与、信託など目的に合う方法を専門家と検討」へ全面的に修正。`tools/check-site.js`に**禁止表現13件と必須表現の回帰防止チェックが追加**されており、以後この表現は自動検出される
  - **YMYL運用方針の変更（2026-08-11、運営者方針）**: 法務に触れるcolumn記事は「運営者が一次情報を読んだ個人の感想・整理」の枠組みで記載し、冒頭・末尾に監修未実施を明記する運用へ。`ymyl-review-queue.md`に反映済み
  - **テクニカルSEO**: BreadcrumbList構造化データを17ページへ一括追加（実装率11/29→28/29）、カスタム404ページ追加、article02のtitle/descriptionに「手順」を追加
  - **計測**: アフィリエイトクリック計測（`affiliate_click`）を`js/main.js`へ追加し、CTA計測（`lp_cta_click`）を3ページのインラインから同ファイルへ集約。商品識別を`data-product-id`/`data-product-name`ベースへ安定化
  - **収益導線**: お盆記事にボイスメモ商品のアフィリエイトリンク4本を追加（もしも経由）。**サイト全体のアフィリエイトリンクは30本→34本**（article08=20／article16=4／article17=4／article09=2／obon=4）
  - **デザイン**: 配色を深緑系→ローズ系パステル→**淡い青系パステル**へ2段階で刷新（現行は青系）。トップページに新着記事セクションを新設（最新3本・公開日つき、「運営者について」直後へ配置）し、全記事一覧への導線ボタンを追加
  - **削除**: Pollet宅配買取LP（`/ihin-kaitori/`）をサイトから削除（アフィリエイト審査が通らなかった等の理由は記録になし）。同ページへの内部リンクも全て差し替え済み
  - **画像**: column記事3本にアイキャッチ画像を追加（`images/column-*.webp`）
- 管理ファイルへの反映状況（2026-08-17時点で確認）:
  - `source-policy.md`・`ymyl-review-queue.md`: **適切に更新されていた**（column記事3本分の一次情報台帳・レビュー方針とも記載あり）
  - `content-inventory.csv`・`keyword-map.csv`・`internal-link-map.csv`: **未更新**（削除済みの`/ihin-kaitori/`が「公開」のまま残存、`legacy-giving-basics`・`obon-family-planning-talk`の行が欠落）→ 2026-08-17の実行で是正
  - `run-log.md`・`automation-state.json`: **未更新** → 本セクションで遡及記録
  - `source-policy.md`のお盆記事分（在ページには出典5件を明記済み）だけ台帳へ未転記だったため、2026-08-17に追記
- 残課題（2026-08-19に解消）: `images/column-legacy-giving-basics.webp`（v2への差し替えで未参照になった旧画像）がリポジトリに残存していた。2026-08-19に運営者のご指示で削除（削除前に、参照が`-v2.webp`の3か所（og:image・JSON-LD image・本文img）のみであることをHTML/CSS/JS/XML/CSV全文検索で確認済み。git履歴には残るため復元可能）
- 再発防止の提案: 運営者からの直接依頼で変更を行う場合も、同じ`docs/seo/`の管理ファイル（特に`run-log.md`・`content-inventory.csv`・`internal-link-map.csv`）を同時に更新する運用に統一することを推奨する

## 2026-08-13（PR #23 最終レビュー対応）

- 最新`main`を取り込み、PR #23の計測変更を統合状態で再検証
- `affiliate_click`の商品識別を、ページごとの見出しではなく安定した`data-product-id` / `data-product-name`から取得するよう修正
- 配置ごとの見出しは`placement`として分離し、同一商品を記事横断で集計できるようにした
- 未知のもしもリンクをAmazon扱いしないよう`shop=other`を追加し、不正なURLエンコードでもクリック処理を止めないようにした
- もしもリンクの正しい内訳は article08=20本、article09=2本、article16=4本、article17=4本（合計30本）
- 30本全件、CTA 16本、二重発火、商品ID・商品名の整合を回帰テストで確認

## 2026-08-12（臨時・運営者からのチャット依頼 その2：アフィリエイトのクリック計測）

- 実行日時: 2026-08-12 JST（PR #21マージ後、運営者から「進めてください」との依頼）
- ブランチ: claude/affiliate-click-tracking-2026-08-12（新規ドラフトPR運用）
- 前提: Google Search Console / Google Analytics への接続手段は引き続きこのセッションに存在しない。実データ分析はできないため、コードから検証できる改善を継続
- 判定: 全29公開ページの外部リンクを監査したところ、**サイトの収益源であるアフィリエイトリンク30本（もしも経由 af.moshimo.com）にクリック計測が一切設定されていない**ことを検出。どのページ・どの商品が実際にクリックされているかを把握できない状態だったため、これを最優先で対応
  - 内訳: article08（10商品×Amazon/楽天＝20本）、article09（2本）、article16（4本）、article17（4本）
  - Pollet（/ihin-kaitori/）のCTAは既に`data-cta`付きで`lp_cta_click`が計測しているため今回の対象外（二重計測を避ける）
- 実施した作業:
  - `js/main.js` にクリック計測を集約（全29ページで読み込み済みのため、HTML側の変更なしに全ページへ適用される）
    - **アフィリエイトクリック計測（新規）**: `af.moshimo.com`へのリンクを自動検出し`affiliate_click`イベントを送信。パラメータは `shop`・`product_id`・`product`・`placement`・`page_path`。商品ID・商品名は`.product-box`の明示属性から取得し、同じ商品を記事横断で集計する
    - **CTA計測の共通化（重複解消）**: 従来 index.html / ending-note/family-story/ / ihin-kaitori/ の3ページに同一のインラインスクリプトを重複記述していた`lp_cta_click`計測を`js/main.js`へ移動し、3ページのインラインブロックを削除。今後CTAを設置するページで計測を書き忘れる事故を防ぐ
  - 変更ファイル: `js/main.js`（計測を追加）、`index.html`・`ending-note/family-story/index.html`・`ihin-kaitori/index.html`（重複インラインを削除）
- 変更したURL: なし（表示内容・本文・title・meta descriptionの変更は一切なし。計測コードのみ）
- 検索意図: 変更なし
- 内部リンク: 変更なし
- 技術変更: GA4イベント`affiliate_click`を新規追加。`lp_cta_click`をmain.jsへ集約
- PDF/DOCX変更: なし
- 参考情報: 新規の法制度・統計・固有名詞の追加なし
- テスト結果:
  - `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 33, internal links checked: 947）
  - `js/main.js` の構文チェック（node vm）→ OK
  - **ヘッドレスChromium（Playwright）で実ページを開き、実際にクリックして`dataLayer`へ送信されるイベントを検証**（11項目すべてOK / NG 0件）
    - CTA計測: トップ3種（ヒーロー・親の終活・体験談バナー）／Pollet LP／体験談LP の5パターンで`lp_cta_click`が発火し、インライン削除後も動作することを確認
    - アフィリエイト計測: article08のAmazon・楽天両方、article09・16・17で`affiliate_click`が発火し、`shop`と`product`が正しく取得できることを確認。例: `{"shop":"rakuten","product":"1. 一番わかりやすいエンディングノート（リベラル社）"}`
    - 二重発火チェック: Pollet CTAのクリックで発火するイベントが`lp_cta_click`の1件のみであることを確認
- Search Console分析: データなし（`docs/seo/sc-data/`が引き続き未配置。SC/Analyticsへの接続手段もこのセッションにないため）
- YMYLレビュー待ち: 変更なし（計測コードのみで本文の記述は変更していない）
- 未解決事項: 計測が実際にGA4へ届いているかは、マージ・デプロイ後にGA4の「リアルタイム」または「イベント」レポートで`affiliate_click`・`lp_cta_click`を運営者にご確認いただく必要がある
- 次回予定: GA4に`affiliate_click`のデータが蓄積されたら、どの記事・どの商品が実際にクリックされているかを踏まえて収益記事（article08/09）の構成・CTA配置を見直す。実データ（SC/Analytics）が共有されれば、そちらに基づく改善を優先する
- PR: ドラフトPRを作成

## 2026-08-12（臨時・運営者からのチャット依頼：テクニカルSEO改善の継続）

- 実行日時: 2026-08-12 JST（PR #6・#7のマージ完了後、運営者から「続きをお願いいたします」との依頼）
- ブランチ: claude/breadcrumb-structured-data-2026-08-12（新規ドラフトPR運用）
- 前提: Google Search Console / Google Analytics への接続手段は引き続きこのセッションに存在しない（`ListConnectors`で確認済み、接続済みはGoogle Driveのみでチャット内は無効）。実データに基づく分析はできないため、**コードから検証可能なテクニカルSEOの不足**を洗い出して対応した
- 判定: 全29公開ページを機械的に監査したところ、**17ページでパンくずリストの構造化データ（BreadcrumbList JSON-LD）が欠落**していることを検出。いずれもDOM上には`<div class="container breadcrumb">`のパンくずが表示されているのに構造化データだけがない状態で、Google検索結果でのパンくずリッチリザルト表示の機会を逃していた。本プロンプト4章「構造化データのJSON構文」および11章「パンくず」の定期確認項目に該当するため、今回これを一括で補完
- 実施した作業:
  - BreadcrumbList JSON-LDを17ページへ新規追加（既存実装ページ＝article05/11/12/14/18・column配下3件・ハブ・30項目・体験談LPと同一形式に統一）
    - 記事14ページ: article01/02/03/04/06/07/08/09/10/13/15/16/17、ihin-kaitori
    - 固定3ページ: about.html、disclaimer.html、privacy.html
  - 各ページのDOM内パンくず（`<li>`要素のテキスト）と`<link rel="canonical">`のURLから機械的に生成し、**DOM表示とJSON-LDの文言が必ず一致する**ようにした（`tools/check-site.js`のDOM↔JSON-LD照合チェックで検証）
  - 挿入位置は既存ページと揃え、記事ページはArticle JSON-LDの直後、固定ページは`</head>`直前とした
  - index.html（トップページ）はパンくず自体が存在せず構造化データも不要のため対象外（意図的な除外）
- 変更したURL: 上記17ページ（本文・title・meta descriptionの変更は一切なし。構造化データの追加のみ）
- 検索意図: 変更なし（各ページの検索意図・コンテンツには手を加えていない）
- 内部リンク: 変更なし
- 技術変更: BreadcrumbList JSON-LDを17ページへ追加。サイト全体のパンくず構造化データ実装率が 11/29 → **28/29ページ**（index.htmlを除く全ページ）へ
- PDF/DOCX変更: なし
- 参考情報: 新規の法制度・統計・固有名詞の追加なし（構造化データのマークアップのみのため、source-policy.mdへの追加なし）
- テスト結果:
  - `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 33, internal links checked: 947）。同チェッカーはDOMのパンくずとJSON-LDの`name`が完全一致することを検査するため、17ページすべてで表示と構造化データの整合が取れていることを機械的に確認済み
  - 全公開ページのJSON-LDブロック67件を個別にJSONパースし、構文エラーがないことを確認
- Search Console分析: データなし（`docs/seo/sc-data/`が引き続き未配置。SC/Analyticsへの接続手段もこのセッションにないため、表示回数・CTR・掲載順位の分析は実施できていない）
- YMYLレビュー待ち: 変更なし（構造化データの追加のみで、本文の記述は変更していない）
- 未解決事項: パンくずリッチリザルトが実際に検索結果へ表示されるかは、Googleの再クロール後にSearch Consoleの「拡張」→「パンくずリスト」レポートで確認が必要。運営者にてマージ・デプロイ後にご確認いただきたい
- 次回予定: GA4クリック計測（`lp_cta_click`）が現状トップページ・体験談LP・Pollet LPの3ページのみのため、記事ページへの展開を検討。ただし実データ（SC/Analytics）が共有されれば、そちらに基づく改善を優先する
- PR: ドラフトPRを作成

## 2026-08-10（週次・定期実行）

- 実行日時: 2026-08-10 09:20 JST（Asia/Tokyo。無人の定期実行）
- ブランチ: claude/seo-weekly-2026-08-10（新規ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（7bf89e9）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認（オープンPRはPR #7「claude/lp-top-page-improvements-2026-07-31」のみで、トップページのクリック計測・CTA改善という別件のため対象外。同一タスクの未完了PRなし）
- 判定: 編集カレンダーの2026-08-10〜14週分は「article05を拒否・NG例まで拡張（大幅更新）」の1タスク。優先順位（本プロンプト3章、親の終活クラスターの柱記事＝優先度3）に該当し、期限どおりの週のため今回実施。前回大幅更新（2026-08-03 article09）から14日未経過だが、編集カレンダーに元々この週として計画されていた別記事のタスクであり、過去の運用実績（2026-07-19→07-27で8日しか空けずarticle12→article14の大幅更新を実施した前例）とも整合するため実施した。新規記事は編集カレンダー上、次回2026-08-17週（きょうだい役割分担）まで予定がないため今回は対象外
- 実施した作業:
  - `articles/article05.html`（親への切り出し方）を大幅改修:
    - 「逆効果になりやすいNGパターン」を4件→5件（新規追加：よその家と比較する）に拡張し、各パターンにNG会話例（実際にあった逆効果な言い方の具体例）と「なぜ逆効果か」「代わりにどうするか」を追加
    - 新規セクション「親が拒否したときの対応（パターン別）」を追加。先送り型・感情的拒否・無言型・自己完結型・きょうだい不一致型の5パターンごとに、対応方針と会話例を掲載
    - 冒頭に結論box・この記事でできるようになることboxを新設。既存の「それでも話が進まないときは」を「3つのステップ」として明確化し、地域の高齢者相談窓口という第三者の選択肢を明記（自治体講座・終活カウンセラーという既存の一般的表現の範囲内で追記、新たな統計・固有名詞は追加せず）
    - よくある質問（FAQ）4問を新設し、FAQPage JSON-LDを追加。BreadcrumbList JSON-LDも新規追加（他記事と同形式、DOM↔JSON-LD一致を確認）
    - `dateModified`・最終更新日を2026-08-10へ更新（本文構成を伴う実質更新）。公開日と最終更新日を併記する表記へ変更（他の大幅更新済み記事と統一）
    - title/meta description/OGPを「拒否されたときの対応」を含む内容に更新（検索意図・URLは変更なし）
  - 内部リンク修正: keyword-map.csvに以前から記載されていたarticle05→30項目（/parent-shukatsu/questions/）の内部リンクが本文に未実装だったため、「それでも話が進まないときの3つのステップ」内と関連記事欄に追加。あわせて関連記事欄へ親の終活ハブ（/parent-shukatsu/）へのリンクも追加し、internal-link-map.csvへ新規行を記録
  - 8月分の月次レビュー（本来8月最初の週次実行=2026-08-03で実施すべきだったが未実施だったため、今回catch-upで実施）:
    - 親の終活クラスタの内部リンク（hub⇄questions⇄article05⇄article11⇄article12等）を確認、internal-link-map.csvどおりで問題なし（今回追加したarticle05→30項目分を除く）
    - title重複: なし（tools/check-site.js検査でも確認）。meta description重複: 全26公開ページのdescriptionを機械比較し重複なし
    - 孤立ページ: なし（articles/ending-note/parent-shukatsu/ihin-kaitori配下の全ページが他ページから最低1件の内部リンクを受けていることを確認）
    - コンテンツカニバリゼーション: keyword-map.csv上、主検索意図の重複なし。article05の主検索意図「親 終活 切り出し方」は他記事と重複なし
    - 低品質ページの統合候補: なし
    - Search Consoleデータ分析: `docs/seo/sc-data/` が引き続き未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
  - 季節需要（6〜10週間後＝2026-09-21頃〜2026-10-19頃）確認: 該当する敬老の日・秋のお彼岸向けの記事更新（article14）は2026-07-27に対応済み。次の季節需要（年末年始・帰省）はeditorial-calendar.csvの2026-11前半・12月前半タスクとして既に計画済みのため、今回の追加着手なし
  - 編集カレンダー確認: 次回未着手タスクは2026-08-17〜21（親の終活を兄弟姉妹で進める役割分担、新規記事）。過去の未完了タスクの新たな遅延なし
  - 個別確認: canonical（26ページ全て固有URLで設定済み、重複なし）、robots.txt（Allow all + Sitemap行で正常）、意図しないnoindex（サイト内に該当なし。drafts/ディレクトリ自体が現存しない）、画像alt（本記事は画像追加なし）、PDF/DOCXリンク（downloads/配下は今回変更なし、既存リンクは前回まで確認済み）、新たな孤立ページ（なし）
- 変更したURL: https://shukatsu-guide.jp/articles/article05.html（本文大幅追加、title/description更新。検索意図・URLは変更なし）
- 検索意図: 主意図「親 終活 切り出し方」は維持。「親 終活 拒否」「親 終活 話したがらない」の周辺意図もカバー範囲に追加（keyword-map.csv更新）
- 内部リンク: article05→/parent-shukatsu/questions/、article05→/parent-shukatsu/ を新規追加
- 技術変更: BreadcrumbList・FAQPage JSON-LDを新規追加（DOM↔JSON-LD一致を`node tools/check-site.js`で確認）
- PDF/DOCX変更: なし
- 参考情報: 新規の法制度・統計・固有名詞の追加なし（本記事はアドバイス・会話例中心のコンテンツのため、source-policy.mdへの新規追加なし）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 30, internal links checked: 807）。Playwright（ヘッドレスChromium）で390px幅のスクリーンショットを取得し、横スクロールが発生しないことをDOM計測（scrollWidth<=clientWidth）で確認
- Search Console分析: データなし（`docs/seo/sc-data/`未配置。上記の月次レビュー参照）
- YMYLレビュー待ち: 変更なし（article05はYMYL区分「低」・専門家レビュー不要のため今回のレビュー対象外。既存のarticle18/15/07/10/17/30項目記事の項目は継続）
- 未解決事項: なし
- 次回予定: 2026-08-17週のきょうだい役割分担記事（新規、/parent-shukatsu/siblings/）に着手予定
- PR: ドラフトPRを作成

## 2026-08-04（臨時・運営者からのチャット依頼：デジタル遺産の相続対策記事）

- 実行日時: 2026-08-04 JST（週次定期実行とは別の、運営者からの詳細仕様つき直接依頼）
- ブランチ: claude/dreamy-noether-i7w9sb（新規ドラフトPR運用。週次PR #6とは別PR）
- 依頼内容: 「デジタル遺産 相続」を主キーワードとする新規記事の実装・掲載。記事構成・SEO要件・CTA・参考一次情報URL（国民生活センター/Apple×2/Google/法務省）が運営者から指定された
- 対応:
  - `articles/article18.html` を新規作成（article16/17が使用済みのため、指定の16ではなく次の空き番号18を使用）
    - H1「デジタル遺産の相続対策｜スマホの中の資産を家族に残す7ステップ」。デジタル遺産/デジタル遺品/デジタル契約の比較表、困る5ケース、資産一覧表（6種類×記録情報×注意点）、生前整理7ステップ、エンディングノートと遺言書の使い分け表、遺族向け初動、FAQ5問、まとめ＋2択カードCTA
    - article06（デジタル遺品全般の整理）とのカニバリ回避のため、本記事は「経済的価値のある資産の発見・相続準備」に限定し、写真・SNS・サブスクはarticle06へ誘導
    - パスワード・暗証番号・秘密鍵・シードフレーズをノートへ直接書かない方針を明記し、「家族がログインする」のではなく「公式相続窓口へ問い合わせる」形を一貫して案内
    - Article/BreadcrumbList/FAQPage構造化データを追加（FAQはDOMと機械照合一致）
  - 指定された一次情報5件＋NISA・暗号資産の取り扱いを事実確認（詳細はsource-policy.md台帳）。**全対象ドメインへの直接WebFetchがブロックされたため、複数検索クエリの一致による確認**。未確認の数値（相談件数・手数料額など）は記事に記載していない
  - アフィリエイトリンクは新規作成せず、CTAはすべて内部記事（article08比較記事・article10専門家相談記事）への送客とした（運営者指定の方針どおり）
  - 既存ページの更新: article06（お金セクション・もしもの設定・注意書きからarticle18へ誘導＋パスコード共有と読める箇所を最小修正＋関連記事欄）、article15（相続財産の調査からarticle18へ誘導＋関連記事欄）、index.html・parent-shukatsu/（全記事一覧へ追加）、sitemap.xml（article18追加、article06/15のlastmod更新）
  - article06の安全性修正: ステップ4の「（パスコードを）信頼できる家族にだけ伝える」を「封筒の保管場所だけを伝える」に修正し、Apple公式のセキュリティ案内（パスワードを共有しない）と整合させた。ステップ5に公式機能の固有名（故人アカウント管理連絡先/アカウント無効化管理ツール）を追記
  - 管理ファイル更新: content-inventory.csv／keyword-map.csv／internal-link-map.csv／editorial-calendar.csv／ymyl-review-queue.md（税理士または司法書士のレビュー待ちとして登録）／source-policy.md
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 29, internal links checked: 778）。モバイル幅（390px）・デスクトップ幅のスクリーンショットで表のはみ出しがないことを確認
- YMYLレビュー待ち: article18のNISA・暗号資産・相続の記述（税理士または司法書士。ymyl-review-queue.mdに登録済み）
- 阻害要因: 公的機関・Apple・Google・金融機関の全ドメインへの直接WebFetchがブロックされ、検索結果経由の確認に留まった（source-policy.mdに明記）。運営者ご本人による参考情報URLの原文確認を推奨
- 次回予定: 週次定期実行は従来どおり（次回はarticle05の大幅更新を予定）。本記事は公開2〜4週間後にインデックス状況を確認予定
- 特記事項: 本ブランチはmain基点のため、週次PR #6（article09/14の変更・同名管理ファイルの更新を含む）とは独立。運営者の指示によりPR #6を先にマージし、本ブランチへmainを取り込んで管理ファイルのコンフリクトを解消した（2026-08-04）

## 2026-08-03（週次・定期実行）

- 実行日時: 2026-08-03 09:12 JST
- ブランチ: claude/seo-weekly-2026-07-27（前回PR #6に追加コミット。article09は同PRの「次回予定」に残っていた同一タスクのため、新規ブランチ・新規PRは作らず既存PRを更新）
- 事前確認: git status（クリーン）／origin/main最新化／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認（PR #6: claude/seo-weekly-2026-07-27＝article09タスク残存、PR #7: claude/lp-top-page-improvements-2026-07-31＝トップページ改善で別件のため対象外）
- 判定: 編集カレンダーの2026-08-03〜07週分（30項目記事）は2026-07-11の初回実行で前倒し完了済みのため対象外。優先順位（本プロンプト3章「4. 公開予定を過ぎている記事」）に従い、PR #6に残っていた期限超過タスクのarticle09（無料EN記事へ独自PDF/Word版追加）を今回実施。前回大幅更新（2026-07-27 article14）から14日未経過のため、隔週の別記事大幅更新は対象外
- 実施した作業:
  - `tools/pdf/free-ending-note.html` を新規作成: 自社オリジナルの記入式エンディングノート（1.基本情報／2.財産・お金／3.医療・介護の希望／4.葬儀・お墓の希望／5.デジタル情報／6.家族へのメッセージ／見直し記録の7セクション。暗証番号・パスワード等は書かない注意書き、専門家相談の目安を明記）。市販品や他社コンテンツは転用せず、article02（書き方ガイド）の項目分類を参考に独自作成
  - ヘッドレスChromium（`/opt/pw-browsers/chromium-1194`）で `downloads/free-ending-note.pdf` を生成（A4・5ページ）。`tools/build-pdf.ps1`はWindows Chrome前提でこの実行環境（Linux）では動作しないため、同等のヘッドレス印刷コマンドを直接実行
  - docxスキル（`docx` npmライブラリ、スクラッチパッドに一時インストールして生成）で `downloads/free-ending-note.docx` を新規作成。PDF版と同一内容をWord形式で用意
  - `articles/article09.html` を更新: 「無料版エンディングノートの入手方法」セクションに、当サイトオリジナルの無料エンディングノート（PDF/Word、会員登録・メールアドレス入力不要）のダウンロード導線を追加。まとめセクションにも1文追加。dateModified/最終更新日を2026-08-03へ更新
  - 管理ファイル更新: content-inventory.csv／keyword-map.csv（article09の最終実質更新日を2026-08-03へ）、internal-link-map.csv（article09→PDF/DOCX、article09→article02の行を追加）、editorial-calendar.csv（2026-07-27〜31週のarticle09行を完了に更新）、sitemap.xml（article09のlastmod更新）
- 変更したURL: https://shukatsu-guide.jp/articles/article09.html（本文にダウンロード導線セクションを追加。検索意図・title・meta descriptionは変更なし）
- 作成ファイル: `tools/pdf/free-ending-note.html`、`downloads/free-ending-note.pdf`、`downloads/free-ending-note.docx`
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 29, internal links checked: 752）
- PDF/DOCX確認:
  - PDF: ヘッドレスChromiumのスクリーンショットで1ページ目のレイアウト・日本語表示（IPAGothicで代替表示）を目視確認。PDF本体は5ページ生成を確認（内部の`/Count 5`）
  - DOCX: python-docxでテキスト構造（86段落・9テーブル、想定どおりの見出し順）を確認し、docx-jsで生成したXML各パーツ（document.xml等）がすべて整形式であることをXMLパーサーで確認。**ただしこの実行環境ではLibreOffice（soffice）headless変換が機能せず**（`.docx`だけでなく単純な`.txt`ファイルの変換すら"source file could not be loaded"で失敗する環境側の制約。トリビアルなdocxでも同様に失敗することを確認済み）、PDF化しての見た目の目視確認はできなかった
- YMYLレビュー待ち: 変更なし（既存のarticle15/article07/article10/article17/30項目記事の項目のまま。article09は低YMYL区分のため今回のレビュー対象外）
- 阻害要因: この実行環境ではWindows向けPDFビルドスクリプト（tools/build-pdf.ps1）とLibreOffice headless変換が動作しないため、代替手段（ヘッドレスChromium直接実行、python-docxでの構造検証）で対応した。次回、Windows環境またはLibreOffice headless変換が正常に動く環境でPDF/DOCXの最終的な見た目を再確認することを推奨
- 次回予定: 2026-08-10週のarticle05（親への切り出し方を拒否・NG例まで拡張）に着手予定
- PR: 既存のPR #6（claude/seo-weekly-2026-07-27）へ追加コミットし、本文を更新

## 2026-07-31（臨時・運営者からのチャット依頼：トップページLP改善）

- 実行日時: 2026-07-31 JST（運営者から「LPの改善点を考えて実行してほしい。Search Console/Analyticsの確認も必ず行って」と依頼。運営者の指す「LP」はトップページ`https://shukatsu-guide.jp/index.html`）
- ブランチ: claude/lp-top-page-improvements-2026-07-31（新規ブランチ、PR #7）
- 重要な制約: このセッションにGoogle Search Console/Google Analyticsへの接続手段が存在しないことを確認（`ListConnectors`実行、接続済みはGoogle Driveのみでこのチャットでは無効）。運営者はご自身のブラウザでSC/Analyticsにログイン済みとのことだったが、それは本セッションのアクセス権とは別物であるため、実データは取得できない旨を運営者に説明した
- 対応（データに依存しない範囲の改善に限定）:
  - トップページの主要CTA・カテゴリカード4種・体験談LPバナー・クロージングCTAに`data-cta`属性とGA4イベント計測（`lp_cta_click`）を追加。`/ihin-kaitori/`・`/ending-note/family-story/`で既に使われている実装パターンを流用し、次回Analyticsを確認できる状態になった際に導線ごとのクリック傾向を把握できるようにした
  - ヒーローのリード文に「親の終活の進め方」を明記し、`docs/seo/seo-strategy.md`が定める最優先クラスタ「親の終活」への副CTA（`/parent-shukatsu/`）をヒーロー内に追加。既存のエンディングノートCTAは変更せず併記
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（作業時点: HTML files 28・内部リンク735件／PR #6マージ後にmainを取り込んで再検証: HTML files 29・内部リンク753件、いずれも全通過）
- 運営者への確認事項（PR本文にも記載）:
  1. Search Console「検索パフォーマンス」・GA4レポートのスクリーンショットまたはCSVをチャットへ貼っていただくか、Google Driveコネクタを有効化してエクスポートを共有いただければ、実データに基づく分析・改善に着手できる
  2. トップページの「よく読まれている記事」ランキング（article08/01/02固定）は実データ未確認のため今回変更していない。実データが得られ次第、見直しを推奨
  3. ヒーロー文言・副CTAの追加は今回の判断によるもので、A/Bテストや実データでの検証は未実施
- PR: ドラフトPR #7を作成
- 次回予定: 運営者から実データ（Search Console/Analytics）が共有され次第、データドリブンなLP改善（CTA文言・導線の見直し、ランキングの実データ反映）に着手
## 2026-07-27（週次・定期実行）

- 実行日時: 2026-07-27 09:15 JST
- ブランチ: claude/seo-weekly-2026-07-27（ドラフトPR運用）
- 事前確認: git status（クリーン）／origin/main最新化（0c6b8fc）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認（オープンPRなし、claude/pollet-lp-2026-07-20とclaude/seo-weekly-2026-07-20はマージ済みブランチとして残存のみ、重複作業なし）
- 判定: 編集カレンダーの2026-07-27〜31週分は「article09 PDF/Word版追加（大幅更新）」「article14 秋彼岸向け更新」の2タスク。1回の実行では大幅更新・記事更新をあわせて大量に行わないという原則と、季節需要（6〜10週間後＝2026年9月上旬〜10月上旬に敬老の日9/21・秋のお彼岸9/23が該当）を優先する順序（本プロンプト3章の優先順位5番）にもとづき、季節性の高いarticle14を今回実施。article09は次回に持ち越し
- 実施した作業:
  - article14.html（お墓の終活）を更新:
    - 改葬許可の法的根拠を明記（墓地、埋葬等に関する法律第5条：改葬には市町村長の許可が必要、申請先は焼骨が現に存する地の市区町村）
    - 「秋のお彼岸は、家族で話す好機」セクションを新設。2026年の秋分の日（9月23日・水）と、敬老の日（9/21）に挟まれた9/22が「国民の休日」で休日となり9/19〜23が連休になる旨（国立天文台の暦要項発表・複数報道で確認）を紹介し、状況別（承継者あり/なし/遠方）の考え方・会話例3パターン・「お彼岸に確認しておきたいことシート」（印刷せず本文チェックリストとして掲載）を追加
    - 「費用とトラブルを避けるために知っておきたいこと」セクションを新設。国民生活センターの相談件数推移（2021年度969件→2023年度1,148件、3〜4割が離檀料・改葬関連）、離檀料に法的基準がない点、宗派相違トラブル例、相談先（消費者ホットライン188・国民生活センター、法律問題は弁護士司法書士）を追加。具体的な費用相場（墓石撤去・永代供養等）は信頼できる一次情報が見つからなかったため数値を記載せず、「複数社の書面見積もりで比較する」案内にとどめた（未確認の価格を記載しない方針を遵守）
    - FAQ（4問）とFAQPage JSON-LD、BreadcrumbList JSON-LDを新規追加。冒頭に結論box・できるようになることboxを追加。関連記事に親の終活ガイド・article05を追加
    - dateModified/最終更新日を2026-07-27へ更新（本文を伴う実質更新）
  - parent-shukatsu/index.html（親の終活ハブ）: 記事一覧にarticle14を追加、状況別ケースに「実家のお墓が気になる場合」カードを新設しarticle14へリンク
  - sitemap.xml: article14・parent-shukatsu/のlastmodを2026-07-27へ更新
  - 管理ファイル更新: docs/seo/keyword-map.csv、docs/seo/content-inventory.csv、docs/seo/internal-link-map.csv、docs/seo/editorial-calendar.csv（該当タスクを完了に更新）、docs/seo/source-policy.md（新規一次情報3件を台帳へ追加）
- 変更したURL: https://shukatsu-guide.jp/articles/article14.html（本文追加・構造化データ追加）／https://shukatsu-guide.jp/parent-shukatsu/（内部リンク追加）
- 検索意図: 「墓じまい」「永代供養」「樹木葬」（既存の主意図は維持）に加え、秋のお彼岸を機に家族で話し合う読者の意図をカバー
- 内部リンク: 親の終活ハブ⇄article14を新規に相互整備。article14→article05（切り出し方）を追加
- 技術変更: BreadcrumbList・FAQPage JSON-LDを新規追加（他記事と同じ形式でDOM↔JSON-LD一致を確認）
- 参考情報:
  - 国立天文台「令和8年（2026）暦要項」（秋分の日9/23、9/19〜23の連休。確認日2026-07-27）
  - 墓地、埋葬等に関する法律第5条（厚生労働省法令等データベース。確認日2026-07-27）
  - 国民生活センター「墓・葬儀サービス（各種相談の件数や傾向）」（確認日2026-07-27）
  - いずれも直接WebFetchはブロックされたため、複数の検索クエリで再現性を確認する方法で裏取りした（詳細はsource-policy.md参照）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 28, internal links checked: 748）
- PR: ドラフトPRを作成
- YMYLレビュー待ち: 変更なし（既存キューを継続。article14自体は「中（行政手続・消費者トラブル）」区分で従来どおり「将来推奨」、緊急の専門家レビュー登録は不要と判断）
- 阻害要因: 墓石撤去・永代供養・樹木葬などの具体的な費用相場について、信頼できる一次情報（公的統計等）が見つからなかったため、本文には数値を記載せず「複数社見積もり」の案内にとどめた。編集カレンダーの「費用」項目は手続き面（改葬許可の法的根拠）とトラブル対応面（相談先）のみ充足し、具体的な金額の記載は今後一次情報が得られ次第の課題として残る
- 次回予定: 2026-07-27〜31週の残タスクであるarticle09（無料エンディングノートPDF/Word版追加）に着手予定

## 2026-07-21（臨時・運営者からのチャット依頼：Pollet LPの公開）

- 実行日時: 2026-07-21 JST（PR #5レビュー後、運営者から「公開してください」と依頼）
- ブランチ: claude/pollet-lp-2026-07-20（PR #5に追加コミット）
- 対応:
  - `drafts/ihin-kaitori/index.html` を `/ihin-kaitori/index.html` へ移動し、相対パス（`../../` → `../`）を修正
  - `<meta name="robots" content="noindex">` を削除
  - `datePublished`/`dateModified`/本文の公開日表記を実際の公開日 2026-07-21 に更新
  - `sitemap.xml` へ追加（lastmod 2026-07-21）
  - 内部リンクを追加: トップページ全記事一覧、親の終活ハブの記事一覧、article12（生前整理）の関連記事欄から、それぞれ`/ihin-kaitori/`へ
  - 管理ファイル更新: content-inventory.csv（状態を「下書き」→「公開」に更新）、internal-link-map.csv（新規リンク行を追加）
  - ページ末尾のTODOコメントを、公開後も残る作業（アフィリエイト承認後のリンク差し替え、キャンペーン条件の反映）だけに整理
- **重要**: Polletのアフィリエイトは引き続き審査中のため、CTAボタン3か所は現時点でもPollet公式サイト（`https://pollet.tech/lp`）への直リンクのまま。**このままでは当サイトにアフィリエイト収益は発生しない。** 承認後、正式なトラッキングURLをいただき次第、差し替えが必要
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 28, internal links checked: 734）
- 次回予定: Polletのアフィリエイト審査が承認され次第、トラッキングURLへの差し替えを実施

## 2026-07-20（臨時・運営者からのチャット依頼 その3：新規アフィリエイトLPの下書き）

- 実行日時: 2026-07-20 JST（PR #4マージ後の、別件のチャット依頼）
- ブランチ: claude/pollet-lp-2026-07-20（新規ブランチ。旧PR #4はマージ済みのため新規ブランチで対応）
- 依頼内容: 運営者が申請中の宅配買取サービス「Pollet」（pollet.tech）のアフィリエイトを促すLPを制作してほしい、あわせてrepo内にアップロードされた「日本の遺品整理市場リサーチ報告書」を参考にする指示
- 対応:
  - pollet.tech/lpへの直接WebFetchはブロックされたため、検索結果経由でサービス内容を確認。**Polletは訪問型の遺品整理業者ではなく、箱詰めして送るだけの宅配買取（リユース）サービス**であることを確認し、誤解を招かないようLP本文中に明記
  - アフィリエイトは運営者から「申請中」（未承認）と共有されており、正式なトラッキングリンクが存在しないため、**CTAボタンは暫定的にPollet公式サイト（https://pollet.tech/lp）への直リンクとし、正式リンクへの差し替えをHTMLコメントでTODOとして明記**
  - 査定額アップの具体的な金額・対象エリア・キャンペーン条件は一次情報で確認できなかったため、本文では断定的な数値を記載せず、「公式サイトでご確認ください」と誘導
  - リサーチ報告書内の公的統計（65歳以上人口比率、単身高齢世帯数、死亡数推移、空き家率）は出典が明記された政府統計のため、背景説明セクションでそのまま引用
  - `drafts/ihin-kaitori/index.html`として新規作成。**下書き運用**（`docs/seo/ymyl-review-queue.md`記載の手順どおり、`<meta name="robots" content="noindex">`付与・sitemap.xml未掲載・トップや他記事からの内部リンクなし）とし、まだ公開していない
  - 管理ファイル: content-inventory.csvに下書きとして1行追加（他の管理ファイルは、公開前のため今回は更新せず）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 28, internal links checked: 731。drafts/配下のnoindex必須チェックも通過）
- 公開前に必要な対応（ページ内TODOコメントにも記載）:
  1. Polletアフィリエイト審査の承認後、正式なトラッキングURLへ3か所のCTAリンクを差し替える
  2. 対象エリア・査定額アップ・キャンペーン条件を公式サイトの最新情報で確認し、本文に反映するか判断する
  3. 確認後、`drafts/ihin-kaitori/`から`/ihin-kaitori/`へ移動し、noindexを外し、sitemap.xmlへ追加する
  4. トップページ・article12等からの内部リンクを追加する
- 次回予定: Polletのアフィリエイト審査結果が出次第、運営者からの指示で公開作業を実施予定

## 2026-07-20（臨時・運営者からのチャット依頼 その2）

- 実行日時: 2026-07-20 JST（article16に続く、同日2件目のチャット依頼）
- ブランチ: claude/seo-weekly-2026-07-20（同PRに追加コミット）
- 依頼内容: ニュースURLの提示のみ（[ファイナンシャルフィールド「独身の兄が64歳で亡くなり、年金を一度も受け取れませんでした…」Yahoo!ニュース配信2026-07-16](https://news.yahoo.co.jp/articles/179865ee953109996557b106404ead565340e7d0)）
- 対応:
  - 記事の内容（独身・子どものいない兄が国民年金を40年納付し老齢基礎年金を受けずに64歳で死亡、同居のきょうだいが対象になりうる制度は何か）を検索結果経由で確認
  - 記事が扱う制度が「死亡一時金」（国民年金第1号被保険者が老齢基礎年金等を受けずに死亡した場合の一時金）であり、混同されやすい「未支給年金」（既に年金を受給していた方が死亡した場合の制度）とは別物である点を、日本年金機構の一次情報ページ2件（死亡一時金／未支給年金）で確認したうえで整理
  - `articles/article17.html`を新規作成。死亡一時金・未支給年金それぞれの要件・金額・時効を一次情報つきで解説し、家族が請求を忘れないためのチェックリストとエンディングノートへの記録項目を提案。アフィリエイトはarticle16と同じ実在リンクを再利用（新規リンクは作成せず）
  - 内部リンク: トップ全記事一覧・親の終活ハブ（記事一覧＋「親が亡くなった直後の方」導線）・article15関連記事欄に相互リンク追加
  - ymyl-review-queue.mdに、金額・時効の記述について社会保険労務士のレビュー待ちとして登録（一次情報での事実確認は済み、個別ケースへの当てはめの専門家レビューは未実施）
  - **注意**: news.yahoo.co.jp・nenkin.go.jpいずれも直接WebFetchがブロックされたため、検索結果経由（複数クエリで再現性を確認）での確認に留まる。詳細はsource-policy.mdに記録
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 27, internal links checked: 709）
- 特記事項: 同日3本目相当の新規記事（週次1本＋臨時2本）となり、通常の「新規記事は週1本まで」の原則を運営者の直接指示により超過している。今後さらにニュース記事の追加依頼が続く場合は、ペースについて運営者に一度確認することを推奨
- 次回予定: 週次側は従来どおり2026-07-27週のarticle09・article14に着手予定

## 2026-07-20（臨時・運営者からのチャット依頼）

- 実行日時: 2026-07-20 JST（同日の週次定期実行とは別に、運営者からセッション内で直接依頼）
- ブランチ: claude/seo-weekly-2026-07-20（週次PRに追加コミット）
- 依頼内容: 「ここ1週間の終活に関する記事を引用してレビューするページを書いてください。それに必要な商品を紹介するアフィリエイトも載せてください」+ もしもアフィリエイトの参考URL（`shop_site_id`が空欄で未完成のもの）
- 対応:
  - もしもの`shop_site_id`が空欄だった点、および「この1週間」の終活ニュースを機械的に検索しても信頼できる一次情報が見つからなかった点を運営者に確認。運営者から具体的なニュースURL（NBS長野放送「急な免許返納はリスク『認知症になりやすく』…『運転終活』」、Yahoo!ニュース配信2026-07-15）の提示を受け、これを基に記事化
  - `articles/article16.html`を新規作成。元記事の内容（長野県東御市の講座、真田自動車学校・宮下拓也氏、長野県警調べの事故統計、「運転終活」2ステップ）を紹介し、親への運転免許返納の切り出し方・会話例・エンディングノートへの記録項目につなげる構成。本文中に元記事へのリンクを明記し、報道の要約であって医学的・法的助言ではない旨を冒頭の注意書きで明示
  - アフィリエイト商品: 運営者から`shop_site_id`の正しい値・新規に紹介したい商品の指定がなかったため、新しいアフィリエイトリンクは作成せず、article08.htmlで既に使用されている実在のもしもリンク（一番わかりやすいエンディングノート／もしもに備える情報ノート、いずれも`a_id=5675374`のAmazon・`a_id=5675373`の楽天リンクをそのまま再利用）を文脈に合わせて再掲載
  - 内部リンク: トップページ全記事一覧・親の終活ハブの記事一覧・article05（親への切り出し方）の関連記事欄に相互リンクを追加
  - 管理ファイル更新: content-inventory.csv／keyword-map.csv／internal-link-map.csv／editorial-calendar.csv（臨時追加として記録）／sitemap.xml／automation-state.json／source-policy.md（ニュース引用元と確認日、直接WebFetchがブロックされたため検索結果の再現性で確認した旨を記録）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 26, internal links checked: 677）
- 特記事項: この記事は編集カレンダーに元々計画されていたものではなく、運営者からの当日のチャット依頼による追加。週次自動運用の「新規記事は週1本まで」の原則とは別に、運営者の直接指示によるものとして扱った
- 次回予定: 週次側は従来どおり2026-07-27週のarticle09・article14に着手予定

## 2026-07-20（週次・定期実行）

- 実行日時: 2026-07-20 09:08 JST
- ブランチ: claude/seo-weekly-2026-07-20（ドラフトPR運用）
- 判定:
  - 編集カレンダーの2026-07-20〜24週分（article11チェックリスト大幅改修＋親の終活ハブ新設）は2026-07-11の初回実行で前倒し完了済みのため、新規記事・大幅更新の対象なし
  - 前回大幅更新（2026-07-19 article12）から14日未経過のため、隔週の既存記事大幅更新も対象外
  - 半期YMYL事実確認（本来2026年7月最初の実行=7/11で実施すべきだったが未着手だったもの）が pending_review_tasks に残っていたため、今回これを実施
- 実施した作業:
  - git status／origin/main最新化（f63d804→43fde4b）／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・オープンPRを確認（mainのみ、オープンPRなし、重複作業なし）
  - 半期YMYL事実確認（2026年7月分）:
    - 対象14分野のうち、公開済み記事があるのは相続・税務（article15）、遺言（article07）、専門職の業務範囲（article10）、デジタルサービス（article06）、医療の一部（parent-shukatsu/questions/ Q6〜Q10）
    - article15の期限4件（相続放棄・限定承認は原則3か月／準確定申告は原則4か月／相続税申告・納付は原則10か月／相続登記義務化は2024-04-01施行・正当な理由なき申請懈怠で10万円以下の過料）について、裁判所・国税庁（2件）・法務省の公式ページを検索結果の引用内容で照合し、既存の記載と数値の齟齬がないことを確認。各記述に一次情報リンクを追加し、source-policy.mdの台帳に確認日2026-07-20で記録
    - article07（遺言3種比較・法務局保管制度）・article10（士業業務範囲）は、いずれも既に「目安」「詳しくは公証役場・法務局・各専門家にご確認ください」「法律アドバイスではありません」等の限定表現・免責があり、断定的な誤記載は見つからず。追加の一次情報付与は不要と判断（内容自体の専門家レビューは引き続き未実施）
    - article06（デジタル遺品）は特定サービス名・価格・統計の記載がなく、問題なし
    - 医療・人生会議・ACP・延命治療・認知症・介護・身元保証・死後事務・行政の相談窓口は該当する公開記事がないため今回はレビュー対象外（該当記事の公開/下書き作成時に実施）。専門家レビューが必要な箇所は引き続き docs/seo/ymyl-review-queue.md に登録したまま、「監修済み」表示はしていない
    - 直接のWebFetchはcourts.go.jp/nta.go.jp/moj.go.jpへのアクセスがブロックされたため実施できず、検索結果に含まれる当該公式ページの引用内容とタイトルの一致による確認とした。詳細はsource-policy.mdに記録
  - サイト健全性チェック: `node tools/check-site.js` 全通過（HTML 25件・内部リンク645件）
  - 個別確認: canonical（22ページ全て固有URLで重複なし）、robots.txt（Allow all + Sitemap行で正常）、意図しないnoindex（drafts以外になし）、画像alt（img要素はすべてalt属性あり）、PDF/DOCXリンク（downloads/配下3件すべて実在・リンク切れなし）、新たな孤立ページ（なし。tools/pdf/配下のPDFソースHTMLは非公開の生成元でありsitemap対象外のため正常）
  - Search Consoleデータ分析: `docs/seo/sc-data/` が未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
  - 季節需要（6〜10週間後 = 2026-08-31〜2026-09-24頃）確認: 敬老の日（2026-09-21）・秋のお彼岸（2026-09-23頃）が該当。対応するお墓記事更新（article14）は editorial-calendar.csv で2026-07-27〜31に計画済みのため、今回は追加着手なし
  - 編集カレンダー確認: 次回未着手タスクは2026-07-27〜31（article09 PDF/Word版追加、article14秋彼岸向け更新）。過去未完了タスクの新たな遅延なし
- 変更したファイル:
  - articles/article15.html（期限4件に一次情報リンク追加、dateModified/最終更新日を2026-07-20へ更新）
  - sitemap.xml（article15のlastmod更新）
  - docs/seo/content-inventory.csv、docs/seo/keyword-map.csv（article15の最終実質更新日を2026-07-20へ）
  - docs/seo/source-policy.md（一次情報台帳へ4件追加）
  - docs/seo/ymyl-review-queue.md（article15のステータス更新、半期事実確認の実施記録セクション追加）
  - docs/seo/automation-state.json、docs/seo/run-log.md
- 変更したURL: https://shukatsu-guide.jp/articles/article15.html（本文の一部・参考リンク追加、検索意図・タイトル・見出し構成は変更なし）
- 作成ファイル: なし（新規記事・新規PDFなし）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 25, internal links checked: 645）
- PR: ドラフトPRを作成
- YMYLレビュー待ち: article15の期限記述4件（一次情報URL付与済み・数値の専門家レビューは未）／article07・article10（専門家レビュー未）／30項目記事の延命治療項目（医療職レビュー推奨）／医療・人生会議・ACP・延命治療・認知症・介護・身元保証・死後事務・行政の相談窓口は該当記事なしのため次回該当記事公開時に実施
- 阻害要因: courts.go.jp/nta.go.jp/moj.go.jpへの直接WebFetchがブロックされたため、検索結果経由での確認に留まった（内容の性質上、数値・制度の同一性は高い確度で一致を確認できたと判断）。Search Consoleの実データが引き続き存在しないため、データ起点の分析は一部実施不可
- 次回予定: 2026-07-27週の article09（無料エンディングノートPDF/Word版追加）・article14（お墓記事の秋彼岸向け更新）に着手予定

## 2026-07-11（初回・手動実行）

- ブランチ: claude/seo-initial-2026-07-11（ドラフトPR運用）
- 実施:
  - 現状調査（site-audit.md）
  - 管理ファイル一式作成（docs/seo/ 配下12点＋.claude/prompts/shukatsu-seo-routine.md）
  - /parent-shukatsu/ カテゴリーハブ新設
  - /parent-shukatsu/questions/ 「親が元気なうちに聞いておくこと30項目」新設＋PDF
  - /articles/article11.html を「終活チェックリスト完全版」へ大幅改修＋PDF
  - トップのカテゴリカードに「親の終活」導線追加
  - sitemap.xml へ2URL追加・article11のlastmod更新
  - チェッカーを tools/check-site.js としてリポジトリへ正式移設（FAQ/パンくずJSON-LD照合・title/H1重複検査を含む）
- テスト: tools/check-site.js 全通過（結果はPR本文参照）
- 特記: カレンダー上7/20週・8/3週予定のタスクを初回に前倒し実施（editorial-calendar.csv に記載）

## 2026-07-16（週次・定期実行）

- 実行日時: 2026-07-16 15:27 JST
- ブランチ: claude/seo-weekly-2026-07-16（ドラフトPR運用）
- 判定: 新規記事・大幅更新ともに今回は対象なし（編集カレンダーの次回未着手タスクは2026-07-27〜31開始で未到来。前回大幅更新2026-07-11から14日未経過のため隔週更新も未到来）
- 実施した作業:
  - git status／デフォルトブランチ最新化／CLAUDE.md（リポジトリに存在せず）／docs/seo配下の管理ファイル一式／既存ブランチ・未完了PRを確認（オープンPRなし、重複作業なし）
  - サイト健全性チェック: `node tools/check-site.js` 全通過（HTML 24件・内部リンク629件、リンク切れ・アンカー不整合・タグ不整合・JSON-LD構文エラー・FAQ/パンくずDOM不一致・title重複・H1重複欠落・sitemap不整合・drafts混入いずれもなし）
  - 個別確認: meta description重複（なし）、canonical欠落（なし・全ページ設定済み）、意図しないnoindex（なし）、robots.txt（Allow all + Sitemap行で正常）、画像alt欠落（なし）、PDF/DOCXリンク（downloads/配下2件とも実在・リンク切れなし）
  - 月次レビュー（前回未実施だったため今回実施。last_monthly_review: null → 2026-07-16）:
    - 親の終活クラスタ内部リンク: hub↔questions↔article11の相互リンク、hubからarticle05/06/08/11/12/15への導線、questionsからhubへの戻りリンク（`href="../"`）を確認、いずれも internal-link-map.csv どおりで問題なし
    - 孤立ページ: なし（全24ページがトップまたは記事・ハブから到達可能）
    - コンテンツカニバリゼーション: keyword-map.csv上、主検索意図の重複なし（site-audit.md記載のとおり）
    - 低品質ページの統合候補: なし（全ページ公開10日以内、統合を要する薄いページなし）
  - Search Consoleデータ分析: `docs/seo/sc-data/` に該当月のCSVが未配置のためデータなし。表示回数・CTR・掲載順位・前月比較は「データ不足」として記録し、数値の推測は行っていない
  - 季節需要（6〜10週間後）確認: 敬老の日（2026-09-21）・秋のお彼岸（2026-09-23頃）が該当。対応するお墓記事更新は editorial-calendar.csv で2026-07-27〜31に既に計画済みのため、今回は追加着手なし
  - 編集カレンダー確認: 次回未着手タスクは2026-07-27〜31（article09 PDF/Word版追加、article14秋彼岸向け更新）。過去未完了タスクの遅延なし
- 変更したファイル: docs/seo/automation-state.json、docs/seo/run-log.md（管理ファイルのみ。記事・サイトページの変更なし）
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 24, internal links checked: 629）
- YMYLレビュー待ち: 半期YMYL事実確認（医療/介護/相続/税務等14分野）が2026年7月分未着手（初回実行2026-07-11時点で未実施のまま）。大型タスクのため今回は着手せず、pending_review_tasksに記録し次回以降で優先着手予定
- 阻害要因: なし（Search Consoleの実データが存在しないためデータ起点の分析のみ一部実施不可。記事コンテンツの安全な変更対象が今回は存在しなかった）
- PR: ドラフトPRを作成（管理ファイル更新のみ）
- 次回予定: 2026-07-27週の article09（無料エンディングノートPDF/Word版追加）・article14（お墓記事の秋彼岸向け更新）に着手予定。半期YMYLレビューも状況を見て早期着手を検討

## 2026-07-19（臨時・手動実行：Search Console改善対応）

- 実行日時: 2026-07-19 午前 JST（運営者依頼による臨時実行。週次ルーチンとは別）
- ブランチ: claude/seo-article12-2026-07-19（ドラフトPR運用）
- きっかけ: Search Console「ページのインデックス登録」レポート（最終更新2026-07-10）の確認依頼
- SC調査結果（未登録6件の内訳）:
  - noindex除外×2: /tag/沖縄/ ほか → 前所有者WordPress時代の残骸（最終クロール2025年2月）。現在404。対応不要
  - リダイレクト×1: https://www.shukatsu-guide.jp/ → www→apexの301で正常。対応不要
  - 代替ページ(canonical)×1: /index.html → canonicalで「/」に統合済みで正常。対応不要
  - クロール済み-未登録×2: http://版トップ（https版が登録済みで対応不要）と **/articles/article12.html（要改善と判断）**
- 実施: article12（生前整理）を大幅改修（編集カレンダー2026-10後半の「部屋別リスト+8週間計画」タスクを前倒し）
  - 冒頭結論ボックス・部屋別チェックリスト6エリア・品目別の手放し方表（家電リサイクル4品目注意含む）・8週間モデルプラン表・親の生前整理の会話例・失敗5つ・業者依頼の注意（一般廃棄物処理業の許可確認・国民生活センター出典リンク・見積もり確認項目）・FAQ6問を追加
  - BreadcrumbList/FAQPage構造化データ追加、dateModified 2026-07-19、title/description刷新（URL変更なし）
  - 4レンズ検証（禁止表現/事実/日本語/検索意図）を実施し、断定表現の緩和・係り受け修正・老前整理の定義補足など17件中15件を反映（不採用2件=架空事例の追加提案・資格記載への疑義は運営者確認事項へ）
  - 印刷用PDF新規作成: downloads/seizen-seiri-checklist.pdf（ソース tools/pdf/seizen-seiri-checklist.html、A4・2ページ・生成確認済み）
  - 導線: トップ/体験談LP/親の終活ハブの記事一覧アンカーを新タイトルへ、article12→hub/30項目/article05リンク追加
  - sitemap.xml: article12のlastmodを2026-07-19へ。SCでサイトマップ再送信済み（検出20→22ページに増加）
  - 管理ファイル: content-inventory/keyword-map/internal-link-map/editorial-calendar 更新（PR#1マージ済みに伴うPR中→公開の状態反映含む）
- テスト結果: node tools/check-site.js → 後述PR本文参照
- 次回予定: PRマージ後にSearch ConsoleでサイトマップTB再送信・article12のインデックス登録リクエスト。/parent-shukatsu/ と /parent-shukatsu/questions/ は公開済みのため即日リクエスト


## 2026-09-06（週次・終活の相談先比較 / Draft PR #39）

- 判定: 編集カレンダー2026-09-07〜11週の「終活の相談先比較」に、最新mainから独立したDraft PR #39として着手。未反映のPR #36（/cost/）とはブランチ・本文とも分離し、相互リンクやトップ/ハブ更新をこの時点では行わない。
- 実施: `/where-to-ask/` を新設。検索意図を「終活で何をどこに相談すればよいか分からない」とし、悩みを「介護・暮らし」「契約・料金」「相続・遺言などの法的手続き」「家族での準備」に分けて、最初の窓口を選ぶ入口記事に限定。
- 棲み分け: article10の士業比較、PR #36の終活費用、`/column/parent-care-without-burnout/` の介護準備とは扱う範囲を分離。業務範囲・制度適用・費用・契約の結論は書かず、公式情報・担当窓口・専門家への確認を案内。
- 出典・YMYL対応: 厚生労働省（地域包括支援センター）、消費者庁（188）、法テラス（情報提供業務）の公式ページを2026-09-06に確認。source-policy.mdとymyl-review-queue.mdへ記録。
- 導線: 本文と関連記事欄からarticle10、親に聞く30項目、兄弟姉妹での分担、終活チェックリスト完全版へリンク。#36の状態に依存する費用記事へのリンクは追加しない。
- テスト結果: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 38、internal links checked: 1150）／`node tools/check-click-tracking.js` → PASSED（public HTML: 34、affiliate links: 34、CTAs: 13、products: 12）／`git diff --check origin/main...HEAD` → PASS。
- 残作業: #36の公開判断後、必要ならトップ・親の終活ハブへの導線を競合なく追加する。

## 2026-09-14 PR #40 → #41 統合確認

- 運営者の「必要な分はマージ」指示に基づく公開前確認。PR #40の公開日・YMYL確認記録を保持し、重複する台帳行を統合。
- `/cost/`は今回の新規公開。下書き作成日2026-08-31と区別し、公開日は2026-09-14で表示・JSON-LD・sitemap・台帳・新着順を同期。
- `/where-to-ask/`の公開日・最終実質更新日は2026-09-06を保持。今回の相互リンク追加日は実行記録に残し、記事更新日を繰り上げない。
- トップと親の終活ハブの新着・ケースカード追加は2026-09-14。sitemapと両台帳を同期。
- 費用記事の一次情報を再確認（source-policy.md参照）。専門家レビュー未実施の扱いは維持。
- `node tools/check-site.js`・`node tools/check-click-tracking.js`を統合後に再実行。結果はPR本文へ記録。

## 2026-09-14 PR #42 統合確認

- PR #40 → #41 → #42の順に統合。上記週次ログの「孤立中」「PR #40・#41未マージ」は作業時点の履歴で、今回の統合後の状態ではない。
- `/cost/`初公開日2026-09-14、`/where-to-ask/`公開日・最終実質更新日2026-09-06を保持。現行台帳から古い孤立ページ注記を削除し、トップ・ハブ・費用記事の内部リンクを保持。
- #41と#42の実行履歴を両方保持し、最新の新規記事は`/cost/`。相談先の公式情報確認済みと専門家レビュー未実施を分けて記録。
- #42のリンク追加対象5ページのdateModified・sitemap lastmod・最終実質更新日は維持（ハブは#41のケースカード追加日2026-09-14を維持）。
# 2026-10-06 臨時（運営者指示）: 生前墓の独自記事とアイキャッチ

- 判定: 運営者指定のLIMO記事は、制度改正ニュースではなく、生前に供養先を選ぶ傾向を示す民間調査記事。既存 article14（墓じまい・供養先の選択肢）とは検索意図を分け、「生前墓を契約する前の比較・税務の誤解防止」に限定した新規記事として作成。
- ブランチ: `codex/pre-need-grave-guide-2026-10-06`
- 変更URL: `/column/pre-need-grave-guide/`
- 新規ファイル: `column/pre-need-grave-guide/index.html`、`images/column-pre-need-grave-guide.webp`
- 内容: 一般墓・納骨堂・樹木葬の2026年平均購入金額、相続税非課税の条件と誤解、未払代金の債務控除不可、契約前7項目、家族会話例、チェックリスト、FAQ3件、CTA、出典。
- 画像: 画像生成機能で作成したオリジナル写真調画像を1200×675 WebP（約51KB）に最適化。文字・ロゴ・墓石・個人情報なし。本文・OGP・Article構造化データで使用。
- 内部リンク: トップ新着・全記事一覧、article14から新記事へ。新記事からarticle14、cost、article13、article05、questions、where-to-askへ。
- SEO: canonical、Article/BreadcrumbList/FAQPage JSON-LD、OGP、width/height、alt、sitemapを追加。管理ファイル（inventory/keyword/internal-link/editorial/source/YMYL）を同期。
- 出典: 国税庁No.4108/4102/4126/4129、鎌倉新書2026年調査、NEXER Group民間調査を2026-10-06確認。LIMOは記事化のきっかけとしてのみ明記。
- YMYL: 税理士レビュー未実施。一次情報と免責を明記し、個別判断は税理士・税務署へ誘導。YMYLレビュー待ちキューへ登録。
- テスト: 実装後に `node tools/check-site.js`、`node tools/check-click-tracking.js`、`git diff --check`、JSON-LD構文、画像寸法を確認する。
- 公開: リポジトリ方針に従い、デフォルトブランチへの直接コミット・直接マージは行わずPRで確認待ちとする。

# 2026-10-13 臨時（運営者指示）: 住宅型有料老人ホームの登録制と入居前チェックリスト（下書き）

- 判定: keyword-map・content-inventory・editorial-calendarに「有料老人ホーム」「住宅型」「高齢者住宅」の既存ページなし。介護の下書き `/column/parent-care-without-burnout/`（家族会議・費用・相談先）とは検索意図が異なる（本記事は入居先の制度と契約前確認）ため新規作成。
- ブランチ: `claude/housing-type-nursing-home-registration-2026-10-13`
- 新規ファイル: `drafts/housing-type-nursing-home-registration-checklist/index.html`（noindex・sitemap非掲載・公開日未定。datePublished/dateModifiedは公開日確定時に追加）
- 内容: ニュースの事実（経過表・登録制の対象の方向・未確定事項）、一般的な解説（住宅型の仕組み）、編集部の提案（入居前10項目・家族の3ステップ・会話例）、相談先、チェックリスト、FAQ4件（FAQPage JSON-LDと一致）、CTA（questions）、出典6件。
- SEO: canonical（公開予定URL）、OGP、Twitter Card、Article/BreadcrumbList/FAQPage JSON-LD。sitemapは下書きのため未追加（check-site.jsがdrafts混入を検出する仕様）。
- 画像: 運営者指定の生成画像 `housing-type-senior-home-checklist-hero.png`（1672×941）がリポジトリに未配置。代替画像・仮画像は使わず、本文のimgは未挿入。og:image・Article imageは既存命名規則の予定パス `images/column-housing-type-nursing-home-registration-checklist.webp` を指す（公開前に画像配置が必須。手順はページ冒頭コメント）。
- 内部リンク: 新記事から parent-shukatsu ハブ・living-alone・questions・siblings・cost・where-to-ask へ。被リンクは公開時に追加（下書きへのリンクを公開ページに置かないため）。
- YMYL: 専門家レビュー未実施。ymyl-review-queueへ登録。法律・医療・税務の断定は追加していない。
- テスト: `node tools/check-site.js`、`node tools/check-click-tracking.js`、`git diff --check`、PC/モバイル表示確認。
- 公開: 画像配置と公開前レビューまで下書きのまま。mainへの直接コミット・マージは行わない。
- 追記（同日）: 運営者がPRブランチへ生成画像（`ChatGPT 画像 2026年10月13日 11_57_34.png`、1672×941 PNG、約2.1MB）をアップロード。指示に従い `images/housing-type-senior-home-checklist-hero.png` へリネームし、既存方式（Pillow・中央フィット・WebP品質82）で `images/column-housing-type-nursing-home-registration-checklist.webp`（1200×675、約77KB）を生成。AVIF・`<picture>` は既存記事で未使用のため作成しない。変換前後を目視確認（文字・ロゴ・個人情報なし、alt と内容が一致）。本文 h1 直後に `width`/`height`/`fetchpriority="high"`（遅延読み込みなし）で挿入。og:image・Article image も同ファイルを指す。
- 追記（同日）: 運営者指示により元PNG `images/housing-type-senior-home-checklist-hero.png`（約2.1MB）をリポジトリから削除。本文・OGP・構造化データはWebPのみを参照しており影響なし。既存記事と同じく元画像は置かない運用に揃えた。
- 追記（同日）: 運営者が生成画像の新しい版（`ChatGPT 画像 2026年10月13日 12_42_22.png`、1672×941）をアップロード。前版との差は細部の質感のみで構図・人物・alt対象は同一。最新版として同じ方式でWebP（1200×675、約78KB）を再生成し目視確認。元PNGは運営者指示に従いリポジトリから削除。

## 2026-10-05（週次・実家の片付け新規記事 / Draft PR）

- 実行日時: 2026-10-05 09:06 JST／ブランチ: claude/seo-weekly-2026-10-05（main 135dd21起点）
- 事前確認: オープンPR #43（身元保証下書き）・#44（article11大幅更新）・#45（article06デジタル終活）・#47（living-alone 4点統一）を確認。いずれも本タスク（実家の片付け）と対象が異なり重複なし。#45が扱う編集カレンダー2026-09-28週のarticle06は処理せず、そちらに委ねる。
- 処理したタスク: 編集カレンダー2026-10前半「実家の片付けを親と喧嘩せず進める手順」を新規作成。
- 作成ファイル: parent-shukatsu/jikka-katazuke/index.html
- 変更: sitemap.xml、index.html・parent-shukatsu/index.html（新着導線）、articles/article12.html（関連記事）、docs/seo管理ファイル一式
- 検索意図: 「実家 片付け 親 嫌がる／喧嘩」。article12（生前整理の方法・部屋別リスト）とは分離し、親との進め方・NG行動・会話例に特化。
- 事実面: 新規の法制度・統計・価格・固有名詞は追加せず。会話例は一般的な例で実在の相談事例ではない。専門家監修の表示なし。
- 月次レビュー（10月）: title・meta description重複なし（機械確認）。Search Consoleデータ（docs/seo/sc-data/）未配置のためSC分析はデータ不足として未実施。
- 四半期（10月）エンディングノート比較記事の商品確認: 未実施（阻害要因: 外部サイト確認が必要）。12月前半の更新タスクと合わせて実施予定。
- 季節確認: 6〜10週後（11月中旬〜12月中旬）は年末年始の帰省需要。既存の「11前半 帰省前確認シート」タスクで対応予定。薄い季節記事は作らない。
- テスト結果: node tools/check-site.js → ALL CHECKS PASSED（HTML 40、内部リンク1252）／node tools/check-click-tracking.js → PASSED／git diff --check → PASS。実ブラウザでの表示確認は未実施。
- YMYLレビュー待ち: 新規なし（低YMYL）。
- 阻害要因: 未マージPR(#43/#44/#45/#47)との軽微なコンフリクト可能性。
- 次回予定: 2026-11前半「帰省前確認シートを30項目記事へ追加」。article11の隔週大幅更新は#44のマージ状況を確認。

## 2026-10-19 PR #48 最新mainとの競合解消

- 対象PR: https://github.com/tfqys680-jpg/shukatsu-site/pull/48 。PR head `48d8195` にmain `c2cd9e5`を統合。
- 競合3件（automation-state/internal-link-map/run-log）は双方の履歴・リンクを保持して解消。生前墓記事・画像・article14/トップ導線・既存34件のsitemap/lastmodを保持。
- 実家の片付け記事の本文は初稿と同一。トップ・ハブ・article12からの導線を保持。リンク台帳のリンク元を3行に分け、相談先article10の記録漏れを補完。
- 未公開状態・初稿の日付仮値・会話例/認知症/溜め込み/不動産案内の公開前判断を台帳とYMYLレビュー待ちへ記録。公開済みの生前墓記事をlast_new_articleに保持。未実施の専門家確認を完了扱いにしない。
- 他オープンPRとの競合をローカル3-way統合で確認。#45/#50/#51/#52はGitHub差分からテキストツリーを再構成（#51の新規画像は対象外）。推奨順と各PRの前提は `pr48-integration-review.md` 。順序のみでは競合は消えず、各段階で再統合する。
- 検証: `node tools/check-site.js` PASS（HTML41・内部リンク1,288）、`node tools/check-click-tracking.js` PASS（公開パスHTML37・affiliate34・CTA13・商品12）、`git diff --check` PASS。追加監査でCSV列数/重複、新記事登録/日付、全main HTMLと既存リンク・台帳行・履歴の保持を確認。
- 実表示/印刷は未検証（Playwright用Chromium実行ファイルなし）。これは表示合格やGitHub CI成功の記録ではない。
- mainへのマージ・公開は未実施。公開前に根拠・内容レビュー・初公開日を判断して同期する。

## 2026-10-19 PR #48 公開承認と公開前整備

- 運営者の「マージ、本番公開してください」を受領。対象はPR #48。
- 公開日・実質更新日を2026-10-19に確定し、記事表示・Article・content-inventory・keyword-map・sitemapを同期。トップ新着は片付け記事→生前墓→費用記事の3件。相談先記事の全記事一覧・ハブ導線は保持。
- 厚生労働省の認知症相談先/意思決定支援紹介と国民生活センターの不用品回収注意の原文を確認し、本文の参考情報とsource-policyへ記録。一般的な提案と出典の範囲を分け、専門家レビュー未実施を本文にも明記。許可・回収方法は自治体で確認する案内を追加。
- 印刷時の表の折返しCSSを既存の実装パターンに沿って追加。実表示・印刷はこの記録時点で未検証。
- `node tools/check-site.js` PASS（HTML41・内部リンク1,288）、`node tools/check-click-tracking.js` PASS、`git diff --check` PASS。CSV列数/URL一意性、新記事の全日付、新着3件順序を個別確認。
- GitHub Pagesの配信結果はマージ後に確認する。専門家レビューを実施済みと扱わない。

### 2026-10-19 追記: PR #45の3回目のマージコンフリクト解消

- 検出: 定期チェックインでPR #45のmergeable_stateが`dirty`に変化。origin/mainを確認したところ、運営者がPR #48（実家の片付け記事 /parent-shukatsu/jikka-katazuke/、生前墓記事との統合・公開承認）をマージ済み（main = `71e9b73`）だったため。
- 対応: `git fetch origin main && git merge origin/main --no-edit` を実行。競合2件:
  - `docs/seo/editorial-calendar.csv`: article06行（本ブランチの完了記録）とjikka-katazuke行（main側でPR #48マージにより完了・URL確定）が隣接行で競合。両方の完了情報を保持する形で解消（article06=本ブランチの記述、jikka-katazuke=mainの記述をそのまま採用）。
  - `docs/seo/automation-state.json`: ヘッダー項目（last_run/last_new_article/last_monthly_review）はmain側の新しい値（2026-10-19公開承認・2026-10-05月次レビュー）を採用し、last_major_updateは本ブランチの値（2026-09-28 article06、PR #45未マージのため一時的にmain側の表記が古いarticle05に戻っている旨を注記）を維持。completed_tasksの末尾は、本ブランチの2026-09-28記録・2026-10-06ドリフト確認記録を保持したうえで、main側が別途記録していたjikka-katazuke公開準備・PR #48競合解消・PR #48公開前整備の3件を時系列順に追加し、重複する2026-10-06のpre-need-grave-guide記録はmain側の簡略版を省略（本ブランチ側がPR45マージ経緯を含めた詳細版のため）。
- 新規ファイル（PR #48分、/parent-shukatsu/jikka-katazuke/の本文・画像・docs/seo/pr48-integration-review.md等）はクリーンに統合。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 41、internal links checked: 1304）、`node tools/check-click-tracking.js` → PASSED（public HTML: 37、affiliate 34・CTA 13・products 12）、`git diff --check` → PASS、`node -e "JSON.parse(...)"` でautomation-state.jsonの構文確認。
- マージ後、GitHub側のmergeable_stateがcleanへ落ち着くことを確認してから監視を再開する。

## 2026-10-22 臨時（運営者指示）: 人生会議（ACP）記事の下書き化

- 運営者がチャットで原稿（スラッグ advance-care-planning-family-checklist・description・本文・FAQ JSON-LD・出典・編集確認用の表）を提供。
- ymyl-review-queue.md の「ACP/延命治療記事は医療職レビュー完了まで公開しない」に従い、`drafts/advance-care-planning-family-checklist/index.html` に noindex 下書きとして作成。sitemap・トップ・ハブへは未追加。公開予定URLは `/column/advance-care-planning-family-checklist/`。
- 本文は原稿どおり。`【内部リンク：…】` を実リンク（/parent-shukatsu/questions/・/articles/article02.html・/articles/article01.html）へ置換し、相談先の節に /where-to-ask/ を追加。FAQはDOMとJSON-LDを同一文にし、表記はQ1.〜にそろえた。アイキャッチは同日追加（運営者提供ZIPの2026-10-20生成画像を1200x675 WebP化、目視確認済み。下記参照）。
- 編集確認用の3表（主張と出典・人手確認箇所・確認できなかったこと）は本文から外し `docs/seo/acp-draft-review.md` へ移した。出典台帳は source-policy.md に追記。
- 管理ファイル: content-inventory / keyword-map / internal-link-map / editorial-calendar（2027-03タスクを一部下書き作成済みへ）/ ymyl-review-queue / automation-state を更新。
- YMYLレビュー待ち: 医療職（必須）、法律部分は司法書士/弁護士推奨。専門家レビューは未実施。
- 次回: 医療職レビュー後に公開手順（HTML冒頭コメント）を実施。公開直前に2027年度介護報酬改定の議論の進捗を再確認。
- 追記（同日・運営者指示「必要な画像を使って、マージしてください」）: 運営者提供ZIP（shukatsu-generated-images-20261009-22、12枚・掲載なし）を全数目視し、ACPの「家族＋医療・ケアチームで話す」内容に合う 2026-10-20 分（sha256 284a3226…）を選定。`images/column-advance-care-planning-family-checklist.webp`（1200x675）に変換し、本文・OGP・Article JSON-LDに設定。文字化け・人物の崩れがないことを目視確認。PR #53 はマージするが、noindex下書きのまま（sitemap・トップ・ハブ未掲載）で、医療職レビュー完了まで公開しない方針は維持。他の11枚は対応記事未確認のため未使用。
# 2026-10-22 臨時（運営者指示）: PR #51 住宅型有料老人ホーム記事の公開準備

- 指示: 運営者「おすすめで進めてください」。PR #48公開時の前例に合わせ、公開できる状態まで整備。マージ（本番配信）は運営者の明示承認を得てから行う。
- 最新main（PR #48: 実家の片付け記事）をPRブランチへマージ。content-inventory・internal-link-map・keyword-map・source-policy・run-logの追記競合は両方の行を残して解消。
- 内容更新: 第10回検討会（2026-10-09）資料の施行予定（2027年12月）と既存ホームの経過措置（1年間）を、経過表・結論・未確定事項の注記・FAQ Q2・まとめへ「予定」として反映。出典を検討会トップ・第10回・第9回の各ページに整理。
- 公開準備: drafts/housing-type-nursing-home-registration-checklist/ → column/ へ移動、noindexと下書きコメントを削除、Article JSON-LDにdatePublished/dateModified=2026-10-22（公開予定日）を追加、表示日付を同期、sitemapへ追加。マージ日が10/22から変わる場合は、表示・Article・台帳・sitemap・トップ新着の日付を実日付へ同期してからマージする。
- 導線: トップ新着（先頭に追加し最古のcost/を外す）・全記事一覧、親の終活ハブ記事一覧、where-to-ask・living-aloneの関連記事欄。リンク追加のみのため各ページのdateModified・lastmodは据え置き。
- YMYL: 専門家レビュー未実施・将来推奨（ymyl-review-queue・automation-stateに記録）。

# 2026-10-22 PR #51 公開（運営者承認）

- 運営者が「マージして公開してください」と明示承認（21:14 JST時点で公開予定日2026-10-22と同日のため日付の再同期は不要）。
- 最新main（PR #53: 人生会議・ACPの下書き）をPRブランチへマージ。internal-link-map・run-log・source-policy・automation-stateの追記競合は両方の記録を残して解消。PR #53の下書き（drafts/・noindex）には手を加えていない。
- 台帳（content-inventory・keyword-map・editorial-calendar・ymyl-review-queue・automation-state）の状態を「公開準備完了・マージ承認待ち」から「公開」へ更新。
- 検証後、PR #51をsquash mergeで配信（元PNGをmain履歴に入れないため）。専門家レビューは未実施・将来推奨。


## 2026-10-22 PR #53 マージ後のCodexレビュー対応（ACP下書き）

> 以下は当時の対応履歴。同意書・署名の記述に関する事実認定と再確認待ちは、2026-10-23の原文照合で訂正・解消（本ファイル末尾、acp-draft-review.md参照）。

- 指摘（P2）: 比較表の「医療同意書」行が出典（がん情報サービス「手術（外科治療） もっと詳しく」）の範囲を超えて、個別の医療行為一般・同意書への署名まで一般化している。台帳にも「署名する」と記録されている。
- 対応: この環境から ganjoho.jp へ接続できず原文は未照合。指摘が正しくても誤りでも成り立つよう、表の行を「医療同意書（手術の同意書など）」「手術などについて、説明を受けて理解・納得したうえで同意したことを確認する」へ限定し、手術以外は医療機関へ確認する一文を追加。参考資料の説明、source-policy・acp-draft-review の台帳も同じ範囲に修正し、署名の記述の有無は運営者の原文再確認待ちと記録。
- 下書き（noindex）のまま。公開状態の変更なし。

## 2026-10-22 ACP記事の公開（運営者指示）

- 運営者が「医療職レビュー済み、公開して」と指示。drafts/advance-care-planning-family-checklist/ を column/advance-care-planning-family-checklist/ へ移動し、noindexと下書きコメントを削除。公開日・最終更新日・参考情報確認日を2026-10-22に設定（Article JSON-LD・article-meta・この記事について）。
- 導線: トップ新着（先頭に追加し最古の生前墓記事を外す）・全記事一覧・親の終活ハブ記事一覧。sitemap追加。
- 台帳: content-inventory / keyword-map / internal-link-map / editorial-calendar / ymyl-review-queue / acp-draft-review / automation-state を更新。
- 公開直前確認: 2027年度介護報酬改定は基本的な視点（案）の段階で未決定（検索で確認）。本文の記述と矛盾なし。

### 2026-10-23 追記: PR #45の4回目のマージコンフリクト解消

- 検出: 定期チェックインでPR #45のmergeable_stateが`dirty`に変化。origin/mainを確認したところ、main（`71e9b73`→`459b077`）にPR #51（住宅型有料老人ホームの登録制記事 /column/housing-type-nursing-home-registration-checklist/）とPR #53/#54/#56（人生会議(ACP)家族共有チェックリスト記事 /column/advance-care-planning-family-checklist/、Codexレビュー対応含む）がマージされていたため。
- 対応: `git fetch origin main && git merge origin/main --no-edit` を実行。競合2件:
  - `docs/seo/automation-state.json`: ヘッダー項目（last_run/last_new_article）はmain側の新しい値（2026-10-22 ACP記事公開）を採用し、last_major_update/last_monthly_reviewは本ブランチの値（article06・9月分月次レビューの経緯を含む注記つき）を維持。completed_tasksの末尾は、本ブランチが既に保持していた2026-09-28〜2026-10-19の記録を維持したうえで、main側が新たに記録していた2026-10-22のACP下書き作成・PR #51公開準備・PR #51公開・ACP記事公開の4件を時系列順に追加。
  - `docs/seo/run-log.md`: 本ブランチの「2026-10-19 PR #45の3回目のマージコンフリクト解消」セクションとmain側の「2026-10-22」以降の複数セクション（ACP下書き化・PR #51公開準備/公開・Codexレビュー対応・ACP記事公開）が同じ見出し階層で隣接しており衝突。両者を時系列順にそのまま連結して解消（本文の変更は行っていない）。
- 新規ファイル（PR #51/#53/#56分、/column/housing-type-nursing-home-registration-checklist/・/column/advance-care-planning-family-checklist/の本文・画像・docs/seo/acp-draft-review.md等）はクリーンに統合。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 43、internal links checked: 1383）、`node tools/check-click-tracking.js` → PASSED（public HTML: 39、affiliate 34・CTA 13・products 12）、`git diff --check` → PASS、`node -e "JSON.parse(...)"` でautomation-state.jsonの構文確認。
- マージ後、GitHub側のmergeable_stateがcleanへ落ち着くことを確認してから監視を再開する。


## 2026-10-23 ACP記事の原文照合・出典記録訂正（レビュー用PR）

- 対象: PR #56で公開された `/column/advance-care-planning-family-checklist/`。基準main: `459b0771643b2c4c253f1df886285a2f2c67b8da`。
- 国立がん研究センター「手術（外科治療） もっと詳しく」のページ本文を取得し、5節・1）・（4）で、説明を十分に理解・納得した患者本人が手術の同意書へサインする記述を確認。出典URL・該当見出し・原文の短い抜粋・取得日2026-10-23・ページ表示の更新日2024-10-15をacp-draft-review.mdに記録。
- PR #53のP2指摘のうち、同意書や署名の記述がないという事実認定を訂正。手術以外の医療行為全般へ一般化しないという趣旨は維持。PR #54当時のアクセス制限・未照合と、今回の確認結果を区別して残した。
- 本文判断: 比較表・出典説明・参考資料・FAQ/FAQPageは手術の例と個別の医療機関への確認案内にとどまり、今回の照合では追加修正不要。HTML、公開日、dateModified、参考情報確認日の表示、sitemap lastmod（2026-10-22）は変更していない。他の出典を今回再確認したとは記録しない。
- 管理記録6件を更新: acp-draft-review / source-policy / ymyl-review-queue / editorial-calendar / automation-state / run-log。出典台帳等の現行URLをcolumnへ統一し、原文の再確認待ちを解消。医療職レビュー完了の運営者報告（2026-10-22、詳細は運営者保管）と法律レビュー未実施・将来推奨の記録を保持。未確認の氏名・資格・監修情報は追加しない。
- 検証: `node tools/check-site.js` ALL CHECKS PASSED（HTML 43件・内部リンク1,367件）。`node tools/check-click-tracking.js` PASSED。CSV4台帳の列数、content-inventory/keyword-mapの公開URL単一行、canonical・og:url・robots・Article日付・sitemapのURLとlastmod・トップ/ハブ導線・旧下書き不在を確認。公開URLはHTTP 200で、取得HTMLと基準mainのHTMLがバイト単位で一致。本文変更がないことも確認。`git diff --check` PASS。
- マージ・本番への追加反映は行わない。管理記録の訂正PRとしてレビュー結果の確認を待つ。

## 2026-10-23 article12 スマホ幅のページ横スクロール修正（表をスクロール枠で囲む）

- 事象: `articles/article12.html` がスマホ幅でページ全体ごと横スクロールしていた。Playwright（Chromium）の計測で `document.documentElement.scrollWidth` が320px幅・390px幅とも578（ページが258px／188px横に動く）。1280pxでは発生なし。
- 原因: `css/style.css` の `table.cmp` は `min-width: 560px`。他記事は表を `.tbl-wrap`（`overflow-x: auto`）で囲んでいるが、article12の2表（ステップ3「品目の例／向いている手放し方／注意点」、8週間モデルプラン）だけ枠がなく、表がページ幅を押し広げていた。変更前のmain（459b077）でも再現する既存の不具合。
- 対応: 2表を `<div class="tbl-wrap" role="region" aria-label="…" tabindex="0">` で囲んだ（aria-label「品目別の手放し方と注意点」「8週間モデルプランの週ごとのやることと目安」）。role／aria-label／tabindex はcolumn記事の `.table-scroll` 枠と同じ付け方。HTMLの差分は開閉divの4行のみ。
- 据え置き: 本文・表の中身・PDFダウンロードリンク・表示日付・Article JSON-LDのdateModified（2026-10-02）・sitemapのlastmod。レイアウトのみの修正のため日付は更新しない。
- 印刷: 本ページとcss/style.cssに `@media print` はないため、jikka-katazukeのような `.tbl-wrap { overflow: visible; }` の上書きは追加しない。印刷メディアのエミュレーション（幅718px＝A4相当）で2表とも枠の切れなし（scrollWidth 682＝clientWidth 682）。A4のPDF出力でも3列とも欠けずに印字されることを目視確認。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 43・内部リンク1,367）／`node tools/check-click-tracking.js` → PASSED（public HTML 39・affiliate 34・CTA 13・商品12）／`git diff --check` → PASS。
- 実表示（Playwright／Chromium、ローカル配信）: 320px・390px・1280pxでscrollWidth＝画面幅、ページの横スクロール量0。表は枠内でスクロール（枠幅284／354px・表560px）。1280pxは枠幅724pxで枠内スクロールも不要。スマホ端末エミュレーションでもレイアウト幅が578→320／390に戻る。Tabで枠にフォーカスでき、→キーで枠内がスクロールする。各幅のスクリーンショットで表示崩れなしを目視確認。sitemap掲載の全37ページを390pxで計測し、ページ単位の横スクロールは修正後0件（修正前はarticle12のみ）。
- ブランチ: claude/happy-maxwell-j6ba65（main 459b077起点）
- PR: ドラフトPRを作成

## 2026-10-26 住まいの終活記事の下書き作成（運営者指示）

- 運営者提供ZIP（article-draft.txt・image-details.txt・生成画像PNG）を原稿として使用。本文の未提供部分はなく、原稿にない事実の補完はしていない。
- 重複確認: keyword-map・全HTMLを「空き家／名義／相続登記／住まいのエンディングノート」で走査。/parent-shukatsu/jikka-katazuke/ は片付けの進め方（sec9で不動産は専門家へ誘導のみ）で検索意図が異なるため、更新ではなく新設とした。
- 配置: 既存の下書き運用（drafts/・noindex・sitemap非掲載・datePublished/dateModifiedなし・公開日「未定」）に合わせ drafts/family-home-future-plan-checklist/ に作成。canonical/og:urlは公開予定URL /column/family-home-future-plan-checklist/。トップ・ハブ・jikka-katazuke・sitemapは公開時に更新するため未変更。
- 画像: 元PNG 1672×941（2,130,246 B）を中央で1672×940（16:9）にクロップし、images/column-family-home-future-plan-checklist.webp（1600×900）・-1200.webp（1200×675）・-800.webp（800×450）をWebP q80で作成。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"（lazyなし）は既存記事の方式に準拠。og:imageは1600×900。元PNGはリポジトリに追加しない（既存運用どおり）。人物・手指・書類・ロゴ・個人情報を目視確認（文字・ロゴ・個人情報なし）。
- 一次情報: 掛川市・国交省2件・法務省（相続登記）・法務省資料（共有物の変更）をWebFetchで原文確認（source-policy.md 2026-10-26節）。原稿の「2026年10月20日に案内」は掛川市ページの更新日のため「2026年10月20日更新のページで」と表現を調整。
- 検証: node tools/check-site.js／node tools/check-click-tracking.js／git diff --check、Playwrightで320/390/1280px表示・画像読み込み・横スクロールを確認（結果は作業報告に記載）。
- コミット・プッシュ・PRは未実施（運営者の確認待ち）。

## 2026-10-26 住まいの終活記事の公開（運営者指示）

- 運営者が「マージして公開してください」と指示。drafts/family-home-future-plan-checklist/ を column/family-home-future-plan-checklist/ へ移動し、noindexと下書きコメントを削除。公開日・最終更新日・参考情報確認日を2026-10-26に設定（Article JSON-LD・article-meta・この記事について）。
- 導線: トップ新着（先頭に追加し最古の実家の片付け記事を外す）・全記事一覧・親の終活ハブ記事一覧・jikka-katazukeの関連記事。sitemap追加。トップ・ハブ・jikka-katazukeの日付はリンク追加のみのため据え置き（過去の公開時の運用に準拠）。
- 台帳: content-inventory / keyword-map / internal-link-map / editorial-calendar / ymyl-review-queue / source-policy / automation-state を公開状態へ更新。
- 司法書士レビューは未実施・将来推奨。掛川市のセミナー（2026-11-18開催）は公開時点で開催前。開催後は【ニュースの事実】の表現（開催予定→開催済み）を見直す。

## 2026-10-26 自宅での看取り記事の掲載準備（運営者指示）

- 2026-10-23に下書き（drafts/home-end-of-life-care-checklist/）を作成。運営者の記事案本文は未受領のため、指定構成（見出し・役割比較表・7項目・チェックリスト・FAQ3件・CTA・出典・注意書き）で一般解説を独自に作成。厚生労働省サイトに作成環境から接続できず、2026-10-19資料の原文は未確認（ニュース欄は資料の存在と「審議中の案で制度決定ではない」旨のみ）。
- 2026-10-26、運営者指示「未掲載分があれば掲載してください」。最新main（PR #61まで）を基に再作成し、追記競合は両方の行を残して解消。
- 画像: 当初の2026-10-20生成画像はACP記事（2026-10-22公開）のアイキャッチ・OGPと同一だったため、ZIP内で未使用の2026-10-09生成画像（sha256 ac854181…）へ差し替え（1200x675 WebP q80・70,070 B、目視で文字・人物の崩れなし）。人物に看護師の服装がないため、altは指定文の「訪問看護師」を「専門職」に変更（運営者確認待ち）。
- 掲載: column/home-end-of-life-care-checklist/ へ移動、noindexと下書きコメントを削除、datePublished/dateModified=2026-10-26（公開予定日。マージ日が変わる場合は表示・Article・台帳・sitemap・トップ新着を同期）。sitemap追加、トップ新着（先頭に追加し最古の住宅型有料老人ホーム記事を外す）・全記事一覧、親の終活ハブ、ACP・where-to-ask・30項目の関連記事欄、本文からACP記事へのリンク。リンク追加のみのページの日付は据え置き。
- 検証: node tools/check-site.js／node tools/check-click-tracking.js／git diff --check、Playwrightで390/1280px表示を確認。
- コミット・プッシュ・PRは未実施。医療職レビュー未実施・厚労省資料原文未確認のため、マージ前に運営者判断が必要。

## 2026-10-26 自宅での看取り記事の公開（運営者指示）

- 運営者が「マージして公開してください」と明示承認。18:41 JST時点で公開予定日2026-10-26と同日のため日付の再同期は不要。最新main（8c750d7）から変更なし。
- 台帳（content-inventory・keyword-map・editorial-calendar・ymyl-review-queue・source-policy）を「公開」へ更新。元PNGはリポジトリに入れない（squash merge）。
- 未了: 医療職レビュー、厚労省2026-10-19資料の原文照合（ニュース欄の要約追記）、alt変更（訪問看護師→専門職）の運営者確認。

### 2026-10-26 追記: PR #45の5回目のマージコンフリクト解消

- 検出: 定期チェックインでPR #45のmergeable_stateが`dirty`に変化。origin/mainを確認したところ、main（`bf48240`→`45636cf`）に住まいの終活「実家を空き家にしないために」記事（/column/family-home-future-plan-checklist/）と自宅での看取りの確認事項記事（/column/home-end-of-life-care-checklist/）が新規公開されていたため。
- 対応: `git fetch origin main && git merge origin/main --no-edit` を実行。競合1件:
  - `docs/seo/automation-state.json`: ヘッダー項目（last_run/last_new_article）はmain側の新しい値（2026-10-26 住まいの終活記事公開）を採用し、last_major_update/last_monthly_reviewは本ブランチの値（article06・9月分月次レビューの経緯を含む注記つき）を維持。completed_tasksの末尾は、本ブランチが既に保持していた2026-09-28〜2026-10-22の記録を維持したうえで、main側が新たに記録していた2026-10-26の住まいの終活記事公開を追加。あわせて、前回（4回目）のマージで取り込んだarticle12のスクロール修正（main `1e6452c`）がcompleted_tasksに未記録だったため、run-log.mdの記録を要約して追記した。
- 新規ファイル（family-home-future-plan-checklist・home-end-of-life-care-checklistの本文・画像）はクリーンに統合。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 45、internal links checked: 1466）、`node tools/check-click-tracking.js` → PASSED（public HTML: 41、affiliate 34・CTA 13・products 12）、`git diff --check` → PASS、`node -e "JSON.parse(...)"` でautomation-state.jsonの構文確認。
- マージ後、GitHub側のmergeable_stateがcleanへ落ち着くことを確認してから監視を再開する。

## 2026-10-27 負担限度額認定の申請前チェック記事の作成・公開（運営者指示）

- ブランチ: claude/care-facility-cost-application-2026-10-27。運営者が公開・デプロイ・コミット・プッシュ・PR作成・マージを明示指示（ZIP同梱のclaude-code-prompt.txtには「公開等は行わず確認待ちで停止」とあったが、チャットでの運営者の直接指示を優先）。
- 原稿: 運営者提供ZIP（article-draft.txt・image-details.txt・生成画像PNG）。description・導入・H2/H3・相談メモ・チェックリスト・FAQ3件・CTA・出典を原稿から実装し、原稿にない制度説明は補完していない。読み方の凡例（【ニュースの事実】【資料の内容】【現行制度の説明】【本記事の提案】）を追加。#sec6の「照会所要日数を個人の審査完了日数として案内しないでください」（編集者向けの文）は読者向けに「個人の審査完了日数ではありません。結果が出る時期は申請先に確認」と言い換えた。
- 重複確認: 全HTML・keyword-mapを「負担限度額／補足給付／居住費／食費」で走査。公開記事で同一検索意図のものはなし（住宅型有料老人ホーム記事は費用内訳に触れるのみ、drafts/parent-care-without-burnout/は未公開の介護負担記事）。新設とした。
- 画像: 元PNG 1672×941（1,981,630 B）をImageOps.fitで1600×900へ中央クロップ・縮小し、images/column-care-facility-food-housing-cost-application-checklist.webp（1600×900・78,354 B）・-1200.webp（1200×675・54,128 B）・-800.webp（800×450・31,248 B）をWebP q80で作成（既存方式。AVIFは既存運用になく作成せず）。元PNGはリポジトリに入れない（public/は本リポジトリの配信構成にないため）。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"・lazyなし。OGP/JSON-LDにも使用し1.91:1クロップで人物の頭部が切れないことを確認。目視で手指・表情に崩れなし、紙面・ノート・フォルダーに読める文字・個人情報・ロゴなし。
- 導線: トップ新着（先頭に追加し最古のACP記事を外す）・全記事一覧、親の終活ハブ記事一覧、住宅型有料老人ホーム記事・自宅での看取り記事の関連記事。リンク追加のみのため既存ページの更新日・sitemap lastmodは据え置き。sitemapへ新URL追加（lastmod 2026-10-27）。
- 検証: node tools/check-site.js（HTML46件・内部リンク1491件 全通過）、node tools/check-click-tracking.js（通過）、git diff --check、Playwrightで1280/375/320px（横スクロールなし・画像404なし・srcset選択・H1=1）。
- 未了: 出典2件の原文照合、専門家レビュー（ymyl-review-queue.md登録済み）。

### 2026-10-27 追記: PR #45の6回目のマージコンフリクト解消

- 検出: 定期チェックインでPR #45のmergeable_stateが`dirty`に変化。origin/mainを確認したところ、main（`45636cf`→`0111454`）に介護施設の食費・居住費 負担限度額認定の申請前チェック記事（/column/care-facility-food-housing-cost-application-checklist/）が新規公開されていたため。
- 対応: `git fetch origin main && git merge origin/main --no-edit` を実行。競合2件:
  - `docs/seo/automation-state.json`: ヘッダー項目（last_run/last_new_article）はmain側の新しい値（2026-10-27 負担限度額認定記事公開）を採用し、last_major_update/last_monthly_reviewは本ブランチの値を維持。completed_tasksの末尾は、本ブランチが既に保持していた記録を維持したうえで、main側が新たに記録していた2026-10-27の負担限度額認定記事公開を追加。
  - `docs/seo/run-log.md`: 本ブランチの「2026-10-26 PR #45の5回目のマージコンフリクト解消」セクションとmain側の「2026-10-27 負担限度額認定の申請前チェック記事の作成・公開」セクションが隣接しており衝突。両者を時系列順にそのまま連結して解消（本文の変更は行っていない）。
- 新規ファイル（care-facility-food-housing-cost-application-checklistの本文・画像）はクリーンに統合。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 46、internal links checked: 1507）、`node tools/check-click-tracking.js` → PASSED（public HTML: 42、affiliate 34・CTA 13・products 12）、`git diff --check` → PASS、`node -e "JSON.parse(...)"` でautomation-state.jsonの構文確認。
- マージ後、GitHub側のmergeable_stateがcleanへ落ち着くことを確認してから監視を再開する。

## 2026-10-28 身寄りがない人の終活支援記事の下書き作成（運営者指示）

- 対象: tfqys680-jpg/shukatsu-site（main 0111454 から作業。ブランチ作成・コミット・プッシュ・PRは運営者指示により未実施）。
- 原稿: 運営者提供ZIP（article-draft.txt・image-details.txt・claude-code-prompt.txt・生成画像PNG）。description・導入・H2/H3・場面別表・チェックリスト7項目・FAQ3件・CTA・出典5件を実装。【ニュースの事実】【一般的な整理】【一般的な解説】【本記事の提案】を表示し、日付（9/30更新・10/1開始・原稿作成10/28）を凡例で区別。
- 公開状態: ymyl-review-queue.md の「身元保証・死後事務はレビュー完了まで公開しない（下書き運用）」方針と運営者の「公開しない」指示により、/drafts/end-of-life-local-support-consultation-checklist/ に noindex 下書きとして作成。datePublished/dateModifiedは付けず「公開日：未定」。sitemap・トップ・ハブ・既存記事からのリンクは公開時まで追加しない（canonical/OGPは公開予定URL）。
- 重複確認: 全HTMLを「身寄り／死後事務／終身サポート／身元保証／終活情報登録」で走査し、公開記事に同一検索意図なし。未マージの codex/draft-mimoto-hosho-keiyaku-checklist（身元保証契約の下書き）と編集カレンダー2026-11後半「おひとりさまの終活チェックリスト」は関連するため公開時に役割分担を判断。
- 画像: 元PNG 1672×941（2,020,552 B）をImageOps.fitで1600×900へ（縦0.5px相当の中央クロップ）、WebP q80で images/column-end-of-life-local-support-consultation-checklist.webp（1600×900・76,946 B）・-1200.webp（1200×675・51,516 B）・-800.webp（800×450・28,746 B）。元PNGはリポジトリに入れない（public/ は本リポジトリの配信構成にない）。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"・lazyなし。画像下に「画像はイメージです。実在の窓口・相談員・利用者の写真ではありません」を表示。目視で文字・ロゴ・個人情報なし、ノートは無地、フォルダーは閉じた状態。
- 検証: node tools/check-site.js（HTML47件・内部リンク1524件 全通過）、node tools/check-click-tracking.js（通過）、Playwrightで1280/390/320px（横スクロールなし・画像404なし・JSON-LD 3種パース可・表は320pxでも3列収まる）。
- 未了: 専門家レビュー（法務・医療・税務）、運営者による公開判断。

## 2026-10-28 身寄りがない人の終活支援記事の公開（運営者指示）

- 運営者が「マージ・公開して」と明示指示（ymyl-review-queue の下書き運用方針より運営者判断を優先。専門家レビューは未実施のまま）。
- drafts/ から column/end-of-life-local-support-consultation-checklist/ へ移動、noindexと下書きコメントを削除、datePublished/dateModified=2026-10-28（指示当日）、本文の公開日表示を更新。ACP記事への相対リンクを column 内の書式（../）へ。
- 導線: トップ新着（先頭に追加し最古の住まいの終活記事を外す）・全記事一覧、where-to-ask の関連記事。リンク追加のみのため既存ページの更新日・sitemap lastmodは据え置き。sitemapへ新URL追加（lastmod 2026-10-28）。親の終活ハブは本人向け記事のため今回は追加せず。
- 検証: node tools/check-site.js（HTML47件・内部リンク1526件 全通過）、node tools/check-click-tracking.js（通過）、git diff --check。
- 未了: 専門家レビュー（法務・医療・税務）。
- 運営者指示「専門家レビューはないので、参考程度にご覧ください。のような表現に」により、冒頭注意書きと「この記事について」に専門家レビュー未実施・参考程度である旨を明記。

## 2026-10-28 負担限度額認定記事の一次資料照合（運営者指示）

- 実行日：2026-10-28（Asia/Tokyo）。ブランチ：`codex/verify-care-cost-sources-20261028`。公開PR #64の記事を対象に、厚労省Vol.1550と新宿区の案内の原文を確認した。
- 起点：main `0111454c873eeb8618f0a4b85084917a1b28a831`。作業中にPR #65がマージされたため、最新main `8ae4255d23f18323a4e2b7b0c805e7d0accea772`へrebase。source-policy・ymyl-review-queue・automation-stateの競合は、本件の訂正と別記事の追加記録を両方保持して解消した。
- 対象URL：https://shukatsu-guide.jp/column/care-facility-food-housing-cost-application-checklist/ 。公開HTMLと照合開始時・追従後mainの対象HTMLはバイト単位で一致。導入・全9節・相談メモ・チェックリスト・FAQ3問（JSON-LD含む）・結び・記事についての説明を照合した。
- 原文：https://www.mhlw.go.jp/content/001763099.pdf ／ https://www.city.shinjuku.lg.jp/fukushi/kaigo05_000101.html 。公式URLから直接取得し、厚労省の10/26付事務連絡、9/29付資料、既存の負担軽減策・添付省略・照会日数、新宿区の8/1更新表示・対象と要件・提出書類を確認。PDFの事務連絡・照会日数表・添付簡素化は目視でも確認した。
- 変更：`docs/seo/source-policy.md`へ記述別の判定、原文のページ・見出し、補足条件と本文への追記要否、専門家確認事項を記録。「原文未照合」を2026-10-28実施済みへ訂正し、`ymyl-review-queue.md`・`automation-state.json`を同期。本ログを含む管理ファイル4件のみ変更し、新規記事・ファイルは作成していない。
- 本文の判断：2資料と掲載本文に、本文修正を要する明確な齟齬は見つからなかった。必要な限定・申請先確認が既にあるため、本文・FAQPage・記事日付・sitemap・内部リンク・画像は変更しない。詳細な申請条件に拡張する場合の追加確認はsource-policyに記録した。
- 検証（最新main追従後）：`node tools/check-site.js` 全通過（HTML47件・内部リンク1526件）、`node tools/check-click-tracking.js` 通過（公開HTML43件）、`git diff --check origin/main` 通過。JSON構文、対象外の台帳記録・PR #65の追加内容の保持、競合マーカーなし、公開HTMLと対象ファイルの同一性も確認。表示変更がないためブラウザでの再検証は行っていない。
- 未了：専門家レビュー（制度・個別適用・申請先・添付省略・適用開始/更新/提示、代理・同意、所得・非課税の定義）。**一次資料の原文照合と専門家レビューを別作業として扱い、監修済み・専門家確認完了には変更しない。**
- PRとして提案。マージ・本番への反映は未実施。次回は専門家の確認者・対象・日付・指摘内容が得られた時点で、原文照合の記録とは分けて追記する。

## 2026-10-30 海産物の電話勧誘・送り付け記事の下書き作成（運営者指示・未公開）

- 実行日：2026-10-30（Asia/Tokyo）。ローカル作業ブランチ：`claude/draft-seafood-telephone-sales-20261030`（起点 main `1a090cf`）。運営者指示によりコミット・プッシュ・PR作成・マージ・公開は未実施（確認待ち）。
- 原稿：運営者提供ZIPの article-draft.txt（2026-10-30作成）。drafts/seafood-telephone-sales-family-checklist/ に noindex 下書きとして作成（公開予定URL /column/seafood-telephone-sales-family-checklist/）。canonical/OGPは公開予定URL。Article JSON-LD に datePublished/dateModified を入れず、本文は「公開日：未定（下書き・公開前レビュー中）」。sitemap・トップ新着・全記事一覧・ハブ・where-to-ask は未変更（公開時に追加）。
- 重複確認：全HTMLを「送り付け／電話勧誘／勧誘／詐欺／クーリング／188」で走査。where-to-ask・cost・article12/14・住宅型有料老人ホーム記事に188や勧誘への言及はあるが、同一検索意図の記事なし。リモートブランチにも同テーマなし。
- 出典：国民生活センター2026-10-28公表ページ、消費者庁Q&A、国民生活センター「クーリング・オフ」、消費者庁「消費者ホットライン」を2026-10-30にWebFetchで原文確認（source-policy.md）。原稿からの追記・補正は source-policy.md に記録。
- 画像：元PNG 1672×941（2,145,009 B、運営者提供ZIP public/images/shukatsu/seafood-telephone-sales-family-hero.png）をImageOps.fitで1600×900へ中央クロップ、WebP q80（method 6）で images/column-seafood-telephone-sales-family-checklist.webp（1600×900・101,952 B）・-1200.webp（1200×675・68,912 B）・-800.webp（800×450・38,690 B）。元PNGは既存運用どおりリポジトリに入れない（public/ は本リポジトリの配信構成にない）。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"・lazyなし。画像下に「実在の人物・相談事例・被害事例の写真ではありません」。目視で文字・ロゴ・宛名ラベル・個人情報なし、手指・表情に破綻なし、ノート無地、荷物は無地で未開封、スマートフォンは伏せた状態。背景の写真立てに小さな人物像あり（判別不能）。
- 検証：node tools/check-site.js（HTML48件・内部リンク1560件 全通過）、node tools/check-click-tracking.js（通過）、Playwrightで1280/390/375/320px（横スクロールなし・画像/リソース404なし・JSエラーなし・表はスクロールなしで3列収まる・JSON-LD 3種パース可・パンくず/CTA/canonical/noindex確認）、OGP想定クロップ（1.91:1・2:1・1:1）で両者の顔が切れないことを確認。
- 未了：専門家レビュー（法務：契約成立・電話勧誘販売の該当性・クーリング・オフ条件・送り付けと誤配の区別・返金請求）、運営者による公開判断、公開時のsitemap・一覧・日付の確定。

## 2026-10-30 海産物の電話勧誘・送り付け記事の公開（運営者指示）

- 運営者が「公開して」と明示指示（専門家レビューは未実施のまま。冒頭注意書き・「この記事について」に参考程度・レビュー未実施を明記済み）。
- drafts/ から column/seafood-telephone-sales-family-checklist/ へ移動（相対パスは同階層のため変更なし）、noindexと下書きコメントを削除、datePublished/dateModified=2026-10-30（指示当日）、本文の公開日表示を更新。
- 導線: トップ新着（先頭に追加し最古の看取り記事を外す）・全記事一覧、where-to-ask の関連記事。リンク追加のみのため既存ページの更新日・sitemap lastmodは据え置き。sitemapへ新URL追加（lastmod 2026-10-30）。親の終活ハブは今回追加せず（ハブのカード構成は変更しない）。
- 検証: node tools/check-site.js（HTML48件・内部リンク1562件 全通過）、node tools/check-click-tracking.js（通過）、git diff --check、共通ハーネス（コミット後に実行）。
- 未了: 専門家レビュー（法務）、10/28報告書PDFの確認。

## 2026-10-30 ACP出典記録訂正ブランチの最新main統合

- 対象: `codex/acp-source-verification-20261023`（2026-10-23の出典記録訂正。未PR）を最新main（`14aaedb`）へ追従させるため、別ブランチ `claude/acp-source-verification-merge` でmainをマージ。元ブランチは書き換えていない。
- 競合3件（run-log / automation-state / ymyl-review-queue）は和集合で解消。ACP記事の行・保留タスクは10-23訂正版（手術同意書の署名記述を照合済み）を採用し、main側の他記事の記録はすべて保持。
- 記事HTML・公開日・dateModified・sitemapは変更なし。医療職レビューは既存記録どおり「運営者報告により完了（2026-10-22、記録はリポジトリ外）」のまま。
- 検証: `node tools/check-site.js`、`node tools/check-click-tracking.js`、共通ハーネス。マージ・公開は運営者の判断待ち。

## 2026-10-31 相続のオンラインサービス終了時の資料保管記事の下書き作成（運営者指示・未公開）

- 実行日：2026-10-31（Asia/Tokyo）。ローカル作業ブランチ：`claude/draft-inheritance-online-service-data-backup-20261031`（起点 main `01c996c`）。運営者指示によりコミット・プッシュ・PR作成・マージ・公開は未実施（確認待ち）。
- 原稿：運営者提供ZIPの article-draft.txt（編集基準日2026-10-31）。drafts/inheritance-online-service-data-backup/ に noindex 下書きとして作成（公開予定URL /column/inheritance-online-service-data-backup/）。canonical/OGPは公開予定URL。Article JSON-LD に datePublished/dateModified を入れず、本文は「公開日：未定（下書き・公開前レビュー中）」。sitemap・トップ新着・全記事一覧は未変更（公開時に追加。トップの一覧はテキストのみでサムネイルなし）。
- 重複確認：全HTMLを「エピログ／Inheritech／サービス終了／ダウンロード／相続税の申告」で走査し、keyword-mapと照合。article15（相続手続きの流れ）・article18（デジタル遺産の相続対策）・article06（デジタル遺品）と隣接するが、「相続のオンラインサービス終了時の確認と資料保管」を主意図とする記事はなく新規と判断。リモートブランチにも同テーマなし（オープンPRはAPI権限がなく未確認）。
- 出典：PR TIMES（2026-08-31発表）、エピログ相続公式サイトの告知、国税庁No.4205を2026-10-31にWebFetchで原文確認（source-policy.md）。原稿からの補正は source-policy.md に記録。
- 画像：元PNG 1672×941（1,954,726 B、sha256 daca02ac…、運営者提供ZIP public/images/shukatsu/inheritance-online-service-data-backup-hero.png）をImageOps.fitで1600×900へ中央クロップ、WebP q80（method 6）で images/column-inheritance-online-service-data-backup.webp（1600×900・79,380 B）・-1200.webp（1200×675・55,112 B）・-800.webp（800×450・31,884 B）。元PNGは既存運用どおりリポジトリに入れない（public/ は本リポジトリの配信構成にない）。AVIF・picture要素は既存運用になく作成せず。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"・lazyなし。画像下に「生成AIで作成したイメージ。実在の利用者・事業者・専門家の写真ではない」。目視で文字・ロゴ・個人情報なし、ノートパソコンは背面のみ、ファイルは閉じた無地、手指・表情に破綻なし。OGP想定クロップ1.91:1・2:1で両者の顔が切れないことを確認（1:1では娘の顔が切れる）。
- 未了：専門家レビュー（税務・法務）、運営者による公開判断、公開時のsitemap・一覧・日付の確定。

## 2026-11-01 相続のオンラインサービス終了時の資料保管記事の公開（運営者指示）

- 運営者が「すべて許可します」（2026-10-31）、「おすすめで進めてください」（2026-11-01）と明示指示（専門家レビューは未実施のまま。冒頭注意書き・「この記事について」に参考程度・レビュー未実施を明記済み）。
- 2026-10-31: drafts/ から /column/inheritance-online-service-data-backup/ へ移動、noindexと下書きコメントを削除、sitemap・トップ新着（先頭に追加し最古の負担限度額認定記事を外す）・全記事一覧・article18 の関連記事へ追加。リンク追加のみのため既存ページの更新日・sitemap lastmodは据え置き。この時点ではリポジトリへの書き込み権限がなくプッシュ不可（git proxy 403）。
- 2026-11-01: 書き込み権限の付与後、ブランチ `claude/inheritance-online-service-data-backup-20261101` でPR作成・マージ。実際の公開日に合わせ datePublished/dateModified・本文の公開日表示・トップ新着の日付・sitemap lastmod・台帳を2026-11-01に修正（10-31の下書き日・出典確認日は流用しない）。
- 検証: node tools/check-site.js、node tools/check-click-tracking.js、git diff --check、共通ハーネス（コミット後）、Playwrightで320/375/390px。
- 未了: 専門家レビュー（税務・法務）。

## 2026-11-06 車売却の終活チェック記事（未公開・確認待ち）

- 対象shukatsu-siteのみ。原稿全文・指定PNGを使用しdrafts/car-sale-retirement-checklist/index.htmlへ実装。新規判定（article16/12と検索意図を分離）。
- noindex、公開日未定、一覧・カテゴリ・sitemap掲載保留。Article/BreadcrumbListと内部リンク、WebP3サイズを設定。
- 既存検証3件はPASS。共通ハーネス総合は未コミット変更のためblocked。コミット禁止指示を優先しコミット等は実行しない。
- PC/320/375/390px相当の表示、画像、表、FAQ、CTA、OGP想定クロップ確認。実SNS・実端末・CLS/LCP実測は未実施。
- 詳細：car-sale-retirement-checklist-review.md。人手レビュー・公開判断待ち。

## 2026-11-06 車売却記事の公開承認・公開設定

- 運営者がコミット・プッシュ・PR作成・マージ・公開を明示承認。column/car-sale-retirement-checklist/へ移動、noindex解除、日付2026-11-06、トップ新着/一覧・親の終活ハブ・sitemap・台帳を同期。
- 専門家レビュー未実施は本文・台帳に保持。原稿・画像と出典条件を保持。既存記事の日付は変更しない。
- 前段の未公開・未コミット・停止記録は承認前の履歴。公開検証結果はPR/Actionsで確認する。

## 2026-11-07 PR #80再検証

- 本番404・未マージを確認。利用者の最新指示により再承認待ち。公開予定日を11月7日に同期し、原稿確認日・過去承認日は維持。翌日以降の承認なら実公開日に再同期。
- 公開方法はREADME記載のmainマージによるGitHub Pages自動配信。詳細はcar-sale-retirement-checklist-review.md冒頭。

## 2026-11-09 週次（ブランチ claude/seo-weekly-2026-11-09）

- 処理: 編集カレンダー11月前半「帰省前確認シート」を /parent-shukatsu/questions/ に追加（見出し・TOC・表・会話例・NG・帰省後対応）。統計・価格・体験談の追加なし。dateModified・sitemap lastmod・台帳を同期。
- 新規記事なし（周辺の未公開下書き・レビュー待ちPRが多数あり、品質・重複回避を優先）。
- テスト: node tools/check-site.js 全通過（HTML53件・内部リンク1769件）。共通ハーネスはコミット後に実行。
- 未実施: 四半期の商品確認（価格確認不可、12月のarticle08更新で実施）、Search Consoleデータ分析（CSV未配置のためデータ不足）。
- YMYLレビュー待ち: 追加分は一般情報のみ。医療判断は医師・薬剤師へ誘導済み。
- 次回: 11月後半「おひとりさまの終活チェックリスト」（身元保証・死後事務は専門家レビュー待ち前提で下書き）。

## 2026-11-09 無料相談の準備記事（ローカル下書き）

- 運営者原稿・指定画像からdrafts/shukatsu-free-consultation-preparation/を作成。noindex、公開日未設定、sitemap非掲載。
- 本文・FAQ全文一致、原PNG一致。出典4ページ取得。検査site/click-trackingはpassed。共通ハーネスの各検査passed、総合は未コミットのためblocked。
- PC/スマホ相当幅の表示・FAQ動作確認。CLS数値未測定。詳細はshukatsu-free-consultation-preparation-review.md。
- ユーザー指示によりコミット・プッシュ・PR作成・マージ・公開を実施せず確認待ち。専門家レビュー未実施。

## 2026-11-09 公開指示による更新

運営者がコミット・プッシュ・PR作成・マージ・公開を明示指示。以下の下書き・禁止記録は前段階の履歴。column/へ移動、noindex解除、公開日/更新日・URL・台帳・sitemap・トップ新着/一覧・相談先記事からの入口を同期。専門家レビュー未実施は継続。


## 2026-11-10 PR #81 公開前統合

- 利用者のマージ・公開指示に基づき、公開済み #83・#82 を統合。既存URLの記事更新として扱い、新規記事は作らない。
- dateModified、可視更新日、sitemap、content-inventory、keyword-mapを11月10日に同期。
- スマホ相当iframe幅320/375/390px（スクロールバーを含む）で目視。表によるページ横はみ出しを既存tbl-wrapで修正し、狭幅の見出しアンカー位置も補正。実端末・CLS未測定。
- HTML55件・内部リンク1821件、クリック計測の静的検査成功。実計測受信は未確認。
- #62とは同一記事・帰省セクションが重複するため、#62はそのまま重ねてマージしない。独自FAQ等の統合要否は残件。
- 今回追加分は一般的な会話・確認の提案。医療判断は専門家へ誘導。専門家レビュー済みとは扱わない。

### 2026-10-30 追記: PR #45の7回目のマージコンフリクト解消

- 検出: 定期チェックインでPR #45のmergeable_stateが`dirty`に変化。origin/mainを確認したところ、main（`0111454`→`01c996c`）に新規記事2本（身寄りがない人の終活支援 /column/end-of-life-local-support-consultation-checklist/、海産物の電話勧誘・送り付け /column/seafood-telephone-sales-family-checklist/）、ACP出典記録訂正、負担限度額認定記事の原文照合、エージェントレビュー用の共有検証ハーネス（.github/workflows/agent-review-harness.yml・tools/agent-harness/・AGENTS.md・CLAUDE.md等）が追加されていたため。あわせて、コンテナ再起動によりローカルが一時的にハーネス指定のデフォルト作業ブランチ（claude/dreamy-noether-z82pfc）へ戻っていたため、`git checkout claude/seo-weekly-2026-09-28` で本来の作業ブランチに復帰してから対応した。
- 対応: `git fetch origin main && git merge origin/main --no-edit` を実行。競合2件:
  - `docs/seo/automation-state.json`: ヘッダー項目（last_run/last_new_article）はmain側の新しい値（2026-10-30 海産物の電話勧誘記事公開）を採用し、last_major_update/last_monthly_reviewは本ブランチの値を維持。completed_tasksの末尾は、本ブランチが既に保持していた記録を維持したうえで、main側が新たに記録していたACP出典記録訂正（2026-10-23）・身寄りがない人の終活支援記事公開（2026-10-28）・負担限度額認定記事の原文照合（2026-10-28）の3件を時系列順に追加（海産物記事の下書き作成・公開の2件は運営者判断待ちの作業中エントリのためcompleted_tasksへは転記せず、run-log.md側の記録のみ保持）。
  - `docs/seo/run-log.md`: 本ブランチの「2026-10-23 PR #45の4回目のマージコンフリクト解消」「2026-10-27 PR #45の6回目のマージコンフリクト解消」の各セクションと、main側の複数セクション（ACP原文照合・article12修正に続く各新記事の下書き/公開・ACP出典記録訂正ブランチのmain統合）が同じ見出し階層で隣接しており衝突。両者を時系列順にそのまま連結して解消（本文の変更は行っていない）。
- 新規ファイル（end-of-life-local-support-consultation-checklist・seafood-telephone-sales-family-checklistの本文・画像、エージェントレビュー用の共有検証ハーネス一式）はクリーンに統合。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML files: 48、internal links checked: 1578）、`node tools/check-click-tracking.js` → PASSED（public HTML: 44、affiliate 34・CTA 13・products 12）、`git diff --check` → PASS、`node -e "JSON.parse(...)"` でautomation-state.jsonの構文確認。
- マージ後、GitHub側のmergeable_stateがcleanへ落ち着くことを確認してから監視を再開する。

## 2026-10-12（週次・状況レポートのみ / ブランチ claude/seo-weekly-2026-10-12）

- 実行日時: 2026-10-12 09:06 JST
- 判定: 変更不要（コンテンツ追加なし）。編集カレンダーの期限到来タスクは全て未マージのオープンPRで対応済み（2026-09-28週 article06 → PR #45、2026-10前半 実家の片付け → PR #48、article11隔週更新 → PR #44、一人暮らしの親の優先項目修正 → PR #47、身元保証チェックリスト下書き → PR #43）。同一タスクの重複作成を避け、これらが未マージのまま積み上がっているため、index.html・ハブ・article12等でのコンフリクトを増やす新規記事・大幅更新は見送り。
- 次の未着手タスク「2026-11前半 帰省前確認シート」は季節需要（年末年始）まで約11週間あり、PR #48の判断後に着手する方が安全。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 40、内部リンク1240）／`node tools/check-click-tracking.js` 実行結果は最終報告参照。ビルド/lint/テスト専用設定なし。
- 四半期（10月）エンディングノート商品確認: 外部での販売状況・価格確認が必要なため未実施。推測で更新せず、blocked_tasksに記録。
- Search Console: `docs/seo/sc-data/` にCSVなし。データ不足のため分析せず。
- YMYLレビュー待ち: 変更なし（ymyl-review-queue.md参照）。
- 阻害要因: オープンPR #43/#44/#45/#47/#48 のレビュー・マージ待ち。#48はmainとコンフリクト状態（mergeable_state=dirty）。
- 次回予定: PRのマージ状況を確認し、マージ後に2026-11前半タスクと10月の商品確認を実施。

## 2026-10-19（週次・状況レポートのみ / ブランチ claude/seo-weekly-2026-10-19）

- 実行日時: 2026-10-19 09:06 JST
- 判定: 変更不要（コンテンツ追加なし）。期限到来の編集カレンダータスクは全て未マージのオープンPRで対応済み（article06 → #45、実家の片付け → #48、article11 → #44、一人暮らし優先項目 → #47、身元保証下書き → #43、住宅型有料老人ホーム下書き → #51）。重複作成を避け、index.html・ハブでのコンフリクト増加も避けるため新規記事・大幅更新は見送り。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 40、内部リンク1240）／`node tools/check-click-tracking.js` → PASSED（public HTML 36、affiliate links 34）。ビルド/lint/テスト専用設定なし。
- 季節需要（6〜10週後＝12月〜1月初）: 年末年始・帰省。article11/30項目記事への帰省前確認シートは2026-11前半タスクで対応予定（未着手）。
- 四半期（10月）エンディングノート商品確認: 外部での価格・販売状況確認が必要なため未実施。推測更新せずblocked_tasksに記録。
- Search Console: `docs/seo/sc-data/` なし。データ不足のため分析せず。
- YMYLレビュー待ち: 変更なし。
- 阻害要因: オープンPRのマージ待ち。#48はmainとコンフリクト（dirty）。
- 次回予定: PRのマージ状況確認後、2026-11前半「帰省前確認シート」と10月商品確認。


## 2026-10-26 週次（自動運用）

- ブランチ: claude/seo-weekly-2026-10-26（main 8c750d7 起点）
- 選定: 編集カレンダー2026-11前半「帰省前確認シート」を前倒し。現在日から6〜10週後に当たる年末年始の帰省需要に対応。最終大幅更新(2026-08-10)から14日以上経過。
- 変更URL: /parent-shukatsu/questions/（帰省前・滞在中・帰省後のセクション、帰省の会話例、年末年始に避けたいこと、FAQ Q6、目次、dateModified/最終更新日を2026-10-26へ）。新規記事なし（同日に運営者指示で住まいの終活記事を公開済みのため）。
- 事実の追加なし（統計・価格・制度の記述を追加していない）。体験談・専門家監修の追記なし。
- テスト: node tools/check-site.js 全通過（HTML 44、内部リンク1411）。
- 月次: 10月分は2026-10-05に実施済み。Search Consoleデータ未配置のため分析はデータ不足。
- 四半期(10月)エンディングノート比較の商品確認: 未実施（価格・販売状況の一次確認が必要。2026-12前半の更新と合わせる）。
- 既存の未完了PR: #43,#44,#45,#47,#50,#52,#57,#58 は別タスク。本作業と対象記事の重複なし。
- YMYLレビュー待ち: 追加なし。
- 次回: 2026-11-02週 article06デジタル終活の確認／おひとりさま下書き。

## 2026-11-02 週次実行（状況レポートのみ・月次機械チェック）

- 実行日時：2026-11-02 09:09 JST（Asia/Tokyo）。ブランチ：`claude/seo-weekly-2026-11-02`（起点 main `29df8e6`）。
- 判定：期限到来タスクはすべて未マージのオープンPRで対応済みのため、重複を避け新規記事・大幅更新は見送り。
  - 2026-11前半「帰省前確認シート」→ PR #62（`claude/seo-weekly-2026-10-26`、draft）
  - 2026-09-28〜10-02 article06 → PR #45、article11隔週更新 → PR #44
  - 2026-11後半「おひとりさま」は身元保証・死後事務の専門家レビュー待ちのため期日前・下書き方針（PR #43が関連）
- 月次レビュー（11月分・機械チェックのみ）：title重複なし／meta description重複なし／新規孤立ページなし（drafts・tools・404除く）。drafts/ に `parent-care-without-burnout` のみ（noindex、sitemap非掲載）。robots.txt（Allow、Sitemap指定）・sitemap（44 URL）に異常なし。
- Search Console：`docs/seo/sc-data/` なし。データ不足のため分析・前月比較は未実施（数値は推測しない）。
- 四半期（10月）エンディングノート比較の商品確認：外部確認が必要なため未実施。12月前半のarticle08更新と合わせる。半期YMYLは次回2027-01。
- 季節需要（6〜10週後＝12月中旬〜1月中旬）：年末年始帰省は #62 で対応済み（マージ待ち）。薄い季節記事は作成しない。
- 検証：`node tools/check-site.js` ALL CHECKS PASSED（HTML 50件・内部リンク1641件）、`node tools/check-click-tracking.js` PASSED。ビルド・lint・テストの専用設定なし。
- YMYLレビュー待ち：既存の登録から変更なし。
- 阻害要因：オープンPR #43/#44/#45/#47/#50/#52/#57/#58/#62 が未マージ。マージ順の判断は運営者。
- 次回予定：#62/#44/#45のマージ後に最新mainへ追従。その後、隔週の大幅更新（article11以降）、12月前半のarticle08更新。


## 2026-11-10 旧PR8件の統合・注意事項

#44/#45/#47/#50/#52/#57/#62を既存#74へ統合。各履歴を保持し、古い台帳状態・更新日への巻き戻しを回避。詳細は approved-backlog-20261110.md。未実施のSC分析・商品確認・専門家レビューは完了扱いにしない。



## 2026-09-19 PR #43 個別レビュー・安全な下書き修正

- 対象: `codex/draft-mimoto-hosho-keiyaku-checklist`、レビュー元HEAD `f5404e27d2dad2bfcb954d37d814d5325d073ad0`、base `69aa145f6c7b57fa7eb8a5e08ea99c6904b31c68`。PR: https://github.com/tfqys680-jpg/shukatsu-site/pull/43
- 判定: 厚労省資料との主要な整合を確認したが、専門家レビューと実表示確認が未完了のためDraft継続・マージ/公開保留。競合なしは内容の承認やCI成功を意味しない。取得時点でreview thread、レビュー投稿、commit status、check run、PR workflow runはいずれも0件。
- 即時修正: FAQの回答に`faq-a`を付け、必須チェックの`FAQ answer count mismatch`を解消。本文とFAQPageを同時修正。預託金の区分管理と破綻時の返還を区別、入院案内の対象と理由を限定、医療同意と意思決定支援を区別。「契約を今日決める必要はありません」の一律断定を変更。専門家未確認の状態が冒頭にも分かる著者表示へ修正。表に既存CSSのクラスを適用。
- SEO: canonical/og:url/Article/mainEntityOfPage/BreadcrumbListをdrafts/パスに同期。noindex、sitemap非掲載、トップ/ハブ未リンク、公開日未定を維持。FAQリッチリザルト終了をGoogle公式履歴で確認し、構文検証と検索結果への表示効果を区別。
- 台帳: content-inventory/keyword-map/source-policy/ymyl-review-queueを同期。レビューキューの空行による表切れを解消し、専門家別の確認項目を具体化。automation-stateへ今回の個別レビュー結果を追記（定期実行のlast_run等は変更しない）。
- 検証: `node tools/check-site.js` → ALL CHECKS PASSED（HTML 40件・内部リンク1235件）。追加照合でH1 1件、JSON-LD 3種、FAQ本文/構造化データ3組一致、内部リンク先8種類の実ファイル、下書きURLメタデータ4箇所、sitemap除外、公開ページからのリンク0件、両CSVの単一行/列数/下書き状態を確認。`git diff --check`通過。
- 表示検証: ローカルHTTPサーバーは起動したがagent-browserがsocket作成不可で起動できず、Cloud Browserもlocalhostへの接続が`ERR_BLOCKED_BY_CLIENT`。PC/320px/375px、FAQ開閉、印刷の実表示はUNVERIFIED。通過扱いにしない。
- 残作業: 専門家の確認者/対象/日付を記録し、実表示検証を完了。公開する段階で正式URLへの移動・noindex解除・日付・各URLメタデータ・sitemap・入口の内部リンク・SEO台帳を一括更新し、改めて公開可否を判断する。


## 2026-11-03 実家の古い家電の確認メモ記事の下書き作成（運営者指示・未公開）

- 実行日：2026-11-03（Asia/Tokyo）。ローカル作業ブランチ：`claude/draft-parents-home-old-appliance-safety-20261103`（起点 main `67c2c1f`）。当初は運営者指示により確認待ちで停止し、同日運営者がコミット・プッシュ・PR作成と共通ハーネス実行を許可。マージ・公開は未実施（運営者判断待ち）。
- 原稿：運営者提供ZIPの article-draft.txt（編集確認日2026-11-03）。drafts/parents-home-old-appliance-safety-checklist/ に noindex 下書きとして作成（公開予定URL /column/parents-home-old-appliance-safety-checklist/）。canonical/OGPは公開予定URL。Article JSON-LD に datePublished/dateModified を入れず、本文は「公開日：未定（下書き・公開前レビュー中）」。注意喚起日（10/29）・確認日（11/03）を公開日に流用しない。sitemap・トップ新着・全記事一覧・ハブ・既存記事の関連記事は未変更（公開時に追加）。
- 重複確認：全HTMLを「家電／電気製品／リコール」で走査。article12（家電の処分方法）・jikka-katazuke（片付け表の家電行）・living-alone（緊急連絡機能）は処分・片付けの文脈のみで、長期使用家電の安全確認を主意図とする記事はなく新規と判断。リモートブランチ（seo-weekly-2026-11-02 等）にも同テーマなし。
- 出典：東京都10/29更新ページ、東京くらしねっと2021年11・12月号（家電製品協会の解説）、消費者庁リコール情報サイトを2026-11-03にWebFetchで原文確認（source-policy.md）。
- 画像：元PNG 1672×941（2,349,870 B、sha256 1ae19020…、運営者提供ZIP public/images/shukatsu/parents-home-old-appliance-safety-hero.png）をImageOps.fitで1600×900へ中央クロップ、WebP q80（method 6）で images/column-parents-home-old-appliance-safety-checklist.webp（1600×900・102,736 B）・-1200.webp（1200×675・70,134 B）・-800.webp（800×450・38,048 B）。元PNGは既存運用どおりリポジトリに入れない（public/ は本リポジトリの配信構成にない）。AVIF・picture要素は既存運用になく作成せず。srcset/sizes、width/height＋aspect-ratio、fetchpriority="high"・lazyなし。画像下に「生成AIで作成したイメージ。人物は架空で、実在の人物・事故・相談事例の写真ではない」。目視で文字・ロゴ・個人情報なし、扇風機は停止しコードはまとめて置かれ人から離れている、工具・分解・煙なし、手指・表情に破綻なし、メモ用紙は無地の罫線のみ。OGP想定クロップ1.91:1で両者の顔が収まることを確認（1:1では娘の顔が切れる）。
- 検証：node tools/check-site.js（HTML51件・内部リンク1674件 全通過）、node tools/check-click-tracking.js（通過）、python3 tools/agent-harness/test_runner.py（4件OK）、git diff --check、Playwrightで1280/390/375/320px（横スクロールなし・画像/リソース404なし・JSエラーなし・CLS 0・ヒーローはファーストビュー内でloading=auto/fetchpriority=high・表は5列の見出しセル（scope=col）で320〜390pxは表内横スクロール・JSON-LD 3種パース可・パンくず/CTA/canonical/noindex確認、内部リンク17件200）。共通ハーネス run.py はコミット後に実行（結果はPR本文に記載）。
- 未了：専門家レビュー（製品安全・法務・医療・税務の該当箇所）、運営者による公開判断、公開時のsitemap・一覧・日付の確定。


## 運営者の確認完了と公開指示（2026-11-10）
2026-11-10：運営者が「要確認も全て確認済みです。マージして公開してください」と申告。要確認は運営者確認済みとして記録。専門家氏名・資格・確認日等の追加証跡は提出されていないため、独立した専門家監修済みという表示は新設しない。#43/#76を正式URLで公開準備。#58は指定画像が見つからず引き続き素材不足。
過去節の未確認・下書き表記は当時の履歴。今回の確認者は運営者、確認方法は本会話での申告。

## 2026-10-22 臨時（運営者指示）: 成年後見制度の相談先記事（作業ツリー・未コミット）

- 指示: 記事案「成年後見制度はどこに相談する？市町村長申立て・費用助成を確認する手順」、推奨slug、画像パス（public/images/shukatsu/adult-guardianship-municipal-consultation-hero.png）を受領。公開・デプロイ・コミット・プッシュ・PR作成・マージは行わず、作業ツリーの変更を保持して確認待ちとする指示。
- ブランチ: なし（main起点 71e9b73 の作業ツリーに未コミットで保持）。
- 作成ファイル: column/adult-guardianship-municipal-support-guide/index.html（column/pre-need-grave-guide/ の構成・CSSを踏襲）。
- 変更: index.html（新着の先頭に追加し最古のcost/を削除、全記事一覧に追加）、parent-shukatsu/index.html（状況別カード・記事一覧）、where-to-ask/index.html（sec3本文・関連記事欄）、parent-shukatsu/living-alone/index.html（sec8本文）、sitemap.xml（新URL追加、/ と /parent-shukatsu/ のlastmod）、docs/seo（content-inventory・keyword-map・internal-link-map・editorial-calendar・source-policy・ymyl-review-queue・automation-state・本ファイル）。where-to-ask・living-aloneは軽微なリンク追加のためdateModified・lastmod据え置き。
- 検索意図: 「成年後見制度 相談先」。既存ページに同じ検索意図の記事なし（where-to-askは終活全般の相談先、living-aloneは見守り）。未マージPR #43（身元保証サービスの契約前チェックリスト・drafts）とも意図が異なるため重複なし。2026-11予定のおひとりさま終活記事を作るときは、法定後見の相談先は本記事へリンクして重複させない。
- 内容: ニュースの事実（厚労省2026-10-21の第24回成年後見制度利用促進専門家会議 開催案内＝会議予定。制度改正・助成拡大の決定とは書かない）、すでに公布された改正法（令和8年法律第45号・成年後見部分は施行日未定）、全国共通の制度（申立先・申立人・費用・候補者・取下げ・報酬）、市町村長申立て、成年後見制度利用支援事業、自治体ごとの差（類型のみ。自治体名と金額は本文に書かない）、確認手順8ステップ、質問チェックリスト、会話例（一般例と明記）、失敗例、状況別、専門家の境界線、FAQ6問、出典。著者は既存表記（運営者・終活カウンセラー1級）のみで、専門職による監修は受けていないと明記。
- 画像: 指定パスにファイルなし（リポジトリにpublic/ディレクトリ自体がない）。指示どおり代替画像の生成・外部取得はせず、アイキャッチ・og:image・Articleのimageは未設定（HTMLコメントで明記）。
- 出典確認: source-policy.md の2026-10-22節。公式サイトへ直接アクセスできず、複数の検索で照合。原文の目視確認は未実施。
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 42・内部リンク1,342）／`node tools/check-click-tracking.js` PASSED（公開パスHTML 38・affiliate 34・CTA 13・商品12）／`git diff --check` PASS／CSV列数一致（7・16・4・6列）／automation-state.json構文OK／Python html.parserでタグ対応・ID重複・見出し階層の飛びなし。
- 表示確認（ローカルサーバー＋Playwright Chromium）: 新記事・トップ・ハブ・where-to-ask・living-aloneを1280/390/375/320pxで確認。横スクロールなし、同一オリジンの404なし、CLS 0、FAQ 6問の開閉、パンくず、CTA遷移先200、内部リンク14件すべて200、外部リンク14件はtarget="_blank" rel="noopener noreferrer"。印刷はA4で13ページ、ヘッダー等非表示・表の折返しを確認。外部リンク先の到達性とGoogleタグの読み込みは、実行環境のネットワーク制限のため未確認。
- YMYLレビュー待ち: ymyl-review-queue.md に登録（弁護士または司法書士・未実施）。
- 阻害要因: アイキャッチ元画像の未配置。公式サイトの原文を直接閲覧できない環境。
- 次回予定: 運営者の確認後、画像配置→WebP生成・hero/OGP設定、公開日を確定して表示・Article・sitemap・台帳・トップ新着を同期、ブランチを作成してコミット・PR。

## 2026-10-23 運営者指示「残課題をおすすめで進めて」: 最新mainへ統合・Draft PR作成

- 判断: 指定画像（public/images/shukatsu/adult-guardianship-municipal-consultation-hero.png）は引き続き未配置のため、代替画像は使わず、マージ・公開はしない。作業ツリーのままでは失われるおそれがあるため、ブランチへコミット・プッシュしてDraft PRで確認待ちにする。
- ブランチ: claude/loving-archimedes-tu5x85（main 459b077 起点）。2026-10-22の作業はmain 71e9b73起点の未コミット変更だったため、PR #51（住宅型有料老人ホーム）・ACP記事の公開後のmainへ載せ直した。
- 統合で変えた点: トップ新着は「成年後見→ACP→住宅型有料老人ホーム」の3本とし、最古の実家の片付けを外した。where-to-askの関連記事欄は住宅型有料老人ホームの次に追加。sitemapの / と /parent-shukatsu/ のlastmodは2026-10-22（新着・ハブの変更日）。台帳は既存行を保持して行を追加。
- 記事の追加変更: 状況別「親がまだ元気で、将来に備えたい場合」と関連記事欄に、公開済みのACP記事（/column/advance-care-planning-family-checklist/）へのリンクを追加。ACP記事は医療職レビュー済みと報告されているため、逆リンクは追加していない。
- 再確認（2026-10-23）: 第24回成年後見制度利用促進専門家会議の日時・議題は検索で確認できず、改正法（令和8年法律第45号）の成年後見部分の施行期日を定める政令も確認できないため、本文は変更なし（source-policy.md 2026-10-23追記）。
- サイト全体の修正: css/style.css の `.breadcrumb` が `padding: 14px 0 0` で `.container` の左右余白を打ち消し、スマホでパンくずが画面端に接していたため `padding-top: 14px` に変更。sitemap掲載38ページを1280/390/320pxで確認し、パンくずの開始位置がヘッダーのサイト名と一致（PC 178px・スマホ 18px）。
- 既存の別不具合（今回は修正せず別タスクとして提案）: articles/article12.html の表2つが `.tbl-wrap` で囲まれておらず、390/320pxでページ全体が横スクロールする（scrollWidth 578px）。CSS修正の前後で同じ挙動。
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 44・内部リンク1,423）／`node tools/check-click-tracking.js` PASSED（公開パスHTML 40・affiliate 34・CTA 13・商品12）／`git diff --check` PASS。Playwrightで新記事・トップ・ハブ・where-to-ask・living-aloneを1280/390/375/320pxで確認（横スクロールなし・同一オリジン404なし・CLS 0・FAQ 6問開閉・CTA/内部リンク15件すべて200・外部リンク14件はnoopener noreferrer）。外部リンク先の到達性は実行環境のネットワーク制限で未確認。
- 公開前に必要なこと: アイキャッチ画像の配置と目視確認・WebP生成・hero/og:image/Article imageの設定、一次情報の原文確認、可能なら弁護士または司法書士のレビュー、公開日の確定と表示・Article・sitemap・台帳・トップ新着の日付同期。


## PR #58 画像生成・公開準備（2026-11-10）
2026-11-10 PR #58：運営者は要確認を全て確認済みと申告し、新しい画像の生成・掲載・マージ・公開を指示。架空の高齢女性・家族・相談員の場面を新規生成し、文字・ロゴ・個人情報なしを目視。1200x675/800x450 WebP化。本文hero・OGP・Article imageに設定。#83は報酬助成の確認、#58は相談先と申立ての入口として新規記事を維持し詳細記事へリンク。公開日とSEO台帳を11月10日に同期。専門家監修の新たな証跡は追加しない。

## 2026-11-16 週次SEO定期実行（Asia/Tokyo 09:10）

- 実行日時: 2026-11-16 09:10 JST
- ブランチ: claude/seo-weekly-2026-11-16（main 9922d5b 起点）
- 既存の未完了PR: なし（open PR 0件）。claude/seo-weekly-2026-11-09 はmainに含まれ未マージ作業なし
- 判定: 新規公開は見送り。おひとりさまの終活チェックリストは専門家レビュー未実施のため、設計と確認事項のみ作成
- 処理したタスク:
  - 週次の機械検証（node tools/check-site.js）: ALL CHECKS PASSED（HTML 60・内部リンク2020）
  - 2026-11後半「おひとりさまの終活チェックリスト」: 設計書作成。本文・公開ページは未作成
  - 編集カレンダーの該当行の状態更新（未着手 → 設計のみ）
- 変更URL: なし（公開ページの変更なし）
- 作成・変更ファイル:
  - 作成: docs/seo/ohitorisama-shukatsu-article-plan.md
  - 変更: docs/seo/editorial-calendar.csv（1行の状態）、docs/seo/automation-state.json、docs/seo/run-log.md
- テスト結果: node tools/check-site.js PASS（本コミット前の状態で実施。管理ファイルのみ変更のため公開ページへの影響なし）。共通ハーネスは本コミット後に実行予定（結果は PR 本文に記載）
- 未実施・データ不足:
  - Search Console分析: docs/seo/sc-data/ にCSVなし。数値は推測せず未実施
  - 外部リンク先の到達性・画像・PDF/DOCXの個別再確認: 今回は機械チェックのみ。個別確認は未実施
  - 季節需要: 現在日から6〜10週間後（2026-12末〜2027-01末）は年末年始。既存の帰省前確認（/parent-shukatsu/questions/）に反映済みのため新規作成なし
  - 定期頻度: 月次は11月2日に実施済み。四半期（商品確認）・半期（YMYL事実確認）の対象月ではない
- YMYLレビュー待ち: おひとりさま（身元保証・死後事務・任意後見、弁護士または司法書士）。既存の下書きparent-care-without-burnout・家電記事の公開可否は運営者判断のまま変更なし
- 阻害要因: 専門家レビュー未実施、運営者の案A/B判断待ち、Search Consoleデータ未取得
- PR: #91（ドラフト）https://github.com/tfqys680-jpg/shukatsu-site/pull/91
- 次回予定: 運営者の案A/B判断を受けてから、一次情報の原文照合と drafts/ での本文作成に着手。Search Consoleデータが届き次第、月次分析へ反映

## 2026-11-17（運営者承認・PR #91の記事実装）

- 案Aを採用し、`/column/ohitorisama-shukatsu-checklist/` に本人向けの6分野のチェックリスト、会話例、印刷用記入シート、FAQ3件を実装。公的支援・情報登録・制度と契約の詳細は既存記事で案内。
- ホーム、総合チェックリスト、自治体の支援記事から導線を追加。既存記事のURL・主検索意図・公開日は維持し、更新日、sitemap、各台帳を同期。
- 11月16日の掲載ルールを `source-policy.md` に反映し、編集プロンプト・公開前チェック・設計書・レビュー台帳を同期。厚労省と消費者庁の一次資料を原文照合。法務・医療の専門家レビューは未実施で、注意事項と相談先は本文に掲載。
- ローカル下書きはnoindex・sitemap非掲載で検証後、運営者承認に基づき公開用パスへ移行。Search Consoleのエクスポートは未配置で、クエリ別実測は未取得。


## 2026-11-21 親の介護と仕事・職場への相談準備（運営者の公開指示）

- 提供原稿からローカル下書きを実装・検証後、運営者がコミット・プッシュ・PR・マージ・公開・デプロイを明示承認。
- `/column/work-care-consultation-preparation/` へ移動、実公開日/更新日を2026-11-21として整合。トップの新着3本・全記事一覧と親の終活ハブに導線追加、sitemap・SEO台帳同期。
- 原稿本文・FAQ3件・チェックリスト7項目・CTA・出典・注意事項と同梱生成画像を保持。編集者向け確認リストは台帳に保持し、公開本文の下書き表示は解除。
- 専門家レビューは未実施。サイト・クリック計測チェックとコミット後共通ハーネスを実行。実行証跡と制約はPR本文に記録する。
- ローカルPC/スマホ表示確認はChromium起動・ブラウザー接続制限で未実施。本番反映後の到達性・画像・metadata・公開導線を別途確認する。

## 2026-11-21 葬儀の見積もり確認補足

- 運営者原稿から既存article13への必要な補足のみ統合。新規ページを作らない。公開・コミット・プッシュ・PR・マージは明示承認済み。
- 変更URL: /articles/article13.html。公開日保持・更新日2026-11-21、sitemap/両台帳と内部リンク記録を同期。
- 指定PNG原本とWebP派生を使用。原稿の公式出典を原文照合。質問例・確認手順は編集提案。法律専門家レビュー未実施、契約・請求は個別確認を案内。
- 検証は既存check-site、click-tracking、共通ハーネスを実行し結果をPRへ記録する。ローカルUI確認はブラウザー起動の環境制限があり未実施として扱う。

## 2026-11-23 週次SEO定期実行（Asia/Tokyo 09:08）

- 実行日時: 2026-11-23 09:08 JST（定期実行）
- ブランチ: claude/seo-weekly-2026-11-23（main a48598d 起点）
- 既存の未完了PR: なし（open PR 0件）。同一タスクの重複なし
- 判定: 公開ページの変更なし。期限到来の新規記事・大幅更新はなし（11月後半のおひとりさま記事は2026-11-17公開済み、12月前半のarticle08は未到来、前回の大幅更新2026-11-10から13日で隔週条件の14日未満）。台帳の状態ずれを是正し、2027-01記事の設計を作成
- 処理したタスク:
  - 週次の機械検証: `node tools/check-site.js` ALL CHECKS PASSED（HTML 64・内部リンク2152）
  - 補助監査（スクラッチの読み取り専用スクリプト）: 公開ページのcanonical一致・意図しないnoindexなし・sitemap 58URLと公開ページ一致・drafts（parent-care-without-burnout）のsitemap混入なし/noindexあり・title/meta description重複なし・画像alt欠落なし（計測用1x1画像はalt=""）・PDF/DOCXのローカルリンク切れなし・sitemap掲載ページの孤立なし。robots.txtはAllow: /とSitemap指定のみ
  - 台帳同期: editorial-calendar.csvの公開済み行（car-sale #80・guardianship-fee #83・家電・成年後見相談先 #58・トイレ修理 #85・職場相談 #94・article06/30項目FAQ #74・生前墓）をgit履歴に合わせて「公開」へ更新、未記載だった老人ホーム退去条件（#96）とarticle13補足（#95）の行を追加。content-inventory.csvの車売却記事の状態を「公開（PR #80マージ）」へ更新
  - automation-state.json: PR #74統合のpendingを解消（2026-11-10マージ済み）、last_major_updateの記載を同期
  - 2027-01「子どものいない夫婦の終活」の設計書を作成（カニバリゼーション確認：will-for-ordinary-families・ohitorisama等との役割分担）
- 変更URL: なし（公開HTML・sitemapの変更なし。日付の変更なし）
- 作成・変更ファイル:
  - 作成: docs/seo/childless-couple-shukatsu-article-plan.md
  - 変更: docs/seo/editorial-calendar.csv、docs/seo/content-inventory.csv、docs/seo/automation-state.json、docs/seo/ymyl-review-queue.md、docs/seo/run-log.md
- テスト結果: check-site PASS（上記）。CSV列数一致（calendar 6列・inventory 7列）、automation-state.json構文OK。共通ハーネスはコミット後に実行（結果はPR本文に記載）。外部リンク先の到達性・実機表示は未確認（公開ページの変更なし）
- 未実施・データ不足:
  - Search Console分析: docs/seo/sc-data/ なし。数値は推測せず未実施
  - 効果測定: 公開2〜4週の記事（11/1〜11/10公開分など）のインデックス・表示回数はSCデータがなく未確認
  - 季節需要: 6〜10週間後（2027-01-04〜02-01）は年始・帰省後。帰省前確認は/parent-shukatsu/questions/に反映済み。春彼岸（03-20）は2027-02上旬の更新予定で対応
  - 定期頻度: 月次は12月最初の実行で実施。四半期（article08、10月分）は外部サイトの価格・販売確認が必要で引き続き未実施、12月前半の2027年版更新と合わせて実施予定。半期YMYLは2027-01
- YMYL: 新記事設計の法務箇所は一次情報未照合として ymyl-review-queue.md に記録。既存の専門家レビュー未実施状態は変更なし
- 阻害要因: Search Consoleデータ未取得、article08の価格・販売状況の一次確認、2027-01記事の案A/B判断
- PR: #97（ドラフト）https://github.com/tfqys680-jpg/shukatsu-site/pull/97
- 次回予定（2026-11-30）: 大幅更新の隔週条件を満たすため、2026-12後半予定のarticle11（導入文・FAQ・年末年始の家族で話す案内）の前倒しを検討。12月最初の実行で月次レビュー。12月前半のarticle08 2027年版の準備（価格・販売状況の確認方法）

## 2026-11-23 PR #97 本番監査後の修正（運営者承認）

- 運営者が問題解決・コード変更・PR操作・マージ・本番公開を明示承認。既存PR #97のブランチを継続。main a48598d、修正前head 2551322。
- 事前本番確認: sitemap 58 URLがすべてHTTP 200、HTMLはmainと全件バイト一致。canonical自己参照、意図しないnoindexなし、公開inventory 58件とsitemap集合一致。PR #80/#94/#58/#74/#83/#85/#95/#96のマージ済みを確認。
- keyword-map: 車売却の公開状態と、トップ・article15・family-story・親の終活ハブ・where-to-askの最終実質更新日を本番・inventoryへ同期。
- sitemap: article08は本文表示・Article dateModified・台帳の2026-07-07へ訂正。aboutは本文追加コミット0b87c27（2026-07-08）に基づきinventoryとsitemapを訂正。privacy/disclaimerは既存台帳と2026-07-07の計測・広告表示導入履歴に合わせる。8月のパンくず構造化データ追加は本文の実質更新に数えない。今回の日付への更新はしない。
- automation-state: 最新新規記事を11/22・PR #96へ同期。おひとりさま記事の旧公開不可・案A/B未決を解消し、任意の専門家レビュー未実施とSCデータ不足は保持。
- カレンダー: 公開済み記事の旧公開前レビュー待ち・公開予定・drafts/noindex記述を過去履歴として明確化。
- 再発防止: check-siteへCSV列数・重複URL・公開状態・公開日/更新日・sitemap lastmod・Article日付の照合を追加。検証結果はコミット後のハーネスとPRの最新CIへ記録する。
- 変更URL: 既存4 URLのsitemap lastmodのみ。記事本文・HTML・内部リンク・画像・PDF/DOCX変更、新規記事、大幅更新なし。
- 2027-01記事設計は別タスク。本文・公開URLの追加なし。一次情報未照合・案A/B未決を保持。Search Console分析はデータ不足のまま。


## 2026-11-24 運営者依頼：川崎市終活情報登録のローカル下書き

- 最新main `fd7d484806d0415495a442c1782cbc244193a348` を新規チェックアウト。開始時git statusは空。他セッションの作業ツリーは変更せず保護。同題のopen PRなし。
- `/drafts/shukatsu-information-registration-checklist/` をnoindexで実装。本文・FAQ3・CTA・出典は添付原稿から取り込み、公式確認による申請条件と注意事項を補足。
- 指定画像原本1672×941を保存、WebP幅640/1200/1600、人物を切らない余白付きOGP1200×630。
- sitemap・公開一覧・既存記事本文は変更せず、台帳に未公開として追記。公開日・更新日は空欄。
- 最終のsite、click-tracking、harness-regressionは通過。共通ハーネス全体は未コミットのためblocked。ブラウザは環境のsocket制限で起動不可、モバイル・フォーカスの実表示は未確認。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージなし。詳細：`shukatsu-information-registration-checklist/implementation-review.md`。

## 2026-11-24 川崎市終活情報登録：公開承認後の反映

- ユーザーが公開・デプロイ・コミット・プッシュ・PR作成・マージを明示指示。最新origin/mainはfd7d484で変更なし。作業ブランチcodex/publish-shukatsu-registration-20261124。同題open PRなし。
- 下書きを `/column/shukatsu-information-registration-checklist/` へ移動しnoindex解除。初回公開日とdateModifiedを実際の公開作業日の2026-11-24に設定。ニュース日付を流用しない。
- トップ新着3件・全記事一覧、sitemap、content-inventory、keyword-map、リンク台帳、編集カレンダー、最新記事記録を同期。指定画像原本・WebP派生・OGPと一般情報の注意事項を維持。
- 公式Webの受付時間の表記不一致は公式窓口への確認を案内する注記を保持。専門家監修済みと表示しない。
- ローカル検査後にコミットし共通ハーネスを実行。公開後のHTTP・HTML・画像の検証結果とPR/CIはPR本文・作業報告へ記録する。

## 2026-11-29 デジタル終活チェック・未公開実装

- 開始時の作業ツリーはクリーン。基点e1f8f24d65eec4125eaaa7dd91709ecb814fda86。
- 既存article06と検索意図が重複。既存記事へ追記するプレビューをdrafts/article06-digital-update/に作成。公開記事本体・記事一覧・sitemapは変更せず。公開済み台帳の行・日付は維持、下書きの行を別途追加。
- 同梱article-draftと画像を使用。news-briefは本文に不使用。PNG保存、WebP640/1280、OGP1200x630。
- node tools/check-site.js / node tools/check-click-tracking.js 成功。ハーネス各3チェック成功、未コミットのため総合blocked（コミット禁止のユーザー指示を優先）。
- package.json/lockfileおよびbuild/lint/型チェック専用コマンドなし。
- コミット・プッシュ・PR・マージ・公開・デプロイ未実施。確認待ち。人による専門事項確認はymyl-review-queue参照。

## 2026-11-29 デジタル終活の公開承認反映

- ユーザーが既存記事反映からコミット・PR・マージ・公開まで明示承認。
- article06へ差分を適用。初回公開日2026-07-06維持、実質更新日2026-11-29。画像・OGP・台帳・記事一覧・sitemap同期。候補slugは公開せず、作業用下書きを撤去。
- 町田市公式案内を再取得し、受付開始前の記述と申込期間を照合。
- 公開前後の検証・PRはdigital-shukatsu-first-checklist/publication-review.md参照。

## 2026-11-30 週次SEO定期実行（Asia/Tokyo 09:08）

- 実行日時: 2026-11-30 09:08 JST（定期実行）
- ブランチ: claude/seo-weekly-2026-11-30（main bfc6f17 起点）
- 既存の未完了PR: #104（介護保険料の通知書記事・codexブランチ）のみ。週次SEO・article11を扱うPRなし、重複なし
- 判定: 前回の大幅更新（2026-11-10）から20日で隔週条件を満たすため、優先順位1位の終活チェックリスト（article11）を大幅更新。編集カレンダー2026-12後半の「導入/FAQ/家族で話す案内更新」を、年末年始（約4〜5週間後）の需要に合わせて前倒し。新規記事は11/24・11/27・11/29に運営者指示の公開が続いており、2027-01予定記事は運営者判断・一次情報照合待ちのため今回は作成しない
- 処理したタスク:
  - article11: 「年末年始に家族で見直す：年1回の確認手順」節を追加（見直す5項目の優先順位、年内・当日・年明けの手順、会話例3、失敗例3、状況別4ケース）。FAQ2件を追加しFAQPage構造化データと一致。導入文・目次から節へ導線。親の確認は/parent-shukatsu/questions/#sec-kiseiへ分担しカニバリゼーションを回避
  - 日付同期: Article dateModified・本文の最終更新日・sitemap lastmod・content-inventory・keyword-mapを2026-11-30へ（マージ日が異なる場合は同期が必要）
  - 内部リンク: article11→questions#sec-kisei、siblings、ohitorisama、where-to-ask、PDF（internal-link-map.csvに1行追加）
  - テクニカル修正（印刷）: Playwrightの印刷メディア確認で、スクロール前のリビール要素がopacity 0のまま印刷される既存不具合をarticle11で確認（PR #102/#103は5ページへの個別対処）。css/style.cssに@media printで.revealを常時表示する全体ルールを追加。article11・questions・トップ・article08で印刷時の非表示0件、画面表示のアニメーションは維持
- 変更URL: /articles/article11.html（本文）。css/style.css変更により全ページの印刷表示に影響（画面表示は変更なし）
- 作成・変更ファイル: css/style.css、articles/article11.html、sitemap.xml、docs/seo/content-inventory.csv、docs/seo/keyword-map.csv、docs/seo/internal-link-map.csv、docs/seo/editorial-calendar.csv、docs/seo/ymyl-review-queue.md、docs/seo/automation-state.json、docs/seo/run-log.md
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 66・内部リンク2249）、`node tools/check-click-tracking.js` PASSED。補助監査: sitemap 60URLのcanonical自己参照一致・意図しないnoindexなし・drafts混入なし・画像alt欠落なし・PDF/DOCXローカルリンク切れなし。robots.txtはAllow: /とSitemap指定のみ。共通ハーネスはコミット後に実行（結果はPR本文）。Playwright（file://）で320/375/390pxの横スクロールなし、印刷メディアで新節を含む全要素の表示を確認。目視のスクリーンショット確認・実機確認は未実施。PDFは変更なし
- Search Console: docs/seo/sc-data/ なし。分析・効果測定は数値を推測せず未実施
- 季節需要: 6〜10週間後（2027-01-11〜02-08）は年明け・春彼岸準備前。春彼岸（03-20頃）は2027-02上旬のarticle14更新で対応予定。年末年始の帰省は今回article11と既存questions#sec-kiseiで対応
- 定期頻度: 月次レビューは12月最初の実行（12/7）で実施。四半期article08確認は外部の価格・販売確認が必要で未実施のまま、12月前半の2027年版更新と合わせる。半期YMYLは2027-01
- YMYL: 新たな法令・期限・金額の記載なし。年末年始の窓口休業は具体日付を書かず公式案内の確認を案内（e-Gov到達不可で原文照合できないため）。専門家レビュー未実施の表示は維持
- 阻害要因: Search Consoleデータ未取得、laws.e-gov.go.jpがネットワーク許可外、article08の価格・販売状況の一次確認、2027-01記事の案A/B判断
- PR: #105（ドラフト）https://github.com/tfqys680-jpg/shukatsu-site/pull/105
- 次回予定（2026-12-07）: 月次レビュー（親の終活クラスタ内部リンク・title/description重複・孤立ページ・カニバリ）。12月前半のarticle08 2027年版更新の準備（価格・販売状況は確認できた範囲のみ、推測しない）
## 2026-12-01 認知症研究ニュースの未公開記事実装

- main 45bd01dce285c51d29c0a63be11f30850c236df9から専用checkoutで着手。初期git statusはclean。同目的のopen PR検索結果なし。既存差分の上書きなし。
- drafts/dementia-research-news-family-checklist/index.html、指定PNGとWebP4点、原稿・検証記録を追加。SEO台帳は下書きとして登録。sitemap・公開ページ導線・既存記事の本文と日付は変更なし。
- node tools/check-site.js / node tools/check-click-tracking.js 通過。共通ハーネス3チェック通過、未コミット差分のため総合blocked。ユーザーのコミット禁止を優先。
- 320/375/390pxの同一オリジンiframeで横はみ出し・欠落なし、初回CLS0。375pxメニュー・FAQ開閉確認。iPhone Safari実機・SNS配信は未検証。
- 公開・デプロイ・コミット・プッシュ・PR・マージ未実施。医学・法務確認事項と変更一覧は同名SEOフォルダーのimplementation-review.mdを参照。

### 2026-12-01 認知症研究ニュース記事の公開承認反映

ユーザーが公開・デプロイ・コミット・プッシュ・PR作成・マージを明示承認。先行する操作禁止を解除。正式URL `/column/dementia-research-news-family-checklist/` に移動しnoindex解除、実公開日・更新日2026-12-01、Article・sitemap・台帳・トップ新着/全記事・ハブ導線を同期。コンピューター解析と臨床試験の区別、公開抄録のみ確認・全文未確認、医療専門家レビュー未実施と注意事項を維持。承認・適応の断定や投薬推奨なし。利用条件・広告該当性の法的判断を確認済みとは扱わない。検証の詳細は同名フォルダーpublication-review.md。


## 2026-12-04 公営墓地申込みチェック・未公開実装

- 最新main 4629b7dの新規checkout（開始時clean）。同目的open PRなし。既存の別作業差分は無変更。
- 添付原稿を基にdrafts/public-cemetery-application-checklistへ確認用記事を追加。公営墓地の申込資格・行政募集の確認に絞り、既存生前墓/墓じまいと区別。指定PNGとWebP4点、原稿・画像情報・実装/ハーネス記録を追加。news-briefは不使用。
- noindex・公開日未定・sitemap非掲載。SEO2台帳は下書き登録。既存公開HTML/画像/共通CSS/JSとsitemapは無変更。
- siteとclick-trackingの既存検査成功。共通ハーネス3チェックpassed、コミット禁止によるdirtyのため総合blocked。専用build/lint/型チェックなし。モバイル/PC描画・CLSはブラウザー環境不足で未実施（合格扱いなし）。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージ未実施。人の確認待ちで停止。詳細はpublic-cemetery-application-checklist/implementation-review.md。


### 2026-12-04 公営墓地記事・公開操作の承認反映

ユーザーが公開・デプロイ・コミット・プッシュ・PR作成・マージを明示指示。当該記事の先行する操作禁止を解除。正式URL `/column/public-cemetery-application-checklist/` へ移動し、index/follow、実公開日・初回更新日2026-12-04、Articleの日付・sitemap・SEO台帳・トップ新着/全記事・ハブ・墓関連記事の導線を同期。米子市公式ページと募集要項を同日再取得。受付時刻・電話を転載せず、地域限定と編集提案の区別を保持。公開前確認事項は同名SEOフォルダーのpre-publication-checklist.mdへ保全。専門家レビューは未実施。検証・公開結果はpublication-review.md参照。

### 2026-12-07 被害回復の契約確認記事・公開操作の承認反映

ユーザーが公開・デプロイ・コミット・プッシュ・PR作成・マージを明示指示。当該記事の先行する操作禁止を解除。正式URL `/column/fraud-recovery-contract-checklist/` へ移動し、index/follow、実公開用日付2026-12-07、Article・sitemap・SEO台帳・トップ新着/全記事一覧・親の終活ハブを同期。公式HTML・PDF5頁・公式相談先案内を同日再確認。全世代の注意喚起と本人・家族向けという編集判断を区別し、回収保証・架空監修を追加しない。専門家レビューとモバイル実描画/CLS実測は未実施のまま明示。指定画像・原本保持を維持。先行する下書き報告とverification.jsonはその時点の記録として残す。公開作業の最新記録は `fraud-recovery-contract-checklist/publication-review.md` を参照。

## 2026-12-07 週次SEO定期実行＋12月の月次レビュー（Asia/Tokyo 09:07）

- ブランチ: `claude/seo-weekly-2026-11-30`（既存のドラフトPR #105を更新）。PR #105の「次回予定」が今回の作業（月次レビュー・article08準備）そのもので、同じ週次タスクの未完了PRのため、新しいブランチ・PRは作らなかった（2026-07-27の前例と同じ扱い）。
- 開始時: 作業ツリーはクリーン。origin/main = e8d08e8。open PRは #105 のみ。
- 最新mainの統合: PR #105（基点45bd01d）へ main e8d08e8 をマージ。run-log.md・ymyl-review-queue.md・automation-state.json のコンフリクトは両方の記録を残して解消（last_new_articleはmainの2026-12-04、last_major_updateはPR #105の内容）。
- 月次（12月最初の実行）:
  - title・meta descriptionの重複なし。sitemap 63 URLのcanonicalはすべて自己参照。意図しないnoindexなし。drafts（parent-care-without-burnout）はnoindex・sitemap非掲載。H1は全ページ1つ。画像altの欠落なし。PDF・DOCXのローカルリンク切れなし。robots.txt問題なし。
  - 孤立ページなし（被リンク最少はarticle03と/column/shukatsu-information-registration-checklist/の各1件。次回以降の関連記事調整の候補）。
  - keyword-mapの公開中ページで主キーワードの重複なし（カニバリゼーションの機械確認）。
  - ハブ→記事・記事→ハブ: 親の終活ハブに掲載されているのにハブへ戻るリンクがない記事を確認し、`/column/care-insurance-premium-notice-checklist/` と `/column/public-cemetery-application-checklist/` の関連記事へハブへのリンクを1件ずつ追加。本文・日付は変更していない（リンク追加は実質更新に数えない）。article08・15・17・18もハブから掲載されているが戻りリンクはなく、関連の深さを見て次回判断。
  - Search Console: docs/seo/sc-data/ がないため、表示回数・CTR・11〜30位クエリ・前月比較は未実施（数値は推測しない）。
- 編集カレンダー2026-12前半（article08 2027年版）: 実行環境から出版社・メーカー・Amazon・楽天へ接続できず、販売状況・価格を確認できなかった。本文は変更せず、設計と確認表を `docs/seo/article08-2027-update-plan.md` に作成。年号だけの変更はしない。2026-10期の四半期確認も同じ理由で未実施のまま。
- 新規記事: なし（2026-12-04に運営者承認の新規記事が公開済み）。大幅更新: なし（article11の大幅更新がPR #105で未マージのため、隔週枠を重ねない）。
- 季節需要（6〜10週間後＝2027-01-18〜02-15）: 該当する主要な季節イベントなし。年末年始の需要はPR #105のarticle11の節で対応済み。春のお彼岸（3月）は次回以降に確認。
- 変更URL: /column/care-insurance-premium-notice-checklist/、/column/public-cemetery-application-checklist/（関連記事リンク1件ずつ）。作成ファイル: docs/seo/article08-2027-update-plan.md。
- テスト: `node tools/check-site.js` ALL CHECKS PASSED（HTML 69・内部リンク2358）。`node tools/check-click-tracking.js` PASSED。Playwright（file://）で変更2ページの320/375/390pxに横スクロールなし。共通ハーネス passed（commit 75f634d、harness-regression／site／click-tracking、release_ready=false）。build/lint専用コマンドはない。外部リンクの到達確認はネットワーク制限のため未実施。
- YMYL: 今回は本文の追加・変更なし。新たな出典照合なし。専門家レビューは任意・未実施のまま、監修済み表示なし。
- 阻害要因: 外部ネットワーク不可（article08の商品確認、e-Gov）。Search Consoleデータなし。
- 次回予定（2026-12-14）: PR #105のマージ状況確認（マージ日に合わせた日付同期）。article08は商品確認ができ次第、隔週枠で2027年版更新。2027-01の子どものいない夫婦の終活は運営者の案A/B判断待ち。

## 2026-12-11 PR #105の競合解消とマージ（運営者指示）

- 指示: 運営者がPR #105の競合解消とマージを明示指示。
- 統合: PR #105（head `b46d423`、基点 `e8d08e8`）へ最新main `84764c0`（PR #108/#109）をマージ。`automation-state.json`・`internal-link-map.csv`・`run-log.md` の競合は両方の記録を残して解消（last_new_articleはmainの2026-12-11、last_monthly_reviewはPR側の2026-12-07を採用）。
- 日付同期: PR #105の保留事項どおり、article11の最終更新日・Article dateModified・sitemap lastmod・content-inventory・keyword-mapをマージ日2026-12-11へ同期。本文は2026-11-30作成時から変更なし。
- テスト: `node tools/check-site.js` ALL CHECKS PASSED（HTML 71・内部リンク2430）。`node tools/check-click-tracking.js` PASSED（アフィリエイト38・CTA13・商品12）。Playwright（ローカルHTTP）でarticle11・介護保険料・公営墓地の各ページを320/375/390pxで確認し横スクロールなし・JSエラーなし。印刷メディアでarticle11のリビール要素67件がすべて表示。
- YMYL: 新たな本文追加・出典照合なし。article11追加部分の専門家レビューは任意・未実施のまま、監修済み表示なし。
- article08 2027年版: 引き続き保留（10商品の一次確認未了）。設計書 `docs/seo/article08-2027-update-plan.md` はこのマージでmainへ入る。

## 2026-12-12（Asia/Tokyo）指定原稿のローカル下書き実装

- ブランチ `codex/parent-contract-contact-support-20261212`、基準main `8d28d79595dd2d457122877a693499b4cb7f207c`。既存リポジトリを別コピーへ複製して作業、他作業場所の未コミット差分を保護。
- 対象 `/drafts/parent-contract-contact-support-checklist/`。指定ZIPの02原稿/04画像仕様・PNGを照合し、既存静的HTMLのnoindex下書きとWebP3サイズ/OGPを実装。公開一覧・sitemapは変更なし、台帳に下書き登録。
- 検索意図は既存の海産物電話勧誘/詐欺回復依頼/身元保証契約前確認/デジタル全体整理と区別。公式出典3件HTML照合、専門家レビュー未実施。本文に一般情報・編集提案と個別判断の注意。
- サイト検査・クリック計測・ハーネス回帰は成功。共通ハーネス総合blocked（未コミット変更維持）。ブラウザ本体欠損、公式ダウンロードHTTP403、代替ブラウザからlocalhost接続不可でモバイル実描画/CLS未検証。
- コミット・プッシュ・PR・マージ・公開・デプロイなし。報告・変更一覧：`parent-contract-contact-support-checklist/implementation-review.md`。次はユーザー確認と表示検証の完了。定期SEOタスクの実行状態は更新しない。

## 2026-12-12（Asia/Tokyo）親の契約トラブル記事の公開承認反映

- ユーザーの明示指示により公開・コミット・プッシュ・PR作成・マージを承認。ブランチ `codex/parent-contract-contact-support-20261212` を継続。基準mainは8d28d79から変更なし。
- 正式URL `/column/parent-contract-contact-support-checklist/` へ移動、noindex解除、公開日/更新日2026-12-12、公開導線・sitemap・台帳を同期。本文と指定画像を保持。
- 先行する下書き段階の禁止・日付未定記録は履歴。公開操作と検証結果の最新記録：`parent-contract-contact-support-checklist/publication-review.md`。

## 2026-12-14 週次SEO定期実行（Asia/Tokyo 09:08）

- 実行日時: 2026-12-14 09:08 JST（定期実行）
- ブランチ: claude/seo-weekly-2026-12-14（main 56af77e 起点）
- 開始時: 作業ツリーはクリーン。open PRなし（PR #105は2026-12-11にマージ済み）。同名ブランチなし。重複タスクなし
- 判定: 新規記事・大幅更新は今回なし。理由は次のとおり
  - 新規記事: 2026-12-11・12-12に運営者指定の新規記事、12-13に既存記事への追記が公開済み。編集カレンダーで次に期限が来る2027-01の2記事のうち「ペットがいる人の終活」は未着手だったが、制度に関わる一次情報（環境省・e-Gov法令検索・法務省）が実行環境から接続不可で原文照合できないため、本文は作らず記事設計と確認事項を作成した
  - 大幅更新: 前回はarticle11（2026-12-11公開、2026-11-30作成）で14日未満。2026-12前半のarticle08 2027年版は、引き続き10商品の販売状況・価格を一次確認できないため保留（年号だけの変更はしない）
- 処理したタスク:
  - docs/seo/pet-owner-shukatsu-article-plan.md を新規作成（検索意図の仮説、keyword-mapと既存5ページの言及箇所によるカニバリゼーション確認、構成案、一次情報の確認事項、運営者判断が必要な点）
  - editorial-calendar.csv: 2027-01行のペット記事の状態を更新。PR #110（2026-12-12公開）とPR #111（2026-12-13既存記事追記）の行が欠けていたため、git履歴・content-inventoryに合わせて追加
- 変更URL: なし（公開ページの変更なし）
- 作成・変更ファイル: docs/seo/pet-owner-shukatsu-article-plan.md（新規）、docs/seo/editorial-calendar.csv、docs/seo/automation-state.json、docs/seo/run-log.md
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 72・内部リンク2472）。`node tools/check-click-tracking.js` PASSED（公開HTML 68・アフィリエイト38・CTA13・商品12）。補助監査: sitemap 66URLのcanonicalがすべて自己参照、sitemap内のnoindexなし、drafts混入なし、インデックス対象なのにsitemap未掲載のページなし、title・meta descriptionの重複なし、画像alt欠落なし、PDF・DOCXのローカルリンク切れなし、robots.txtはAllow: /とSitemap指定のみ。孤立ページなし（被リンク最少は各1件: obon-family-planning-talk、shukatsu-information-registration-checklist、after-guardianship-role-checklist、article03。関連記事調整の候補）。build/lint専用コマンドはない。外部リンクの到達確認はネットワーク制限のため未実施。公開ページ・CSSの変更がないためモバイル・印刷表示の再確認は不要と判断。共通ハーネスはコミット後に実行（結果はPR本文）
- Search Console: docs/seo/sc-data/ なし。効果測定・CTR・11〜30位クエリ分析は数値を推測せず未実施
- 季節需要（6〜10週間後＝2027-01-25〜02-22）: 該当する主要な季節イベントなし。春のお彼岸に向けたarticle14の更新は編集カレンダーどおり2027-02上旬に実施予定
- 定期頻度: 月次レビューは12月分を2026-12-07に実施済み。四半期article08確認は未実施のまま（外部接続不可）。半期YMYL確認は2027-01の最初の実行で実施予定
- YMYL: 公開ページの本文追加・変更なし。新たな出典照合なし。ペット記事の設計書には未照合の制度事項を「確認事項」として列挙し、本文化していない。専門家レビューは任意・未実施のまま、監修済み表示なし
- 阻害要因: 外部ネットワーク不可（www.env.go.jp・laws.e-gov.go.jp・www.moj.go.jp・article08の商品確認先）。Search Consoleデータなし。2027-01の2記事は運営者の案A/B判断待ち
- PR: ドラフトPRを作成（番号はPR本文・最終報告に記載）
- 次回予定（2026-12-21）: 年末の需要確認、article08の商品確認（確認できた範囲のみ、推測しない）、被リンクの少ないページの関連記事調整の検討。2027-01の最初の実行で半期YMYL確認と四半期確認の状況整理

## 2026-12-15（Asia/Tokyo）通信機能付き福祉用具のローカル下書き実装

- 基準main `56af77e5cf4b3b5f3b9c6a0953b88ea6e936936e`、ローカルブランチ codex/connected-welfare-equipment-20261215。他の作業コピーは変更せず、既存リポジトリの新しいクリーンなコピーで作業。
- 指定ZIPの02/04/manifestと画像を照合し、noindex下書き1本・WebP3サイズ/OGPを実装。公開一覧・sitemapは変更せず、台帳とリンクマップに未公開として登録。公式2資料の参照問を照合し、一般情報と編集提案を区別。既存見守り準備記事と検索意図を分離。
- 専門家レビュー未実施。定期SEO実行ではないためautomation-stateは更新しない。公開・デプロイ・コミット・プッシュ・PR・マージなし。検証・変更一覧と残課題は同名SEOフォルダーのimplementation-review.mdを参照。運営者の確認待ち。

### 2026-12-15（Asia/Tokyo）通信機能付き福祉用具記事の公開承認反映

- 運営者の「公開等をお願いいたします。」に基づき公開関連操作を承認。基準main 56af77e5cf4b3b5f3b9c6a0953b88ea6e936936e のまま、同じローカルブランチで作業。
- 公式資料再取得・参照事項の照合。正式URLへ移動、noindex解除、公開日・初回更新日2026-12-15、トップ新着（最新3本維持）・全記事・親の終活ハブ・sitemap・SEO台帳を同期。専門家監修未実施・個別判断の注意、指定画像は保持。
- 下書き状態の検証記録は履歴。公開準備の確認内容は同名SEOフォルダーpublication-review.md。定期実行設定・その他記事の本文は変更しない。

## 2026-12-16（Asia/Tokyo）年金請求審査記事のローカル下書き

- 最新main基準 `f4b6263aadafc352c70e26edcdcd7a54c48c1a72`、ローカル作業ブランチ `codex/pension-claim-review-20261216`。別の既存作業コピー・未コミット変更は保護。
- 指定ZIPの原稿・manifest・画像一致を確認。noindex下書き1本と指定画像のWebP/OGP、SEO台帳を追加。公開ページ・sitemap・既存CSS/JSは変更なし。年金請求（審査・決定通知・初回振込）に特化し、既存死亡後の年金手続きとは別。12/9給付金記事は対象mainに確認できないためリンクなし。
- 公式一次資料照合、家族の電話相談範囲を補足。専門家レビュー未実施。公開承認・コミット・プッシュ・PR・マージ・デプロイなし。定期実行ではないためautomation-stateは変更しない。詳細は同名SEOフォルダの implementation-review.md。

### 2026-12-16（Asia/Tokyo）年金請求審査記事の公開承認反映

- 運営者の明示指示により本記事の公開関連操作を承認。基準main f4b6263、作業ブランチ codex/pension-claim-review-20261216。公式5ページを再取得・照合。正式URL `/column/pension-claim-review-family-checklist/`、日付、noindex解除、トップ新着・全記事・ハブ、sitemap、SEO台帳/編集カレンダーを同期。
- 指定原稿・画像を保持、専門家レビュー未実施。下書き時の操作禁止・検証記録は履歴。定期SEO実行ではないためautomation-stateは変更しない。公開検証は同名SEOフォルダ publication-review.md およびPR/CIで記録。

## 2026-12-17（Asia/Tokyo）ペットの終活記事の公開承認反映

- 運営者が新規URL実装・検証・コミット・プッシュ・PR・マージ・公開を明示承認。2027-01予定の記事を前倒し。PR #112は週次設計のみで、本PRでは記事の独立公開。子どものいない夫婦の終活計画は維持。
- 新規URL：/column/pet-owner-shukatsu-checklist/。最新mainのkeyword-mapに同一主検索意図のページなし。原稿・生成PNG原本、出典照合、FAQ5問、段階別チェックリスト、記入表、WebP・OGP、公開用日付、sitemap・トップ最新3本/全記事・ハブ・計3関連記事への導線、台帳を同期。既存記事は案内リンク追加のみで日付は変更しない。
- 専門家レビュー未実施、登録手続きの個別例は指定登録機関へ。GSC実測なし。検証・公開結果はPRで報告。

## 2026-12-17（Asia/Tokyo）遺言押印任意化等の記事ローカル実装

- ブランチ: codex/will-seal-reform-local-20261217、未コミット。最新main #115の変更24ファイルを既存コピーと照合し、別作業コピーで実装。既存変更・公開ページは保持。
- 指定ZIPの原稿・slug・画像SHAを照合。下書き1本、原本とWebP/OGP、SEO台帳・レビュー記録を追加。新規公開URLはなし、sitemap非掲載。
- 法務省の施行日説明・現行民法968条・衆議院制定法律附則第1条・第5条を照合。官報原本・会見該当部分未取得につき公開保留。専門家レビュー未実施。
- site/クリック追跡/回帰チェック成功、共通ハーネスは未コミットのためblocked。ローカルHTTP 16件200。ブラウザ実体欠如でモバイル実描画・CLS実測は未実施。
- 定期SEOではないためautomation-state変更なし。操作禁止を維持。詳細は `will-seal-reform-effective-date-checklist/implementation-review.md`。

## 2026-12-17（Asia/Tokyo）遺言押印任意化等の記事 公開承認反映

- 運営者から明示承認。官報号外第271号4頁 政令第377号（2026-12-16公布）を官報発行サイトPDF表示で直接閲覧。施行期日と附則の該当条項、法務省の説明を照合。
- 下書きを正式URLへ移動。公開日時・noindex解除、本文の官報出典、sitemap、トップ3件と全記事、ハブ、既存遺言記事の施行期日の注記、台帳を同期。既存遺言記事は実質更新日を更新。専門家レビュー未実施・一般情報の注意は維持。
- 初回ローカル確認履歴を保持。定期SEO実行とは別の運営者指定作業。CI/公開結果はPRで確認。

### 2026-12-17 遺言押印任意化記事の独立再照合（PR #117）

- 先行PR #116の公開を保持。官報原本PDF・現行民法PDFのリンク、改正後の残存要件、既存関連記事2件からの導線を補強。重複URLを増やさず台帳と検証記録を更新。

## 2026-12-19 定年後の働き方と生活設計（運営者指定・ローカル実装）
- 作業ブランチ: codex/retirement-work-local-20261219（起点main 0c51744）。以前の別ブランチの未コミット変更を保護。
- 原稿・manifest・同梱画像の一致を確認し、`drafts/retirement-work-family-checklist/index.html` に未公開下書きを追加。予定正式URL: /column/retirement-work-family-checklist/。noindex・公開/更新日未定。公開一覧・sitemapは変更なし。
- 画像: public/images/shukatsu/retirement-work-family-checklist-hero-{640,960,1600}.webp と同ogp.webp。SEO管理CSV、レビュー記録を更新。最新集計と既存制度を区別。一次情報2件＋発表PDFを再照合。専門家レビュー未実施。
- 検証: check-site、check-click-tracking、harness-regression成功。共通ハーネスは未コミット状態のためblocked（意図どおり）。PC/モバイル実描画・CLS/LCPは環境不足で未検証。静的検証・画像目視は実施。
- コミット・プッシュ・PR・マージ・公開・デプロイなし。運営者確認待ち。詳細: retirement-work-family-checklist/implementation-review.md と source-review.md。

## 2026-12-19 定年後の働き方と生活設計（公開承認反映）
- 運営者の明示承認により `/column/retirement-work-family-checklist/` を正式公開用に整備。既存原稿・画像保持。公開日/最終実質更新日2026-12-19。noindex解除。トップ新着3件・全記事一覧・親の終活ハブ、sitemap・SEO台帳を同期。
- 専門家レビュー未実施、注意事項維持。公開結果はPR・CI・GitHub Pagesを別途確認する。

## 2026-12-21 週次SEO定期実行（Asia/Tokyo 09:08）

- 実行日時: 2026-12-21 09:08 JST（定期実行）
- ブランチ: `claude/seo-weekly-2026-12-14`（既存のドラフトPR #112を更新）。PR #112は同じ週次タスクの未完了PRで、その「次回予定」が今回の作業そのもののため、`claude/seo-weekly-2026-12-21` と新しいPRは作らなかった（2026-12-07の前例と同じ扱い）。
- 開始時: 作業ツリーはクリーン。origin/main = 0ba48f0（PR #118まで）。open PRは #112 のみ。
- 最新mainの統合: PR #112（head 21eb07f）へ main 0ba48f0 をマージ。automation-state.json・editorial-calendar.csv・run-log.md のコンフリクトは両方の記録を残して解消（last_new_article・2027-01行はmain側、2026-12-12/12-13の台帳行はPR側を保持）。
- PR #112の設計書の扱い: ペット記事は2026-12-17に運営者承認で公開済みのため、`docs/seo/pet-owner-shukatsu-article-plan.md` に公開済みの状態を追記し履歴として残した。automation-stateの「案A/B判断待ち」「一次情報照合不可」の2件は解消済みとして削除。
- 判定: 新規記事・大幅更新は今回なし。
  - 新規記事: 2026-12-15〜12-19に運営者指定の新規記事が5本公開済み。2027-01「子どものいない夫婦の終活」は運営者の案A/B判断と民法の原文照合（e-Gov接続不可）が未了のため本文を作らない。
  - 大幅更新: 前回（article11、2026-12-11公開）から10日で14日未満。article08 2027年版は今回も出版社・メーカー・Amazon・楽天へ接続できず（プロキシで拒否）、10商品の販売状況・価格を確認できないため保留。年号だけの変更はしていない。
  - article12の年末向け導入文（カレンダー2026-10後半行の再確認事項）: 追加しない。8週間計画の節に年末など期限がある場合の案内が既にあり、年末まで約10日の時点で導入文だけを足しても実質的な追加にならないため。
- 処理したタスク（内部リンク。本文・日付・sitemap lastmodは変更なし）:
  - 被リンクがトップのみだった2ページへの導線: article01・article02 → article03、end-of-life-local-support-consultation-checklist・ohitorisama-shukatsu-checklist → shukatsu-information-registration-checklist
  - adult-guardianship-municipal-support-guide・guardianship-fee-assistance-checklist → after-guardianship-role-checklist、article05 → obon-family-planning-talk
  - 親の終活ハブに掲載されているのに戻りリンクがなかった新着4記事（connected-welfare-equipment・parent-contract-contact-support・pension-claim-review・retirement-work）の関連記事欄へハブへのリンクを追加
  - editorial-calendar.csv: 欠けていた2026-12-15公開記事の行と今回の行を追加。internal-link-map.csv: 上記5行を追加
- 変更URL: /articles/article01.html、/articles/article02.html、/articles/article05.html、/column/end-of-life-local-support-consultation-checklist/、/column/ohitorisama-shukatsu-checklist/、/column/adult-guardianship-municipal-support-guide/、/column/guardianship-fee-assistance-checklist/、/column/connected-welfare-equipment-family-checklist/、/column/parent-contract-contact-support-checklist/、/column/pension-claim-review-family-checklist/、/column/retirement-work-family-checklist/（いずれも関連リンク1件の追加）
- 作成ファイル: なし
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 77・内部リンク2694）。`node tools/check-click-tracking.js` PASSED（公開HTML 73・アフィリエイト38・CTA13・商品12）。補助監査: sitemap 71URLの実ファイルあり・canonical自己参照一致、sitemap内のnoindexなし、drafts混入なし、インデックス対象でsitemap未掲載のページなし、title・meta description重複なし、H1は各1、画像alt欠落なし、PDF・DOCXのローカルリンク切れなし、robots.txtはAllow: /とSitemap指定のみ、孤立ページなし（被リンク元が1ページだけのページは解消）。Playwright（ローカルHTTP）で変更ページのうち5ページを320/375/390pxで確認し、横スクロールなし・JSエラーなし。共通ハーネスは最終コミットに対して実行し、結果（対象SHA）はPR #112本文に記載。build/lint専用コマンドはない。外部リンクの到達確認はネットワーク制限のため未実施。
- Search Console: docs/seo/sc-data/ なし。効果測定・CTR・11〜30位クエリ分析は数値を推測せず未実施。
- 季節需要（6〜10週間後＝2027-02-01〜03-01）: 該当する主要な季節イベントなし。春のお彼岸（3月中旬〜）に向けたarticle14の更新は編集カレンダーどおり2027-02上旬。
- 定期頻度: 月次は2026-12-07に実施済み。四半期article08確認は未実施のまま（外部接続不可）。半期YMYL確認は2027-01の最初の実行で実施予定。
- YMYL: 本文の追加・変更なし（リンクのみ）。新たな出典照合なし。専門家レビューは任意・未実施のまま、監修済み表示なし。
- 阻害要因: 外部ネットワーク不可（article08の商品確認先、www.env.go.jp、laws.e-gov.go.jp）。Search Consoleデータなし。子どものいない夫婦の終活は運営者の案A/B判断待ち。
- PR: ドラフトPR #112を更新（マージ・公開は未実施）
- 次回予定（2026-12-28）: PR #112のマージ状況確認。隔週の大幅更新枠が再開（12-25以降）するが、article08は商品確認ができるまで保留のため、優先順位に沿って別の既存記事を検討。2027-01の最初の実行（2027-01-04）で月次・四半期・半期YMYL確認。

## 2026-12-21 既存デジタル終活記事の更新

- 原稿 digital-estate-family-sharing-checklist は既存 article06 へ統合。恒久URL、既存title/H1、初回公開日を維持。検索意図に合わせた家族共有5項目・最新民間調査・秘密情報の区別・FAQ2件を追加。指定画像WebP・OGPを使用。町田市学習会満員の案内を訂正。日付は実質更新予定日。新規URLなし。
- 2026-12-21 運営者が実画面未確認を了承し、コミット・プッシュ・PR作成・マージ・公開を承認。実画面・CLS/LCP実測を未確認のまま明記。

## 2026-12-22 年金サイトの情報漏えいのお知らせを見たら｜家族で確認する5項目

- main `92d666f897362a5a8794634583003982c8ec2134` からローカル `codex/draft-pension-site-incident-20261222` で作業。原稿・PNGを含めmanifest記載の5件の容量・SHA-256一致。既存の年金請求、詐欺被害の回復契約、デジタル終活とは異なる「不正アクセスの発表直後の確認」を扱う。
- `drafts/pension-site-incident-family-checklist/index.html` と `public/images/shukatsu/pension-site-incident-family-checklist-{hero-640,hero-960,hero-1600,ogp}.webp` を追加。元PNGは添付ZIPに保持。記事台帳・キーワード表は下書き。公開一覧・サイトマップは不変。出典・未レビュー事項はymyl-review-queue参照。
- check-site（HTML 78件、内部リンク2,714件）、check-click-tracking、ハーネスの回帰テスト4件は成功。ローカルChromium 141で320/375/390/1366pxの各幅で横あふれなし、CLS 0、LCPは本文画像（順に112/88/108/180ms、各1回、実利用環境の指標ではない）。390/1366pxの画像404でも代替テキストと領域を保ち、本文位置は不変。外部計測なし。
- 未公開のため公開日と更新日は未定。公開前に続報と画像を再確認し、公開日の設定・通常の計測タグへの復帰・公開導線の追加が必要。運営者確認待ち。コミット・プッシュ・PR・マージ・デプロイなし。

### 2026-12-22 公開承認後の変更（年金サイトの情報漏えい）

- 運営者がコミット、プッシュ、PR作成、マージ、公開を明示承認。三井住友信託銀行の「重要なお知らせ」とニュースリリース一覧を再確認し、12月21日付以降の本件の続報は確認できなかった。発表時点の記述を維持。
- `/column/pension-site-incident-family-checklist/` に移動。公開・更新日を2026-12-22とし、既存の計測タグ、トップ新着3件・全記事一覧、親の終活ハブ、sitemapとSEO台帳を更新。公開後の応答はマージ後に別途確認。


## 2026-12-23 親の介護の役割分担（統合承認・ローカル実装）

- 最新main `6248cf81ab48ae0a479dda905ae4abf32090b52b` を取得した別コピーで `codex/parent-care-role-sharing-local-20261223` を作成。別コピー・未コミット作業を保護。
- ZIPの全5件の容量・SHA-256・原本1672×941を照合。検索意図が重なる公開済み `/column/parent-care-family-conversation/` へ統合し、既存タイトル・URL・初回公開日を維持。未公開の共倒れ防止記事には手を加えず、新規ページなし。
- 厚労省の調査結果と限界、役割分担5項目、記入表、チェックリスト、FAQ5件、出典・関連記事を反映。指定PNG原本とWebP3サイズ・OGPを追加。
- 既存公開一覧・sitemap・前回公開版の更新日は維持。SEO台帳には更新案のローカル確認待ちを記録。公開反映日が確定した時点で日付を同期する。定期SEO運用ではないためautomation-stateは変更なし。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージなし。検証・人による確認事項は `parent-care-family-conversation/role-sharing-20261223-review.md` を参照。


### 2026-12-23 親の介護の役割分担（統合更新・公開承認反映）
- 運営者が実画面未検証を明示了承し、コミット・プッシュ・PR作成・マージ・公開を承認。mainの起点は引き続き `6248cf81ab48ae0a479dda905ae4abf32090b52b`。
- 厚労省の公表ページ・報告書・報道発表資料を再確認。公開URL・初回公開日2026-11-27・title/H1を保持。本文更新日2箇所・Article.dateModified・sitemap lastmod・content-inventory/keyword-mapを2026-12-23に同期。関連リンク表・編集カレンダー・承認記録も更新。
- 実画面/CLS/LCPおよび専門家レビュー未実施の記録を保持。公開承認は検証済み・専門家監修済みを意味しない。CIと本番反映は別途確認する。

## 2026-12-25 東京の火葬日程・費用（運営者指定のローカル下書き）

- `codex/tokyo-cremation-draft-20261225` で `drafts/tokyo-cremation-schedule-cost-checklist/index.html`、原稿・照合記録、WebP 4点、台帳を追加・更新。公開日未定。既存の葬儀準備はarticle13に残し、候補日と延長費用を新記事で扱う。
- サイト検査、クリック計測、Chromium 5幅の描画・キーボード・印刷を確認。実機・本番計測は未実施。都の資料4-2本文と会議録は未照合。運営者確認待ち。コミット・公開操作なし。

## 2026-12-25 東京の火葬日程・費用（公開承認）

- 運営者の公開・マージ指示に基づき `/column/tokyo-cremation-schedule-cost-checklist/` へ移動し、公開用の日付とメタデータ、画像、一覧、関連リンク、sitemapと台帳を同期。article13は関連リンクのみ変更。
- 都の中間まとめ案PDF本文を照合し、報道に基づく了承と区別して追記。会議録は後日掲載予定。専門家レビュー未実施。
- 公開用ページでサイト検査（HTML 79件・内部リンク2,759件）とクリック計測検査に合格。Chromiumで320・375・390・768・1360pxの表示、FAQ・チェック欄のキーボード操作、相談先リンクを確認。原稿テキストは公開ツリー外に保管。

## 2026-12-28 週次SEO定期実行（Asia/Tokyo 09:08）

- ブランチ: `claude/seo-weekly-2026-12-14`（既存のドラフトPR #112を更新）。同じ週次タスクの未完了PRのため、`claude/seo-weekly-2026-12-28` と新しいPRは作らなかった。
- 開始時: 作業ツリーはクリーン。origin/main = 65276fc（PR #122まで）。open PRは #112 のみで、mainと競合していた。
- 最新mainの統合: automation-state.json・editorial-calendar.csv・internal-link-map.csv・run-log.md のコンフリクトを両方の記録を残して解消。
- 判定: 新規記事・大幅更新は今回なし。
  - 新規記事: 2026-12-22・12-25に運営者指定の新規記事が2本公開済み。次の予定は2027-01「子どものいない夫婦の終活」で、運営者の案A/B判断と民法の原文照合（e-Gov接続不可）が未了。
  - 大幅更新: 直近は2026-12-23の親の介護記事（PR #121）で、14日未満。automation-stateのlast_major_updateが2026-12-11のままだったため同期した。
  - article08 2027年版: 保留を継続。公式サイトへ接続できず、検索でもコクヨLES-E101の公式価格・販売状況を確認できなかった（試行は1商品のみ）。
- 処理したタスク:
  - 開催日を過ぎた催しの記述を修正: `/column/family-home-future-plan-checklist/`（掛川市 2026-11-18）、`/column/shukatsu-free-consultation-preparation/`（福津市 2026-11-22）。現在も参加できると読める表現を過去形にし、開催後の内容は未確認と明記。各1段落の修正のため更新日・sitemap lastmodは変更なし。
  - 被リンクがトップと親の終活ハブだけだった8記事へ、関係する記事の関連記事欄からリンクを追加。
  - columnの10記事から親の終活ハブへの戻りリンクを追加。対象はinternal-link-map.csvの末尾9行。
- 変更URL: 上記2記事のほか、/articles/article16.html、/parent-shukatsu/living-alone/、/column/配下の adult-guardianship-municipal-support-guide・advance-care-planning-family-checklist・care-facility-food-housing-cost-application-checklist・dementia-research-news-family-checklist・fraud-recovery-contract-checklist・home-end-of-life-care-checklist・mimoto-hosho-keiyaku-checklist・nursing-home-transfer-contract-checklist・older-parent-winter-bath-checklist・parent-care-family-conversation・parents-home-old-appliance-safety-checklist・pension-claim-review-family-checklist・pension-site-incident-family-checklist・will-seal-reform-effective-date-checklist・work-care-consultation-preparation
- 作成ファイル: なし
- テスト結果: `node tools/check-site.js` ALL CHECKS PASSED（HTML 79・内部リンク2791）。`node tools/check-click-tracking.js` PASSED（公開HTML 75・アフィリエイト38・CTA13・商品12）。補助監査: sitemap 73URLの実ファイルとcanonical自己参照、noindex・drafts混入、title・description重複、H1、画像alt属性、PDF・DOCXのローカルリンク、robots.txt、孤立ページに異常なし。表示確認と共通ハーネスの結果はPR #112本文に記載。build/lint専用コマンドはない。外部リンクの到達確認はネットワーク制限のため未実施。
- Search Console: docs/seo/sc-data/ なし。データ不足のため分析は未実施。
- 季節需要（6〜10週間後＝2027-02-08〜03-08）: 春のお彼岸（3月中旬〜）の準備期間。article14の更新は編集カレンダーどおり2027-02上旬。
- YMYL: 制度・期限・金額の記述は変更なし。新たな一次情報の照合なし。専門家レビューは任意・未実施のまま、監修済み表示なし。
- 阻害要因: 外部ネットワーク不可（laws.e-gov.go.jp、法務省、国税庁、裁判所、掛川市、コクヨ、Amazon）。Search Consoleデータなし。
- PR: ドラフトPR #112を更新（マージ・公開は未実施）
- 次回予定（2027-01-04）: 月次確認、四半期のarticle08商品確認、半期YMYL事実確認。いずれも外部サイトの確認が必要。子どものいない夫婦の終活は、運営者の判断がなければ設計書のとおり案Aでnoindex下書きを検討。大幅更新枠は2027-01-06以降（2027-01-11の実行）。

## 2026-12-31 終活情報登録記事へ鈴鹿市の例を追記（公開承認済み）

- 新規記事案（municipal-shukatsu-information-registration-checklist）は既存の川崎市の記事と検索意図が重なるため、運営者の了承を得て既存記事への追記に変更。新規URL・画像追加なし。
- 変更：`/column/shukatsu-information-registration-checklist/` に #sec5、目次、出典[8][9]、記事の範囲と確認日の記述。
- ローカル実装の確認後、運営者がコミット・プッシュ・PR・マージ・公開を明示承認。最終更新日・dateModified・sitemap lastmod・content-inventory・keyword-mapを2026-12-31へ同期（公開日2026-11-24は維持）。
- 未実施：Search Console申請、スマートフォン実機確認、専門家レビュー、川崎市資料の再確認。

## 2027-01-01 生前贈与加算の移行期間と家族の記録（公開承認済み）

- 運営者指定の原稿・画像をmanifestと照合し、/column/gift-addback-2027-family-records/ を公開用に実装。生前贈与加算を主題とする既存記事はなく、article15・遺言関連記事とは検索意図を分けた。
- 国税庁No.4161・4103・4408、令和5年度改正のあらまし、相続税法第19条の原文を直接取得して照合。専門家レビュー未実施。詳細は source-policy.md、ymyl-review-queue.md、`gift-addback-2027-family-records/source-review.md`。
- トップ新着・全記事、親の終活ハブ、article15、相続のオンラインサービス記事の関連記事、sitemap・台帳を同期。既存記事はリンク追加のみで実質更新日は維持。検証結果は公開PRを参照。

## 2027-01-02 自立段階の高齢者住宅選び（公開承認済み）

- 運営者指定の原稿・画像をmanifestと照合し、下書きの確認後、運営者の明示承認を受けて `/column/independent-senior-housing-family-checklist/` を公開用に実装。
- トップ新着・全記事、親の終活ハブ、サ高住と老人ホーム退去条件の関連記事、sitemap、台帳を同期。既存記事はリンク追加のみで実質更新日は維持。検証結果は `independent-senior-housing-family-checklist/implementation-review.md`。
