# デジタル遺品の家族共有・既存 article06 更新（2026-12-21）

## 実装と公開境界

- 基点：main `0ba48f06014b797b61f220e37d273cf57f0d6f14`、作業開始時 clean。既存セッションの作業ツリーには変更なし。
- 同梱 manifest.json、02-lp-article.txt、画像ファイル名、日付、題名、slug、全5ファイルのハッシュを照合。画像は 1672×941 px、SHA-256 `05fd4cd6e0f8c25b0287a35b38b18193c5901ec130b8753bc65870ed52ae8af0`。
- 既存記事 article06 と実質検索意図が重複するため、ユーザー承認に従い恒久 URL `/articles/article06.html` に統合。記事索引、既存 title/H1、初回公開日 2026-07-06、canonical、パンくず、印刷用シートと既存アンカーを維持。新原稿の題名は H2 とし、meta description と OGP を更新。最終実質更新日 2026-12-21 は本日公開する場合の日付。未マージ時点で本番更新済みとは扱わない。
- news-brief、指示ファイル、原稿ファイル、画像原本は公開用ツリーへコピーしない。同梱ZIPの原本を維持。
- FAQ 8件を保ったうえで同義のQ6を更新、Q9/Q10を追加。既存 FAQPage と本文を一致させる。検索表示を保証しない。
- 記事の入力フォームなし。具体的なパスワード、回復コード、秘密鍵・実アカウント情報を取り扱わない。アカウント操作なし。

## 出典確認（2026-12-21、日本時間）

1. 燦ホールディングスの発表 https://prtimes.com/main/html/rd/p/000000033.000146686.html ：公表2026-12-16、調査2026-11-11、親が存命かつ18歳以上の子どもを持つ40〜79歳400人の条件付きネット調査。52.0% と 29.8% を照合。指定出典表記を本文に記載。グラフ・企業画像の転載なし。
2. 国民生活センター https://www.kokusen.go.jp/news/data/n-20241120_1.html ：2024-11-20の背景資料。契約先不明・サブスク解約困難の相談例。
3. 国民生活センター https://www.kokusen.go.jp/mimamori/mj_mailmag/mj-shinsen505.html ：2025-02-20の背景資料。事例と秘密情報の管理、携帯電話解約後のサブスクを照合。
4. 町田市 https://www.city.machida.tokyo.jp/kurashi/kurashisoudan/shohi/event/degital2026.html ：2026-12-16更新、定員に達した旨を確認し旧受付案内を訂正。

## 画像

既存の `public/images/shukatsu/` に以下の WebP を配置し、旧画像および同梱元PNGを保持（原本は公開用ツリー外）。

| ファイル（共通接頭辞 digital-estate-family-sharing-checklist-） | 寸法 | バイト |
|---|---:|---:|
| hero-640.webp | 640×360 | 27894 |
| hero-960.webp | 960×540 | 51686 |
| hero-1600.webp | 1600×900 | 111260 |
| ogp.webp | 1200×630 | 73910 |

中央クロップ、元画像とOGPを目視。父・娘の顔・手、紙・端末・左余白が維持されている。指定alt、架空人物のAI生成表示、width/height、srcset/sizes、fetchpriority=high、lazyなし、preload重複指定なしを確認した（実際の通信取得数は未測定）。

## 検証

- node tools/check-site.js：77 HTML、内部リンク2686件、ALL CHECKS PASSED。
- node tools/check-click-tracking.js：成功、公開HTML73、アフィリエイトリンク38、CTA13、商品12。
- python3 tools/agent-harness/test_runner.py：4件成功。
- git diff --check：成功。
- 画像寸法、実在パス、alt、JSON-LD、FAQ件数、同一URL、日付、出典数値・指定文言、フォーム0、sitemap・台帳の静的照合成功。
- ローカルHTTP確認：本文、内部リンク、画像srcset、OGP等27 URLはすべて200。
- 静的HTML構成。package.json/lockfile、個別build/lint/typecheckは存在しない。
- PC・モバイル320/375/390pxの実ブラウザ確認、CLS/LCP実測、取得重複の実測は未実施。Chromium本体が存在せず、公式Playwrightの配布先はHTTP 403、別ブラウザのローカルファイル表示は制限により不可。静的な確認と画像クロップ目視は実描画の代替としない。

## 人による確認

法務（本人同意・代理権・相続、規約）、セキュリティ（保管方法と公式承継機能）、医療（判断能力の個別評価）、税務（資産評価・申告）は専門家のレビュー未実施。架空監修や手続きの保証なし。人による最終確認が必要な場合は別途実施する。運営者は2026-12-21にPC・モバイル実画面の検証とCLS/LCP実測が未確認であることを明示的に了承し、コミット・プッシュ・PR作成・マージ・公開まで承認した。未確認項目を成功と扱わず、公開はCIと配信の確認により区別する。
