# ローカル実装・検証報告（2026-12-16 JST）

判定：未公開下書き実装済み、確認待ち。共通ハーネス総合はblocked（未コミット必須指定）、実ブラウザ検証は未実施。公開・デプロイ・コミット・プッシュ・PR作成・マージなし。

## 作業範囲
- 既存GitHubリポジトリ tfqys680-jpg/shukatsu-site の最新mainを読み取り取得して新しいローカルコピーで作業。基準SHA f4b6263aadafc352c70e26edcdcd7a54c48c1a72（PR #113マージ済み）。ブランチ codex/pension-claim-review-20261216。
- 作業場所 /workspace/scratch/e960fffdf0b5/shukatsu-site。作業前git statusはclean。他の作業コピー（未コミット変更を含む）には変更なし。
- AGENTS/CLAUDE/README、静的HTML、CSS/JS、drafts、SEO台帳とsitemap、CI・共通ハーネスを確認。package.json/lockfileなし。別サイトの作成なし。
- 指定原稿、slug、画像、manifestのSHA-256一致。本文に他のニュースは入れない。出典・検索意図・人の確認はsource-review.md参照。ユーザー指示の原稿に、S3/S4の代理相談・家族による電話相談の公式情報を補足し、本文とFAQに反映。
- 下書きのtitle/H1、description、将来のcanonical・OG URL、Article/BreadcrumbList/FAQPageを既存テンプレートに合わせた。FAQ3件をDOMと同じ内容にし、リッチ表示は保証しない。datePublished/dateModifiedは未設定。公開予定パスはメタデータ・台帳内で未公開として管理。トップ・ハブ・sitemap・正式ルートは変更なし。

## 画像
すべて `public/images/shukatsu/` に配置（既存方式）。接頭辞 pension-claim-review-family-checklist。
| 接尾辞 | 寸法 | 容量 bytes |
|---|---:|---:|
| -hero.png | 1672×941 | 2,334,363 |
| -hero-640.webp | 640×360 | 25,414 |
| -hero-960.webp | 960×540 | 51,480 |
| -hero-1600.webp | 1600×900 | 116,582 |
| -ogp.webp | 1200×630 | 66,110 |

PNGのSHA-256：6a3491f93c1c3ff707e505c0ee8f0a7bd0b4e4741958a69b981afc35ae5cf61c（manifestと一致）。原本保持。
Pillowで16:9へ等比リサンプリング（差は1px未満相当のトリミング）、OGPは全景を維持した等比縮小＋左右余白。1600px版とOGP目視：人物の不自然な切れ・明らかな歪み・可読の個人情報なし。最終的な第三者権利・人物表現確認は人が行う。指定altと架空人物のキャプションを使用。imgのwidth/height=960/540、CSS aspect-ratio 16:9、srcset 640/960/1600w、sizes、eager、fetchpriority=high、decoding=async。preloadは重複防止のため追加しない。

## 検証
| 項目・コマンド | 結果 |
|---|---|
| node tools/check-site.js（実装前） | 成功：73 HTML、2510内リンク |
| node tools/check-site.js（実装後） | 成功：74 HTML、2542内リンク。JSON-LD/FAQ/パンくず/リンク/アンカー/タイトル/H1/sitemap等 |
| node tools/check-click-tracking.js | 成功：公開HTML70・アフィリエイト38・CTA13・商品12 |
| python3 tools/agent-harness/test_runner.py | 成功：4テスト |
| python3 tools/agent-harness/run.py --output ../pension-claim-harness | 個別3検査passed、総合blocked（終了1、dirty_before/after=true、release_ready=false）。既存CI起動はなし |
| git diff --check | 成功 |
| ローカルHTTP＋静的追加検査 | 16リソースのHTTP 200、全レスポンス本文取得、画像SHA一致。画像・CSS・JS・既存内部リンク等。OGPサイズ・参照先・canonical・日付・noindex・SEO台帳・sitemap非掲載を照合。 |
| 公式一次資料 | S1/S2/S3/S4及び窓口CTA案内の公式本文をWeb取得で確認 |
| build/lint/型チェック | 専用コマンドなし。未定義を合格とはしない |
| PC/スマホ320/375/390px・印刷・実測CLS/LCP | 未確認。Playwright Chromium本体欠損、システムChromiumの実バイナリも欠損し起動失敗。属性・静的構造のみ確認。 |

検証結果：static-verification.json、harness-report.json、harness-summary.md。既存公開HTML・CSS・JS・依存・ワークフローを変更していない。Search Console実測・ライブOGPレンダリング・実機確認なし。

## 変更ファイル（20件）
新規：
- drafts/pension-claim-review-family-checklist/index.html
- public/images/shukatsu/pension-claim-review-family-checklist-hero.png
- public/images/shukatsu/pension-claim-review-family-checklist-hero-640.webp
- public/images/shukatsu/pension-claim-review-family-checklist-hero-960.webp
- public/images/shukatsu/pension-claim-review-family-checklist-hero-1600.webp
- public/images/shukatsu/pension-claim-review-family-checklist-ogp.webp
- docs/seo/pension-claim-review-family-checklist/ 以下8件（02-lp-article.txt、04-image-and-review.txt、manifest.json、source-review.md、static-verification.json、harness-report.json、harness-summary.md、implementation-review.md）

追記：
- docs/seo/content-inventory.csv、keyword-map.csv、internal-link-map.csv、source-policy.md、ymyl-review-queue.md、run-log.md

## ローカル確認
作業場所で `python3 -m http.server 8765 --bind 127.0.0.1` を実行し、同じ環境のブラウザで http://127.0.0.1:8765/drafts/pension-claim-review-family-checklist/ を開く。終了はCtrl+C。今回の一時HTTPサーバーは停止済み。

## 残課題と公開時の手順
1. PC、320/375/390px実描画、印刷、横スクロール有無、CLS/LCPの確認。公開前に公式一次資料再取得・本文と突合。年金実務・法務、必要に応じて税務・医療の人による確認。画像の権利・表示も最終確認（source-review.md）。
2. 運営者の別途明示承認後のみ、下書きからcolumnへ移動しnoindex解除。実際の公開日と実質更新日にArticle・本文・sitemap・台帳を同期し、トップと親の終活ハブから公開導線を追加。必要な検査・レビューを再実行する。
3. コミット許可の取得後にクリーンな作業ツリーでハーネス総合判定を取り直す。現時点では一切の公開関連操作を行わない。
