# ローカル下書き実装報告（2026-12-17 JST）

- 対象: drafts/will-seal-reform-effective-date-checklist/index.html
- ブランチ: codex/will-seal-reform-local-20261217（未コミット）
- 最新mainのGitHub確認: 0ba3014a46e45cb09207e4dec0acb676b55d9364（PR #115マージ）。直接git fetchは証明書エラー。既存作業コピーのコミット95d9f73ac0083c4d0ae9ce1b7fc79e2afc235449を別の作業ディレクトリへローカルclone。共通直前main 6e278bdからの変更24件のファイル一覧とblob SHAを照合し、編集前内容すべて一致（台帳2件は編集前SHAを別途確認済み）。リモートのコミットSHA自体はローカルにはない。既存作業コピーは変更なし。未完了PR #112はペット・子どものいない夫婦の記事設計で今回テーマと重複しない。
- 原稿・画像・slug・manifest一致。PNG SHA-256一致。原本・WebP 3種・OGPを既存public/images/shukatsu/方式で配置。画像の人物を確認し、OGP切り抜きは縦方向のみ・顔とノートを維持。
- 検索意図: article07は方式の種類と費用、article10は依頼先、will-for-ordinary-familiesは必要性と保管制度（2026-09-05時点の改正予定の短い注記あり）、handwritten-will-storage-preparationは現行の保管相談・予約、article01/02/04はエンディングノートの定義・書き方・注意、成年後見記事は助成・窓口・死後の役割。今回の記事は押印任意化の具体的施行日と経過措置に特化。検索意図の実質重複なしと判断。GSC実測ではなく既存見出し・台帳・本文で判断。公開時にwill-for-ordinary-familiesの注記を最新の施行日に更新し、こちらへ案内する案（今回は変更しない）。
- 既存の静的HTML・CSS・JS・公開一覧・sitemap.xmlを変更しない。draftsのnoindex、正式予定URLのcanonical/OGP、Article・BreadcrumbList・FAQPage、FAQ3問の一致。表示上の下書き日12/17、公開日・最終更新日未定（既存下書き方式に従いArticleのdatePublished/dateModifiedなし）。GAタグは既存テンプレートと同じ。原稿とニュースは分離。
- content-inventoryとkeyword-mapは予定正式URLを下書き状態で追記、公開日・最終実質更新日未定（既存形式）。公開用sitemapへの追記なし。定期SEO運用ではないのでautomation-stateは変更しない。

## 検証
- node tools/check-site.js: 76 HTML、2638内部リンク、ALL CHECKS PASSED。
- node tools/check-click-tracking.js: 初回はGA定義の漏れで失敗。既存テンプレートのGoogle tagを復元し再実行に成功（公開HTML72、affiliate38、CTA13、products12）。
- python3 tools/agent-harness/run.py --output /tmp/will-seal-harness-20261217: 回帰4件/site/click-tracking は全てpassed、全体status=blocked（未コミットのため仕様通り）。release_ready=false。コミットは禁止のため最終コミットベースの検証は保留。
- ローカルHTTP確認: 下書き・内部リンク・画像3種・OGP・CSS・JS等16 URL 200、予定正式URLは404。静的FAQ/Article/Breadcrumb/OGP/title/description/台帳・sitemap照合は合格。static-verification.json参照。
- Playwright/Chromium起動を試したが /usr/lib/chromium/chromium 実体が存在せず起動失敗。320/375/390pxの実描画、実測CLS、印刷表示は未実施。width/height、16:9、srcset/sizes、eager/fetchpriorityを静的確認。GA外部送信検証・外部リンク全件HTTP確認は未実施。
- 静的HTMLプロジェクトのためpackage.json・lockfile・build/lint/typecheck専用コマンドなし。未定義を合格扱いしない。

## 人手確認・公開手順（未実行）
1. 官報原本、出典の直接再取得、法務レビュー、モバイル実描画・CLSを解消し、運営者の明示承認を得る。
2. draftsからcolumnへ移動、noindexと下書き注記を解除、実際の公開日時・実質更新日を本文とArticle JSON-LDへ同期。本文中の「官報未取得」記述は解消後のみ更新する。施行前後で現行方式の説明を再確認。
3. sitemap、トップ・親の終活ハブ等、関連記事とSEO台帳、編集カレンダー・内部リンクマップ、レビューキューを実公開状態と同期。FAQ構造化データは検索表示を保証しない。
4. 既存チェックと共通ハーネス、モバイル・OGP・リンクを再検証、承認の範囲でGit操作。

公開、デプロイ、コミット、プッシュ、PR作成、マージはいずれも実施していない。
