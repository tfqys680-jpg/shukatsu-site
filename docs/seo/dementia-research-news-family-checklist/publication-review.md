# 公開承認と検証

2026-12-01ユーザーが公開・デプロイ・コミット・プッシュ・PR作成・マージを明示承認。下書きを正式URLへ移し、公開日とdateModifiedを2026-12-01に設定。noindex解除・sitemap登録・トップ新着3本/全記事・親の終活ハブ導線・各台帳を同期。

既存本文・FAQ・出典・PNG/WebP・CLS対策を維持。本文から公開前作業の説明のみ除去。原稿・実装時記録は過去の下書き記録として保持。医学/法務の専門家レビュー、全文確認、iPhone実機とSNS配信は未実施であり、公開承認とは別。

検証コマンド：node tools/check-site.js、node tools/check-click-tracking.js、git diff --check、コミット後 python3 tools/agent-harness/run.py（出力先はcheckout外）。コミット済みSHAの結果とCIはPRへ記録し、マージ後GitHub Pages配信と本番HTML/画像を照合する。
