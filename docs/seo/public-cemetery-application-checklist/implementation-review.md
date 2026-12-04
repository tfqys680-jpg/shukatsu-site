# 公営墓地申込み記事・実装確認報告

原稿・公式資料確認日：2026-12-04（日本時間）。未公開・確認待ち。

## 作業範囲と状態

- 対象リポジトリ：tfqys680-jpg/shukatsu-site。最新mainを新規checkout、開始時のgit statusはclean。基点HEAD：4629b7d47d8f53a7ca0a4448f3ec70e2c9659d8f（2026-12-01）。過去の別checkout・未コミット差分には手を加えていない。
- AGENTS.md→CLAUDE.md→README、ハーネス案内・設定、SEO戦略・定期運用仕様、source-policy、draftテンプレート、既存記事、共通CSS/JS、sitemap、SEO台帳を確認。package.json・ロックファイルは存在せず、手書き静的HTML。専用build/lint/型チェックなし。画像自動変換スクリプトはなく、既存記事の記録に合わせPillow/WebP方式を踏襲。
- GitHub接続検索 `repo:tfqys680-jpg/shukatsu-site is:open` はissues空配列。同目的の未完了PRは見つからなかった。
- 記事：`drafts/public-cemetery-application-checklist/index.html`。
- 将来の正式URL案：`/column/public-cemetery-application-checklist/`。canonical・OG URL・Article mainEntityOfPage・BreadcrumbListは既存draft方式でこのURLを指す。正式URLのファイルは未作成。
- noindex/nofollow、sitemap非掲載。公開日・最終公開更新日は未定、ArticleのdatePublished/dateModifiedは未設定。2026-12-04は原稿内容更新・確認日としてのみ表示。
- 本番sitemap、トップ、既存記事、共通CSS/JSはバイト一致で変更なし。公開ページから下書きへの導線なし。SEO台帳は正式URL案を「下書き」として登録、公開日・最終実質更新日欄は空欄。
- 公開・デプロイ・コミット・プッシュ・PR作成・マージは一切未実施。コミット禁止を優先し、ローカル差分のまま確認待ちで停止。

## 重複判定

`content-inventory.csv`・`keyword-map.csv`・記事本文を比較。

| 既存ページ | 主な検索意図 | 今回との関係 |
|---|---|---|
| `/articles/article14.html` | お墓の選択肢・承継・墓じまい・秋彼岸の家族会話 | 管理の話は共通だが、公営墓地の応募資格・受付区分は主題でない |
| `/column/pre-need-grave-guide/` | 生前墓の選択・形式別費用・税務・契約前チェック | 費用・管理・解約は一部重複。今回は公営墓地の行政募集への申込資格・残区画・要項確認が中心 |

強い検索意図の重複とは判断せず、新規draftとして実装。税務・葬送全般を広げず、既存2記事へ内部リンク。大規模統合・削除なし。

## 原稿と公式資料の照合

- 添付 `article-draft.txt` と `image-details.txt` はそのまま同名SEO資料フォルダーに保全。news-brief.txtと原稿末尾の実装プロンプトを記事本文に混ぜていない。
- SEOタイトル・description・導入・5組のH2/H3・本文・チェックリスト5項目・FAQ3・CTA・出典・公開前の人の確認事項を保持。FAQは既存方針に合わせFAQPageを1件、可視FAQと一致する形で出力。Article/BreadcrumbListも各1件。
- 時限表現の変更：原稿「今回の優先受付は12月4日まで、一般受付は12月7～11日です」を「2026年12月募集要項に記載された期間」に改め、年付き日付と「現在も受付中という案内ではない」を併記。冒頭にも確認日と現時点の受付を保証しない旨を表示。一般受付を現在受付中と書かない。募集終了後にそのまま現行募集として紹介しない。
- 確認資料[1] 米子市「市営墓地の使用者を募集します（令和8年12月）」 https://www.city.yonago.lg.jp/49590.htm ：掲載日2026-11-27、優先11/30〜12/4・一般12/7〜11、住所・本籍等の資格、一般は優先受付後の希望者なし区画、使用料と年額管理料、墓地別の市外割増、返還時の条件を本文で確認。
- 確認資料[2] 「米子市営墓地使用者募集要項（12月募集）」 https://www.city.yonago.lg.jp/secure/63224/boshuuyoukou_R8.12.pdf ：全3頁の抽出本文を確認。優先者の証明・審査、現地確認、設備の有無、除草等の使用者管理、死亡等の承継、改葬の個別窓口を照合。返還の還付は原則なし・許可から3年以内は使用料の半額という限定。本文は原稿の控えめな説明を維持し、全国共通化しない。
- 「編集上の提案」を各節に明示。FAQ3は編集提案。家族の役割や税務効果を制度の保証として扱わない。受付時刻・電話番号は転記せず公式URLへ誘導。窓口と要項で申請場所の表現が異なるため、受付場所を独自に統一せず最新公式案内で直接確認する。
- 内部リンクは実在する生前墓記事・article14・article02、出典リンクは上記2件。ローカルアンカー・リンクは既存チェック通過。架空の監修・サービス・実績・フォームなし。

## 画像

- 原PNGを添付とバイト一致で保持。指定altを本文・OG/Twitter画像へ設定。人物は架空のAI生成イメージ、実在利用者事例ではないと本文に明記。
- 原本とOGPを目視確認。読める文字・ロゴ・個人情報は見当たらず、明らかな余剰指などは確認範囲では見られない。細部の手指・実在人物との類似・利用先規約について最終的な人の確認は残る。
- 既存方式どおりPillowでWebP（quality82/method6）。本文は原比率で640/960/1672のsrcset、sizesは760px以下calc(100vw - 36px)、それ以上724px。共通article-containerの幅・余白に合わせた。
- width1672/height941、width:100%/height:autoで画像領域を確保。ファーストビューのLCP候補としてeager/high/async。lazyは使っていない。
- OGP1200×630は全画面を収めるcontain方式で左右に背景色の余白。顔・手の追加切り抜きなし。本文派生も切り抜きなし。SNS側の追加トリミングは未検証。

| ファイル | 実寸 | bytes |
|---|---|---:|
| `public/images/shukatsu/public-cemetery-application-hero-1672.webp` | 1672×941 | 108,266 |
| `public/images/shukatsu/public-cemetery-application-hero-640.webp` | 640×360 | 25,670 |
| `public/images/shukatsu/public-cemetery-application-hero-960.webp` | 960×540 | 47,148 |
| `public/images/shukatsu/public-cemetery-application-hero.png` | 1672×941 | 2,148,818 |
| `public/images/shukatsu/public-cemetery-application-ogp.webp` | 1200×630 | 60,726 |

## 検証結果と未実施

| 検証 | 結果 |
|---|---|
| `node tools/check-site.js` | 成功：HTML69・内部リンク2345。タグ・アンカー・JSON-LD・可視FAQ/パンくずとの一致・title/H1・sitemap/draft状態・台帳整合 |
| `node tools/check-click-tracking.js` | 成功：public HTML65・affiliate38・CTA13・products12。既存計測規約を保持 |
| `python3 tools/agent-harness/run.py --output .../cemetery-verification/harness` | harness-regression/site/click-trackingは3件ともpassed。総合blocked、release_ready=false。ユーザーのコミット禁止によりdirtyな作業ツリーのため。コミット済み成果の最終合格とは扱わない |
| 個別の静的検査 | 原稿段落保持、H2/H3各5、FAQ3、画像のバイト一致・実寸、構造化データの単一出力、日付未設定、正式ページ未作成、受付時刻/電話/フォームなし、sitemap等既存公開ファイル無変更を確認 |
| `git diff --check` | 成功 |
| build/lint/型チェック | 専用スクリプト・package.json・ロックファイルなし。上記の既存検査で確認 |
| 320/375/390px・PC実描画、メニュー/FAQ操作、CLS実測 | 未実施。Playwrightで起動した `/usr/bin/chromium` は実体 `/usr/lib/chromium/chromium` が存在せず失敗。代替クラウドブラウザーはローカルfile URLがポリシー対象外で開けず。回避して公開する等はしていない。CSS/実寸による静的確認だけで表示合格・CLS=0とはしない |
| iPhone Safari実機・低速回線/CPU・SNSカード実配信 | 未実施 |

harness-report.json / harness-summary.mdは実行記録の写し。実行対象HEADは基点SHAであり、追加記事をコミット済みと主張しない。

## 人の確認点・未解決事項

- 法務：自治体ごとの使用許可・承継・返還・改葬、土地所有や遺産相続との違い。個別の適用・還付・家族の義務は管理者・専門家へ確認。法律専門家によるレビュー未実施。
- 医療：健康状態から参拝・移動の可否を断定せず、必要な配慮を本人と相談。医療職レビュー未実施。
- 税務：非課税・控除・節税の説明は追加していない。追記する場合のみ税務署・税理士へ確認。税務レビュー未実施。
- 編集：公開時点で公式募集の受付期間・残区画・申請場所・リンクを再確認。募集終了後は過去の例に整理する。原稿確認日を公開日へ流用せず、実公開日と実更新日を確定する。公開前チェック欄の各項目を人が確認する。
- 画像：手指などの細部、人物表現、利用先規約・第三者権利・実在人物との類似は運営者の最終確認。架空生成イメージの注記を維持。
- 表示：320/375/390px・PCの実描画、横はみ出し、顔や手の見え方、srcset選択、メニュー・FAQ、画像読込前後のCLSをブラウザーで確認する必要がある。
- 今回はユーザーが公開操作を明示禁止した確認用実装。全チェック成功や専門家レビューの有無から公開承認を推定しない。

## 変更ファイル一覧

- `docs/seo/content-inventory.csv`
- `docs/seo/keyword-map.csv`
- `docs/seo/public-cemetery-application-checklist/article-draft.txt`
- `docs/seo/public-cemetery-application-checklist/harness-report.json`
- `docs/seo/public-cemetery-application-checklist/harness-summary.md`
- `docs/seo/public-cemetery-application-checklist/image-details.txt`
- `docs/seo/public-cemetery-application-checklist/implementation-review.md`
- `docs/seo/run-log.md`
- `docs/seo/source-policy.md`
- `docs/seo/ymyl-review-queue.md`
- `drafts/public-cemetery-application-checklist/index.html`
- `public/images/shukatsu/public-cemetery-application-hero-1672.webp`
- `public/images/shukatsu/public-cemetery-application-hero-640.webp`
- `public/images/shukatsu/public-cemetery-application-hero-960.webp`
- `public/images/shukatsu/public-cemetery-application-hero.png`
- `public/images/shukatsu/public-cemetery-application-ogp.webp`
