# 公開準備・検証記録（2026年11月30日）

ユーザーの公開指示に基づき、下書きを正式URL `/column/care-insurance-premium-notice-checklist/` に移動。公開日・実質更新日を2026-11-30に設定。noindex解除、Articleの日付を設定、sitemap・トップの新着3件/全記事・親の終活ハブ・管理台帳・内部リンクマップを同期。

`implementation-review.md`と既存のstatic-verification/harness証跡は、下書き実装時点の履歴として保持。そこにある禁止・未公開・blockedは下書き段階の記録であり、今回の状態とは区別する。

一次資料の確認と本文の区別・地域限定・注意事項・専門家レビュー未実施を維持。PNG原本・WebP・OGPを維持。未確認は個別の所得/住民税課税判定、減免/猶予/代理相談の地域条件、専門家レビュー、SNS上でのOGPカード表示、スマホのブラウザー描画・文字あふれ・実測CLS。前回、ブラウザー本体不在・追加取得HTTP403で描画確認できず、今回も実画面合格とは扱わない。

検証：`node tools/check-site.js`、`node tools/check-click-tracking.js`、`git diff --check`を実行。コミット後の共通ハーネス証跡はリポジトリ外の `/workspace/scratch/7c0ebe842623/care-premium-publication-harness/` に保存し、PRに実結果を記録する。独立したbuild/lint/型チェック設定は存在しない。
