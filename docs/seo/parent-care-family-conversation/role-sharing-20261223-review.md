# 親の介護の役割分担・既存記事統合レビュー（未公開更新案）

実装日：2026-12-23（日本時間）。最新 main `6248cf81ab48ae0a479dda905ae4abf32090b52b`（PR #120）を取得済み。ローカルブランチ：`codex/parent-care-role-sharing-local-20261223`。既存作業コピーを変更していない。作業前はクリーン。今回の承認はローカル統合実装・検証のみ。

## 統合・SEO・日付

- 対象：`column/parent-care-family-conversation/index.html`。既存のtitle/H1/canonical/パンくず・公開済みURL・初回公開日を維持し、description、OGP/Twitter、Article、FAQPage、目次、本文を実質更新。
- 既存の「切り出し方」記事、兄弟姉妹の分担記事、未公開の共倒れ防止記事、ACP、職場相談と検索意図を比較。運営者の承認どおり既存公開記事へ統合し、提案slugの新規URLは作成しない。未公開の共倒れ防止記事はnoindexのまま保持。関連する公開記事へ3件の導線を追加。既存の企業調査・会話例、相談先、本人同意・代理権等の注意を維持。
- 既存公開一覧、ハブ、sitemap、GA4/共通CSS・JS変更なし。新規の公開URLやsitemap項目なし。ローカル更新案はSEO台帳に記録した。初回公開日・前回公開版の最終更新日は2026-11-27のまま。今回の原稿作成・実装日2026-12-23を実公開済みの更新日としては扱わない。公開承認後、実際の反映日を画面上2箇所、Article.dateModified、sitemap lastmod、両SEO台帳へ同期し、台帳の状態・HTML内の暫定コメントを更新する。公開日・canonicalは不変。
- GitHubの関連open PR検索（parent-care-family-conversation / parent-care-role-sharing-checklist）は各0件。検索範囲内で重複タスクなし。専門家による監修を追加していない。GSC実測なし、検索順位上昇・FAQ特別表示は保証しない。

## 原稿・一次資料

同梱manifestと原稿・画像のタイトル・slug・作成日・サイズ・SHA-256（全5件）一致。現行の原稿と統合して、最新調査、役割分担5項目、5列×3場面の記入表、チェックリスト、FAQ（既存3問維持・Q1の補足と2問追加、計5問）を反映。本文以外の実装指示やニュース一覧は転載していない。原稿とmanifestの写しは本ディレクトリに保存し、ZIP全体はユーザー添付のまま保持。

| 一次資料（2026-12-23照合） | 照合事項 |
|---|---|
| https://www.mhlw.go.jp/stf/houdou/102-1_r06kekka.html | 公表2026-12-22 |
| https://www.mhlw.go.jp/content/12605000/R06hou.pdf | 調査概要1頁（2024-07-11実施）、17頁・図22の集計対象20～64歳 |
| https://www.mhlw.go.jp/content/12605000/001783324.pdf | 理想とする親の介護：20～64歳女性の外部の担い手中心・家族も介護する形30.7% |

実利用率・過半数・2026年の意向ではない、全体有効回答6325人を該当設問の分母にしない。調査の事実と編集提案を区別。既存[1][2]の確認日は2026-11-27の記録を維持し、今回の3点と区別。リンク先の取得は公開情報の読取のみ。

## 画像

配置先 `public/images/shukatsu/`、すべて `parent-care-role-sharing-checklist-` 接頭辞。ImageMagickで元画像を切り抜かず縮小・余白調整。OGPは左右余白で全体を表示。既存の以前の画像は削除しない。

| ファイル末尾 | 寸法 | 容量 (bytes) |
|---|---:|---:|
| hero.png | 1672×941 | 2311361 |
| hero-640.webp | 640×360 | 26856 |
| hero-1200.webp | 1200×675 | 79112 |
| hero-1600.webp | 1600×900 | 123948 |
| ogp.webp | 1200×630 | 73270 |

原本SHA-256：472eeec6d14d50a559c8be5e3e42fa952b9ceeb9aa07efbe6e2c062b91616a89。指定alt、AI架空人物のキャプション、srcset/sizes、width/height、aspect-ratio、eager/high/asyncを確認。元画像・640w・OGPの目視では全員の顔が維持され、既存原本より余分に切れていない。読者用役割表は既存tbl-wrap/cmpを使い、スクロール案内、フォーカス可能な領域、列/行見出しを付与。外部画像取得、別画像生成なし。

## 検証

- 着手前：共通ハーネス全3チェック合格、HEAD一致。
- 実装後：`node tools/check-site.js` 合格（HTML78、内部リンク2724）、`node tools/check-click-tracking.js` 合格（公開HTML74、アフィリエイト38・CTA13・商品12）、ハーネス回帰4件合格。`git diff --check` 合格。
- `python3 tools/agent-harness/run.py --output /tmp/shukatsu-care-sharing-20261223-final` 総合blocked（終了1）。理由はユーザー指示による未コミット。個別チェックはすべてexit 0。release_ready=false。reportを保存。
- 静的検証：既存title/H1/canonical/date、FAQ5組/構造化データ、表列行数、役割5項目、出典3件、画像属性・実寸・hash・OGP/Twitter/Articleの画像URL一致、既存一覧・sitemap・旧下書きのバイト一致を確認。ループバックの一時サーバーによるHTTP 15件200、存在しない画像URLは404。構造上のalt/予約領域は設定済みだが、欠落画像時のブラウザ表示は未確認。
- **PC/スマホ実ブラウザ・実描画未検証**。ローカルChromiumは起動ファイル不在、クラウドブラウザからローカルへの接続も拒否。画面幅320/375/390/1366pxの横あふれ、スクロール動作、画像切れ・実際のsrcset選択、FAQ操作、CLS/LCP実測は合格にしない。SNSの実カード未検証。外部計測の実行なし。
- package.json・lockfileなし。独立したbuild/lint/型チェックは未定義（静的HTMLサイト）。静的・構造化・リンク検査で代替。

## 人による確認と公開前条件

公開操作の承認・実画面確認・画像権利の最終確認・統計解釈・個別の法律/医療介護/税務判断をしていないことの確認。公開承認の後のみ日付と管理台帳を実際の公開反映日に同期、最新mainとの差分を再確認し、必要な回帰テストおよび実画面検証を行う。今回はコミット・プッシュ・PR作成・マージ・公開・デプロイなし、確認待ち。


## 2026-12-23 運営者の公開承認反映

運営者が実画面未検証を了承し、更新日・sitemap・SEO台帳の同期、コミット・プッシュ・PR作成・マージ・公開まで明示承認した。上記のローカル保留時点から状態を更新する。本文の最終更新日2箇所・Article.dateModified・sitemap lastmod・content-inventory/keyword-mapを2026-12-23へ同期。既存URL・初回公開日・title/H1は維持する。公開一覧/ハブの初回公開日は変更しない。厚労省の3資料を再確認。PC/スマホ実画面、CLS/LCP、専門家レビューは未実施のまま。公開承認と検証完了・本番反映確認を区別する。
