# 公開承認反映・検証記録（2026-12-12 JST）

ユーザーが今回の記事の公開・デプロイ・コミット・プッシュ・PR作成・マージを明示承認。下書き作成時の禁止は今回の承認で解除。以前のimplementation-review.md/static-verification.json/harness-report.json等は下書き時点の履歴で、公開作業の判定には使わない。

- 正式URL：`https://shukatsu-guide.jp/column/parent-contract-contact-support-checklist/`
- 記事：`column/parent-contract-contact-support-checklist/index.html`
- 公開日・初回更新日：2026-12-12（Asia/Tokyo）。下書き日/東京都公表日の転用ではなく、今回の公開操作に合わせて設定。
- noindex解除、Articleの日付・canonical/OGP URL・パンくず/FAQ整合を確認。トップ新着最新3本・全記事一覧・親の終活ハブ・sitemap/lastmod・content-inventory/keyword-map/internal-link-mapを同期。
- 本文は指定原稿、元PNGとWebP/OGPは指定生成画像を維持。専門家監修未実施・本人の希望/同意・相談と代理解約の区別・個別判断と結果非保証を維持。法務/医療/税務/人物表現の確認事項はsource-review.mdに保持。
- 出典[1]〜[3]は公開前に公式HTMLを再取得し、使用事項を照合する。
- `node tools/check-site.js` 成功：HTML72・内部リンク2469。`node tools/check-click-tracking.js` 成功。`git diff --check` 成功。コミット後の共通ハーネスで対象SHAとクリーンな状態を再検証する。
- package.json・lockfile・専用build/lint/typecheck設定はなく、既存検証を使用。
- モバイル320/375/390px実描画・CLS実測は未実施。ローカルChromium実行本体なし、公式配布ダウンロードHTTP403、クラウドブラウザからlocalhost接続不可。実測成功と扱わない。公開後のページ/画像HTTP応答と可能な範囲の描画を確認する。
- PR/CI/マージ・GitHub Pages反映と公開後検証は実行後にこのチャットで報告。未実行を完了と記載しない。
