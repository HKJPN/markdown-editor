# MD//WORKS 設計判断記録

日本語初版　2026年12月17日作成・同日補足更新

## 1. 文書の目的と利用方法

変更を提案する人が、過去にどんな不都合を解決し、どの制約を受け入れたかを調べるための記録である。[開発哲学](DEVELOPMENT_PHILOSOPHY.md)の第4章を共通の判断基準とし、版ごとの変更は[変更履歴](CHANGELOG.md)で追う。

まず第3章の一覧から近い判断を開き、背景と再検討条件を読む。次に、当時の制約が今も残っているかを根拠資料と現行実装で確かめる。例えば画像付きのViewerを変えるなら、次の三点を別々に検討する。

- [DD-010](#dd-010-閲覧用と再編集用の配布形式を分ける) で受け手が必要とする形式を確かめる。
- [DD-011](#dd-011-操作の抑制と閲覧前の保護を分ける) で閲覧時と原文復元時の保護を区別する。
- [DD-012](#dd-012-配布時に限ってローカル画像を埋め込む) で画像の欠落や容量の増加、原文を再編集するときの条件を確認する。

### 初版の調査範囲

作業版の `index.html` は内部表記がv1.6.9で、[公開コミット 0e0746d1 の本体](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/index.html)とGitのファイル識別値が一致した。手元のREADMEはv1.6.5表記で、マニュアルや変更履歴にも公開版との差がある。版が異なる資料は、その時点の設計や説明を確認するために用いた。

公開リポジトリのコミット、Issue、Pull Request（PR）と、作業版のコード、文書、試験記録を照合した。公開版と所在が異なる可能性のある試験や検討資料は、作業版での相対パスを示す。開発者が[開発哲学](DEVELOPMENT_PHILOSOPHY.md)にまとめた過去の議論は背景として扱い、非公開の会話を一次資料として引用していない。

### 開発経緯の出典

2026年12月17日の補足更新では、開発者が過去の開発議論を検索・整理して提供した要約を用いた。以下で「開発者補足」と記す情報は、この要約に基づく。非公開の会話原文を直接照合したものではない。本文中の議論・試算・実機確認の日付は各出来事の日を示す。判断日を表すDate欄は、判断日を特定できる場合に限る。

### 検証結果の読み方

各記録の検証欄で「今回」と記した試験は初版作成時のものを指す。補足更新ではアプリの試験を再実行していない。開発者から報告された実機確認は、確認した日付と対象を区別して記す。

- **今回の試験**　作業版のNode.js v24.24.0で `tests/*.test.cjs` の8ファイルを単一プロセスで実行した。155件中147件成功、1件失敗、7件スキップ。失敗したヘルプ定義の検査は[DD-021](#dd-021-プレビュー切替を編集欄の専用操作にする)に記す。スキップは比較元のHTMLや別途取得する依存資産を要する試験である。
- **追加確認**　現行コードから対象の関数を取り出し、ヘルプ、画像パス、無害化処理の欠落、Escの分岐をメモリ上で確認した。元のテストの成否には加えていない。
- **過去の報告・静的確認**　検証報告書やPRに記載された結果は当時の条件に限る。コードや文書の照合だけで実機の動作を確認済みとは扱わない。今回、実機やブラウザによる再試験は行っていない。

## 2. 設計判断の記録・更新ルール

### 何を記録するか

文書の持ち運び方、保護範囲、操作習慣、外部依存、復旧、公開判断など、将来も理由を参照したい変更を記録する。通常の不具合修正や軽微な表示調整は変更履歴に残す。同じ問題が別の機能にも及ぶ場合は、再利用できる判断を抽出する。

| Status | 意味 |
| --- | --- |
| 採用済み | 記載した対象・版で採用を確認した。将来の版に対する恒久的な承認を意味しない。 |
| 提案中 | 具体案があり、採否は未確定。 |
| 保留 | 判断材料や再検討条件が整うまで着手を留保した。 |
| 見送り | 比較の結果、当該案を採用しないと決めた。 |
| 置換済み | 後続の判断に引き継がれた。旧記録と置換先を残す。 |

| Evidence | 判断理由の根拠 |
| --- | --- |
| 明示的な記録あり | 目的や理由が文書、変更説明、Issue、PR、検証記録のいずれかに明記されている。 |
| 実装・履歴からの推定 | 挙動は確認できるが、なぜその案を選んだかの全部または一部は解釈を含む。 |
| 開発者確認待ち | 正式な意図や承認を裏付ける資料が足りない。確認先を第5章に残す。 |

Statusは採否、Evidenceは主たる判断理由の裏付けを表す。比較のために挙げた案は、過去の検討を確認できた案と区別する。影響の評価、未実施の検証方法、再検討条件には初版作成時の提案を含む。判断日を確認できた場合だけDateを記載する。Related Versionには関連版や確認版を示し、リリース日やコミット日で判断日を補わない。

### 変更をどう残すか

1. 新しい重要判断には未使用の連番を振る。IDは改番・再利用しない。提案の採否が決まったときは、同じIDに決定と根拠を追記する。
2. 既存の判断を変更するときは、新しいIDを付ける。旧記録を「置換済み」とし、旧記録に置換先、新記録に置換元を記す。当時の理由と検証結果は残す。
3. 誤記や根拠の補足は同じ記録で直せる。推定が確認できた場合は、根拠と更新内容を追記し、Evidenceと一覧を合わせる。
4. 変更が原則そのものに及ぶ場合は開発哲学との整合を検討する。承認前の例外や疑問点は第5章に残す。見出しを直した場合は一覧と本文のリンクを再確認する。

## 3. 設計判断の一覧

初版は10分類・28件。採用済み26件、保留1件、提案中1件。判断理由は明示的な記録あり21件、推定6件、開発者確認待ち1件。

| ID | 名称 | 分類 | Status | Evidence |
| --- | --- | --- | --- | --- |
| [DD-001](#dd-001-執筆と受け渡しに製品の範囲を絞る) | 執筆と受け渡しに製品の範囲を絞る | 製品方針 | 採用済み | 明示的な記録あり |
| [DD-002](#dd-002-表示された文字列の検索を保留する) | 表示された文字列の検索を保留する | 製品方針 | 保留 | 明示的な記録あり |
| [DD-003](#dd-003-単一htmlで基本編集を完結させる) | 単一HTMLで基本編集を完結させる | アーキテクチャ | 採用済み | 明示的な記録あり |
| [DD-004](#dd-004-表示の修正を原文に書き戻さない) | 表示の修正を原文に書き戻さない | アーキテクチャ | 採用済み | 明示的な記録あり |
| [DD-005](#dd-005-基本描画を同梱し拡張機能の依存を分ける) | 基本描画を同梱し拡張機能の依存を分ける | アーキテクチャ | 採用済み | 明示的な記録あり |
| [DD-006](#dd-006-配布物の版と整合性を照合する) | 配布物の版と整合性を照合する | セキュリティ | 採用済み | 明示的な記録あり |
| [DD-007](#dd-007-安全に表示できる原文だけを代替表示する) | 安全に表示できる原文だけを代替表示する | セキュリティ | 採用済み | 実装・履歴からの推定 |
| [DD-008](#dd-008-文書処理と外部通信の境界を明示する) | 文書処理と外部通信の境界を明示する | プライバシー | 採用済み | 明示的な記録あり |
| [DD-009](#dd-009-下書きの保護とファイルの保護を分ける) | 下書きの保護とファイルの保護を分ける | プライバシー | 採用済み | 明示的な記録あり |
| [DD-010](#dd-010-閲覧用と再編集用の配布形式を分ける) | 閲覧用と再編集用の配布形式を分ける | 可搬性 | 採用済み | 明示的な記録あり |
| [DD-011](#dd-011-操作の抑制と閲覧前の保護を分ける) | 操作の抑制と閲覧前の保護を分ける | セキュリティ | 採用済み | 明示的な記録あり |
| [DD-012](#dd-012-配布時に限ってローカル画像を埋め込む) | 配布時に限ってローカル画像を埋め込む | 可搬性 | 採用済み | 明示的な記録あり |
| [DD-013](#dd-013-リッチコピーで目次と見出しの対応を保つ) | リッチコピーで目次と見出しの対応を保つ | 可搬性 | 採用済み | 明示的な記録あり |
| [DD-014](#dd-014-タブ間で下書きと作業履歴を分離する) | タブ間で下書きと作業履歴を分離する | 保存と復旧 | 採用済み | 明示的な記録あり |
| [DD-015](#dd-015-保存先を文書の切替時に切り離す) | 保存先を文書の切替時に切り離す | 保存と復旧 | 採用済み | 明示的な記録あり |
| [DD-016](#dd-016-保存経路を端末の能力に合わせる) | 保存経路を端末の能力に合わせる | 保存と復旧 | 採用済み | 実装・履歴からの推定 |
| [DD-017](#dd-017-改行形式を文書単位で引き継ぐ) | 改行形式を文書単位で引き継ぐ | 保存と復旧 | 採用済み | 実装・履歴からの推定 |
| [DD-018](#dd-018-既定値の変更と保存済み設定を区別する) | 既定値の変更と保存済み設定を区別する | UI/UX | 採用済み | 実装・履歴からの推定 |
| [DD-019](#dd-019-escで一度に一つの操作を閉じる) | Escで一度に一つの操作を閉じる | UI/UX | 採用済み | 実装・履歴からの推定 |
| [DD-020](#dd-020-通常編集のundoを守り例外は事前に知らせる) | 通常編集のUndoを守り例外は事前に知らせる | UI/UX | 採用済み | 明示的な記録あり |
| [DD-021](#dd-021-プレビュー切替を編集欄の専用操作にする) | プレビュー切替を編集欄の専用操作にする | UI/UX | 採用済み | 実装・履歴からの推定 |
| [DD-022](#dd-022-執筆に使うaiを利用者が選べるようにする) | 執筆に使うAIを利用者が選べるようにする | AIとの協働 | 採用済み | 明示的な記録あり |
| [DD-023](#dd-023-会話の受け渡しにmarkdownとプロンプトを使う) | 会話の受け渡しにMarkdownとプロンプトを使う | AIとの協働 | 採用済み | 明示的な記録あり |
| [DD-024](#dd-024-推敲を振り返るログを本文とundoから分離する) | 推敲を振り返るログを本文とUndoから分離する | 執筆過程 | 採用済み | 明示的な記録あり |
| [DD-025](#dd-025-執筆記録の検証と本文の再利用を分ける) | 執筆記録の検証と本文の再利用を分ける | 執筆過程 | 採用済み | 明示的な記録あり |
| [DD-026](#dd-026-日英とipadの案内を使い分ける) | 日英とiPadの案内を使い分ける | 品質保証 | 採用済み | 明示的な記録あり |
| [DD-027](#dd-027-自動試験と実機での公開判断を分ける) | 自動試験と実機での公開判断を分ける | 品質保証 | 採用済み | 明示的な記録あり |
| [DD-028](#dd-028-aiを開発に活用し重要な判断は人間が担う) | AIを開発に活用し重要な判断は人間が担う | AIとの協働 | 提案中 | 開発者確認待ち |

## 4. 個別の設計判断

### DD-001 執筆と受け渡しに製品の範囲を絞る

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.5のREADMEで確認
- Category　製品方針

#### Context（背景）

報告書の下書きを始める人と、完成した資料を読む人が、同じサービスや拡張機能を使えるとは限らない。

#### Decision（採用した設計）

日常の執筆、保護、復元、持ち運びを優先する。IDE、プラグイン基盤、ナレッジグラフ、クラウド共同編集、高度な組版を主要目的に含めない。

#### Alternatives（代替案）

比較可能な代替案は、共同編集や出版工程まで本体で引き受ける構成、拡張機能を前提にした構成である。

#### Rationale（判断理由）

日英のREADMEは、文章に集中でき、後で移動・再編集・保護しやすいことを製品の目的に挙げている。

#### Consequences and Trade-offs（影響と代償）

編集を始める準備は少なくて済む。専門的な後工程には別のツールと互換性のある受け渡し方法が要る。

#### Validation（検証）

資料確認で日英の対象用途と対象外の用途が一致した。利用者層ごとの需要や性能差は測定していない。

#### Related Principles（関連する開発原則）

User Ownership、Open Standards、Simplicity & Performance

#### Reconsideration Criteria（再検討条件）

標準的なファイルの受け渡しでは日常の執筆が繰り返し中断され、説明の改善や外部連携でも解決できないとき。

#### References（根拠資料）

[README 日本語](README-ja.md)・[英語](README.md)、[開発哲学](DEVELOPMENT_PHILOSOPHY.md)

### DD-002 表示された文字列の検索を保留する

- Status　保留
- Evidence　明示的な記録あり
- Date　2026-10-08
- Related Version　版指定なし。保留時の記録
- Category　製品方針

#### Context（背景）

原文の `H~2~O` はプレビューで下付き文字を使って読めるが、原文検索では `H2O` と一致しない。閲覧中に見える語を探す用途と、編集位置を探す用途が異なる。

#### Decision（採用した設計）

原文検索と置換の意味を維持し、表示テキストの検索は保留する。公開予定や実装時期は定めない。

#### Alternatives（代替案）

記録にある案は、原文検索からプレビューの対応位置へ移る方法と、表示文字列を閲覧専用で検索する方法である。

#### Rationale（判断理由）

検討メモは、原文との位置対応、強調表示、文字列の区切り、数式、長文での応答性が未整理であることを保留の理由に挙げた。

#### Consequences and Trade-offs（影響と代償）

置換対象は明確に保てる。書式をまたぐ語を表示どおりに見つけたい場合は、原文の記法を意識する必要がある。

#### Validation（検証）

静的確認で `performSearch()` の検索対象は編集欄の原文。表示検索を望む利用者の要件や試作の性能は未確認。

#### Related Principles（関連する開発原則）

Open Standards、Simplicity & Performance、Backward Compatibility

#### Reconsideration Criteria（再検討条件）

具体的な閲覧事例を確認でき、表示と原文の対応が取れない箇所の扱いを長文の試作で評価できるとき。

#### References（根拠資料）

[index.html](index.html) `performSearch`、作業版の `docs/future-preview-search-ja.md`

### DD-003 単一HTMLで基本編集を完結させる

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.2、v1.6.6、v1.6.9で確認
- Category　アーキテクチャ

#### Context（背景）

インストールやクラウド利用に制約のある環境でも、手元の原稿を開いて書き続けたい。

**開発者補足**　2026年5月19日には、新しい端末でも検索から使い始められる個人用の執筆環境として評価された。6月10日には、当初想定した小さなWebアプリから機能が増え、複雑さを考慮して慎重に開発する必要があるとの認識が示された。

#### Decision（採用した設計）

基本編集に専用バックエンド、利用登録、クラウド保存を要求しない。ローカルのHTMLで使える構成を保ち、Web配布やPWAのファイル関連付けは利用経路として加える。

**開発者補足**　2026年6月26日にPWA版と単一HTML版を並行して開発する方針が示された。6月29日には開発者が単一HTMLのコンセプトを維持すると明言し、表示用アイコンは任意の外部アセットとして扱うことを許容した。

#### Alternatives（代替案）

比較可能な代替案は、サーバー上の編集セッションを必要とする構成や、インストール専用の配布である。

#### Rationale（判断理由）

単一HTMLを重視する目的は、利用者が特別な環境を構築せずに原稿と編集環境を持ち運び、端末が変わっても使い続けられることにある。表示用アイコンを取得できなくても、基本編集は続けられる。外部資源を取得できないときにどの機能が残るかは、[DD-005](#dd-005-基本描画を同梱し拡張機能の依存を分ける)で扱う。

#### Consequences and Trade-offs（影響と代償）

配信元に再接続できなくても手元の本体を使える。Web版の初回起動、PWAの起動、外部資源を要する機能まで一律にオフライン対応とはいえない。

#### Validation（検証）

静的確認でマニフェストの読み込みには配信条件がある。PR #53もWeb、PWA、ローカルHTMLの区別を明記。各OSでの初回起動は今回未試験。

#### Related Principles（関連する開発原則）

User Ownership、Standalone First、Local First、Platform Independence

#### Reconsideration Criteria（再検討条件）

配布方式の変更やビルド工程の導入を検討するとき。配布物単体で入力・保存できるか、第三者が内容を検証できるかを先に試す。将来のビルド工程の導入は未承認である。

#### References（根拠資料）

[セキュリティポリシー](SECURITY.md)、[README 日本語](README-ja.md)・[英語](README.md)、[manifest.json](manifest.json)、[PR #53](https://github.com/HKJPN/markdown-editor/pull/53)、[開発者補足](#開発経緯の出典)（2026年5月19日、6月10日・26日・29日の開発議論）

### DD-004 表示の修正を原文に書き戻さない

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9で現行処理を確認
- Category　アーキテクチャ

#### Context（背景）

Issue #52ではVHDLの `<=` がフォントの合字で `≤` に見え、コードの文法を確認しづらいという報告があった。

#### Decision（採用した設計）

編集欄の文字列を基準にする。対象のコードブロックには表示側で合字を無効にするCSSを適用し、原文や構文解析には手を加えない。

#### Alternatives（代替案）

記録上、PR #54は文字列の置換やパーサー変更を対象外とした。比較可能な別案には画面全体の合字無効化がある。

#### Rationale（判断理由）

問題は保存された文字列ではなく字形にあった。コードを読む場面だけに変更範囲を絞れば、入力・コピー・保存される2文字を保てる。

#### Consequences and Trade-offs（影響と代償）

本文の意味と見た目を分けて改善できる。編集欄や別の出力経路で同じ字体になる保証はない。

#### Validation（検証）

PR #54は当時のプレビュー、印刷用HTML、HTML出力のCSSを静的に確認。今回も該当規則を確認したが、すべてのViewerでの見え方や実印刷は未確認。

#### Related Principles（関連する開発原則）

Open Standards、Backward Compatibility、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

新しい描画先を増やすときや、表示のための処理がコピー・保存した文字列まで変えてしまうとき。

#### References（根拠資料）

[Issue #52 と回答](https://github.com/HKJPN/markdown-editor/issues/52#issuecomment-5901883753)、[PR #54](https://github.com/HKJPN/markdown-editor/pull/54)、[index.html](index.html) `renderPreview`・`exportHtml`

### DD-005 基本描画を同梱し拡張機能の依存を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.2、v1.6.4、v1.6.7
- Category　アーキテクチャ

#### Context（背景）

キャッシュのない端末で通信が遮断されると、外部のMarkdown解析や無害化処理を取得できず、通常のプレビューまで使えなくなる。

**開発者補足**　2026年7月30日の議論では、数式対応を第1段階のPreview、第2段階のViewer、第3段階のStandalone Appとオフライン対応に分けて進める方針が示された。

#### Decision（採用した設計）

本体のMarkedとDOMPurifyを同梱する。数式・図・Word変換用の資源には外部取得を使う。Word変換用の隔離フレームには別のDOMPurify参照がある。

#### Alternatives（代替案）

**開発者補足**　2026年7月30日の試算では、当時約393 KiBだった本体にKaTeXを完全に内蔵すると、全体で概算1.0～1.3 MBになると見込まれた。これは当時の見積もりであり、実測値や配布容量の上限を示すものではない。

比較可能な別案には、全資源の同梱と、基本描画も含めた外部配信がある。

#### Rationale（判断理由）

v1.6.2の記録は、初回オフラインでも通常のMarkdownプレビューを使えるようにする目的を明記している。数式は描画できなくても原文を表示できるため、基本描画とは取得失敗時の影響が異なる。KaTeXの試算だけで外部取得が決まったか、当時どの容量を許容したかは未確認。

#### Consequences and Trade-offs（影響と代償）

基本描画は外部配信の障害から切り離せる。同梱版の更新と外部参照の点検が両方必要になり、古い書き出し済みHTMLは自動更新されない。

#### Validation（検証）

過去の依存更新報告ではCDN障害時も安全なMarkdown表示が継続した。現行版の初回オフライン起動は今回再試験していない。

#### Related Principles（関連する開発原則）

Standalone First、Local First、Simplicity & Performance

#### Reconsideration Criteria（再検討条件）

基本操作が外部配信に依存する変更、外部資源の廃止、同梱容量や更新頻度の大幅な変化があるとき。同梱と外部取得を、取得失敗時の基本機能への影響、得られる機能、配布容量、オフラインでの利用範囲、安全性、保守負担の各面から比較する。

#### References（根拠資料）

[コミット e14541cc](https://github.com/HKJPN/markdown-editor/commit/e14541cca1a27a3e909c9eddaef57f58f3615a5e)、[依存台帳 日本語](docs/dependency-inventory-ja.md)・[英語](docs/dependency-inventory.md)、[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)、[開発者補足](#開発経緯の出典)（2026年7月30日の段階案と容量試算）

### DD-006 配布物の版と整合性を照合する

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.5.4、v1.6.7、v1.6.8.2
- Category　セキュリティ

#### Context（背景）

単一HTML内の同梱コードとCDN参照は、パッケージ管理ファイルだけでは追跡しにくい。同じ版番号でも配信経路によって配布バイトが異なることがある。

#### Decision（採用した設計）

直接依存の版、配布元、ライセンス、ハッシュを台帳化する。対象スクリプト等はSRI、辞書は取得時の整合性検証を使う。正式配布するHTMLにも照合用のSHA-256を示す。

#### Alternatives（代替案）

記録にある具体例では、TurndownのCDN生成版を、同じ版の公式配布物と照合できる形式に切り替えた。

#### Rationale（判断理由）

台帳は、実行する内容が確認した配布物と一致することを検証するためにURLを変更したと説明している。

#### Consequences and Trade-offs（影響と代償）

差し替えを検出できる一方、正規の更新もハッシュの変更が必要になる。フォントや間接依存のすべてに同じ確認が及ぶわけではない。

#### Validation（検証）

今回のNode試験で固定版、URL、整合性設定の一致を確認。配布バイトの再取得・比較はスキップ。過去の報告では不一致時の拒否を確認済み。

#### Related Principles（関連する開発原則）

Privacy by Design、Transparency、検証可能なオープンソース

#### Reconsideration Criteria（再検討条件）

配布先の変更、ライブラリ更新、台帳にない資源の追加時。取得失敗時に検証を迂回する経路が生じた場合も再点検する。

#### References（根拠資料）

[セキュリティポリシー](SECURITY.md)、[依存台帳 日本語](docs/dependency-inventory-ja.md)・[英語](docs/dependency-inventory.md)、[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)、[公開版の変更履歴](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/CHANGELOG.md)、作業版の `tests/dependency-security.test.cjs`

### DD-007 安全に表示できる原文だけを代替表示する

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.6.2、v1.6.4、v1.6.8.2
- Category　セキュリティ

#### Context（背景）

数式や図の描画に失敗する場合と、HTMLを安全に表示する処理自体が使えない場合では、残せる情報が違う。

#### Decision（採用した設計）

KaTeXやMermaidを取得できないときは元の記法を残す。図の処理エラーではソースとエラーを示す。本体のDOMPurifyが欠けたときはプレビューを無効にし、生HTMLを代わりに挿入しない。

#### Alternatives（代替案）

比較可能な代替案は、一か所でも描画に失敗したら表示全体を止める方法、または安全にエスケープした文書全体をプレーンテキストで示す方法である。

#### Rationale（判断理由）

**推定**　個別の装飾だけが失われる場合には本文の可読性を保てる。無害化の前提が崩れた場合には、解釈済みHTMLを表示しないことを優先したと読める。

#### Consequences and Trade-offs（影響と代償）

本文の編集を続けられるが、数式や図が記法のまま出力されることがある。停止と代替表示の両方を保守する必要がある。

#### Validation（検証）

今回の追加確認ではDOMPurifyがない模擬環境で停止警告を確認。過去の報告ではKaTeX取得失敗時の原文保持と復帰を確認。現行版の通信復帰は未試験。

#### Related Principles（関連する開発原則）

Privacy by Design、Transparency、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

描画器や出力先の追加時。安全な代替表示を用意できない場合や、失敗した出力が完成品と誤解される場合。

#### References（根拠資料）

[index.html](index.html) `renderPreview`・`setMermaidError`・`sanitizeMermaidSvg`、[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)、[PR #40](https://github.com/HKJPN/markdown-editor/pull/40)、[コミット f4bf6c44](https://github.com/HKJPN/markdown-editor/commit/f4bf6c44d706db27b46b9c108ba3b526e905db37)

### DD-008 文書処理と外部通信の境界を明示する

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9で確認
- Category　プライバシー

#### Context（背景）

端末で編集していても、更新確認、ライブラリやフォントの取得、外部AI、同期フォルダーが関係する。利用者はどこに何が渡るかを知る必要がある。

#### Decision（採用した設計）

本体は文書、ファイル名、履歴、保存用パスフレーズを提供者へ自動送信しない。更新確認等に本文や作業履歴を付加しない。利用者による外部共有やOSの同期は別に説明する。

#### Alternatives（代替案）

比較可能な代替案は、完全な無通信を前提に全資源を配布する方法や、文書を預かって同期するサービス方式である。

#### Rationale（判断理由）

ポリシーは端末内での処理を基本に据え、セキュリティ文書は不要な通信とサーバー側のリスクを減らす目的を明記する。

#### Consequences and Trade-offs（影響と代償）

アカウント登録は不要。外部資源の接続先には要求URLや接続情報が伝わり得る。「完全ローカル」という表現だけでは範囲が伝わりにくい。

#### Validation（検証）

日英ポリシーと更新確認のリクエスト構成を照合。全経路の通信計測、拡張機能や同期サービスの挙動の検証は行っていない。

#### Related Principles（関連する開発原則）

Local First、Privacy by Design、Transparency

#### Reconsideration Criteria（再検討条件）

新しい配信元、解析、同期、AI連携を加えるとき。送信先、項目、開始条件、拒否した場合の動作を再評価する。

#### References（根拠資料）

[プライバシーポリシー 日本語](docs/privacy-policy-ja.md)・[英語](docs/privacy-policy.md)、[セキュリティポリシー](SECURITY.md)、[index.html](index.html) `fetchLatestRelease`

### DD-009 下書きの保護とファイルの保護を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.5.5、v1.6.9
- Category　プライバシー

#### Context（背景）

復旧用の下書きには機密情報も残り得る。一方、手元の下書きを保護しても、別に保存した原稿の受け渡し条件は変わらない。

#### Decision（採用した設計）

通常の自動暗号化は平文での保存を避ける。Private Storageを選ぶとブラウザ内の下書き・履歴にパスフレーズ保護を加える。配布先の保護は書き出し形式で選ぶ。

#### Alternatives（代替案）

比較可能な代替案は、起動時のパスフレーズを一律に必須にする方式、または復旧用データを保持しない方式である。

#### Rationale（判断理由）

アプリの案内は通常モードの目的を平文保存の回避、Private Storageの目的を追加保護と説明している。マニュアルは保護対象を明確に分けている。

#### Consequences and Trade-offs（影響と代償）

日常の復旧と保護の強さを選べる。パスフレーズ紛失や保存領域消去で復旧できなくなる。通常保存した `.md` にはこの保護は及ばない。

#### Validation（検証）

設定切替の処理と両マニュアルを照合。iPad版にはバックグラウンド移行後の復元失敗の注意がある。今回は鍵の移行や実機復旧を再試験していない。

#### Related Principles（関連する開発原則）

User Ownership、Privacy by Design、Transparency

#### Reconsideration Criteria（再検討条件）

保存先や鍵管理を変更するとき。旧下書き、取消し、パスフレーズ誤入力、保存領域消去を含めて確認する。

#### References（根拠資料）

[コミット 955cc05e](https://github.com/HKJPN/markdown-editor/commit/955cc05e3b3ed2919c7d1ac30631605609b9ce13)、[index.html](index.html) `togglePrivateStorage`・`migrateToMode`、[一般版 日本語](docs/manual-ja.md)・[英語](docs/manual.md)、[iPad版 日本語](docs/ipad-manual-ja.md)・[英語](docs/ipad-manual.md)、[プライバシーポリシー 日本語](docs/privacy-policy-ja.md)・[英語](docs/privacy-policy.md)

### DD-010 閲覧用と再編集用の配布形式を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.5.3、v1.5.7、v1.6.1
- Category　可搬性

#### Context（背景）

読むだけの相手、他のエディタで直す人、同じ編集環境で続きを書く人では、必要なものが違う。

#### Decision（採用した設計）

再利用の基準はMarkdownと関連資料に置く。閲覧にはViewer、編集環境ごと渡すにはStandalone Appを使う。通常のViewerには原文復元を期待しない。

#### Alternatives（代替案）

記録では旧来の通常HTML出力をViewerに統合した。すべての受け手に編集機能入りHTMLを渡す案は比較用である。

#### Rationale（判断理由）

READMEと一般版マニュアルは、閲覧用の配布と、相手がインストールせずに編集を再開する用途を明確に分けている。

#### Consequences and Trade-offs（影響と代償）

用途に応じて渡す情報と機能を減らせる。編集環境を含む古いHTMLは更新されない。長期保存には原文、画像、必要な保護情報の管理が要る。

#### Validation（検証）

過去の依存更新報告にViewer各種とStandalone Appの生成・開封例がある。将来のブラウザでの互換性や全形式の往復を保証しない。

#### Related Principles（関連する開発原則）

User Ownership、Standalone First、Open Standards

#### Reconsideration Criteria（再検討条件）

新形式を加えるとき。既存形式で閲覧・原文復元・編集再開のどれを満たせないのかを先に特定する。

#### References（根拠資料）

[README 日本語](README-ja.md)・[英語](README.md)、[一般版 日本語](docs/manual-ja.md)・[英語](docs/manual.md)、[変更履歴](CHANGELOG.md)、[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)、[index.html](index.html) `exportViewer`・`exportStandalone`

### DD-011 操作の抑制と閲覧前の保護を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.5.7、v1.6.9
- Category　セキュリティ

#### Context（背景）

配布資料のコピーや印刷を抑えたい場合と、受領者がパスワードを入力するまで本文を見せたくない場合がある。

#### Decision（採用した設計）

制限付きViewerはパスワードなしで閲覧でき、復元用パスワードで再編集用Markdownを保護する。パスワード付きViewerは閲覧前に解除を求める。通常Viewerの本文は平文である。

#### Alternatives（代替案）

比較可能な代替案は、全閲覧者への認証を一律に求める方式、または権限サーバーで閲覧を管理する方式である。

#### Rationale（判断理由）

制限付きの復元用パスワードを閲覧用と誤認しないよう、PR #62と書き出し画面の説明は、誰が読めるかと誰が原文を復元できるかを分けている。

#### Consequences and Trade-offs（影響と代償）

開きやすさと保護範囲を選べる。操作抑制を完全なDRMとは扱えず、解除後の複製や再共有まで防げるとはいえない。

#### Validation（検証）

表示用データと復元用データの作成処理を静的に照合。過去の報告に開封試験あり。すべての端末での操作抑制は未確認。

#### Related Principles（関連する開発原則）

User Ownership、Privacy by Design、Transparency

#### Reconsideration Criteria（再検討条件）

保護形式や名称を変えるとき。閲覧・コピー・印刷・原文復元の各権限を受け手と書き手の両方で確認する。

#### References（根拠資料）

[index.html](index.html) `exportRestrictedViewer`・`exportPrivateViewer`、[一般版 日本語](docs/manual-ja.md)・[英語](docs/manual.md)、[PR #62](https://github.com/HKJPN/markdown-editor/pull/62)、[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)

### DD-012 配布時に限ってローカル画像を埋め込む

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9
- Category　可搬性

#### Context（背景）

相対リンクは編集に便利だが、HTMLだけを渡すと画像が欠ける。編集時から画像データを本文に入れると原文が長くなる。

#### Decision（採用した設計）

Viewerの3形式で任意に埋め込む。選択したフォルダー内の対象画像を読み、表示用HTMLの参照をデータURLに置き換える。対象の不足は通知して中断し、容量が大きい場合は続行を確認する。

#### Alternatives（代替案）

比較可能な代替案は、元画像を別送する方法、Markdownに直接埋め込む方法、外部ホストに置く方法である。

#### Rationale（判断理由）

コミットは本文と画像を一つのHTMLで共有することを目的に挙げる。PR #70は再編集用の原文には元の相対リンクが戻ることを明記する。

#### Consequences and Trade-offs（影響と代償）

閲覧者は画像フォルダーを必要としない。再編集する側は元画像の保管が必要。この版では元画像の合計が20 MBを超えると続行を確認する。これは容量の上限を示す値ではない。

#### Validation（検証）

追加確認で相対パス、空白、親階層への逸脱、外部URLの4例を確認。PR #70・#71の案内検証と実機の選択操作は別であり、今回もiPadの選択画面は未確認。

#### Related Principles（関連する開発原則）

User Ownership、Standalone First、Privacy by Design、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

参照可能な画像形式やフォルダー権限を広げるとき。画像欠落、選択取消し、復元後の再利用、端末のメモリ負担を確認する。

#### References（根拠資料）

[コミット 6ad89917](https://github.com/HKJPN/markdown-editor/commit/6ad8991771b38aa948fde0002c1b4ec67a8f21aa)、[PR #70](https://github.com/HKJPN/markdown-editor/pull/70)、[PR #71](https://github.com/HKJPN/markdown-editor/pull/71)、[index.html](index.html) `getViewerImagePath`・`createViewerRenderPackage`・`confirmViewerImageSize`

### DD-013 リッチコピーで目次と見出しの対応を保つ

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9
- Category　可搬性

#### Context（背景）

目次側のリンクが残っていても、貼り付けた見出しから移動先のIDが消えると、文書内ジャンプは成立しない。

#### Decision（採用した設計）

コピー用HTMLの属性を整理する際に見出しのIDを残す。選択が見出し内に収まり、複製時に見出し要素が落ちる場合にも対応する。

#### Alternatives（代替案）

比較可能な代替案は、全要素の属性をそのまま渡す方法、またはリンク先を持たないプレーンテキストだけを渡す方法である。

#### Rationale（判断理由）

変更履歴は文書内リンクの互換性向上を目的としている。修正は対応する見出しIDの保持に絞られた。

#### Consequences and Trade-offs（影響と代償）

目次と移動先を一緒に渡せる。貼り付け先による属性削除やリンク処理、選択範囲外の移動先までは制御できない。

#### Validation（検証）

コミット差分と現行コードを照合。再試験ではクリップボード上の `href` と見出しの `id` の対、貼り付け後の属性、実際の移動を分ける。貼り付け先別の再試験は未実施。

#### Related Principles（関連する開発原則）

Platform Independence、Open Standards、Backward Compatibility

#### Reconsideration Criteria（再検討条件）

コピー経路や見出しIDの生成規則を変更するとき。重複見出し、部分選択、移動先を含まないコピーも対象にする。

#### References（根拠資料）

[コミット 844586ff](https://github.com/HKJPN/markdown-editor/commit/844586ff2cb2afc4e0fa0519ba0005219fd0fe9e)、[index.html](index.html) `cleanPreviewClipboardHtml`・`slugifyHeading`、[公開版の変更履歴](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/CHANGELOG.md)

### DD-014 タブ間で下書きと作業履歴を分離する

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.3
- Category　保存と復旧

#### Context（背景）

複数の原稿を同時に開くと、自動保存が別の文書を上書きするおそれがある。再起動時は、どのタブに原稿があったか思い出せないこともある。

#### Decision（採用した設計）

タブごとに本文・ファイル名・履歴を分離する。対応環境では複製時点までの履歴を引き継ぎ、その後は分ける。再起動後の履歴一覧には複数の作業領域をまとめて表示する。

#### Alternatives（代替案）

比較可能な代替案は、全タブで一つの自動保存領域を共有する方式、または再起動後もタブ間の履歴を完全に隔離する方式である。

#### Rationale（判断理由）

マニュアルはタブ間の相互上書きを防ぐための分離と明記する。PR #37には再起動後の履歴の見え方を明確にする理由が残る。

#### Consequences and Trade-offs（影響と代償）

並行執筆と再発見を両立できる。同じ実ファイルを別々に上書きする問題は残る。旧データの移行、複製検出、保存容量の管理も必要になる。

#### Validation（検証）

複製・移行処理とPR #34・#37を照合。旧版から移行し、複製後に別の編集を行い、再起動して両方を復元する通し試験は今回未実施。

#### Related Principles（関連する開発原則）

Backward Compatibility、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

同期や複数ウィンドウの起動規則を変えるとき。片方の保存・削除が他方の下書きに及ばないかを確認する。

#### References（根拠資料）

[コミット a274d4c6](https://github.com/HKJPN/markdown-editor/commit/a274d4c6c4ae0368d70e80e4f3a54da43181439b)、[PR #34](https://github.com/HKJPN/markdown-editor/pull/34)、[PR #37](https://github.com/HKJPN/markdown-editor/pull/37)、[index.html](index.html) `forkDuplicatedWorkspace`・`migrateLegacySharedDataToWorkspace`

### DD-015 保存先を文書の切替時に切り離す

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.5.2、v1.6.6、v1.6.9
- Category　保存と復旧

#### Context（背景）

新規作成や終了後に前のファイルへの書き込み権限が残ると、次の保存で別の原稿を上書きする。OSからの起動にも作業中の原稿を置き換える危険がある。

#### Decision（採用した設計）

新規作成・終了で保存先との結び付きを解除し、直接保存先が確定した状態では名前欄を固定する。PWAでファイルを受け取るときは既存文書の置換を拒み、初回起動時に保護すべき自動保存があれば履歴への退避を確認する。

#### Alternatives（代替案）

比較可能な代替案は、表示名の変更だけで保存先も変更したと扱う方法や、受信したファイルを常に現在の画面に開く方法である。

#### Rationale（判断理由）

PR #1は誤上書き、PR #7は表示名と保存先の不一致を直接の修正理由に挙げる。PR #53にはファイル起動時の保存保護も記録されている。

#### Consequences and Trade-offs（影響と代償）

意図しない書き込みを防げる一方、改名には別名保存が要る。ファイルハンドル経由ではUTF-8として厳密に読めないファイルを中止する。通常のファイル入力とは読込経路が異なる。

#### Validation（検証）

今回のNode試験で通常タブとPWAを模擬し、保存と別名保存の宛先を確認。起動時退避と読込拒否はコード確認のみ。OSからの実起動は未試験。

#### Related Principles（関連する開発原則）

User Ownership、Platform Independence、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

関連付け、既存ウィンドウの再利用、文字コード対応を変えるとき。新規作成後の保存や退避失敗時に元ファイルと下書きが残るかを調べる。

#### References（根拠資料）

[PR #1](https://github.com/HKJPN/markdown-editor/pull/1)、[PR #7](https://github.com/HKJPN/markdown-editor/pull/7)、[PR #53](https://github.com/HKJPN/markdown-editor/pull/53)、[manifest.json](manifest.json)、[index.html](index.html) `resetDocumentIdentity`・`preserveAutoSaveForFileLaunch`・`openFileFromHandle`

### DD-016 保存経路を端末の能力に合わせる

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.6.9で確認
- Category　保存と復旧

#### Context（背景）

直接書き込み、ファイル共有、ダウンロードの可否は環境ごとに異なる。共有を取り消した直後にダウンロードが始まると利用者の意図に反する。

#### Decision（採用した設計）

対応するデスクトップでは直接保存し、他の環境では共有やダウンロードを使う。Androidの共有取消しでは次の保存処理に進まず、共有中の追記は未保存として残す。

#### Alternatives（代替案）

比較可能な代替案は、すべての環境をダウンロードに統一する方法、共有の取消しと失敗を区別せず再試行する方法である。

#### Rationale（判断理由）

**推定**　OSごとの通常操作を活かし、取消しの意思と共有に渡した時点の原稿を尊重するための分岐と読める。

#### Consequences and Trade-offs（影響と代償）

保存方法の選択肢を保てるが、上書き、別ファイルの作成、OSへの引き渡しの結果は異なる。共有先で実際に保管されたかは判定しきれない。

#### Validation（検証）

今回のNode試験ではAndroidの取消しと共有中の変更、iPadの共有不能時、デスクトップの保存先を模擬。OSの共有画面は実機未確認。

#### Related Principles（関連する開発原則）

Platform Independence、Transparency、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

共有APIやダウンロードの挙動が変わるとき。取消し、拒否、共有中の編集、履歴保存失敗を別々に試す。

#### References（根拠資料）

[index.html](index.html) `handleSave`・`handleAndroidSave`、[PR #37](https://github.com/HKJPN/markdown-editor/pull/37)、[iPad版 日本語](docs/ipad-manual-ja.md)・[英語](docs/ipad-manual.md)、作業版の `tests/android-save.test.cjs`

### DD-017 改行形式を文書単位で引き継ぐ

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.6.8
- Category　保存と復旧

#### Context（背景）

編集欄の内部表現とファイルの改行は一致しないことがある。一部だけ直した原稿でも、保存のたびに全行が変わると差分を追いにくい。

#### Decision（採用した設計）

編集用の改行をLFにそろえ、保存時には文書のLFまたはCRLFを適用する。混在・単独CR・形式情報のない旧データはLF扱いとする。不可視文字の記号は本文に入れない。

#### Alternatives（代替案）

比較可能な代替案は、すべてLFで保存する方法、または行ごとに元の改行を保持して編集後も追跡する方法である。

#### Rationale（判断理由）

**推定**　文書単位なら一般的な改行を維持しつつ、貼り付けや置換のたびに個々の改行の由来を管理せずに済む。行単位の案を実際に退けた理由は不明。

#### Consequences and Trade-offs（影響と代償）

通常のLF・CRLF原稿では差分を抑えられる。混在改行と文字の正規化を含め、入力バイトの完全な再現は約束できない。

#### Validation（検証）

今回のNode試験でLF、CRLF、混在、単独CR、旧メタデータ、共有・ダウンロード時の出力を確認。全形式の復元後の往復は未試験。

#### Related Principles（関連する開発原則）

Open Standards、Backward Compatibility、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

行ごとの忠実な保存が必要な用途を扱うとき。履歴、自動保存、Standalone Appにも形式が引き継がれるかを再確認する。

#### References（根拠資料）

[PR #59](https://github.com/HKJPN/markdown-editor/pull/59)、[変更履歴](CHANGELOG.md)、[index.html](index.html) `detectDocumentLineEnding`・`serializeDocumentText`、作業版の `tests/line-endings.test.cjs`

### DD-018 既定値の変更と保存済み設定を区別する

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.6.8
- Category　UI/UX

#### Context（背景）

空白や改行を見落としにくくする一方、不可視文字の表示を自分で切った利用者には、その選択を維持したいという期待がある。

#### Decision（採用した設計）

Show Invisiblesは未設定なら既存利用者でもオンにする。保存済みのオン・オフは維持し、設定読込に失敗しても初期化を続ける。

#### Alternatives（代替案）

比較可能な代替案は、更新時に全員をオンにする方法、新規利用者にだけ新しい既定値を適用する方法である。

#### Rationale（判断理由）

**推定**　変更記録は表示の効用と保存済みの選択を明記している。利用開始時期より明示した選択を優先したと読めるが、全設定に適用する恒久方針かは未確認。

#### Consequences and Trade-offs（影響と代償）

自分で選んだ状態が残る。以前の既定値をそのまま使っていた人には、更新で見た目が変わる。

#### Validation（検証）

今回のNode試験で新規・既存の未設定、保存済みオン・オフ、読込失敗、変更後の再初期化を確認。

#### Related Principles（関連する開発原則）

Simplicity & Performance、Backward Compatibility

#### Reconsideration Criteria（再検討条件）

既定値の変更が記録開始や外部共有に影響するとき。表示設定の前例をそのまま適用せず、明示的な選択が必要か判断する。

#### References（根拠資料）

[コミット b92632a8](https://github.com/HKJPN/markdown-editor/commit/b92632a8c756480f9743fb5f9b161333eeee2fb1)、[PR #60](https://github.com/HKJPN/markdown-editor/pull/60)、[index.html](index.html) `getStoredShowInvisibles`、作業版の `tests/invisibles-settings.test.cjs`

### DD-019 Escで一度に一つの操作を閉じる

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.5.4、v1.6.3、v1.6.9
- Category　UI/UX

#### Context（背景）

検索後に一致箇所を見ながら編集したい。複数のパネルが開いていると、一度のEscで作業状態がどこまで解除されるか分かりにくい。

#### Decision（採用した設計）

対象を優先順で管理し、ダイアログ、検索パネル、メニュー、補助パネル、集中プレビューなどから一つを閉じる。閉じる対象がなくなれば検索の強調を解除する。IME変換中は処理しない。

#### Alternatives（代替案）

比較可能な代替案は、各パネルに独立してEscを処理させる方法や、検索パネルと同時に強調を消す方法である。

#### Rationale（判断理由）

**推定**　入力中の取消しを妨げず、直前の作業へ段階的に戻れるようにしたと解釈できる。個別パネルの順位を決めた議論は未確認。

#### Consequences and Trade-offs（影響と代償）

検索結果を残せる。別パネルがある場合、強調の解除が必ず2回目になるとは限らない。新しいパネルには優先順の検討が要る。

#### Validation（検証）

今回の関数単位の確認で変換中の無反応、対象を一つ閉じた後の強調解除を確認。順位はコードで照合。実際の日本語変換と全パネルの組合せは未確認。

#### Related Principles（関連する開発原則）

Simplicity & Performance、Backward Compatibility

#### Reconsideration Criteria（再検討条件）

新しいモーダルやモードを加えるとき。フォーカス、変換中の取消し、検索結果の保持、次のEscの対象を確認する。

#### References（根拠資料）

[コミット f6fa7b32](https://github.com/HKJPN/markdown-editor/commit/f6fa7b32da789543a482bfe9f7a8c84fd4a0736c)、[コミット a274d4c6](https://github.com/HKJPN/markdown-editor/commit/a274d4c6c4ae0368d70e80e4f3a54da43181439b)、[index.html](index.html) `closableUiRegistry`・`handleGlobalEscape`

### DD-020 通常編集のUndoを守り例外は事前に知らせる

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9で確認
- Category　UI/UX

#### Context（背景）

字下げなどで本文を直接書き換えると、その操作をUndoできず、直前までのUndoが途切れる場合があった。大きな貼り付けには別の処理経路もある。

#### Decision（採用した設計）

通常の字下げや一括置換ではブラウザの編集履歴を使う。選択方向やスクロールを保ち、部分適用後の二重挿入を避ける。正規化後の長さが閾値以上の貼り付けでは、実行前にUndoの制約を知らせる。

#### Alternatives（代替案）

記録にある比較は本文への直接代入、範囲置換、履歴に登録される編集コマンド。大容量時は別経路を維持し、続行の確認を加えた。

#### Rationale（判断理由）

調査では表示更新処理を維持したまま書き換え方法を変えるとUndoの途切れが解消した。取消し不能の操作を利用者が事前に避けられるようにした。

**未確認事項**　開発者補足でも、閾値に1万UTF-16コード単位を選んだ具体的な理由や、選定時の実測結果は確認できなかった。以下の回帰試験で確認したのは警告や編集の動作であり、閾値の妥当性は別途検討が必要である。

#### Consequences and Trade-offs（影響と代償）

操作のやり直しがしやすくなる。大容量貼り付けでは、それ以前の編集もUndoできなくなる可能性が残る。この版の判定値は正規化後の文字列の長さ1万（UTF-16コード単位）である。

#### Validation（検証）

作業版の過去の報告ではEdge・Chrome合計で通常編集142件、貼り付け警告36件が成功。今回のNode試験では複数行書式の選択方向・スクロールを確認。ネイティブUndoは再試験していない。

#### Related Principles（関連する開発原則）

Simplicity & Performance、Backward Compatibility、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

編集APIや警告閾値を変えるとき。境界値の前後、取消し、直前のUndo／Redo、逆方向の選択で確認する。

#### References（根拠資料）

[index.html](index.html) `replaceEditorText`・`PASTE_SET_RANGE_TEXT_THRESHOLD`、作業版の `artifacts/undo-fix-stage1-20261017/report.md`、作業版の `artifacts/paste-warning-stage2-20261017/report.md`、[開発者補足](#開発経緯の出典)（閾値の選定根拠は未確認）

### DD-021 プレビュー切替を編集欄の専用操作にする

- Status　採用済み
- Evidence　実装・履歴からの推定
- Related Version　v1.5.8、v1.6.8、v1.6.8.3
- Category　UI/UX

#### Context（背景）

原文を直しながら一部を確認し、全文を眺め、同じ場所に戻る操作が繰り返される。選んだキーには書式なし貼り付けという慣習もある。

#### Decision（採用した設計）

**開発者補足**　2026年11月16日、開発者自身が `Ctrl+Shift+V`（Macでは `Cmd+Shift+V`）を候補に挙げ、「編集のみ → 分割表示 → Focused Preview → 編集のみ」の循環を指定した。

**現行実装**　ボタンとキーで同じ順序をたどる。対象領域ではプレビュー切替を優先し、別の入力欄、ダイアログ、IME変換中は切り替えない。

#### Alternatives（代替案）

比較可能な代替案は、ブラウザの貼り付けを常に優先する方法、別キーへの割当て、ボタンだけで切り替える方法である。

#### Rationale（判断理由）

**推定**　同一操作で表示を往復し、フォーカスや選択を復元する利便性を優先したと読める。開発者がこのキーを選んだ具体的な理由、代替キーとの比較、標準操作との競合を許容した条件は未確認。

#### Consequences and Trade-offs（影響と代償）

編集位置を保ちやすい。対象領域では標準の書式なし貼り付けが使えない。ファイル切替時は分割幅を保持し、前の文書のプレビューを残さない。

#### Validation（検証）

今回の模擬試験で循環・選択復元・IME除外は成功。ヘルプ試験1件は旧定義を探す段階で失敗した。現行の取得処理を別途呼び出し、日英のキー名と順序を確認した。実機のキー到達は未確認。

**開発者補足**　2026年11月26日、別のファイルを開いたときに旧文書のプレビューが残る問題の解消を開発者が実機で確認した。確認対象はファイル切替時の表示であり、各環境でのショートカットの動作は別の検証項目である。

#### Related Principles（関連する開発原則）

Simplicity & Performance、Backward Compatibility、実機に基づく判断

#### Reconsideration Criteria（再検討条件）

貼り付けの誤操作が報告された場合や、OS・ブラウザがキーを先に処理する場合。代替操作、設定化、文言を比較する。

#### References（根拠資料）

[PR #58](https://github.com/HKJPN/markdown-editor/pull/58)、[コミット 8e972a30](https://github.com/HKJPN/markdown-editor/commit/8e972a305ac489b6e043d04bd26e4bcda3c047bd)、[index.html](index.html) `handlePreviewShortcut`・`keyboardShortcutsDoc`、作業版の `tests/preview-shortcut.test.cjs`、[開発者補足](#開発経緯の出典)（2026年11月16日の操作案、11月26日の実機確認）

### DD-022 執筆に使うAIを利用者が選べるようにする

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.5のREADME、v1.6.9で確認
- Category　AIとの協働

#### Context（背景）

校正や比較にAIを使いたい人もいれば、原稿を外部に渡せない人もいる。同じ人でも文書ごとに必要な扱いが変わる。

#### Decision（採用した設計）

本体の編集に特定のAI、アカウント、APIキーを要求しない。利用者がブラウザAI、クラウドAI、ローカルLLM、AIを使わない環境を選ぶ。AIへの自動送信は行わない。

#### Alternatives（代替案）

比較可能な代替案は、専用のAIアカウントでログインさせる方式や、単一モデルへの接続を本体に組み込む方式である。

#### Rationale（判断理由）

READMEとマニュアルは執筆支援を積極的に使う場合と、共有を制限する場合を扱う。プライバシーポリシーも、共有範囲の選択を利用者に委ねている。

#### Consequences and Trade-offs（影響と代償）

提供元が変わっても文書は残る。ブラウザ内の操作でも外部処理があり得る。ページの読取権限や処理先は本体だけで統制できない。

#### Validation（検証）

日英の一般版・iPad版で外部AI利用時の注意を確認。各AIの現行の設定画面、処理場所、サービス条件は今回の確認対象外。

#### Related Principles（関連する開発原則）

User Ownership、Privacy by Design、AI Independence

#### Reconsideration Criteria（再検討条件）

本文や選択範囲を自動で外部に渡す提案が出たとき。無効化時の基本編集、送信範囲の確認、利用者の同意を再評価する。

#### References（根拠資料）

[README 日本語](README-ja.md)・[英語](README.md)、[プライバシーポリシー 日本語](docs/privacy-policy-ja.md)・[英語](docs/privacy-policy.md)、[一般版 日本語](docs/manual-ja.md)・[英語](docs/manual.md)、[iPad版 日本語](docs/ipad-manual-ja.md)・[英語](docs/ipad-manual.md)、[PR #28](https://github.com/HKJPN/markdown-editor/pull/28)

### DD-023 会話の受け渡しにMarkdownとプロンプトを使う

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.9
- Category　AIとの協働

#### Context（背景）

複数回訂正した調査結果は、元のチャットを離れると結論、条件、表、出典の関係を追いにくくなる。

#### Decision（採用した設計）

利用者が会話側で使うエクスポート用プロンプトを日英で提供する。結果をMarkdownとして開くか貼り付け、関連画像を相対参照で渡せるよう案内する。

#### Alternatives（代替案）

比較可能な代替案は、サービスごとの履歴取得APIを組み込む方法、チャット画面をそのまま画像やPDFで保存する方法である。

#### Rationale（判断理由）

公開プロンプトは特定サービスに依存せず、情報を持ち運び、編集・再利用できることを目的に掲げている。API方式を実際に比較したかは不明。

#### Consequences and Trade-offs（影響と代償）

本体にサービス別の接続処理を持たずに済む。訂正の反映、数値の単位、引用元、画像の実在は書き手が確認する必要がある。

#### Validation（検証）

PR #69では4マニュアルのリンクとプロンプト表示等を確認。iPad実機の一連の操作やAI出力の正確性を検証した記録とは扱わない。

#### Related Principles（関連する開発原則）

User Ownership、AI Independence、Open Standards

#### Reconsideration Criteria（再検討条件）

原文の欠落、引用の追跡不能、画像参照切れが繰り返されるとき。まずプロンプトと受け渡し形式を見直す。

#### References（根拠資料）

[コミット a36e8fcb](https://github.com/HKJPN/markdown-editor/commit/a36e8fcb97dc8956f84679a9f8128a1076752951)、[PR #69](https://github.com/HKJPN/markdown-editor/pull/69)、[index.html](index.html) `releaseNotesContent`

### DD-024 推敲を振り返るログを本文とUndoから分離する

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.1、v1.6.4
- Category　執筆過程

#### Context（背景）

削除した仮説や推敲の過程は完成稿から消える。書き手には後から見直す価値がある一方、配布物に意図せず残ると困る。

#### Decision（採用した設計）

Deep Editを利用者が制御し、ログを本文・自動保存・作業履歴・通常のUndoから独立させる。オン・オフ設定を保持し、再読み込み後に以前のログは引き継がない。

#### Alternatives（代替案）

比較可能な代替案は、文書に履歴を常時埋め込む方法、またはUndo履歴だけで振り返る方法である。

#### Rationale（判断理由）

READMEとマニュアルは、書き手が思考の変化を振り返り、必要に応じてAIの視点も取り入れる目的を説明する。例えば、いったん削った仮説を見直し、当時の判断を次の調査に生かせる。書き手自身が何を記録し、どこまで共有するかを決めるため、推敲の記録を配布する本文から切り離している。

#### Consequences and Trade-offs（影響と代償）

原稿とは別に試行錯誤を見直せる。ログは復元用の完全な履歴ではない。オン設定のままなら新規記録が始まり、利用者が別にコピーしたログは消去後も残り得る。

#### Validation（検証）

設定保存・ログ消去処理とPR #42を照合。記録をオフにした場合やログ消去時のUndo連続性は今回実機で再試験していない。

#### Related Principles（関連する開発原則）

User Ownership、Privacy by Design、原文の保護と復旧

#### Reconsideration Criteria（再検討条件）

ログの永続化、自動共有、保存形式への追加を提案するとき。記録開始の認識、削除、第三者への露出を改めて評価する。

#### References（根拠資料）

[コミット 687701b5](https://github.com/HKJPN/markdown-editor/commit/687701b5f499235b5f304300d7ce38d0bcdac1ee)、[PR #31](https://github.com/HKJPN/markdown-editor/pull/31)、[PR #42](https://github.com/HKJPN/markdown-editor/pull/42)、[プライバシーポリシー 日本語](docs/privacy-policy-ja.md)・[英語](docs/privacy-policy.md)、[index.html](index.html) `saveDeepEditModeSetting`・`clearDeepEditLog`、[開発者補足](#開発経緯の出典)（書き手による振り返りと知識の再利用）

### DD-025 執筆記録の検証と本文の再利用を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　通常版v1.6.9と派生版の公開資料で確認
- Category　執筆過程

#### Context（背景）

**開発者補足**　Deep EditとPROVENANCEは、完成稿に至る過程にも価値があるという共通の考えから発展した。記録を誰が何のために使うかによって、信頼の前提と責任の範囲が異なる。

| 観点 | 通常版のDeep Edit（[DD-024](#dd-024-推敲を振り返るログを本文とundoから分離する)） | 派生版のPROVENANCE |
| --- | --- | --- |
| 主な利用者と目的 | 書き手が推敲を振り返り、考察や知識を再利用する。 | 提出された執筆記録の整合性を第三者が確かめる。 |
| 信頼の前提 | 書き手が自分の管理するログを振り返りの手がかりにする。 | 検証者が記録の連鎖や署名を照合し、確認できた範囲を判断する。 |
| 責任の範囲 | 記録・消去・共有の選択を支える。第三者への証明を前提にしない。 | 記録の不一致や未検証の範囲を示す。内容の評価は検証結果と分ける。 |

#### Decision（採用した設計）

通常版はPROVENANCEの対応レポートから本文をMarkdownとして取り込み、検証情報や署名を継承しない。派生版ではLocal Hash Chainで記録の連続性、Server Anchorで時点と記録の対応、Final Signatureで署名対象との一致を検証する。

#### Alternatives（代替案）

比較可能な代替案は、本文の再編集にも検証基盤を必須にする方法、または提出後の原稿を閲覧専用にする方法である。

#### Rationale（判断理由）

PR #50は本文を編集し続けられることと、検証情報を保持しないことを明記する。署名の対象は提出時の記録であり、取り込んで編集した本文にその検証結果を適用できない。PROVENANCEの検証から、AI利用の有無、著者の本人性、文章内容の正しさを証明することはできない。

**未確認事項**　両者の役割は確認できるが、機能を分離すると決めた当時の具体的な経緯と判断日は確認できていない。

#### Consequences and Trade-offs（影響と代償）

派生版はオフラインで編集・記録できる。新規の時点記録や提出署名には通信が必要で、未確認区間の操作時刻までは証明できない。再編集用Markdownと検証用の元レポートを分けて保管する必要がある。

#### Validation（検証）

本体の読込処理と派生版の公開READMEを照合。通常版での読込は署名の検証ではない。派生版のサーバーや暗号処理を今回試験・監査していない。

#### Related Principles（関連する開発原則）

User Ownership、Local First、Transparency

#### Reconsideration Criteria（再検討条件）

署名を継承する形式、本人認証、提出判定を扱う提案が出たとき。検証対象と、本体に新たに必要となる通信を個別に評価する。

#### References（根拠資料）

[PR #50](https://github.com/HKJPN/markdown-editor/pull/50)、[index.html](index.html) `tryParseAcademicReport`・`importAcademicReportHtml`、[派生版README 日本語](https://github.com/HKJPN/MD-WORKS-PROVENANCE/blob/main/README-ja.md)・[英語](https://github.com/HKJPN/MD-WORKS-PROVENANCE/blob/main/README.md)、[開発哲学](DEVELOPMENT_PHILOSOPHY.md)、[開発者補足](#開発経緯の出典)（通常版と派生版の役割分担）

### DD-026 日英とiPadの案内を使い分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.3、v1.6.6、v1.6.9
- Category　品質保証

#### Context（背景）

デスクトップの上書き保存とiPadの共有画面では、同じ原稿を残すための操作が異なる。文言を直訳すると別のボタンを案内しかねない。

#### Decision（採用した設計）

日英の一般版とiPad版を分ける。共通の挙動や警告の意味をそろえ、端末別にキー表記、保存先、利用できる機能を説明する。長い共通資料は参照先を集約する。

#### Alternatives（代替案）

比較可能な代替案は、単一の全環境向けマニュアルや、4冊への同一手順の複製である。

#### Rationale（判断理由）

PR #53はWindowsのPWA固有の説明をiPad向け手順に混ぜない理由を明記する。PR #34は言語ごとの自然な表現と機能説明の一致を求めている。

#### Consequences and Trade-offs（影響と代償）

利用者は実画面に沿って操作できる。4冊とアプリ内案内の更新時期がずれると、設定、警告、相互リンクが一致しなくなる。

#### Validation（検証）

作業版4冊の保存・保護説明と公開PRを照合。PR #71では各版の説明位置を確認したが、iPadの実ダイアログは未確認。Private Storageの一部に日本語固定の文面が残る。

#### Related Principles（関連する開発原則）

Platform Independence、Transparency、実機に基づく判断

#### Reconsideration Criteria（再検討条件）

保存経路やキー割当ての変更時と、案内の食い違いが繰り返されるとき。共通化する説明と端末固有の手順を再分類する。

#### References（根拠資料）

[一般版 日本語](docs/manual-ja.md)・[英語](docs/manual.md)、[iPad版 日本語](docs/ipad-manual-ja.md)・[英語](docs/ipad-manual.md)、[PR #34](https://github.com/HKJPN/markdown-editor/pull/34)、[PR #53](https://github.com/HKJPN/markdown-editor/pull/53)、[PR #69](https://github.com/HKJPN/markdown-editor/pull/69)、[PR #71](https://github.com/HKJPN/markdown-editor/pull/71)

### DD-027 自動試験と実機での公開判断を分ける

- Status　採用済み
- Evidence　明示的な記録あり
- Related Version　v1.6.7の依存更新、v1.6.8の画面調整
- Category　品質保証

#### Context（背景）

イベントを模擬できても、OSがキーを先に処理する場合や、画面キーボードを閉じた後の表示位置、印刷ダイアログの結果までは再現できない。

**開発者補足**　開発者が説明した検証方法の変遷を示す。

| 時期 | 当時の進め方と確認できた範囲 |
| --- | --- |
| 2026年5～6月 | 手動テストを中心に、実装後は数日間の実使用を経て公開の可否を判断していた。 |
| 2026年9月15日 | 検証の大半をCodexで行い、iPadなどの実機確認を人間が担う方法への移行を表明した。 |
| 2026年11～12月 | 仕様検討、AIによる実装と自動検証、人間による実機確認、正式公開の判断を分けて実践した。 |

#### Decision（採用した設計）

依存更新や端末固有の修正では、自動試験の結果と残る実機確認を分けて記録した。ここでの採用済みはこの検証方法を指す。全リリース共通の必須端末や承認条件は未確定。

#### Alternatives（代替案）

比較可能な代替案は、自動試験のみを合否の基準にする方式、または再現可能な不具合まで毎回人手で確認する方式である。

#### Rationale（判断理由）

依存更新報告は自動試験後も実機確認が残るため公開準備を条件付きとした。Ctrl+Hの検証記録も、ページへのキー到達とOS実機の打鍵を区別する。

#### Consequences and Trade-offs（影響と代償）

再現可能な条件を繰り返し試せる。入力方法や表示の変化には人による観察が要り、未試験の環境を明示する負担が残る。

#### Validation（検証）

今回のNode試験では画面寸法の遅延変化やキー操作を模擬した。ブラウザ実機、実際のIME、OS保存画面、物理印刷は今回未実施。ヘルプ検査の失敗はDD-021を参照。

#### Related Principles（関連する開発原則）

Transparency、検証可能なオープンソース、実機に基づく判断

#### Reconsideration Criteria（再検討条件）

端末固有の問題が自動試験をすり抜けた場合や、対象環境を増減するとき。どの条件を自動化し、どの操作を実機に残すかを見直す。

#### References（根拠資料）

[依存更新の検証報告](docs/dependency-security-update-stage2-ja.md)、作業版の `docs/ctrl-h-verification-ja.md`、作業版の `docs/ipad-keyboard-phase1-ja.md`、作業版の `tests/viewport-resample.test.cjs`、[開発者補足](#開発経緯の出典)（2026年5～12月の検証方法の変遷）

### DD-028 AIを開発に活用し重要な判断は人間が担う

- Status　提案中
- Evidence　開発者確認待ち
- Related Version　製品版に依存しない運用案
- Category　AIとの協働

#### Context（背景）

試作や調査を複数の開発者やAIが引き継ぐと、提案、実装、動作確認、正式な承認の区別が失われやすい。

**開発者補足**　2026年5～6月には、人間とAIが仕様を十分に検討してからCodexで実装していた。その後、[DD-027](#dd-027-自動試験と実機での公開判断を分ける)に記したように、AIが担う検証範囲が広がった。ツール名は当時の実践を示すもので、今後の開発環境を指定するものではない。

#### Decision（採用した設計）

**継続的な運用の提案**　課題発見、仕様検討、代替案比較、実装、テスト、レビューにAIを活用する。複雑な変更では議論・試作・検証を繰り返し、仕様確定、原則の例外、開発哲学の変更、正式リリースは人間が最終判断する。

#### Alternatives（代替案）

比較可能な代替案は、すべての工程を人間が直接行う方式や、一定のテスト条件を満たせば自動で仕様確定・公開まで進める方式である。

#### Rationale（判断理由）

**提案理由**　検討と検証の範囲を広げつつ、利用者が負うリスクを誰が判断したかを追える。議論を特定のチャットに閉じ込めずに済む。

#### Consequences and Trade-offs（影響と代償）

判断根拠が引き継ぎやすくなる。承認者、例外、未確認の範囲を記す手間が増える。テスト合格だけで正式承認とは扱わない。

#### Validation（検証）

開発哲学第9・10・12章と照合。実践例はあるが、この責任分担を恒久的な方針として正式に承認した記録は未確認。次の重要変更で、別の担当者が提案と承認を記録だけから区別できるか確認する。

#### Related Principles（関連する開発原則）

AI Independence、Transparency、検証可能なオープンソース、実機に基づく判断

#### Reconsideration Criteria（再検討条件）

承認権限やリリース方法の変更時。判断の所在を追えない事例が生じた場合も再検討する。

#### References（根拠資料）

[開発哲学](DEVELOPMENT_PHILOSOPHY.md)、[開発者補足](#開発経緯の出典)（実装前の仕様検討と運用の変遷）

## 5. 開発者への確認事項

開発哲学の第12章は未承認事項を含む。以下に、初版で確認した説明の食い違いと、開発経緯の補足後も残る確認事項を示す。

### 実装や説明とのずれ

| 関連する判断 | 確認できた差 | 確認したいこと |
| --- | --- | --- |
| [DD-003](#dd-003-単一htmlで基本編集を完結させる)、[DD-008](#dd-008-文書処理と外部通信の境界を明示する) | READMEの「完全ローカル」や安全性の断定と、外部通信や監査の限界を示す各ポリシーでは読み手が受け取る保証範囲が異なる。 | 基本編集のオフライン対応、本文の非送信、外部資源の取得を配布形態別にどう表すか。 |
| [DD-009](#dd-009-下書きの保護とファイルの保護を分ける)、[DD-026](#dd-026-日英とipadの案内を使い分ける) | 保護の判断材料を日英でそろえる指針に対し、Private Storageの一部の重要な確認文は日本語固定。 | 警告・取消し・復旧で両言語の同等性をどこまで公開条件に含めるか。 |
| [DD-015](#dd-015-保存先を文書の切替時に切り離す)、[DD-017](#dd-017-改行形式を文書単位で引き継ぐ) | 手元の日本語READMEにはShift_JIS読込の表記がある。確認したハンドル経由はUTF-8で厳密に読み、別経路は `File.text()` を使う。 | 対応する文字コードと、読めない場合の扱いを経路ごとにどこまで保証するか。 |
| [DD-018](#dd-018-既定値の変更と保存済み設定を区別する)、[DD-021](#dd-021-プレビュー切替を編集欄の専用操作にする) | 保存した選択は維持する一方、未設定時の見た目は変わる。プレビュー切替も既存の貼り付け習慣と競合する。 | どの影響なら案内で足り、どの影響から代替キー・互換設定・移行手段を求めるか。 |

### 正式な判断や過去の議論で補いたい点

- [DD-003](#dd-003-単一htmlで基本編集を完結させる)・[DD-005](#dd-005-基本描画を同梱し拡張機能の依存を分ける)　単一HTMLの維持と任意のアイコンの許容は確認できた。今後も単一HTMLを求める範囲は配布物までか。ビルド工程の導入や同梱容量の増加をどの条件なら許容するか。
- [DD-007](#dd-007-安全に表示できる原文だけを代替表示する)・[DD-016](#dd-016-保存経路を端末の能力に合わせる)・[DD-017](#dd-017-改行形式を文書単位で引き継ぐ)　安全な代替表示の最低条件、共有先に渡した時点での保存扱い、混在改行の扱いには、他案を見送った具体的理由があったか。
- [DD-020](#dd-020-通常編集のundoを守り例外は事前に知らせる)・[DD-021](#dd-021-プレビュー切替を編集欄の専用操作にする)　貼り付けの判定値を1万UTF-16コード単位とした理由や実測資料は残っているか。プレビュー切替のキー選定ではどの候補を比較し、書式なし貼り付けとの競合をどう評価したか。
- [DD-024](#dd-024-推敲を振り返るログを本文とundoから分離する)・[DD-025](#dd-025-執筆記録の検証と本文の再利用を分ける)　振り返りと第三者検証の役割を分けた経緯や判断日を示す記録はあるか。今後、通常版と派生版の責任範囲を変更するとすればどのような条件か。
- [DD-027](#dd-027-自動試験と実機での公開判断を分ける)・[DD-028](#dd-028-aiを開発に活用し重要な判断は人間が担う)　実践してきた分担を踏まえ、開発哲学第9・10章の責任分担と優先順位を正式に採用するか。変更の種類ごとに必要な実機確認、例外の承認者、公開判断の記録方法をどう定めるか。

補足を受けたら、公開可能な判断理由、比較した案、確認できた時期と対象版を該当IDに記す。個人のアカウントや非公開の会話へのリンクは根拠にしない。

## 6. 新規設計判断のテンプレート

次のブロックを第4章の末尾に複製し、未使用のIDと短い名称を入れる。該当しない任意行を削り、第3章にも同じ状態・根拠区分で追加する。

```markdown
### DD-XXX 設計判断の名称

- Status　採用済み／提案中／保留／見送り／置換済み から一つ
- Evidence　明示的な記録あり／実装・履歴からの推定／開発者確認待ち から一つ
- Date　YYYY-MM-DD（判断日が不明ならこの行を削除）
- Related Version　関連版または確認版。特定できなければ不明
- Category　分類
- 置換元　該当する旧ID
- 置換先　該当する新ID

#### Context（背景）

誰がどの環境で何に困ったか。

#### Decision（採用した設計）

採用した範囲と対象外。提案や保留ならその時点の扱い。

#### Alternatives（代替案）

記録にある案と、今回の比較用に挙げた案を分ける。

#### Rationale（判断理由）

判断を左右した制約や観察。推定なら明記する。

#### Consequences and Trade-offs（影響と代償）

得られる利点、残る制約、利用者や保守担当者の負担。

#### Validation（検証）

実施時の対象版、方法、環境、結果、未確認事項。未実施の確認案は区別する。

#### Related Principles（関連する開発原則）

開発哲学第4章にある原則名。

#### Reconsideration Criteria（再検討条件）

どの前提や観察結果が変わったら見直すか。

#### References（根拠資料）

資料名、該当箇所、コミット、Issue、PR、検証報告など。

#### 更新履歴（必要な場合）

更新内容、根拠、関連ID。判断日と記録の更新日を分ける。
```
