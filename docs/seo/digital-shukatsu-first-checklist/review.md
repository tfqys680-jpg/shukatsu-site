# デジタル終活：既存記事への追記案（確認待ち）

情報確認日：2026-11-29（日本時間）。実装は未公開・未コミット。

## 重複判断と実装先

代表ページは `/articles/article06.html`（デジタル終活チェックリスト）。keyword-map・content-inventory・本文の4分類／5ステップ／パスワード・サブスクの整理と今回の検索意図は重複する。article18は資産の相続準備、オンラインサービス終了記事はサービス終了時の資料引継ぎに特化しており、今回の統合先にはarticle06が適切。

候補slugで新規の公開ページは作成していない。`drafts/article06-digital-update/index.html` に既存記事全体の追記後プレビューを作成。元記事のアンカー・既存の印刷用シート・関連記事・FAQ5件を保ち、原稿の新情報・表・FAQ3件・CTA・出典を統合。既存の重複部分を削除する大規模統合は行っていない。今回の追記は下書き内だけに反映し、本番用article06のファイルは変更していない。

開始時git statusはクリーン。基点はe1f8f24d65eec4125eaaa7dd91709ecb814fda86。接続済みGitHubで「is:open デジタル」を検索した結果、該当PRは0件（本文やタイトルに別表記で記されたPRの不存在までは保証しない）。

## 原稿・情報源

同梱article-draft.txtを使用。news-brief.txtおよびclaude-code-prompt.txtを記事本文へ掲載していない。原稿・画像詳細はこのディレクトリへ保存。

- 町田市の公式本文を確認：更新2026-11-26、2027-01-21 10〜12時、対象は市内在住・在勤・在学、無料、先着40人、申込期間は2026-12-03正午〜2027-01-17。2026-11-29時点は受付開始前。残席は確認していない。公式案内へのリンクを設け、終了後も申込可能と断定せず、公開前の再確認を必要事項として記録。
- 国民生活センター2024-11-20と2025-02-20の本文を読み、背景資料として区別。直接引用なし。チェック表・整理の段取り・写真の希望・見直し日は編集提案と表示。
- 架空の著者・監修者・無料相談サービスは追加せず、既存の運営者へのリンクを維持。今回の追記に専門家監修を受けたとは表示していない。パスワードを収集するフォームは0件。

公式URL：
- https://www.city.machida.tokyo.jp/kurashi/kurashisoudan/shohi/event/degital2026.html
- https://www.kokusen.go.jp/news/data/n-20241120_1.html
- https://www.kokusen.go.jp/mimamori/mj_mailmag/mj-shinsen505.html

## 画像・SEO・公開管理

画像配置は既存の `public/images/shukatsu/` に合わせた。元の `digital-shukatsu-first-checklist-hero.png`（1672×941、2,036,832バイト）を保存し同梱元とのSHA256一致を確認。新規生成・外部画像取得・代用なし。

- ヒーロー：`digital-shukatsu-first-checklist-hero-1280.webp`（1280×720、66,388バイト）、`digital-shukatsu-first-checklist-hero-640.webp`（640×360、23,816バイト）。
- OGP：`digital-shukatsu-first-checklist-ogp.webp`（1200×630、67,420バイト）。og:image、twitter:image、Article.imageで同じ生成画像を使用。
- 指定alt、AI生成の表示、実在講座の記録写真ではない旨を実装。元画像は目視確認したが第三者の権利不存在まで保証するものではない。
- width/height=1280/720、aspect-ratio=16/9、srcset/sizes、レスポンシブ幅、fetchpriority=highを設定。LCP候補画像はlazyにしていない。下方の追加画像はない。
- title・description・OGタイトル・Article headline/descriptionは同梱原稿に合わせ、下書きtitleに確認用の表示を追加。canonical/og:url/mainEntityOfPage/パンくずは既存article06の恒久URLを維持。
- ArticleのdatePublished=2026-07-06、dateModified=2026-11-10は元記事の履歴を維持。2026-11-29は情報確認日と表示し、今回の追記の公開・更新日は未定。公開時に実際の実質更新日を確定する。
- FAQは既存5件＋原稿3件の計8件。既存採用のFAQPageと本文を一致させた。
- noindex,nofollow。公開記事本体・index.html・sitemap.xmlは差分なし。inventory/keyword-mapに下書きの管理行のみ追加し、公開済みarticle06の行と日付・代表検索意図を維持。

## 検証結果

| 検査 | 結果 |
|---|---|
| node tools/check-site.js | 成功：HTML67ファイル、内部リンク2285件。JSON-LD構文、FAQ/パンくず一致、sitemap・下書き除外等を含む |
| node tools/check-click-tracking.js | 成功 |
| ハーネス回帰テスト | 4テスト成功 |
| 共通ハーネス総合 | blocked：全3検査はpassedだが未コミット。コミット禁止の依頼を守った結果であり、総合合格とは報告しない |
| ローカルHTTP資産・内部リンク | 23パスの最終応答200。srcsetの640/1280、og:image/twitter:imageの実在パスを含む。外部出典3ページは検索サービスで本文取得済み |
| 見出し階層 | H1は1件、H1〜H6の段飛び0件 |
| git diff --check | 最終実行で確認（CSV追記の改行コードを既存LFに統一） |
| build・lint・型チェック | 未定義。package.json/lockfileなしの静的HTML構成のため専用コマンドなし |
| 320/375/390px・PC表示 | 未検証。ブラウザー実行ファイル不足、取得HTTP403、クラウド側はローカルプレビューに接続不可 |
| ページ横スクロール・CLS実測・OGP目視 | 未検証。寸法指定・表の折返し・ファイルパス検査まで実施 |

証跡：static-verification.json、harness-report.json、harness-summary.md。ブラウザー起動と依存ライブラリ不足で失敗した試行は成功扱いにせず、静的検査は標準ライブラリで完了した。

## 未解決事項・人による確認

- 公開前に320/375/390pxとPCの表示、横スクロール、画像トリミング、OGP、CLSを実ブラウザーで確認。
- 公開直前に町田市の受付状況・開催変更を再確認。申込終了・開催後に新たな申込を誘導する文言を追加しない。
- 法務：本人の承諾、秘密情報の共有範囲、各サービスの利用規約、相続・解約の権限、ノート・チェック表の効力を混同していないか。
- 医療：判断能力低下がある人の同意・支援を一般チェック表だけで判断させないこと。診断・治療の推奨は追加していない。
- 税務：資産評価・相続税申告の要否は扱っていない。将来具体的な説明を加える場合は税理士等に確認。
- 専門家による確認は未実施。確認待ちの主たる理由は今回のユーザー指定範囲であり、専門家レビューを一律の公開許可条件にはしていない。
- 後続の公開作業では下書き全体を別URLへ移さず、既存article06に承認済みの差分を適用し、公開時点のdateModified・台帳・sitemap lastmodを同期する。

コミット・プッシュ・PR作成・マージ・本番公開・デプロイは行っていない。確認待ちで停止。

## 変更ファイル一覧

- `docs/seo/content-inventory.csv`
- `docs/seo/digital-shukatsu-first-checklist/article-draft.txt`
- `docs/seo/digital-shukatsu-first-checklist/harness-report.json`
- `docs/seo/digital-shukatsu-first-checklist/harness-summary.md`
- `docs/seo/digital-shukatsu-first-checklist/image-details.txt`
- `docs/seo/digital-shukatsu-first-checklist/review.md`
- `docs/seo/digital-shukatsu-first-checklist/static-verification.json`
- `docs/seo/keyword-map.csv`
- `docs/seo/run-log.md`
- `docs/seo/ymyl-review-queue.md`
- `drafts/article06-digital-update/index.html`
- `public/images/shukatsu/digital-shukatsu-first-checklist-hero-1280.webp`
- `public/images/shukatsu/digital-shukatsu-first-checklist-hero-640.webp`
- `public/images/shukatsu/digital-shukatsu-first-checklist-hero.png`
- `public/images/shukatsu/digital-shukatsu-first-checklist-ogp.webp`
