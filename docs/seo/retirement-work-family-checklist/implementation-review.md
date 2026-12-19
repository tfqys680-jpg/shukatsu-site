# ローカル実装記録（2026-12-19）

- 入力ZIPのmanifest全5ファイルSHA-256一致。原本PNGは1672×941px、SHA-256 329e239f702fbec7ff5441a4c4f287ca88d2224280bc67071ac32e65704e0a8a。
- 原本・manifest・原稿は作業コピー外の inputs/retirement-work-family-checklist/ に保護。入力ZIP原本は upload/ に保持。news-brief本文混在なし。
- 下書き: drafts/retirement-work-family-checklist/index.html。noindex,nofollow、予定canonical /column/retirement-work-family-checklist/。日付メタ未設定、公開・更新日未定。既存Article・BreadcrumbList・FAQPageに合わせる（FAQ表示を保証しない）。
- 画像: public/images/shukatsu/retirement-work-family-checklist-hero-640.webp (640×360)、-hero-960.webp (960×540)、-hero-1600.webp (1600×900)、-ogp.webp (1200×630)。同梱原本から派生。本文srcsetとsizes、width/height、aspect-ratio、eager、fetchpriority=high。OGP専用派生画像、冗長preloadなし。altは正本どおり。
- 公開一覧・sitemap・既存ページへの新記事導線は変更しない。下書き状態としてSEO管理表を追加。
- 原稿の内容を保持。明示的な既存制度と公表の区別、参考資料の母数、質問メモ記入例、個別判断の注意事項を補足。架空監修なし。
- 既存のクリック計測テストに従いGA4タグは既存ページと同一方式。ローカルブラウザ検証時は外部通信を遮断し、実計測は送信しない。
- コミット・push・PR・merge・公開・デプロイ禁止。承認待ち。

## 検証結果
- `node tools/check-site.js`: ALL CHECKS PASSED（HTML 77、内部リンク2681）。
- `node tools/check-click-tracking.js`: PASSED（公開HTML 73、アフィリエイト38、CTA13、商品12）。
- `python3 tools/agent-harness/test_runner.py`: 4件 OK。
- 共通ハーネス：3チェック成功、全体 blocked（未コミット状態を意図的に維持、dirty_before/after=true）。release_ready=false。コミット禁止に従う。
- 補助静的確認：画像寸法・原本ハッシュ、alt、srcset/sizes、eager/priority、余計なpreloadなし、Article/BreadcrumbList/FAQPage、日付・公開状態、一覧・sitemap不変、5項目・FAQ3件、出典・関連リンク確認。画像原本、本文用とOGPの顔・手・余白を目視比較し、必要部分が残ることを確認。
- Chromium実行本体がないためPC/320・375・390pxモバイルの実描画と印刷表示、CLS/LCP計測・画像要求の重複実測は未実施。別クラウドブラウザはローカルURLへの接続拒否。公開前に実ブラウザで再確認。
- 静的HTML構成のためpackage.json・lockfile・専用ビルド・lint・型チェックなし。Search Console実測なし。
