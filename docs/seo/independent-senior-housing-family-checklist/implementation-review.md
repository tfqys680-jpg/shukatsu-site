# ローカル実装記録（2027-01-02）

- manifestの全6ファイルのサイズ・SHA-256、タイトル、スラッグ、画像寸法1672×941が一致。
- 下書き：`drafts/independent-senior-housing-family-checklist/index.html`。noindex,nofollow。予定canonicalは /column/。datePublished・dateModifiedは未設定。
- 画像：`public/images/shukatsu/` に原本PNGと派生WebP（640×360、960×540、1600×900、OGP 1200×630）。直近記事の配置方式を優先。
- 公開：承認後に `column/independent-senior-housing-family-checklist/` へ移動し、index, follow、公開日・更新日2027-01-02を設定。
- 検索意図：サ高住の記事は公開情報の読み方と見学質問、老人ホームの退去記事は退去・入院時の条件、登録制の記事は制度変更が主題。本記事は自立段階での住宅種別を横断した比較とし、詳細は各記事へ案内する。費用・住み続ける条件・契約は一部重なる。統合・削除は行わない。

## 検証
- `node tools/check-site.js`、`node tools/check-click-tracking.js`、`python3 tools/agent-harness/test_runner.py`：成功。
- Chromium実描画（幅1280・390・375・320px）：横はみ出しなし、CLS 0、srcsetの選択、ページ内リンク、JSON-LDとFAQ本文の一致を確認。外部通信は遮断。
- 共通ハーネスは公開PRのCIで実行する。iPhone等の実機とLCP時間は未計測。
- package.json・ロックファイル・専用build/lint/型チェックはない。
