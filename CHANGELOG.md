# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

### Changed

- `edit --project` を廃止し、親 project の設定・変更は `/todo link <#> <project-#>` へ誘導するようにした（Issue #2192）。従来の `edit 42 --project 7` は親の存在や種別（project ラベルか）を確認せず、body の `project: #7` 行だけを書き換えていたため、project でない Issue や存在しない Issue への紐付けが通り、GitHub 上の sub-issue 登録と body が食い違った。今後は `--project` を付けると Issue の取得・更新より前に「親 project の設定・変更は /todo link を使ってください」（例: `/todo link 42 7`）で終了コード 1 になり、本文は書き換えない。`link`（親を確認して sub-issue 登録まで行う）と `add --project` / `template use`（#2102・#2103 で作成前に親を確認済み）の挙動は変えていない。`template save --project` は保存だけで Issue を書き換えず、使用時（`template use`）に親が確認されるため変更しない。
- `dashboard` / `today` / `stats` の完了数と、`archive list` の一覧が、閉じた Issue を取りこぼさないようにした（Issue #2152）。v2.10.0 で `report` を直したのと同じ問題で、従来はクローズ済みの Issue を作成日の新しい順に固定の件数（`dashboard` / `today` / `archive list` は 30 件、`stats` は 50 件）だけ取得していた。そのため、古く作られて最近閉じた Issue は「今日」「今週」「直近7日間」の完了数に入らず、件数を超えた分も数えられなかった。今後は `dashboard` と `stats` が8日前から、`today` が1日前から、閉じた Issue をすべて取得して数える（取得の上限と警告は `report` と同じ 3000 件）。`archive list` は「作成日の新しい順の 30 件」ではなく「閉じた日時の新しい順の 30 件」を表示する（更新日時の新しい順に 100 件を取得し、閉じた日時で並べ直す）。完了数の表示形式・`archive list` の件数と絞り込みは変わらない。`api list-closed` と `api list-issues --state closed` の取得は変わらない。
- 余った引数を黙って捨てて本実行していた19のコマンドを、エラー終了するようにした（Issue #2113）。`--zzz` のような `--` 始まりの語は従来から止まっていたが、`abc` のような裸の語や単ダッシュの `-x` は検出されず、書き込みまで進んでいた。今後は位置引数の後ろに余った語がひとつでもあれば、書き込み系の API を1回も呼ばずに「余分な引数があります: <語>」で終了コード 1 になる。対象: (1) `done` / `move` / `edit`（`done 42 abc` が余剰を捨てて close していた）。(2) `tag rename`（3語目以降を検査しておらず、`--zzz` も通っていた）/ `label add` / `label delete` / `label rename`。(3) `template save <名前> from <#>` / `template save`（インライン形式）/ `template delete`。インライン形式の `template save` はテンプレートにタイトルを保存できないため、`template save tn next 週次レビュー` の「週次レビュー」は黙って捨てられていた。(4) `archive reopen`（`archive reopen 50 next` が「next に戻す」つもりでも inbox に戻していた）/ `view delete` / `bulk move` / `bulk priority` / `unlink` / `review-someday` / `migrate sub-issue`。(5) 引数を取らない `promote` / `weekly-project-audit`。**とくに `migrate sub-issue` と `promote`**: `migrate sub-issue dry-run`（ダッシュ忘れ）や `migrate sub-issue -n` は `--dry-run` のつもりで打っても本実行（sub-issue の一括登録）になり、`promote --dry-run` や `promote 42` は全件の一括昇格を実行していた。`unlink` は `--force` だけを許可し、それ以外の語を拒否する。エラーの順序は従来の規約どおりで、`--` 始まりの語があれば「不明なフラグです」が先に出る。余剰語を渡さない正しい入力の挙動は変わらない
- 値を取るフラグ（`--label` を除く）が異なる値で2回指定されたとき、後の値を黙って採用せずエラー終了するようにした（Issue #2113）。従来は `edit 42 --due 2026-10-01 --due 2026-10-02` が後の日付で更新し、先に書いた値は捨てられていた。今後は書き込みの前に「`--due` が異なる値で複数回指定されています: 2026-10-01 / 2026-10-02」で終了コード 1 になる。同じ値の重複は通る（`--depends-on #44 --depends-on 44` のように正規化後に同じ値になる場合も同じ値として扱う）。`--p1` / `--p2` / `--p3` / `--priority` は同じ優先度の指定として扱い、`--p1 --p2` や `--p1 --priority p3` はエラー、`--p1 --priority p1` は通る。`--body` と `--body-file` は別のフラグなので併用でき、従来どおり `--body-file` が優先される（変えていない）。`--label` は複数指定が仕様のため対象外。検査は全コマンド共通の引数解析（`parseArgs`）の1か所で行う
- `comment` に位置引数の本文と `--body` / `--body-file` を一緒に渡したとき、位置引数を黙って捨てて投稿せず、エラー終了するようにした（Issue #2170）。従来は `comment 42 hello --body world` が「world」だけを投稿し、「hello」は失われていた。今後は書き込みの前に「本文の指定方法を1つにしてください」で終了コード 1 になり、投稿しない。あわせて `--body` / `--body-file` を異なる値で2回渡したときも、後の値を採用せず `--body が異なる値で複数回指定されています: A / B` でエラー終了する（#2113 の `parseArgs` と同じメッセージ。同じ値の重複は通る）。変えていないもの: `--body` と `--body-file` を両方付けたときに `--body-file` を使う挙動、位置引数だけのときに語を空白でつなぐ挙動（#2113）。
- `comment` の位置引数の本文が複数の語に分かれていたとき、先頭の1語だけでなくすべてを空白でつないで投稿するようにした（Issue #2113）。従来は `comment 42 hello world` が「hello」だけを投稿し、「world」を黙って捨てていた（`desc` と `rename` は余った語を連結する）。1語だけの場合と、空白を含む1つの引数として渡した場合は変わらない。`--body` / `--body-file` を指定したときは従来どおりそちらが優先され、位置引数の語は使われない（`--body-file` が `--body` より優先される点も変えていない）

- `template use` と `add --project` の親 project の確認が、Issue・ラベルを作る前にそろうようにした（Issue #2103）。従来の `template use` は Issue を作った後で親を確認していたため、親が project でなくても Issue が作られ、警告を出して終了コード 0 で終わっていた。`add --project` は親が project でなければ作成前に止まっていたが、親の番号が存在しない（404）場合は警告して作成を続けていた。今後は、親が project でない場合も、親が存在しない（404）場合も、`template use` と `add --project` のどちらも、ラベル・Issue を1つも作らずエラーメッセージを出して終了コード 1 になる。404 以外の取得失敗（ネットワーク断・5xx 等）は従来どおり警告して作成を続ける（本文の `project: #N` で親子関係が残るため、sub-issue の登録だけを省く）。`template use` は作成後に親を取り直すのをやめ、作成前に確認した結果で sub-issue を登録する。`link` と `migrate sub-issue` の挙動は変えていない（`link` は取得失敗で終了コード 1、`migrate sub-issue` は1件ずつスキップする設計のまま）。

### Fixed

- `done` の直後に出るプロジェクト昇格候補のヒントに、いま完了したばかりの Issue 自身が並ぶことがあったのを直した（Issue #2171）。Issue を閉じた後にオープン Issue の一覧を取り直しているが、GitHub の一覧 API は閉じた直後の状態をすぐには反映せず、閉じた Issue を返すことがあった。今後は完了した番号を一覧から明示的に除く。`done` / `bulk done` / `api done-issue` の3経路とも同じ後処理を通るため、すべてに効く。depends_on による next への自動昇格の挙動は変わらない。
- `todo-engine.js` の直接サブコマンド（`list-all` / `dashboard` / `normalize-due` / `template save` 等。テストと外部ツールが位置引数・環境変数で入力を渡す入口）が、必須の入力が欠けていると未捕捉例外のスタックトレースを出して落ちていたのを、使い方（`Usage:`）を示すエラーメッセージを出して終了コード 1 で終わるようにした（Issue #2104）。全サブコマンドを環境変数なし・引数なし・空の HOME で実行して確かめたところ、116 個中 17 個が落ちていた。(1) 集計・表示系（`list-all` / `list-summary` / `weekly-summary` / `stats` / `today` / `eisenhower` / `dashboard` / `report` / `done-count`）は `TODAY_ENV`（`YYYY-MM-DD`）を必須にした。未設定・形式違い・実在しない日付はエラーにする（`today` / `eisenhower` / `done-count` は従来、落ちずに空の表示や 0 を黙って出していた）。(2) `OPEN_ENV` / `CLOSED_ENV` / `CONTEXTS_ENV` / `TAGS_ENV` が JSON でない・配列でないときはエラーにする（未設定・空文字は従来どおり空配列）。(3) 日付系ユーティリティ（`normalize-due` / `add-days` / `add-month` / `next-due` / `first-due` / `next-due-catchup` / `cycles-overdue`）と `gtd-label`、`validate ctx` / `validate due` / `validate recur` は位置引数を必須にした（空文字は値として扱うので、`validate due ''` は従来どおり期日削除として通る）。(4) `template show` / `save` / `save-from` / `use` / `delete` は `TNAME_ENV`、`view save` / `use` / `delete` は `VNAME_ENV` を必須にした（従来は未設定のまま保存すると `undefined` という名前で保存されていた）。(5) テンプレート・ビューの保存は、`~/.claude` がまだないときに作成してから書き込む。`/todo`（`run` 経由）の挙動は (5) を除いて変わらない

---

## [v2.10.2] - 2026-12-05

### Changed

- Anthropic Directory のポリシー検査で v2.10.1 が拒否された理由2件に対応した。(1) 掲載名が「Claude + 機能語」と読めるため、`.claude-plugin/plugin.json` の `name` を `claude-todo-gtd` から `todo-gtd` に変更した（version は 2.10.2）。リポジトリ名と GitHub URL は変えていない。(2) 配布用 README（`plugin-dist/README.md`）が plugin.json に宣言のないサーバーを追加するように読める案内をしていたため、「このプラグインはサーバーを同梱・追加しない。GitHub MCP サーバー（`github` コネクタ）は利用者が別途用意する前提条件である」ことを Requirements 節で明示した。plugin.json に mcpServers は追加していない。`README.md` / `README.ja.md` の Directory 検索名を `todo-gtd` に変え、旧名でインストール済みのユーザー向けに改名の注記を加えた。

---

## [v2.10.1] - 2026-11-23

### Changed

- Anthropic Directory 向けの配布用ブランチ `directory` を新設した。v2.10.0 は Directory の検証で「許可リスト外のファイル（.js / .sh / .example）」「ユーザーの端末の資格情報を読む記述」「256 KB 超で検査できないファイル」を理由に差し戻されたため、プラグインとして動作するのに必要な `.claude-plugin/plugin.json` / `commands/todo.md` / `LICENSE` / `README.md` の4ファイルだけを直下に置いたブランチを `scripts/build-directory-branch.sh` で生成する（README の原本は `plugin-dist/README.md`）。スクリプトは拡張子・先頭の `#!`・256 KiB 未満・UTF-8 と NUL バイト・資格情報を連想させる文字列を検証し、1つでも違反すれば何もコミットしない。履歴は書き換えず、2回目以降は新しいコミットを積む。push はしない。
- `.claude-plugin/plugin.json` の version を 2.10.1 にし、description から CLI mode (todo.sh) の言及を外した（プラグインとして働くのは `commands/todo.md` と GitHub MCP のみのため）。CLI 版の使い方は従来どおり README の手動インストールを参照。
- プラグインのアイコン `.claude-plugin/icon.png`（512×512 の PNG。PWA と同じ絵柄）を追加し、`directory` ブランチの配布物に含めるようにした（Directory の「No icon」警告への対応）。`scripts/build-directory-branch.sh` は、アイコンについて PNG の署名・512〜2048 px の正方形・2 MB 未満・zip データを含まないことを検証する。

---

## [v2.10.0] - 2026-11-01

### Added

- `TODO_TIMING=1` を設定すると、`run` / `api` サブコマンドの実行後に実行時間の内訳を stderr へ1行出力するようになった（Issue #455）。既定（未設定時）は挙動・出力とも一切変化しない（オプトイン方式）。出力例: `[timing] total 842ms (github 780ms / parse 12ms)`。`github` は GitHub API 呼び出しに実際に費やされた壁時計時間で、並行呼び出し（`Promise.all` を使う `dashboard`/`today`/`report` 等）は重複区間を1回分に統合して数えるため、値が実時間の合計より水増しされたり `parse`（`total - github`）が負値になったりしない。診断出力のため他の固定英語出力（`api` サブコマンドの JSON・`Usage:` 文字列）と同様、言語設定に関わらず常に英語固定とする。実装上の注意点として、多くのバリデーションエラーは Promise チェーンではなく `process.exit()` を直接呼んで即終了するため、`.finally()` ではこれらの終了経路を捕捉できない（実機確認）。`process.on('exit', ...)` を使うことで、正常終了・エラー終了（`.catch()` 経由）・`process.exit()` 直接呼び出しのいずれの経路でも1回だけ出力されるようにしている。GitHub API 呼び出しの計測は Octokit インスタンスの各メソッドを `Proxy` の `apply` トラップで包む方式で行う（`.endpoint`/`.defaults` という Octokit 内部が参照する関数プロパティを保持するため。単純な関数再代入によるラップはこれらを失わせ、`TODO_TIMING=1` を付けた途端に実 GitHub API 呼び出しそのものが機能停止する不具合があったため、この方式に修正した。詳細は DEVELOPMENT.md 参照）
- `routine` ラベルとチクラーファイル（tickler file）の説明を `todo.md` / `todo-manual.md` / `README.md` / `README.ja.md` に新設した（Issue #1883）。いずれも実装は存在するのに文書での説明が実質ゼロだった。(1) `routine` は `GTD_LABELS` で `next` / `waiting` / `someday` / `reference` と同格の一級カテゴリとして定義され、`today` / `dashboard` の専用表示区分・`list` の遅延マーカー・ステータスラインのカウントという専用ロジックを持つが、`todo.md` の frontmatter に列挙されるのみで本文の説明が4文書とも存在しなかった。`todo-manual.md` の「引き出しの種類」を5つから6つへ構成変更し、「6. 応用機能」に `today` / `dashboard` の3段階表示（今日のルーティン / ルーティン未実施 / 要確認）と判定基準を説明する節を新設した。あわせて `README.md` / `README.ja.md` の Features が `routine` を欠いたまま「6 categories」と件数を断言していた誤りを 7 に訂正した。(2) チクラーファイルは `--activate` / `--before` / `--depends-on` / `--resume-condition` / `review-someday` が個別コマンドとしてバラバラに並ぶだけで、「これらが1つの GTD プラクティスの実装であり、予約の実行役が `promote` である」ことに文書から到達できなかった。`todo-manual.md` に統合説明の節を新設し、`todo.md` には要点のみを置いた。個別の未掲載オプション（`tag rename` / `--before` / `--depends-on` / `--resume-condition` / `activate` 簡略形 / `promote` 単体行）も各文書へ補った

- 個別フラグ6件（`--actual` / `--due-offset` / `--group` / `--label` / `--no-due` / `--no-estimate`）の説明を、掲載が漏れていた文書へ補った（Issue #1884）。実装が持つフラグ20件を `todo.md` / `todo-manual.md` / `README.md` / `README.ja.md` の4文書と突き合わせ、欠落していた17箇所を埋めたもの。`--label`（`add` に任意の汎用ラベルを付与する。存在しなければ色 `EDEDED` で自動作成される）は4文書とも未掲載だった。あわせて実装から確認した2点を注記した: `--label` で作成したラベルは `/todo label list` に現れない（`label list` は `@` で始まるコンテキストラベルのみを対象とするため。確認は `/todo show` または GitHub 側のラベル一覧で行う）、`--no-due` は `--group` と同時指定した場合に優先される
- `#tag`（ハッシュタグ形式のラベル）の説明を4文書に新設した（Issue #1884）。`@ctx` が「どこで・何があるときにできるか」という場所・状況の軸であるのに対し、`#tag` は案件や人物など自由な分類軸を表すもう一系統のラベルで、`add` 時のトークン指定・`tag` / `untag`・`list #タグ名` でのフィルタの4経路から使える。実装は以前から存在し `help` にも `@ctx/#tag` と出ていたが、4文書での言及は0件だった。タグ名を数字のみにできない制約（`#42` のような Issue 番号参照との衝突を避けるため）と、`@` も `#` も付けないトークンが後方互換でコンテキスト扱いになる挙動もあわせて記載した
- `/todo add` で `--recur` を指定し `--due` を省略した場合、初回 `due` を自動算出するようになった（Issue #1950）。`due` が未設定の `routine` Issue は `/todo today` のどのセクションにも表示されないという構造的な欠陥があり（表示ロジックが `due` の有無で分岐するため、`due` が空だとどの分岐にも該当しない）、一度も `done` を打つ機会がないまま存在に気づけなくなる問題があった。新設した `firstDueFromToday()` が recur パターンから「`today` を含む、`today` 以降で最初の該当日」を算出する: `daily` / `weekly`（無サフィックス）/ `monthly`（無サフィックス）は `today` 自身、`weekdays` は土日なら翌月曜、`weekly:<曜日>` / `monthly:<日>` は該当日が `today` 以降に来るまで進める（該当日がその月に存在しない場合は月末にクランプし、既存の `next-due` と同じ警告を出す）。**`--due` を明示指定した場合は上書きしない**。GTDカテゴリでは分岐しないため、`routine` 以外（`waiting` 等）で `recur` を使う場合にも同様に働く
- `todo-engine.js` の内部整理（挙動を変えない抽出）で、変更前後の出力が一致することを確かめる差分ハーネス `tests/tools/engine-diff-harness.js` を追加した（Issue #2102 R3）。stdout / stderr / 終了コード / スタブの呼び出しログ / HOME 配下のファイルを日英で比較する。HOME の隔離とスタブ指定が効いていなければ1件も実行しない。あわせて `tests/run-tests-write.sh` に §W58 を追加し、既存テストが届いていなかった分岐（`template use` / `migrate sub-issue` / `link` の親 project 確認の失敗、絵文字なし GTD ラベルを持つ Issue の `move` / `promote` / `done` による昇格、`promote-project` と優先度ラベル付け替えの API 呼び出し順、ctx / tag ラベル作成時の色、`--body-file` に読めないパスを渡したとき、`bulk` の番号列に数字でない語が混ざったとき、`show --json` / `list --json` の出力全体）の現状を固定した。エンジンの挙動は変えていない
- `process.exit(1)` を例外に置き換える内部整理（Issue #2102 R5）の前準備として、テストだけを追加した。エンジン本体は変えていない。(1) 差分ハーネスに `--coverage-exits` と `--coverage-from <dir>` を追加した。旧エンジンの `process.exit(` の呼び出し箇所（119）ごとに、いずれかのケースで実行されたかを行番号・関数名つきで一覧にする（`--coverage-lines` は行の先頭で判定するため、`if (...) { write; process.exit(1); }` の1行形では分岐の到達を取り違える）。(2) ハーネスのコーパスに `x` 系列を追加し、ハーネス単独で 119 箇所のうち 118 箇所に到達するようにした（残る1箇所 `runAdd` の `--activate` の正規化失敗は、`normalizeDue` が解釈できない語をそのまま返すため到達できない）。直接サブコマンド（`validate` / `template` / `view` / `extract-issue-fields` / 未知コマンド）、ガード4種、`run` 層の引数不足・検証エラー・取得後のエラーを含む。(3) `tests/run-tests-write.sh` に §W60 を追加し、`bulk done` の途中で壊れた `recur:` に当たると全体が止まる（終了コード 1・集計行なし・後続は未処理）現状と、`api done-issue` の recur エラー表示を固定した。あわせて、`try` / `catch` が `process.exit` 箇所に届くのは `api` の本体と `bulk done` のループだけで、`bulk move` / `tag` / `untag` / `priority` のループは API の失敗を `item_error` にして続行する（終了コード 0）ことをテストで確かめた

### Changed

- `report` が、期間内に閉じた Issue を取りこぼさないようにした（Issue #2138）。従来は、クローズ済みの Issue を作成日の新しい順に 200 件だけ取得して、その中から期間内に閉じたものを数えていた。そのため、`report 90d` のように期間内に閉じた Issue が 200 件を超えると、警告なしに件数が欠けていた。古く作られて最近閉じた Issue は後ろの順番にあるため、200 件を超えていなくても数えられないことがあった。今後は、期間の開始日（の1日前）以降に更新されたクローズ済み Issue をすべて取得し、閉じた日時で数える。取得の上限は 3000 件（1年分程度のクローズ済み Issue を収める値）。上限で取得を打ち切ったときは、標準エラー出力に「クローズ済み Issue の取得が上限の 3000 件に達したため、このレポートの完了件数は実際より少ない可能性があります。期間を短くすると正確に集計できます。」（英語は `Closed issue fetching reached the limit of 3000, so the completed counts in this report may be lower than actual. Use a shorter period for exact counts.`）と出す。期間が長いほどリクエストの数が増える（100 件ごとに 1 回）。`dashboard` / `today` / `stats` / `archive list` / `api list-issues --state closed` のクローズ済み Issue の取得は変わらない。
- 値を取るフラグ（`--due` / `--note` / `--actual` / `--desc` / `--outcome` など）の値が欠けていたり、書き方が違ったりした入力を、黙って進めずにエラーで止めるようにした（Issue #2134）。従来は次の入力が、エラーも出さず GitHub への書き込みまで進んでいた。(1) `--actual=2h` / `--note=memo` / `--due=2026-11-01` のように `=` でつないだ書き方: 値だけが捨てられていた（`done 42 --note=memo` はコメントなしで完了、`edit 42 --due=2026-11-01` は何も変えずに「updated」と表示、`comment 42 --body=memo` は本文に `--body=memo` という文字列が投稿された）。(2) 値のかわりに別のフラグを書いた入力: 次のフラグが値として取り込まれていた（`done 42 --note --actual 1h` はコメント本文が `--actual` になり、`1h` は捨てられて完了。`add ... --depends-on --zzz` は本文に `depends_on: #--zzz` が書かれた）。(3) `promote-project <N> --outcome` で値が欠けたとき: タイトルの変更だけが省かれて、昇格は進んでいた。(4) `bulk done 42 -x` のように `-` で始まる語が混ざったとき: 黙って無視して完了していた。今後は、いずれも書き込みを1回も行わずに終了コード 1 で止める。`=` の書き方と別フラグはいずれも「不明なフラグです: ...」、`--outcome` の値欠けは「--outcome には値が必要です」、`bulk done` の `-` 始まりの語は従来の「この語は使えません」のエラーになる。空白で区切った正しい書き方（`--actual 2h` / `--note "memo"` / `--actual 43` のような数字の値）、`add` / `comment` / `rename` など自由記述を持つコマンドの本文に含まれるフラグの字面（`"see --foo"` のように空白を含む文章、`comment 42 --foo=bar` の本文）は、従来どおり通る。自由記述を持たないコマンド（`done` / `move` / `edit` / `bulk` / `list` など）では、未知のフラグ名の `--typo=値` も不明なフラグとして止める。

- `api` サブコマンドと `run api` の出力（stdout の JSON 内の文言と stderr）を、`LANG_ENV` に関わらず英語固定にした（Issue #2136）。`api` は他プログラムが読む機械向けインターフェースで、もともと英語固定の方針だったが、`api done-issue` が呼ぶ共有関数（`recur:` の検証、次周期 Issue の作成、`depends_on` の昇格、プロジェクトの昇格候補ヒント、月末へのクランプや取得上限の警告）と、`api move-gtd` の3種のエラー、401（認証拒否）の案内、`run api` のリポジトリ未設定エラーは、日本語モード（`LANG_ENV` 未設定）で日本語が出ていた。たとえば `recur: weekly:INVALID` の Issue に `api done-issue` を実行すると、従来は `エラー: weekly の曜日サフィックスは ...` が出ていたが、今後は `Error: weekly day suffix must be one of mon/tue/wed/thu/fri/sat/sun (lowercase 3-letter)`（既存の英語メッセージと同じ文）が出る。`done-issue` の JSON の `recurLine` / `otherLines` も同様に英語になる。エラーの終了コード・出力の行数・`LANG_ENV=en` の出力は変わらない。CLI（`api` / `run api` 以外のコマンド）の日本語出力は変わらない。`api` / `run api` を受けた入口で出力言語を英語に切り替える方式なので、日本語と英語が二重に出ることはない。Web 版が `engine` の stderr を表示用に取り込む場合は、日本語だった文言が英語に変わる。

- 開いている Issue を取得する上限を 200 件から 1000 件に引き上げた（Issue #2130）。従来は、open の Issue が 200 件を超えると `dashboard` / `today` / `stats` / 絞り込みなしの `list` などで古い Issue が一覧に出なかった。1000 件まで取得するので、現状の件数（100 件台）では挙動は変わらない。上限で取得を打ち切ったときは、必ず標準エラー出力に警告を出す。文言は「古いタスクのクローズを推奨します」をやめ、「オープン Issue の取得が上限の 1000 件に達したため、この一覧にはすべての Issue が表示されていません。」（英語は `Open issue fetching reached the limit of 1000, so this list does not show all open issues.`）に変えた。従来は取得件数がちょうど 200 件のときだけ警告していたため、PR が混ざって 200 件をまたぐと、警告なしに一部だけを表示することがあった（今後は上限で切ったとき常に警告する）。あわせて `api list-issues` も、`--state` と `--limit` を指定しないとき（open のみ。Web 版などが使う呼び出し）は 1000 件まで返す。`--state closed|all` と `--limit` 指定時の上限は従来の 200 件のままで、`api list-issues` が警告を出さない点も変わらない。上限を超える件数でなければ、取得のためのリクエストの数も変わらない（200 件ちょうどのときだけ、続きがないことを確かめる空のページを 1 回余分に取得する）。

- 入力が不正でエラー終了するとき、その前に GitHub への書き込みが残らないようにした（Issue #2135）。従来は、検証が書き込みの後にあったため、エラーで終わっても書き込みだけが残ることがあった。今後はエラーの場合に書き込みを1回も行わない。エラーの文言と終了コードは変わらない。対象: (1) `add` の `--before` / `--activate` / `--body-file` が不正なとき、`@ctx` / `#tag` / 優先度 / `--label` のラベルが作られていた。(2) `done` の `--note` が空または長すぎるとき、actual の更新と完了（close）が済んだ後でエラーになっていた。(3) `move` の `--note` が空または長すぎるとき、GTD ラベルの付け替えが済んだ後でエラーになっていた。(4) `promote-project --outcome` のタイトルが不正なとき、`📁 project` ラベルの作成と GTD ラベルの付け替えが済んだ後でエラーになっていた。(5) `tag` / `bulk tag` で 2 個目以降のラベル名が不正なとき、1 個目のラベルだけが作られ「新規ラベル」の行が出ていた。(6) `done` / `bulk done` で、`recur:` が壊れた Issue に `--actual` を付けたとき、actual だけが更新されていた（エラー自体は従来どおり）。副作用として、エラーのときに従来出ていた「完了しました」「移動しました」「新規ラベル」などの成功行は出なくなる。複数のエラーが重なったときは、検証が前に出るため先に出るエラーが変わる場合がある（例: 存在しない Issue に不正な `--note` を付けた `done` は、取得エラーでなく `--note` のエラーになる）。
- `bulk done` で、`recur:` の書式が壊れた Issue に当たったときの動きを変えた（Issue #2102 R5 PR-4）。従来は、その Issue でエラーを出して終了コード 1 で全体を止め、後ろの Issue は処理されず、`✅ N completed` の集計行も出なかった。今後は、その Issue だけを `#番号 error: ...` の行として報告し（Issue は閉じず、次周期の Issue も作らず、そのまま残る）、残りの Issue の処理を続け、集計行に `(errors: N)` を付けて終了コード 0 で終わる。ほかの失敗での `bulk done` の動きと同じになった。エラーの文言は標準エラー出力にも1行出るため、ターミナルでは同じ文が2回見える。`done` 単体と `api done-issue` は変わらない。終了コードで `bulk done` の成否を判定しているスクリプトがある場合は、集計行の `errors` を見るようにしてほしい。
- `todo-engine.js` の失敗時の終わり方を内部で整理した（Issue #2102 R5 PR-1〜PR-3。挙動は変わらない）。バリデータ・ガード・`run` ハンドラが失敗時に `process.exit(1)` を直接呼ぶ代わりに、stderr へ書いてから例外（`exitWith()`）を投げ、トップレベルの `main()` と `api` / `run` の `.catch` が終了コード 1 に変換して `process.exit` で終わる。stderr の文言・行の順序・終了コード・`[timing]` 行は従来と同じで、変更前後の出力一致を差分ハーネス（499 ケース）で確かめた。これにより、異常系をプロセス内（`require()` したエンジン）から呼んで検査できるようになった。`tests/run-tests.sh` に §58〜§60 を追加した（§60 は `process.exit(1)` の再混入をソース走査で検出する）。書き込みの後で検証が走る既存の順序（`add` の `--before` / `--activate` の検証、`done` / `move` の `--note` の検証、`promote-project` のタイトル検証）はそのまま。
- `bulk done` の `--actual` に解釈できない値（例: `--actual xyz`）を渡したとき、何も処理せずエラー終了するようにした（Issue #2102 R3 PR-B J1）。従来は値を黙って捨て、対象の Issue を閉じたうえで actual を書き込まず、`✅ N completed` で終了コード 0 だった。今後は API を1回も呼ばずに `Error: Time must be in 30m / 1h / 1h30m format` を出して終了コード 1 になる（単体の `done --actual` と同じ）。正しい値（`--actual 2h` 等）の挙動は変わらない
- `done` の `--actual` の検証を、Issue の取得より前に移した（Issue #2102 R3 PR-B J2）。正しい値の挙動と、Issue が存在して値が不正な場合の出力は変わらない。Issue が存在せず、かつ値も不正な場合（`done 99999 --actual xyz`）は、従来は取得エラー（`Not Found` 系）で終了コード 1 だったのが、`Time must be in ...` のエラー（終了コード 1）になる。API の呼び出しが1回減る
- `bulk done` / `bulk tag` / `bulk untag` で、番号の並びに数字でない語が混ざっていたら、何も処理せずエラー終了するようにした（Issue #2102 R3 PR-B J12）。番号は先頭から数字だけの語を集め、最初の数字でない語から後ろは操作の引数として読まれる。そのため従来は、`bulk done 42 43abc 44` が #42 だけを閉じて終了コード 0（`43abc` と `44` は黙って無視）、`bulk tag 42 43abc @x` が `@43abc` というコンテキストラベルを作って #42 に付けて終了コード 0 だった。今後は書き込み系の API を1回も呼ばず、終了コード 1 になる。判定は操作ごとに違う。**`bulk done`**: 番号（数字だけの語）と `--actual <時間>` 以外の語が1つでもあればエラー（`bulk done 42 abc`、`bulk done 42 --actual 2h 44`＝フラグの後ろの番号、`bulk done 42 43abc 44` はいずれもエラー。`bulk done 42 43 --actual 2h` は従来どおり処理される）。**`bulk tag` / `bulk untag`**: 番号の直後の語が数字で始まる（`43abc` のように番号のつもりで打ち間違えた語）ときだけエラー。そのため `bulk tag 42 4home` のように数字で始まる名前を `@` なしで書いたコンテキストもエラーになる（`@4home` と書く）。数字で始まらない語（`bulk tag 42 home` → `@home`）の扱いは変わらない。`bulk move` / `bulk priority` は従来からエラーになるため変わらない
- `promote-project` で、`📁 project` ラベルの存在確認・作成を、旧 GTD ラベルの削除より前に行うようにした（Issue #2102 R3 PR-B J4）。正常系の出力・終了コードは変わらず、API の呼び出し順だけが変わる。ラベルの取得や作成が失敗したときは、従来は旧 GTD ラベルだけが外れて project ラベルの付かない Issue が残ったが、今後は何も変えずにエラー終了する
- `priority` と `edit --priority` で、優先度ラベルの存在確認・作成を、旧優先度ラベルの削除より前に行うようにした（Issue #2102 R3 PR-B J5。`bulk priority` と同じ順）。正常系の出力・終了コードは変わらず、API の呼び出し順だけが変わる。ラベルの取得や作成が失敗したときは、従来は旧優先度ラベルだけが外れた状態で終了した（`edit` では本文も更新されなかった）が、今後は何も変えずにエラー終了する
- `show <N> --json` の `labels` が、`schema` の説明（「GTD絵文字なし正規化済み」）どおり、`list --json` / `search --json` と同じ正規化済みの名前になった（Issue #2102 R3 PR-B J7）。**`labels` の形が変わる**: すべての Issue で、`"🎯 next"` は `"next"`、`"📁 project"` は `"project"` になる（`@ctx` / `#tag` / `p1` 等は変わらない）。`show --json` の `labels` を読んでいる外部のスクリプトは、絵文字付きの名前との比較を短縮名へ直すこと。あわせて、絵文字なしの GTD ラベル（`next` 等）だけを持つ Issue では、`gtd` が `null` から `"next"` になり、`tags` から `next` / `project` が消える。通常表示（`--json` なし）も同様に、`GTD Category: (uncategorized)` が `GTD Category: 🎯 next` になり、`Other Labels` から `next` / `project` が消える。絵文字付きラベルの Issue の `gtd` / `tags` / 通常表示、`labels` 以外のフィールド、キーの順序、終了コードは変わらない
- `template save <名> from <#>` のタグ抽出も、正規化したラベルで判定するようにした（Issue #2102 R3 PR-B J8）。絵文字なしの GTD / project ラベル（`next` 等）を持つ Issue から保存したとき、従来はテンプレートの `tags` に `"next"` などが入り、後の `template use` で `next` という名前のタグラベルが付いていた。今後は入らない（絵文字付きラベルの Issue から保存した場合と同じ内容になる）。ほかの入力では変わらない

- Issue 番号の引数が、数字だけで構成された 1 以上の整数でなければエラーになるようにした（Issue #2132）。従来は位置引数を `parseInt` で数値化してから検証していたため、`42abc`・`4.2`・`0x10`・`1e3`・` 42`（前置空白）・`+42` が 42・4・16・1・42・42 という別の Issue 番号として受け付けられ、たとえば `/todo done 21O4`（0 を O と打ち間違え）が #21 を閉じていた。対象は番号を位置引数で受け取る全経路（`done` / `close` / `move` / `comment` / `edit` / `due` / `desc` / `recur` / `link`（2つの番号）/ `rename` / `priority` / `tag` / `untag` / `activate` / `review-someday` / `promote-project` / `unlink` / `archive reopen`、`api` の番号を取る11サブコマンド）。エラー文言・出力順・終了コードは、従来エラーになっていた入力では変わらない（番号が足りない・0・負数は従来どおり各コマンドの Usage か `正の整数が必要です`）。変わるのは「別の番号として受け付けていた入力がエラーになる」ことと、`show 0` が（API を呼ぶ前に）Usage エラーになることだけ。先頭ゼロ（`042` は 42）は数字だけなので従来どおり受け付ける。先頭 `#` は従来どおり `show` と `--depends-on` だけが受け付ける。`--project` / `--depends-on` / `template save ... from` / `bulk` の番号は従来から厳密だった。共通の検証関数 `parseIssueNumberArg` / `assertIssueNumberArg` を新設して各経路をそこへ寄せた。`tests/run-tests-write.sh` §W57 が全経路に不正な番号を渡し、exit≠0・エラー文言あり・書き込み系 API 0件を確かめる
- 先頭語が既知コマンド名の複数語を1つの引数として `add` なしで渡した場合（例: `"list next"`）、Inbox へ追加せずエラー終了するようにした（Issue #2131）。シェルでコマンド文字列が1引数にまとまると、従来は未知コマンド判定をすり抜けて Issue が作られていた。`add inbox "<タイトル>"` や `<GTD> <タイトル>` の明示経路、先頭語がコマンド名でない英字タイトル・日本語タイトルの挙動は変わらない
- 読み取りコマンドの GitHub API 待ちを短縮した（Issue #2111）。表示内容（stdout / stderr / 終了コード）は変えない。(1) `list <GTD>`（`next` / `waiting` / `someday` / `inbox` / `routine` / `reference` / `project`。`@ctx` / `#tag` / `p1` 等・`--json` / `--group` / `--no-due` / `--no-estimate` との併用を含む）は、open 全件を取得して手元で絞る代わりに、そのカテゴリのラベルで GitHub 側に絞り込んで取得する。GTD ラベルには絵文字付き（`🎯 next`）と絵文字なし（`next`）の2種が同一カテゴリとして扱われるため、`normLabel()` が同じカテゴリに寄せる全ての名前を別リクエストで同時に取得し、Issue 番号で重複排除して合流する（別名の一覧は `GTD_DISPLAY` / `normLabel` から導き、ハードコードしない）。どちらかの取得が失敗した場合は、欠けた一覧を正常結果として表示せずエラー終了する。(2) 全件が必要な `dashboard` / `today` / `stats` / `report` / `eisenhower` / 絞り込みなしの `list` / `list project <N>` は、open の1ページ目と2ページ目を逐次ではなく同時に要求する（200件の上限警告の判定は従来と同じ）。**挙動の差が出る境界**: open がちょうど200件以上のとき、従来の `list <GTD>` は全件取得が200件で打ち切られ「上限に達しました」警告を出していた（201件以上では古い Issue がカテゴリ一覧から欠落した）。今後は絞り込み取得のためこの警告が出ず、カテゴリ内の Issue は欠落しない。書き込み系コマンド（`done` / `tag rename` 等）と `view use` は従来どおり全件を逐次取得する

- `todo.sh` がコマンド実行のたびに `~/.claude/{inbox,next,waiting,someday,routine,projects,reference}-count` の7ファイルを更新する処理をやめた（Issue #2106）。この処理は実行後に毎回 `gh issue list --limit 500` を呼んでいたため、コマンド本体の所要時間に関係なく約1.2秒が上乗せされていた。7ファイルの読み手は本リポジトリ内にも既知の利用箇所にも存在せず、ステータスライン（`statusline-command.sh`）は別キャッシュ `~/.claude/gtd-counts-cache` を自前で取得して使うため影響を受けない。**ユーザーから見える変更**: `~/.claude/*-count` は更新されなくなった（既存ファイルは古い値のまま残る。不要なら削除してよい）。件数が必要な場合は `todo.sh counts` を使う（従来どおり GTD 7カテゴリの件数を出力する）。`counts` コマンドと `_todo_fetch_counts` 関数は変更していない
- `todo-engine.js` を `require()` しても何も実行されないようにし、純粋関数・定数・run ハンドラを `module.exports` で公開した（Issue #2102 R1）。従来はファイル読み込みの途中でトップレベルの `switch` が `process.argv` を読んで走っていたため、読み込んだだけで `Unknown command` を出して終了していた。ディスパッチャを `main()` に包み、ファイル末尾の `if (require.main === module) main();` から呼ぶ。あわせて、ファイル後半の `const`（`ADD_USAGE` 等）が初期化される前にディスパッチャが走る TDZ（初期化前参照）の制約が解消した。コマンドラインからの実行（直接サブコマンド・`run` / `api`）の stdout / stderr / 終了コードは変わらない（例外: 入力不備でエンジンが未捕捉例外を出す場合のスタックトレースは、フレームに `main` が加わりパスも変わる）

- コマンドごとの仕様（`Usage` 以外の、`parseArgs` 由来で読むフィールド・未知フラグの許可リストとヒントの種類・余剰引数の検査方針・help のキー・予約語としての登録）を、`todo-engine.js` の宣言表 `COMMAND_SPECS` に集めた（Issue #2102 R2）。ユーザーから見える挙動（stdout / stderr / 終了コード）は変えない。(1) 手で同期していた表のうち、未サポートフラグのヒント文に出すコマンド一覧 `FLAG_SUPPORTED_BY` と、予約語タイトル誤爆ガードの語彙 `RESERVED_TITLE_GUARD_COMMANDS` を、この表から導出するようにした（コマンドを足したときの更新漏れが起きない）。(2) `list` が自前で解釈する `--group` / `--no-due` / `--no-estimate` の許可リストと判定を、1つの対応表にまとめた。(3) 各コマンドが「どの位置で未知フラグ・未サポートフラグ・余剰引数を検査するか」を表に宣言し、その宣言どおりにガードが配線されていることを子プロセスで実行して確かめる適合テストを追加した（`tests/run-tests-write.sh` §W56。ガードの呼び忘れ・取り違えを検出する）。表に宣言した結果、ガードを持たないまま残っている経路（`dashboard` / `today` / `eisenhower` / `stats` / `help` / `schema` / `promote` / `weekly-project-audit` が受け取る引数、`archive list` / `archive reopen` / `report` / `view list` / `view delete` / `view use` の後続トークン等）が一覧で確認できる。これらを塞ぐと挙動が変わるため本変更では塞いでいない。
- `todo-engine.js` の内部整理（挙動を変えない抽出、Issue #2102 R3 PR-A）。重複していた処理を7つのヘルパにまとめた: 完了フロー（`completeIssue`）、GTD ラベルの付け替え（`swapGtdLabel`）、優先度ラベルの付け替え（`replacePriorityLabel`）、`@ctx` / `#tag` ラベルの作成と色の定数化（`ensureCtxLabel` / `ensureTagLabel`）、親 project の取得と判定（`fetchParentProject`）、`--body-file` の読み込み（`readBodyFileOrExit`）、body の `reviewed_at` / `recur` / `project` の読み取り（`getReviewedAt` / `getRecurValue` / `getBodyProjectNum`）。stdout / stderr / 終了コード / GitHub API の呼び出し順は変わらない（差分ハーネスで新旧の一致を確認済み）。

- `todo-engine.js` の `api` サブコマンドの重複を整理した（挙動を変えない内部整理、Issue #2102 R6）。`api list-closed` のページング取得と整形を `run` 層の `fetchRecentClosed()` に、`api create-comment` の本文の正規化と長さ・空の判定を新設した `sanitizeCommentBody()`（`run` 層の `createCommentSanitized()` と共用）に寄せた。`api list-issues` の上限にあった直書きの `200` は `MAX_OPEN_ISSUES_LIMIT` に一本化した。出力 JSON の形・英語のエラーメッセージ・`ok` / `created` / `exists` などの戻り文字列・終了コード・GitHub API の呼び出しは変わらない（外部から `api` を呼ぶ利用者への影響なし）。`api list-issues` は `--state` / `--limit` と、200 件で警告を出さずに打ち切る挙動を外部向けに持つため、`fetchAllOpen()` には寄せていない。差分ハーネスに `api` のケースを25件、`tests/run-tests-write.sh` に §W59 を追加した。

- `add --project N`（`next <title> --project N` 等を含む）の親検証を Issue 作成の前へ移した（Issue #2102）。親が `📁 project` でない場合、従来は Issue を作成したうえでエラー終了（exit 1）していたため孤児 Issue が残っていたが、今後は何も作らずに exit 1 する。親の取得失敗（ネットワーク断等）は従来どおり警告して作成を続行する。
- `/todo comment` の未知フラグエラーが、日本語モードで日本語表示になった（Issue #1921）。`comment` は #1919 の修正時に `Error: unknown flag: --xxx` を英語ハードコードで出しており、日本語モードでも英語のまま表示されていた。他コマンドと文言を揃えるため `add` と同じメッセージ定義（`エラー: 不明なフラグです: --xxx`）へ寄せ、あわせて「本文全体を1つの引数としてクォートしてください」というヒント行を1行追加した。**ユーザーから見える出力が変わる唯一の後方非互換な変更**のため `Fixed` ではなくここに記載する。英語モード（`LANG_ENV=en`）の本文は従来と完全に一致する（ヒント行が1行増えるのみ）。エラーになる条件・exit code・API を呼ばないことは変わらない
- `runList()` の `extra` 走査ループから `@` 始まりトークンの判定分岐を削除した（Issue #1934 パート3）。**これは挙動の変わらないデッドコード削除である**。`parseArgs()` が `@` 始まりトークンを無条件に `parsed.contexts` へ消費するため、この分岐は構造的に到達不能だった（実測で確認）。一方、当初 Issue が同じくデッドコードと記述していた `#` 始まり分岐は、`parseArgs()` の `#tag` 消費条件に「空白を含まない」という制約があるため、**空白を含む `#` トークン**（例: `list "#1299 タイトルの続き"`）が到達しうることが判明し、削除しなかった（削除するとこの入力が「エラー終了」から「黙って無視」に変わってしまう。挙動変更のためスコープ外）。回帰テストとして `tests/run-tests-write.sh` に §W30（4ケース）を新設した。全1869件PASS（書き込み系922/922）
- `listSubIssues()` を `fetchAllOpen()` と同型のページング実装に変更した（Issue #1881）。**これは現時点で挙動の変わらない防御的な変更である**。GitHub の sub-issue は現行仕様で「親1つにつき最大100件」（公式ドキュメント "Adding sub-issues" に明記。2026-08-23 確認）のため、従来の `per_page: 100` の単発リクエストでも常に全件を取得できており、欠落は発生していなかった。この上限が将来引き上げられた場合に黙って欠落しないよう、あらかじめページングに寄せておくもの。無限ループ防止用の上限として `MAX_SUB_ISSUES_LIMIT`（500件）を新設し、到達時は `warn.sub_issue_list_limit` で警告する（ja/en）。この結果は4箇所が使うため、仮に欠落するとどれも静かに誤動作する: (1) `addSubIssue()` の422判別（既登録の子を「未登録」と誤判定し `error` に計上）、(2) `/todo list project <N>`（子一覧から欠落）、(3) `/todo unlink`（食い違いと誤判定し `--force` を要求）、(4) `weekly-project-audit`（棚卸しの走査対象から漏れる）。取得失敗時に `[]` を返す既存仕様（成功と失敗を区別しない）は本Issueのスコープ外として維持した

### Fixed

- `来週` / `来月` / `今週末` の `--due` 日付表現の説明が、実装の挙動と食い違っていたのを修正した（Issue #2009。#2004 で判明した「記載どおりの意図と違う挙動を選んでしまう」型の誤記が、`来週`/`来月` は記載そのものが実装と異なるためより起きやすいと判断し着手）。`normalizeDue()`（`todo-engine.js:973-975`）を基準日を変えて実測したところ、`来週` は `add(d(), 7)`（単純な+7日。曜日は変わらない）、`来月` は `addMonths(d(), 1)`（同じ日を翌月へ）であり、「月曜」「1日」へ丸める処理は存在しなかった。一方 `todo.md` / `docs/todo-manual.md` / `README.md` は「来週月曜」「来週の月曜日」「来月1日」と記載していた（`README.ja.md` の該当2行は元々実装どおり正しく、修正不要）。記載を実装に合わせる方針（実装変更は既存Issueの期日設定の後方互換を壊すため見送り）で、`来週`→「+7日（同じ曜日）」、`来月`→「翌月の同じ日」へ表現を統一した。あわせて `今週末`（`dow===6?0:6-dow` で土曜実行時は当日を返す）の説明「次の土曜日」も、未来を含意し誤読を招くため「今週の土曜日（土曜なら当日）」へ訂正した（`docs/todo-manual.md` / `README.ja.md` / 英語版 `README.md` の `this weekend` = "Saturday of this week (today, if today is Saturday)"）。実装（`todo-engine.js`）自体の変更はない。修正対象は `todo.md`（SSoT・production）/ `docs/todo-manual.md` / `README.md` / `README.ja.md` の4ファイル
- `/todo comment` が `--body-file` / `--body` に対応しておらず、しかも未知の `--` フラグを黙って本文として投稿していた不具合を修正した（Issue #1919）。従来の `runComment()` は `tokens[1]` だけを本文として読み `tokens[2]` 以降を無条件に捨てていたため、`comment <#> --body-file <path>` を実行すると「--body-file」という**文字列そのもの**が本文として投稿され、`<path>` の指す実ファイルの中身は黙って失われていた（エラーなし・exit 0）。実際にこの経路で誤ったコメントが投稿され、`gh api -X PATCH` での事後修復が必要になった。修正後は `runAdd()` と同じ `--body`（文字列）/ `--body-file`（ファイルパス、優先）に対応しつつ、`--body`/`--body-file` 以外の `--` で始まる引数（既知フラグの値欠落を含む）は本文へ連結せずエラー終了するようにした。既存の位置引数形式（`comment <#> <テキスト>`）は後方互換のためそのまま動作し、単一ハイフンで始まる本文（例: `"- 箇条書き"`）は誤ってフラグ扱いしない。`help.comment` を ja/en とも更新した。回帰テストとして `tests/run-tests-write.sh` に §W26 を新設し、修正前コードでは body が `"--body-file"` というリテラル文字列になることを直接反証する形で検証している。**追補（同日）**: 初版は `--` で始まるトークンを一律未知フラグ扱いにしたため、Markdown水平線（`"--- 区切り線 ---"`）や「`--body` を説明する文章」のような正当な本文まで拒否する副作用があった（実測: exit 1）。判定を `^--[A-Za-z][A-Za-z0-9-]*$`（フラグの字面＝1語・英字始まりのみ）に絞り込み、`--boddy-file` のようなタイポは引き続き検出しつつ、`--` の直後がハイフンや空白・非英字のトークンは本文として扱うよう修正した。位置引数とフラグを同時指定した場合はフラグが優先され位置引数は無視される仕様も回帰テストで固定した。全1445件PASS（書き込み系539/539）
- `/todo add`（および GTD ラベル省略記法・日本語タイトルの暗黙 add 経路）が、引数パーサの解釈できなかった `--` 始まりのトークンを黙ってタイトルへ連結していた不具合を修正した（Issue #1921）。`add next "設計書を書く" --boddy-file /tmp/body.txt` のようにフラグ名をタイプミスすると、エラーも警告も出ないまま「設計書を書く --boddy-file /tmp/body.txt」というタイトル・本文空の Issue が exit 0 で作成されていた（実測で再現確認）。`comment` で修正した #1919 とまったく同じ構造の問題で、値を書き忘れた既知フラグ（末尾の `--due` 等。引数パーサが「次のトークンが存在する」条件を満たさず読み飛ばすもの）や、`--p4` のように似ているが存在しないフラグでも同じ経路をたどる。修正後は、未知のフラグを検出した時点で Usage 行・エラー本文・ヒント行を stderr へ出して終了し、GitHub API を1回も呼ばない（コンテキストラベルの作成より前に検査するため、`@ctx` を併用しても副作用はゼロ）。エラーメッセージは ja/en 両対応で、`--dry-run` のような語をタイトルに含めたい場合の脱出口（タイトル全体を1つの引数としてクォートする）を案内する。判定は #1919 で確定した「フラグの字面＝`--` + 英字始まり + 英数字/ハイフンのみで構成される1語」の線引きをそのまま使うため、Markdown 水平線（`--- 区切り線 ---`）・「`--body` を説明する文章」・単一ハイフン始まり・全角ダッシュ始まりのタイトルは従来どおり通る。実装では判定を `findUnknownFlag(tokens, allowedFlags)` として共通化し、`comment` 側の同一実装もこれを参照するよう統一した（挙動・出力は不変）。回帰テストとして、判定器の単体テスト `tests/run-tests.sh` §51（20アサーション。入力文字パターン・境界値・500要素のパフォーマンス）と、`add` の振る舞いテスト `tests/run-tests-write.sh` §W27（71アサーション。修正前コードでは汚染タイトルでの Issue 作成が起きることを直接反証する形式）を新設した。追加したガードを一時的に外すと §W27 の異常系が確実に FAIL することも実測で確認済み。全1536件PASS（書き込み系610/610）。GitHub への実書き込みは行わず、スタブ経由のみで検証した
- 上記と同じ「引数を黙って捨てる／自由記述へ混入させる」問題が、`add` 以外の13コマンドにも残っていたのを一括で塞いだ（Issue #1921）。症状は3種類ある。**(a) 指定した値が黙って捨てられる**: `due 42 2026-09-10 --note "理由"` の `--note` は効かず、エラーも警告も出ない（`recur` / `link` / `priority` / `bulk move` / `bulk priority` / `label delete` / `label rename` / `template list` / `template show` / `template save from` / `template delete` も同じ構造で、固定位置の引数だけを読んで残りを捨てていた）。**(b) フィルタが黙って無視される**: `list next --no-duee` はタイプミスに気づけないまま全件を表示していた（`done` / `move` / `edit` / `label add` / `template save` / `bulk done` も同様に、引数パーサが解釈できなかったフラグを捨てていた）。**(c) 自由記述へ混入する**: `template use daily --boddy-file /tmp/x` はタイトル「--boddy-file /tmp/x」のゴミ Issue を exit 0 で作り（`add` を経由せず自前で Issue を作るため #1921 の初回修正の網にかかっていなかった）、`rename 42 --boddy-file /tmp/x` は**既存タイトルをフラグ名で上書きして消し**、`desc 42 --boddy-file /tmp/x` は説明欄にフラグ名を追記していた。修正後はいずれも Usage 行・エラー本文・ヒント行を stderr へ出して `exit 1` し、GitHub API を1回も呼ばない（ラベル作成・Issue 取得・一覧取得のいずれにも到達しない）。ヒント行はコマンドの性質で3種類に出し分ける（タイトルを持つ `add` / `rename` / `template use`、本文を持つ `comment` / `desc`、自由記述を持たないその他）。**サブコマンドの「名前の位置」も対象**: `label add --boddy-file` は `@--boddy-file` というゴミラベルを GitHub 上に作り（手動削除が必要）、`label rename --foo new` / `label rename old --bar` は実在ラベルの削除とゴミラベルの作成を同時に行い、`template save --foo next` はローカルの `todo-templates.json` に `--foo` エントリを書き込んでいた。名前を検証する既存バリデータはシェル注入対策の文字集合しか見ておらず、ハイフンを禁止していないためフラグ字面がそのまま通っていた。`label` の `add` / `delete` / `rename`（old / new の両方）と `template` の `show` / `save` / `use` / `delete` について、名前の位置にフラグ字面が来た場合もエラー終了するようにした。**`tag rename` も同じ扱いにした**: `tag rename` は `label rename` とまったく同じ共通関数（`renameCtxLabel`）を呼ぶ第2の入口で、実害も同一（`tag rename old --bar` が `@--bar` を作ったうえで実在の `@old` を削除する）。ガードは呼び出し元ではなく共通関数の冒頭に置き、両経路を1箇所で塞いでいる。**互換性のために意図的に残した3点**: (1) `list` の `--group` / `--no-due` / `--no-estimate` は `list` が自前で解釈するフラグとして許可リストで通す（`--json` は引数パーサより前に除去されるため他フラグと併用でき、`list next --json --group` のような複合形も従来どおり通る）、(2) フラグではない位置引数の余剰（`due 42 今週 金曜` / `priority 42 p1 p2` 等）は従来どおり通す（本件の主題はフラグの取りこぼしであり、位置引数の余剰は別軸のため）、(3) `bulk tag` / `bulk untag` の `-` 始まりトークンは既存の「オプション指定に見えます」エラーのまま変更しない。判定は #1919 で確定した「フラグの字面＝`--` + 英字始まり + 英数字/ハイフンのみで構成される1語」をそのまま使うため、Markdown 水平線や日本語を含む自由記述は誤検知しない。回帰テストとして `tests/run-tests-write.sh` に §W28（200アサーション）を新設し、`tests/run-tests.sh` §51 に許可リストの完全一致判定を固定する2件を追加した。`list --group` を実際に実行する end-to-end テストは本変更が最初となる。追加した全ガードを一時的に無効化して実行し、異常系ケース全件が確実に FAIL することも実測で確認済み（この過程で「ガードを外しても PASS したままのアサーション」を1件見つけて書き換えた）。全1747件PASS（書き込み系819/819）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。あわせて、`label` / `bulk` に残っていた旧 `Usage: run ...` 形式の4本を各コマンドの Usage 文言へ差し替え、同じコマンドから2種類の Usage が出る状態を解消した。`todo.md` と `/todo help` の注記は、**未知フラグをエラーにするコマンドを列挙する**形に改めた（対象外のコマンドと、「別のコマンドでは有効だがそのコマンドが読まないフラグは今も黙って捨てられる」ことを明記）。同時に、実装済みで表に載っていなかった `list` の `--json` と `add` / `edit` / `template save` の `--p1` / `--p2` / `--p3` を引数欄へ追記した
- `parseArgs()` が消費する17種の値付きフラグ（`--due` / `--desc` / `--recur` / `--project` / `--priority` / `--estimate` / `--actual` / `--due-offset` / `--color` / `--activate` / `--before` / `--depends-on` / `--resume-condition` / `--note` / `--body` / `--body-file` / `--label`）のうち、各ハンドラが実際には読まないフラグが、エラーも警告も出さずに値だけ消えていた不具合を修正した（Issue #1934 パート1）。#1921 で導入した `findUnknownFlag()`/`guardUnknownFlag()` は `parsed.extra`（parseArgs が解釈できなかったトークン）だけを検査対象にしており、「フラグの綴りは正しく `parseArgs()` が正常に消費したが、そのハンドラが読まない」という第3の型（`add next "テスト" --note "メモ"` の `--note` は投稿されない、`add ... --actual` / `--color` / `--due-offset` も同様に無視される、`edit 42 --note` も効かない、`list --due 2026-09-10` はフィルタが効かず全件表示される）は検出できなかった。新設した `FLAG_FIELD_MAP`（フィールド名→代表フラグ表記）・`FLAG_SUPPORTED_BY`（フィールド名→実際に読むコマンド一覧）・`findUnsupportedFlagField()`（純粋関数）・`guardUnsupportedFlag()` により、`parseArgs()` を呼ぶ8ハンドラ（`add` / `list` / `done` / `move` / `edit` / `label add` / `template save`のインライン形式 / `bulk done`）それぞれに「実際に読むフィールド一覧」を明示し、それ以外の17フラグ由来フィールドが値ありで渡された場合は Usage・エラー本文（`error.flag_not_supported`、ja/en）・「どのコマンドでは使えるか」のヒント（`error.flag_not_supported_hint`）を出して `exit 1` するようにした。既存の `error.unknown_flag`（タイポ用）とはメッセージキーを分離しており、`--note` が `add` では「不明」ではなく「対象外」であることを区別して伝える。判定は各ハンドラの `guardUnknownFlag(...)` 呼び出しの直後（API 副作用より前）に置いたため、サポート対象フラグとの混在時（例: `edit 42 --due 2026-09-10 --note "x"`）でも部分適用は起きず、エラー終了時は `issues.update` 等の API 呼び出しが0回であることを確認済み。grep による既存呼び出しの全数調査では、本変更により後方互換が壊れる実呼び出しは1件も見つからなかった（ヒットしたのは症状を説明するドキュメント記述のみ）。回帰テストとして `tests/run-tests.sh` に判定器の単体テスト §52（15アサーション）、`tests/run-tests-write.sh` に8ハンドラの振る舞いテスト §W29（64アサーション）を新設した。追加した8箇所のガードを一時的に無効化して実行し、異常系14ケース（W29-1〜11・W29-13〜15）が全件確実に FAIL することも実測で確認済み。全1826件PASS（書き込み系883/883）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。`todo.md` の共通注記と `help.unknown_flag_note`（ja/en）も、この17フラグに限定した形で「黙って捨てられる」から「エラーになる」へ更新した（`@ctx`/`#tag` が読まれない同型の問題は本パートのスコープ外として残る）
- 上記と同じ構造の問題が `@ctx` / `#tag`（`parseArgs()` が消費する位置トークン）にも残っていたのを塞いだ（Issue #1934 パート1.5）。`@ctx`/`#tag` はフラグではなく位置トークンだが、`parseArgs()` が消費した後にハンドラが読まないと値が黙って消える構造は17フラグと同一で、`done` / `move` / `edit` / `label add` / `bulk done` はいずれも `parsed.contexts`/`parsed.tags` を一切読んでいなかった（`add` / `list` は元から両方読んでいる）。`FLAG_FIELD_MAP`/`FLAG_SUPPORTED_BY` に `contexts`（代表表記 `@ctx`）/`tags`（代表表記 `#tag`）を追加し、`guardUnsupportedFlag()` の対象を17フラグから19フィールドへ拡張した。実装コードを直接確認したところ、`template save`（インライン形式）は `parsed.contexts` は読む（`@ctx` は使える）が `parsed.tags` はこの分岐のどこからも読んでいない非対称が既存コードに存在した（`template save tmpl next #tag` は従来 exit 0 で `#tag` が黙って消えていた）。この非対称を tags 側の実装を直して解消するかはスコープ外の判断とし、今回は `contexts` のみを対象に加えて `#tag` は引き続き「使えません」エラーとした（tags を読むよう実装を変えると挙動追加になるため）。呼び出し元リポジトリ全体の grep 全数調査では、本変更により後方互換が壊れる実呼び出しは1件も見つからなかった。回帰テストとして `tests/run-tests.sh` §52 に4アサーション、`tests/run-tests-write.sh` §W29 パート1.5 に12ケース（異常系8・境界値1・i18n1・正常系3、37アサーション）を新設した。追加したガード対象拡張（`FLAG_FIELD_MAP` の `contexts`/`tags` 追加）を一時的に無効化して実行し、異常系ケース全件が確実に FAIL することも実測で確認済み（正常系の回帰確認ケースと、`assert_no_japanese` 1件のみ既知の理由でPASSしたまま残る。詳細はパート1の同型の注記を参照）。全1863件PASS（書き込み系916/916）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。`todo.md` の共通注記・`help.unknown_flag_note`（ja/en）も、`@ctx`/`#tag` を対象に含めた形へ更新した（`template save` の非対称も明記）
- `due` / `recur` / `link` / `priority` が値の直後に残った非フラグの余剰位置引数（クォート漏れ・値の指定過多）を黙って捨てていた不具合を修正した（Issue #1934 パート2）。`tokens[0]=番号 / tokens[1]=値` の固定インデックスで読むこれら4コマンドは、#1921 パターンCで配線した `guardUnknownFlag()` がフラグ字面のトークンのみを検査していたため、`due 42 2026-09-10 余剰トークン`（`余剰トークン` が黙って捨てられ期日は `2026-09-10` になる）、`link 42 100 101`（project番号は `100` のみ登録される）、`priority 42 p1 p2`（優先度は `p1` のみ設定される）のような余剰は素通りしていた。この挙動は #1921 で「手順書に日本語日付の未クォート運用が実在するため塞がない」という理由で意図的に残していたが、#1930（コミット `3973ff99`）で手順書側のクォート漏れが解消されたため前提が満たされ、本パートで着手した。新設した `guardExtraPositional(extraTokens, usage, hintKey, example)` により、値の後に1つでも非フラグトークンが残っていれば Usage・エラー本文（`error.extra_positional`）・修正例のヒント（`due`/`recur` は値全体をクォートする例、`link`/`priority` は余剰を外す例）を出して `exit 1` する。Issue本文が明示していなかった `recur` も完全に同型のため対象に含めた。`runUnlink`（`tokens.includes('--force')` で走査するだけの構造）は「第2の位置引数スロット」を持たないため本パートの対象外とした（`guardUnknownFlag` 自体が未配線という別の既存ギャップが残っており、別Issue化を検討中）。既存の後方互換仕様固定テスト（`due 42 2026-09-10 余剰トークン` が exit 0 で通ることを固定していたテスト）は本パートで意図的に反転させ `exit 非0` を固定し直した。回帰テストとして `tests/run-tests-write.sh` に §W31（13ケース）を新設し、追加したガード呼び出し4箇所を一時的に無効化して異常系全件が確実に FAIL することも実測で確認済み。全1914件PASS（書き込み系967/967）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。`todo.md` の共通注記・`help.unknown_flag_note`（ja/en）も、この挙動を反映した形へ更新した
- `search` / `archive search` がキーワードを `join(' ')` で組み立てる際、`--json`（`search` のみ）以外のフラグ字面（タイプミス）を検査せず黙って検索クエリの一部に混入させていた不具合を修正した（Issue #1934 パート4）。`add` / `rename` / `template use` 等の同型ハンドラには #1921 で `guardUnknownFlag()` が配線済みだったが、`search` / `archive search` は対象から漏れていた。読み取り専用で副作用がないため実害は小さいが（Issue本文にも明記）、一貫性のため他のハンドラと同じ `guardUnknownFlag()` を配線した。`search --keywrd foo` のようなタイプミスは、従来は文字列 `"--keywrd foo"` のままゼロ件検索されエラーなく完了していたが、修正後は Usage・エラー本文を出して `exit 1` する。回帰テストとして `tests/run-tests-write.sh` に §W32（5ケース）を新設した。全1914件PASS（書き込み系967/967）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。**Issue #1934 は本パートで全パート完了**
- `/todo activate <#> <date>`（`edit <#> --activate <date>` の簡略記法）と `/todo unlink <#> [--force]` の2箇所に残っていた「引数の静かな消失」を修正した（Issue #1937。#1921/#1934 の網から構造的に漏れた残り2件）。(1) `activate` は dispatcher の `case 'activate'` が `rest[0]`/`rest[1]` だけを取り出して `[num,'--activate',date]` という新しい配列を合成してから `runEdit()` へ渡す構造のため、`rest.slice(2)` 以降（フラグ字面・非フラグの余剰トークンとも）が `runEdit` に一切渡らず消滅していた。`due`/`recur` と同様に `guardUnknownFlag()` → `guardExtraPositional()` を `runEdit` への委譲より前に dispatcher 側で直接呼ぶよう修正した（`activate` の値は `normalizeDue()` 経由で自然文の日付を許すため、`due`/`recur` と同じ `hint_quote` を使う）。修正前は `activate 42 2026-09-10 余剰トークン` も `activate 42 2026-09-10 --note "x"` も exit 0 で出力に痕跡なく消えていた。(2) `runUnlink` の `--force` は `tokens.includes('--force')` という走査型判定のみで未知フラグ（タイポ）を検出しておらず、`unlink 42 --forse` は `force=false` のまま処理が進み、たまたま「未登録」エラー（`error.unlink_mismatch`）で止まっていた（デフォルト値 `false` がフェイルセーフに働くため実害は限定的だが、ユーザーは自分の入力ミスに気づけない）。`unlink` は `due`/`recur`/`link`/`priority` と違い「第2の位置引数スロット」を持たないため `guardExtraPositional()` の対象ではなく、`guardUnknownFlag(tokens.slice(1), ['--force'], ...)` のみを配線した。回帰テストとして `tests/run-tests-write.sh` に §W33（23ケース）を新設し、追加したガード呼び出し3箇所（`activate` に2箇所・`unlink` に1箇所）を一時的に無効化して実行し、メッセージ内容・API呼び出し抑止を検証するアサーション群が確実に FAIL することも実測で確認済み（`exit非0` のみを見るアサーション・`assert_no_japanese` の一部は、ガード無効化時に別経路のエラー（スタブ未設定応答等）で偶然 exit 非0 のまま残るため、この2種は単独では判定力を持たない。メッセージ内容とAPI呼び出し回数を見るアサーションが実際の判定を担っている）。全1947件PASS（書き込み系1000/1000）。GitHub への実書き込みは行わず、スタブ経由のみで検証した
- `runMigrateSubIssue` / `runPromoteProject` / `runView save` / `runShow` / `runReviewSomeday` / `runReport` に残っていた「引数の静かな消失」5件を修正した（Issue #1938。#1937 パート3の横断調査で発見された残存候補）。1件ずつ判定器を選定した。(1) `migrate sub-issue` の `--dry-run` は `tokens.includes()` の走査型判定のみで未知フラグ（タイポ）を検出しておらず、`--dryrun`（ハイフン抜け）は `dryRun=false` のまま処理が進み、**ドライランのつもりで実行したユーザーに対し `addSubIssue()` の一括登録が実際に走っていた**（`unlink --force` と違いデフォルト値が危険側で実害が大きい）。`guardUnknownFlag(tokens, ['--dry-run'], ...)` のみを配線した（位置引数を取らないコマンドのため `guardExtraPositional` は対象外）。(2) `promote-project` の `--outcome` は `tokens.indexOf()` の走査型判定のみで、タイポ時はタイトル変更が黙ってスキップされていた。加えて値のクォート漏れ（`--outcome New Marketing Campaign` のような複数トークン）は先頭語だけが使われ残りが黙って消えていた（`due`/`activate` と同型）。`guardUnknownFlag(tokens.slice(1), ['--outcome'], ...)` と `guardExtraPositional()` の両方を配線した（#1938 以前は `--outcome` の end-to-end テストが1件も存在しなかった）。(3) `view save` は GTD ラベル・優先度・`@ctx` のいずれにも一致しないトークンを黙って無視していた（ローカル `views.json` のみの書き込みで GitHub API 影響なし）。フラグ字面（`--nxt` 等）は `guardUnknownFlag`、それ以外の非対応語（`waitng` 等）は `guardExtraPositional` で塞いだ。(4) `show` の `--json` はタイポ（`--jsn`）で通常表示に化けて出力を見ても気づけず、`review-someday` は `tokens[0]` 以降を無条件に無視していた。いずれも「第2の位置引数スロット」を持たないため `guardUnknownFlag` のみを配線した（#1937 の `runUnlink` と同型判断）。(5) `report` は `weekly`/`monthly`/`Nd` のいずれにも一致しない `sub`（例: `monthy`）を `days=7`（weekly相当）へ黙ってフォールバックしており、**「30日のつもりが7日になる」ことに出力からは気づけなかった**。これは他4件のようなフラグのタイポではなく位置引数の値そのものが不正なパターンのため、`guardUnknownFlag`/`guardExtraPositional` は使わず、`sub` が既知の3パターンいずれにも一致しない場合に Usage・エラー本文（新設 `error.report_invalid_sub`、ja/en）を出して `exit 1` する専用分岐を追加した。リポジトリ全体の grep 全数調査（スケジューラ登録を含む）では、本変更により後方互換が壊れる実呼び出しは1件も見つからなかった（同梱ドキュメント中のコマンド例 `promote-project <N> --outcome "タイトル"` / `report 1d` / `migrate sub-issue --dry-run` / `review-someday <N>` はいずれも本変更後も通る形式）。回帰テストとして `tests/run-tests-write.sh` に §W34（63アサーション）を新設し、追加した5箇所のガード・分岐を一時的に無効化して実行し、`migrate sub-issue --dryrun` が実際に `fetchAllOpen` まで到達する／`promote-project` のタイポとクォート漏れがいずれも黙って通る／`view save` の非対応トークンが黙って保存される／`show --jsn` が通常表示になる／`review-someday` のタイポが黙って `reviewedAt` を更新する／`report monthy` が `days=7` の週次レポートを黙って出力する、という5パターンをそれぞれ実測で確認した（詳細は完了報告を参照）。全2010件PASS（書き込み系1063/1063）。GitHub への実書き込みは行わず、スタブ経由のみで検証した。`todo.md` の共通注記に本パートの5件を追記した
- `template save`（インライン形式）が `@ctx` は保存するのに `#tag` は保存できない非対称を修正した（Issue #1936。#1934 パート1.5で「使えませんエラー」に変わっただけで機能ギャップとして残っていた）。テンプレートDBのスキーマに `tags`（`context` と同形式の配列）を追加し、`runTemplate` の save（インライン形式）・save-from（既存Issueからのコピー）・use（テンプレートからのIssue作成）の全経路で `#tag` を `@ctx` と対称に扱うようにした。save-from はコピー元Issueのラベルから `issueToJsonObj()`/`renderIssueList()` と同じ「GTD・project・context・`@claude`・priority 以外」の線引きでタグを抽出する。use はテンプレートの `tags` を Issue 作成時に `runAdd` と同じ色（`0075CA`）・説明でラベル付与する。`tags` キーを持たない既存テンプレートは `template show`/`list`/`use` のいずれでも空配列として扱われ後方互換を保つ。`FLAG_SUPPORTED_BY.tags` を `['add','list']` から `['add','list','template save']` に更新した。回帰テストとして `tests/run-tests-write.sh` に §W35（9ケース・32アサーション）を新設し、`#tag` がエラーになることを固定していた旧テスト（§W29-32）は保存されることを確認する内容へ更新した。追加した実装（`t.tags` 代入・`validateTag` ループ）を一時的に無効化して実行し、該当ケースが確実に FAIL することも実測で確認済み。全2,042件PASS（書き込み系1,095/1,095）。GitHub への実書き込みは行わず、スタブ経由のみで検証した
- `/todo add` のタイトル先頭語が角括弧・鉤括弧・隅付き括弧で装飾された GTD ラベル（`[inbox]` / `「next」` / `【project】` 等）と完全一致する場合、カテゴリ指定の書き損じとしてエラー終了するガードを追加した（Issue #1928。2026-08-09 の実事故 #1757 の再発防止）。事故の構造: `GTD_LABELS.includes(tokens[0])` の完全一致判定は `[inbox]` に一致しないためカテゴリ抽出されず、`[inbox]` はタイトルの先頭語としてそのまま連結され、`[inbox] 本来のタイトル` という汚染タイトルの Issue が exit 0 で作成されていた（ある呼び出し元で「zshのグロブ展開エラー回避」のため `add [inbox]`（裸トークン）を `add "[inbox]"`（クォート済み）へ変更したことで顕在化）。新設した `BRACKETED_GTD_RE`（`GTD_LABELS`/`PROJECT_LABEL` から動的に組み立てる。設計書 `2026-09-01_todo-arg-parsing-pattern-a-1921.md` の元の正規表現は開き・閉じ括弧をともに省略可にしていたが、それだと素の `inbox` 等の単語1語だけの正当なタイトルまで誤検知するため、実装時に両側必須へ変更した）と純粋関数 `findBracketedGtdLabel()`・ラッパ `guardBracketedGtdLabel()` により、タイトル構成トークン列（`parseArgs()` 後の `extra`）の**先頭語のみ**を判定する。先頭語のみを見るのは、実事故が `add "[inbox]" "本来のタイトル"` という2トークン入力（`[inbox]` が単独トークンとしてタイトル先頭語に連結される形）だったため（設計書の「誤検知の範囲」記述はタイトル全体が1語だけの場合に限定するとも読める書き方だったが、実装時にこの実事故のパターンを再現できる形へ判断して先頭語判定を採用した）。クォート済み1トークンに埋め込まれた場合（例: `add next "[inbox] の仕様を調べる"`）は空白を含む1トークンで完全一致に該当しないため通る。検査は #1921/#1934 の未知フラグ・非対応フラグ検査（`guardUnknownFlag`/`guardUnsupportedFlag`）より後、GitHub API 副作用（`ensureLabel`/`issues.create`）より前に置いた。**品質ゲートのレビューで2件の🔴修正必須が見つかり、マージ前に修正した**: (1) `findBracketedGtdLabel()` が `titleTokens[0]` の生の値をトリムせずに検査していたため、前後に空白1文字（半角・タブ・全角スペース）を含めるだけでガードを回避でき、`add ' [inbox] ' '本来のタイトル'` が exit 0 で通ってしまっていた（本Issueが塞ごうとした事故と同型）。判定にのみ `trim()` を使うよう修正し、実際のタイトル文字列は書き換えない。(2) エラーヒント「前後に語を足すか」は、判定が先頭語のみを見る仕様のため実際には「前に足す」場合しか機能せず、後ろに足しても解消しなかった。クォートを主案内にし、語を足す場合は「このラベルより前」に限定する文言へ ja/en/`todo.md` を修正した。回帰テストとして `tests/run-tests-write.sh` に §W36（20ケース・52アサーション）を新設し、追加したガード呼び出し1箇所（`trim()` 込み）を一時的に無効化して実行し、核心アサーション（W36-1/4/5/6/7/14〜17）が確実に FAIL することも実測で確認済み。タブケースは `validateTitle()` の制御文字禁止にも該当し「別の理由」で偽陽性のPASSが起きうることを実装中に発見し、エラー本文の内容確認を追加して判定力を持たせた。全2,094件PASS（書き込み系1,147/1,147）。GitHub への実書き込みは行わず、スタブ経由のみで検証した
- `/todo unlink` が sub-issue 一覧の取得に失敗したとき、`--force` 指定時に body の `project: #N` 行だけを削除してしまう経路を塞いだ（Issue #1885）。`listSubIssues()` は GET 失敗を catch して `[]` を返す仕様のため、`runUnlink()` から見ると「取得に失敗した」と「本当に子0件（=未登録）」が区別できなかった。`--force` 指定時はこれを「GitHub 側に解除すべき関係が元々ない」と解釈して `removeSubIssue()` を呼ばずに body を更新するため、実際には親子関係が残っているのに body 上は解除済みになる。#1880 で修正したデータ喪失と同型の結果であり、発火にはネットワークエラー等での GET 失敗と `--force` の同時成立が必要なため確率は低いが、経路としては開いていた。`listSubIssues()` に `{ throwOnError: true }` オプションを追加し（省略時は従来どおり `[]` を返す）、`runUnlink()` だけがこれを使って GET 失敗を例外として捕捉、`--force` の有無にかかわらず body を一切更新せずエラー終了するようにした。他の3呼び出し元（`addSubIssue()` の422判別 / `/todo list project <N>` / `weekly-project-audit`）は「失敗時は空扱い」で実害がない設計のため、シグネチャ・呼び出し形とも変更していない。回帰テストとして `tests/run-tests-write.sh` に §W24 を新設し、GET 失敗 + `--force` で `issues.update` が呼ばれないことを直接アサートする（GET 成功・子0件・`--force` の対照ケースが従来どおり body のみ解除されることも併せて確認する）
- `help()` に、実装済みなのに出力されていなかった3件を追加した（Issue #1906）。(1) `help.routine_hint`（`routine` ラベルは `--recur` と併用する旨のヒント）はロケール定義が ja/en 両方に存在するのに `help()` から一度も呼ばれておらず、出力されていなかった。v2.9.0 で修正した `--depends-on` の配線漏れとまったく同型。(2) `/todo activate <#> <date>`（`/todo edit <#> --activate <date>` の簡略形）は dispatcher に実体があるのにコマンド行がなかった。`help` の出力中に `activate` という文字列は複数回現れるが、いずれも `--activate` オプションや説明文の一部で、コマンド形としては一度も現れていなかった。(3) `/todo add <title>` は、GTD ラベルを伴わない英字始まりのタイトルにおいて誤入力ガードを回避する唯一の明示形であるにもかかわらず、コマンド形で掲載されていなかった（`add` の文字列自体は `/todo label list/add/delete` の行に現れるため、単純な文字列検索では欠落として検出されない）
- `tests/run-tests.sh` に、`runMain` の dispatcher にあるコマンドがすべて `help()` の出力にコマンド形で現れることを日英両モードで検証するテストを新設した（Issue #1884）。従来の同期テストは dispatcher とタイトル誤爆ガードの2点しか対象にしておらず、`help()` はどの自動テストからも検証されていなかった。v2.9.0 で修正した「7コマンドが `help` に載っていない」はその穴から出たもの。実装はロケール定義を解析せず、実際にレンダリングされた `help` 出力に対して `/todo <コマンド名>` というコマンド形の有無を確認する（上記 (2) のように、ロケールキーは存在するのにコマンド形では現れないケースを部分一致では検知できないため）。掲載を省く対象は `close` と `dash` の2件のみで、いずれも `done` / `dashboard` へ委譲する別名であることを dispatcher の実装で確認している
- `tests/run-tests.sh` の §11（テンプレートファイル操作）で稀に template 系12件がまとめて FAIL する事象（Issue #1882）の根本原因を特定し修正した。原因は macOS(BSD) の `mktemp` が「`XXXXXX` の後に拡張子など固定文字列が続くテンプレートでは `XXXXXX` を展開せずリテラルな固定ファイル名を返す」挙動で、`TEMP_TFILE=$(mktemp /tmp/todo-test-templates-XXXXXX.json)` は実行のたびに同じ固定パスを返していた。BSD の `mktemp` は `O_EXCL` でファイルを作るため、同名が既に存在すると `mkstemp failed on ...: File exists` で失敗する。したがって同一テストが並行実行されると、2つ目のプロセスの `mktemp` が失敗して `TEMP_TFILE` が空文字列になり、`set -uo pipefail`（`-e` なし）のため処理が続行して、`TEMP_TFILE` を共有する §11 の12件がまとめて FAIL する。単独実行では起きないため「再実行では再現しない」という形でしか症状が見えていなかった。修正前のコードを2部同時に走らせる再現実験で3回中3回この経路を観測し（`mkstemp failed ... File exists` を実際に確認）、修正後の同実験では `mkstemp failed` も template 系 FAIL も0件になることを確認した。裏付けとして、固定名の残骸ファイル `/tmp/todo-test-templates-en-XXXXXX.json` が #1882 発見当日（2026-08-23）のタイムスタンプで実在していた。修正は `tests/run-tests.sh`（16箇所）・`tests/run-tests-write.sh`（89箇所）・`tests/gh-tests.sh`（1箇所）の計106箇所で `mktemp` テンプレートの拡張子を落とし `XXXXXX` を末尾に置く形へ統一した（例: `.../XXXXXX.json)` → `.../XXXXXX)`）。既に末尾が `XXXXXX` で正しくランダム化されていた `mktemp -d` の2箇所（`run-tests-write.sh` の `W3_FAKE_HOME` / `run-tests.sh` の `FAKE_HOME`）は変更対象外。直前の対応で追加した `mktemp` 直後の存在検証・§11 開始時の再検証・FAIL 時の診断フックは、ディスク容量不足など別要因による `mktemp` 失敗への防御として維持した（今回の再現実験でも当該検証が実際に発火し、12件の FAIL ではなく原因が一目で分かる形で停止した）。あわせて、対になる cleanup が無く実行のたび `/tmp` に残り続けていた `TEMP_TFILE_EN` の後始末も追加した。修正後、`run-tests.sh` / `run-tests-write.sh` とも全件 PASS（1374/1374、うち書き込み系480/480）を確認した
- `routine` カテゴリで `--recur` を指定せずに `/todo add` した場合、`due` / `recur` がともに空の Issue がノーガードで作成でき、上記の「`/todo today` から消える」欠陥（Issue #1950）をそのまま再現できてしまう不具合を修正した。`routine` は `recur` とセットで使う設計だったが、これを強制するバリデーションが存在しなかった。`/todo add routine <title>`（`--recur` 省略時にエラー）・`/todo move <#> routine`（移動先Issueが既に `recur` を持つことを要求）・`/todo bulk move <#>... routine`（対象ごとに個別判定。`recur` を持たない項目のみエラー表示し、残りは処理を続ける既存の `bulk` の挙動を踏襲）の3経路すべてに同じ不変条件（`routine` へ入るには `recur` が必須）を追加した。生の JSON を直接投入する `api create-issue` 等のエスケープハッチはこの検証を経由しない既存の設計のまま変更していない。エラーメッセージは `--recur weekly` 等の具体例、または既存Issueの場合は `edit --recur` で先に設定してから移動する案内を示す（ja/en 両対応）。**既知の残課題（本修正では対応していない）**: (1) `template save`（`routine` カテゴリで `--recur` 省略）→ `template use` の経路は `add`/`move`/`bulk move` のいずれのガードも経由しない独立実装のため、依然として `due`/`recur` ともに空の `routine` Issue を作成できる。(2) `/todo add` → `/todo edit --recur weekly` → `/todo move <#> routine` という3手順では、`move` の時点で既に `recur` が存在するためガードを通過し、`due` は空のまま残る（`edit` 単体では `due` を自動算出しない設計のため）。いずれも既存挙動を壊さない範囲での意図的なスコープ外判断であり、別途対応を検討する
- `template use <name> [タイトル上書き]` の上書きタイトルが、改行等の制御文字を禁止するタイトルバリデーションを通っていなかった不具合を修正した（Issue #1977）。タイトルを設定・変更する経路（`add` / `rename` / `promote-project --outcome`）はいずれもこのバリデーションを通るが、`template use` は独立実装（`add` を経由せず自前で Issue を作成する）のためこの検証が構造的に効かず、上書きタイトルだけが素通りしていた。上書きタイトル省略時はテンプレート側のタイトルを使う仕様のため、検証は上書きタイトルが指定された場合のみ行う（空文字は従来どおりエラーにしない）。全数調査の結果、他に同型の未検証経路は見つからなかった。回帰テストとして `tests/run-tests-write.sh` の §W28 に2ケースを追加した

---

## [v2.9.0] - 2026-08-23

### Changed

- タイトルに丸括弧 `()` 等の記号が使えない制約を緩和（Issue #1825）。従来、Issue タイトル（`/todo add` / `/todo rename` / `/todo promote-project --outcome`）はシェル注入対策の `validateName`（`; $ \` ( ) " ' \ | & > < { }` を禁止）を経由していたが、タイトルは Octokit 経由の HTTP API にのみ渡りシェル展開を一切経由しないため、この禁止は過剰だった（grep実測: `todo-engine.js` 内で `execSync`/`spawnSync`/`execFileSync`/`child_process` は0ヒット）。タイトル専用の `validateTitle` を新設し、改行等の制御文字（Unicode `Cc` カテゴリ）のみを禁止するよう緩和した。テンプレート名・ビュー名（`process.env.TNAME_ENV`/`VNAME_ENV` 経由でシェル変数として扱われうる）は引き続き `validateName` を使用し、シェル危険文字を禁止し続ける
- `todo.sh` の `--remind`（macOS Reminders 連携）で、AppleScript ヒアドキュメントへ埋め込む前にタイトルをエスケープするよう変更（Issue #1825）。上記のタイトル許可緩和により `"` や `\` を含むタイトルが通るようになったため、エスケープなしでは AppleScript の文字列リテラルが破損する。Reminders 登録完了メッセージ（stdout）にはエスケープ前の元タイトルを表示する

### Fixed

- `help()` に実装済みだが出力されていなかった7コマンド（`promote-project` / `unlink` / `review-someday` / `weekly-project-audit` / `migrate` / `comment` / `api`）を追加し、`--depends-on` オプション（ロケール文字列は定義済みだが `help()` から一度も呼ばれていなかった配線漏れ）も表示されるようにした（Issue #1655）。あわせて、`runMain` の switch に実体が存在しない `/todo review` / `/todo daily-review` / `/todo weekly-review` が `help()` と `docs/todo-manual.md`・`README.md`・`README.ja.md` に「動く現役コマンド」として案内されていた不整合を修正した。これら3つは実行すると `error.unknown_command` で `exit 1` になる（`todo.md` 自身は既に移行注記を持っていたが、他の文書・`help()` が追従していなかった）。`help()` からは削除し、代わりに正しい移行先（`todo.md` の「対話コマンド」節）への誘導メッセージを新設の「統合済みコマンド」セクションに追加した。`--body`/`--body-file`（プロジェクトルート `CLAUDE.md` のグローバルルールが使用を義務付けているが4文書とも未掲載だった）と `schema`/`show`（4文書とも未掲載だった）も `todo.md`/`README.md`/`README.ja.md`/`docs/todo-manual.md` に追記した
- `runPriority`/`runEdit`（`priority`変更）と `runDone`（recur再作成）の2箇所で、状態整合性の順序が「破壊 → 検証/確認」になっており、途中で失敗すると中途半端な状態のまま終了する問題を修正（Issue #1652）。(1) `runPriority`/`runEdit` は、旧priorityラベルを `removeLabel` で削除した「後」に `validatePriority()` を呼んでいたため、`p9` のような不正値を指定すると旧ラベルだけが削除された状態でエラー終了していた。`validatePriority()` をラベル削除より前に呼ぶ validate-before-mutate の順序へ統一した（`runBulk` の `priority` サブコマンドは元から正しい順序だったため対象外）。(2) `runDone`（および `runBulk done`・`api done-issue` の計3呼び出し経路）は、Issueを `close` した「後」に `postDoneProcessing()` 内で次周期のIssueを `create` していたため、`create` が失敗すると繰り返しタスクの次周期が永久に失われていた。`postDoneProcessing()` から次周期作成部分を `createRecurIssue()` として分離し、`close` より前に呼ぶ create-before-close の順序へ変更した。`postDoneProcessing()` に残した depends_on昇格・project昇格ヒントは意図的に `close` の「後」のまま維持している（`close` 前に呼ぶと、`fetchAllOpen()` が完了直後でまだ `open` のままの自分自身を次タスク候補に混入させてしまうため）。`create` 成功後に `close` が失敗した場合、同じタスクのオープンなIssueが2件（元Issueと新規作成Issue）残る可能性があるため、エラーメッセージに作成済みの新Issue番号を含めるようにした（`error.close_failed_after_recur`、ja/en両対応）
- `migrate sub-issue` が1件も sub-issue を登録できないのに、サマリーは `0件登録 / N件スキップ / 0件エラー` と正常に見える問題を修正（Issue #1879）。2つの欠陥が重なっていた。(1) `fetchAllOpen()` が返す Issue オブジェクトに `id`（database ID）が含まれておらず、`runMigrateSubIssue` から `addSubIssue(..., issue.id)` を呼ぶと `sub_issue_id: undefined` で POST され、GitHub が 422 を返していた（同じ `addSubIssue` を呼ぶ `link` コマンドが正しく動いていたのは、`fetchAndParseIssue()` 経由で `id` を持っていたため）。(2) `addSubIssue()` が 422 を無条件に「既登録」と解釈して `skipped` を返していた。GitHub の 422 は汎用の Unprocessable Entity で、「既に同じ親へ登録済み」のほか「子が別の親に登録済み」「`sub_issue_id` が不正」でも返るため、実際の失敗がスキップ件数に紛れて `0件エラー` になっていた。(1) は `fetchAllOpen()` の map に `id` を追加して修正した（`issueToJsonObj()` は明示ホワイトリストでフィールドを組み立てるため、`list --json` 等の出力には現れない）。(2) は 422 を受けたときに `listSubIssues()` で親の sub-issue 一覧を取得し直し、子が実際に含まれるかで「既登録（冪等スキップ）」と「それ以外のエラー」を判別するよう変更した。エラー側では GitHub の元メッセージをそのまま出力する。GitHub のエラー文言は仕様として保証されないため、`e.message` の文字列一致では判定していない
- `/todo list` の見積もり表示（`⏱`）が、`estimate:` に時間単位（`h`）が付いた値（例: `2h`）を正しく解釈できず、`2h` が `⏱2m` のように60〜120倍誤って表示される問題を修正（Issue #1854）。原因は、単位付き文字列を分へ変換する `parseTime()` が既に存在するのに、表示側の各所（`list` / `today` / `dashboard` / `report` の集計、`--json` の `estimateFormatted` を含む）が値抽出とパースの両方で `parseInt()` ベースの経路（正規表現 `/^estimate: (\d+)/m` で先頭の数字だけを切り出す）を使っていたため。抽出を `\S+`（値全体）に広げた上で `parseTime()` に統一し、「数値のみ」「`Nh`」「`Nm`」「`NhMm`」のいずれの保存形式でも正しく分へ変換されるようにした。`actual:` フィールドの集計（`report` コマンドの見積 vs 実績）にも同型の問題があったため合わせて修正した。`parseTime()` が解釈できない不正な形式（例: `estimate: abc`）は、従来 `⏱0m` と黙って表示されていたのを、`⏱⚠️abc` のように生値付きの警告表示に変更した（`show`（非JSON）は「（形式不正）」を添えて表示、`--json` の `estimateFormatted` は `null` を返す）
- `/todo unlink` が sub-issue 解除（GitHub 側の親子関係の DELETE）に失敗しても、body の `project: #N` 行を無条件に削除してしまい、GitHub 上の親子関係は残ったまま紐付け情報だけが消えるデータ喪失を修正（Issue #1880）。実事故あり: body が `project: #1640` を指す Issue に対し `unlink` を実行したところ、実際の GitHub 上の親は `#1133` で DELETE 対象が存在せず `Not Found` を返したが、warning は stderr に出るだけで直後に成功メッセージが表示され、body の行だけが削除された。原因は2つ。(1) 対になる `addSubIssue()`（`'registered'`/`'skipped'`/`'error'` を返す）と非対称に、`removeSubIssue()` が戻り値を返さず、呼び出し側の `runUnlink()` が成否を判定できなかった。(2) `runUnlink()` は body の `project: #N` を「実際の親」と無条件に仮定して DELETE を試みており、body と GitHub の実態が食い違うケース（`migrate sub-issue` の登録失敗やプロジェクト付け替え時の body 直書き換え等で発生しうる）を検知していなかった。修正は次の3点。(1) `removeSubIssue()` を `addSubIssue()` と対称に `'removed'`/`'error'` を返す設計に変更し、`'removed'` 以外では body を更新せずエラー終了するようにした。(2) `runUnlink()` は DELETE を試みる前に `listSubIssues()` で親の実際の sub-issue 一覧を取得し、body が指す子が実際に含まれるか事前確認する。含まれない場合は黙って body を消さず、食い違いを明示してエラー終了する。(3) 食い違いを認識した上で body のみ解除したい場合の明示的な手段として `--force` フラグを新設した（GitHub 側に解除すべき関係が元々ないため `removeSubIssue()` は呼ばれない）。GraphQL の `issue.parent` を使えば実際の親を直接特定できるが、`todo-engine.js` は REST のみで構成されており（GraphQL呼び出しは0件）、新規導入は依存追加になるため見送った。「body と GitHub の親子関係の食い違いを検出する専用コマンド」は本Issueのスコープ外とした

---

## [v2.8.1] - 2026-08-11

### Fixed

- `activate`（NEXT自動昇格日）にカレンダー上実在しない日付（`2026-13-01`、`2026-02-30`、非うるう年の `2/29` 等）を指定しても検証されず保存できてしまう問題を修正（Issue #1803）。`normalizeDue` は正規化のみで実在性を判定しないため、`due` は #1650 で `validateDue` 経由の検証が入っていたが `activate` には同等の検証が抜けていた。`add --activate` / `edit --activate` の2箇所の呼び出し経路に、YYYY-MM-DD形式チェックに加え `isValidCalendarDate` による実在日付チェックを追加した共通関数 `validateActivateFormat` を通すようにした。`--before` 指定経由（`addDays` で due から逆算する経路）は JS Date の日数加算で常に実在する日付が生成されるため対象外（影響なしを確認済み）
- `isValidCalendarDate` が西暦0000〜0099年の日付を誤って INVALID 判定していた問題を修正（Issue #1804）。原因は `new Date(y, mo-1, da)` コンストラクタが年 0〜99 を 1900+年 とみなす歴史的仕様（例: `new Date(99, 4, 1)` は `1999-05-01` になる）で、逆変換一致チェックの前提が崩れていたため。`Date.prototype.setFullYear()`（この2桁年吸収が発生しない）経由に変更して回避した。実害はほぼゼロだが、#1803 で `activate` 側にも本関数の適用範囲が広がるため同時に修正した

---

## [v2.8.0] - 2026-08-11

### Added

- GTDルーティンの周期遅延検知を追加（Issue #1776）。`recur` 付きの routine タスクについて、期日から今日まで何周期分「進めずに」経過したか（`cycles_overdue`）を計算し、`/todo today` に新設の「🕰 要確認（推定サイクル遅延）」セクションを設ける。従来の「ルーティン未実施」（1周期分の遅延=通常運用の範囲）と、2周期以上遅延した「実施はしたが done を打ち忘れている可能性が高い」ものを別枠に分離して表示する。`/todo list` の `routine`/`next`/`waiting` 表示にも 🕰 マーカーを追加した。routine は cycles_overdue が2以上（`recur` が欠落している routine は代わりに `updated_at` が30日以上前かで判定）、next/waiting は `updated_at` が30日以上前の場合にマーカーが付く。**検知のみを行い、タスクの状態やラベルを自動で変更することはない**（副作用ゼロ。今回追加した計算関数はいずれも読み取り専用で、`done` コマンド等の既存の書き込みパスには一切変更を加えていない）

### Fixed

- 日付処理のバグ3件を修正（Issue #1650、親 project #1640）
  - `normalizeDue` の M/D 形式（例: `1/5`）が常に「今年」の日付に変換され、today より過去の日付になっても繰り上げられず過去日として登録されていた問題を修正。変換結果が today より過去になる場合は自動で翌年に繰り上げる（例: today=2026-12-20 に `1/5` を指定すると `2027-01-05`）。副作用として、M/D 形式で過去日を意図的に指定する用途は使えなくなった（`YYYY-MM-DD` 形式で代替可能）。`2/29` のような閏日指定は、繰り上げ先の年がうるう年でない場合、実在するうるう年まで繰り上げる
  - `validateDue` が `YYYY-MM-DD` / `M/D` の両形式でカレンダー妥当性（実在する月日か）を検証していなかった問題を修正。`2026-13-01`（存在しない月）や `2026-02-30`（2月に30日は存在しない）、非うるう年の `2/29` 等が検証を通過し、`recur` と組み合わせると `NaN-NaN-NaN` の due が生成されるケースがあった。逆変換一致チェック（`isValidCalendarDate`）を追加し、`YYYY-MM-DD` と `M/D` の両形式に適用した。うるう年の `2/29`（例: `2028-02-29`）は引き続き許可される
  - サフィックスなしの `recur: monthly`（`monthly:<日>` は対象外）で、次回 due が月末を超過する場合に `addMonth()` の JS Date 自動繰り上げがそのまま使われ、対象月をスキップして数日先に飛び、以降ズレが蓄積する問題を修正（例: `1/31` の次回が `3/3` になり2月をスキップ、以降3日ずつドリフトしていた）。次回 due は月末にクランプするようになった（`1/31 → 2/28`、以降は `2/28 → 3/28 → ...` とクランプ後の日を基準に進むためドリフトしない。`3/31` への復帰はしない。復帰が必要な場合は `monthly:<日>`（Issue #1676）を使う）。`add-month` サブコマンド・自然言語の「来月」「Nヶ月後」（`addMonths()` 経由）は本修正の対象外で、従来の（クランプなしの）挙動のまま

---

## [v2.7.0] - 2026-08-09

### Added

- README を英語化し、英語版を `README.md`、日本語版を `README.ja.md` として提供するようにした（Issue #1636、OSS展開 #1634 の一環）。英語版に日本語版限定だったセクション（セキュリティ、開発、技術スタック、Pro機能、アーカイブコマンド群、言語設定）をすべて追加し、逆に日本語版に英語版限定だったセクション（プラグインインストール手順、日付入力パターン表）を追加して双方向のパリティを取った。あわせて README 内のローカルテスト件数表記を陳腐化した「423+ アサーション」から実測値「1,110+」に更新した
- `show` が closed Issue に対して完了状態と完了日を表示するようになった（Issue #1746）。人間可読表示に `- 状態: ✅ 完了（YYYY-MM-DD）` を追加し、JSON 出力（`show --json`）・`schema` にも `state` / `closedAt` フィールドを追加した
- `recur` に曜日・日付固定サフィックスを追加（Issue #1676）。`weekly:<曜日>`（例: `weekly:sat` = 毎週土曜固定）と `monthly:<日>`（例: `monthly:15` = 毎月15日固定）の2種類の構文を、`add --recur` / `edit --recur` / `recur <#>` / 完了時の周期再作成（`postDoneProcessing`）すべてで使用可能にする。次回due計算は「厳密加算」方式（基準日＝前回の期日（未設定なら完了日）に最低1周期分を加えてから、対象の曜日・日付に合わせる。基準日が土曜でも `weekly:sat` の次回は7日後の次の土曜になり当日には戻らない。逆に予定より早く完了した場合は直近の該当日を飛ばす。例: 期日が木曜のタスクは2日後の土曜ではなく9日後の土曜になる）。`monthly:<日>` でその月に存在しない日（2/30等）を指定した場合はその月の末日にクランプし、指定日そのものは保持し続けるためズレは蓄積しない（例: `monthly:31` は2月なら28日/29日、3月は31日に自動復帰）。サフィックスなしの既存 `daily`/`weekly`/`monthly`/`weekdays` の挙動は完全に維持（後方互換）

### Fixed

- `LANG_ENV=en` で実行しても成功メッセージ・エラーメッセージの多くが日本語のまま出力されていた問題を修正（Issue #1653、OSS展開 #1634 の前提作業）。`runAdd`/`runDone`/`runMove`/`runEdit`/`runDue`/`runDesc`/`runRecur`/`runLink`/`runRename`/`runPriority`/`runTag`/`runUntag`/`runLabel`/`renameCtxLabel`/`runSearch`/`runArchive`/`runBulk`/`runReviewSomeday`/`runPromoteProject`/`runUnlink`/`runWeeklyProjectAudit`/`runMigrateSubIssue`/`runSchema`/`runShow`/`runView`/`postDoneProcessing`/`ensureLabel` の呼び出し元・`fetchAllOpen`・`addSubIssue`/`listSubIssues`/`removeSubIssue`・未知コマンド/予約語ガードのエラーメッセージなど、出力関数に直書きされていた日本語リテラルを `MESSAGES`/`t()`/`tpl()` 経由に置き換えた（新規キー157件、ja/en 両方）。日付キーワードの日本語入力パース（`今日`/`明日`/`来週`等、`normalizeDue`）は言語設定と独立という既存設計のため対象外（`LANG_ENV=en` でも引き続き解釈される）
- GitHub API が返す UTC の `closed_at`/`updated_at` を `.slice(0,10)` でそのまま日付化していたため、JST 0〜9時台に完了・更新したタスクが前日扱いになっていた問題を修正（Issue #1748）。`toJstDateStr()` ヘルパーを新設し、`done-count` / 週次集計 / stale 判定 / 完了一覧表示など日付化する全箇所をこのヘルパー経由に統一した
- Web セッション等 `.env` が使えない環境で `TODO_REPO_OWNER`/`TODO_REPO_NAME` が未設定のまま実行すると、原因不明の `Not Found` エラーとして露出していた問題を修正（Issue #1695）。`runMain()` の入口で未設定を検知し、環境変数の設定例と GitHub MCP ツールによる手動フォールバック手順（ラベル・body 書式）を案内するようにした（`help`/`schema` は GitHub API を使わないため対象外）。あわせて GitHub REST API が 401（認証拒否）を返すケースも検知し、`Bad credentials` 等の生メッセージではなく再設定手順・フォールバック手順を案内する（`run` サブコマンド・`api` サブコマンドの両方）
- `tag` / `bulk tag` で不正なラベル名が検証なく GitHub 上に新規作成される問題を修正。`bulk tag <nums...> -- @ctx` のように `--` を渡すと、`normalizeTagTokens` が `@`/`#` の付かないトークンをコンテキスト扱いして `@--` に正規化し、`validateCtx` はシェル危険文字（`FORBIDDEN_CHARS`）しか見ないため `-` が通過して `@--` ラベルが作成・付与されていた。出力は通常の成功メッセージと区別がつかず、静かに永続的な副作用が残っていた
- `list` 系表示（`renderIssueList`）で `recur: weekly:sat` のようなコロン付き値が `weekly` に切り詰められて表示されるバグを修正。正規表現 `/^recur: (\w+)/m` はコロンにマッチしないため発生していた（`\S+` に変更。曜日・日付固定サフィックス機能の実装時に発見）

### Changed

- `validateCtx` / `validateTag` に「文字または数字を1文字以上含むこと」の検証を追加。記号のみ・空文字のラベル名を拒否する
- `normalizeTagTokens` が `-` 始まりのトークンをコンテキストへ正規化せず、オプション指定の誤りとしてエラーにするようになった
- `ensureLabel` が「新規作成したか」を戻り値（boolean）で返すようになった。`tag` / `bulk tag` は未登録ラベルを作成したとき `🆕 新規ラベル <name> を作成しました` を出力する。打ち間違いによる新ラベル化を呼び出し側が出力で気づけるようにするため（TOCTOU 競合で 422 になった場合は既存扱いとし通知しない）

---

## [v2.6.0] - 2026-08-04

### Added

- `resume_condition` フィールドを新設（`due:`/`activate:` と同じ行プレフィックス方式）。`edit --resume-condition <テキスト>`（`clear` でクリア）・`add --resume-condition <テキスト>` に対応。`promote` は activate 到来かつ resume_condition 設定済みの Issue を機械的に自動昇格せず、`⏸` の確認待ちメッセージを出力するのみに留める（resume_condition なしの既存挙動は完全維持）。JSON出力（`show`/`list`/`search --json`）・`schema` にも `resumeCondition` フィールドを追加。実際の条件充足判定はエンジン側に持ち込まず、週次レビュー時にユーザー自身が確認してから `promote` させる運用に委ねる設計（背景: activate 到来のみで機械的に next 昇格したタスクが、実質的な再開条件を満たさないまま昇格していた実例があった）

### Known limitations

- CLI `build-body` サブコマンド（後方互換のための固定位置引数API、10個）は `resume_condition` を受け取る引数を持たない。`buildBody`側はデフォルト空文字のため実害はないが、このAPI経由で`resume_condition`を設定することはできない（`edit --resume-condition`を使うこと）
- リカレンスタスク完了時の再作成（`postDoneProcessing`）で `resume_condition` は次回分に引き継がれない（due/recur/project等の他フィールドと異なる挙動のため要注意）

---

## [v2.5.0] - 2026-08-03

### Added

- `api done-issue <number>` を新設。Web版 `GitHubIssueRepository.done()` は旧実装で `api close-issue` を呼ぶだけで、CLIの `runDone` が呼ぶ `postDoneProcessing`（recur再作成 + depends_on昇格）を一切経由しないため、Web版で繰り返しタスクを完了すると周期チェーンが無言で途切れていた。`done-issue` は Issue を close した後に `postDoneProcessing` を呼び、`{ok, recurLine, otherLines, newIssueNumber}` の JSON を返す（Issue #1669）

### Fixed

- `postDoneProcessing()`: depends_on 昇格チェックが `if (issue.project || issue.dependsOn)`（完了する Issue **自身**の project/dependsOn の有無）でガードされ、完了 Issue 自身がどちらも持たない場合は他の Issue からの依存関係チェックごとスキップされていたバグを修正。depends_on 昇格は「他のオープン Issue がこの完了 Issue に依存しているか」を調べる処理であり、完了した Issue 自身の project/dependsOn 有無とは論理的に無関係なため、ガードを撤去し常に `fetchAllOpen` を実行するようにした（実例: #1275 完了後に #1299 が waiting のまま昇格しなかった不具合。プロジェクト昇格候補ヒントの表示条件は変更なし）（Issue #1660）
- `parseArgs()`: `#` 始まりトークンのタグ判定に「空白を含まない」制約がなく、タイトル全体が1トークンで `#` 始まりの場合（例: `#1299 depends-on強化について`）に丸ごとタグ扱いされ「タイトルが空です」エラーになるバグを修正。タグ判定に `!tok.includes(' ')` を追加（Issue #1660）
- `runView`: `view save` で複数の `@ctx` を同時指定した場合に無言で握りつぶしていたのを、明示的なエラー（`エラー: view save では @ctx は1つのみ指定できます`）で終了するように修正。エラー時はビューが保存されない（Issue #1675）

---

## [v2.4.0] - 2026-08-03

### Added

- `todo-engine.js` の `initOctokit()` に環境変数トリガー方式の Octokit 注入シームを追加（`OCTOKIT_STUB_ENV`/`OCTOKIT_STUB_LOG_ENV`/`OCTOKIT_STUB_RESPONSES_ENV`）。記録型スタブ Octokit（`tests/stubs/octokit-stub.js`、JSONL記録 + キュー式応答解決 + `__throw`によるエラーシミュレーション）を経由し、書き込み系ハンドラ（`runAdd`/`runDone`/`runEdit`/`runBulk`/`runView`/`runPriority`/`runTag`）を GitHub 接続・トークンなしでCLI直叩きテストできるようにした。テスト基盤として `tests/run-tests-write.sh` を新設し、優先6ハンドラに正常系・異常系（副作用の過不足検証込み）の振る舞いテストを追加。`runPriority`/`runEdit` の validate-before-mutate 順序バグは修正せず、現状挙動を記録する characterization テストとして固定（修正は別Issue）。実行口は `bash tests/run-tests.sh` の1コマンドのまま変わらない（Issue #1648）

### Changed

- `apiMain()` 冒頭のトークン取得・Octokit構築の重複コードを `initOctokit()` 呼び出しに統合（DRYリファクタ、Octokit注入シームの恩恵が `api` サブコマンド系にも自動的に適用されるようになった）。挙動・エラーメッセージ文言に変更なし
- テスト資産の一部をスタブベースの振る舞いテストに置換: §24 View CRUD（`node -e` コピー実装）、Issue #1643 回帰テスト（実HOMEのnode_modulesシンボリックリンク+スキップ分岐）、`POSTDONE_USES_CATCHUP`/`DONE_CALLS_POSTDONE`/`BULK_CALLS_POSTDONE`/`TAG_RENAME_DELEGATES`（いずれもソースgrep型で実行結果非検証）を `tests/run-tests-write.sh` の実CLI直叩きテストへ置換・削除。`run` 系テストの `GH_TOKEN=dummy`（実 `@octokit/rest` の実インストールに暗黙依存）をバリデーションのみで完結するものから順次 `OCTOKIT_STUB_ENV` に置換（Issue #1648）

---

## [v2.3.0] - 2026-08-03

### Added

- 予約語タイトル誤爆ガード: `/todo <GTDラベル> <タイトル>`（`project` 含む暗黙add経路）でタイトルが単一トークンかつ `list`/`help`/`done`/`project`/`counts` 等の既知コマンド名と完全一致する場合、ゴミ Issue を作らずエラー終了し `/todo list <ラベル>` または `/todo add <ラベル> <タイトル>` を提案するようにした。`add` を明示した経路には影響しない（Issue #1646）

### Fixed

- `runBulk`（`bulk done`）がリカレンス再作成・`depends_on` 昇格処理を一切行わず、繰り返しタスクを一括完了すると周期チェーンが無言で途切れるデータ損失バグを修正。`runDone` の完了後処理（recur再作成 + depends_on昇格 + プロジェクト昇格候補ヒント）を共通関数 `postDoneProcessing` に抽出し、`runDone` と `runBulk`（`done`）の両方から呼び出すように統一。`bulk done` のサマリーに再作成件数を表示（例: `✅ 3件完了（うち繰り返し再作成: 1件）`）（Issue #1642）

---

## [v2.2.1] - 2026-08-03

### Fixed

- `runView`: `view delete <name>` が「名前扱いフォールバック」（`sub === 'use' || !sub.startsWith('-')`）に吸われ、削除機能がCLI経路から到達不能だったバグを修正。`delete` サブコマンドの判定をフォールバックより前に移動（Issue #1643）
- `runMain`: `run` プレフィックス経由（`todo.sh` は常にこの経路）で `api` サブコマンドが「未知のコマンド」エラーになり、`api list-comments` 等のドキュメント記載の使用例が実行不能だったバグを修正。`runMain` に `case 'api'` を追加し `apiMain` へ委譲するようにした（Issue #1644）
- `tag rename <old> <new>` を実装。`label rename` と同一のコンテキストラベル一括リネーム処理を共通関数 `renameCtxLabel` に切り出し、両コマンドから呼び出す形に統一（ドキュメント記載のみで未実装だった機能。Issue #1644）
- `README_EN.md` Quick Start の先頭例が英字ガードで即エラーになっていたのを `/todo add buy groceries` に修正し、英字タイトルは `add` を明示する旨を追記（Issue #1644）

---

## [v2.2.0] - 2026-08-03

### Added

- `/todo due <#> clear` — 期日を削除する（`recur clear` と同一命名規則）(Issue #1473)
- `/todo edit <#> --due clear` — `edit` コマンドでも期日削除が可能
- `/todo edit <#> --due ""` — 空文字指定でも期日削除として扱う
- `MAX_OPEN_ISSUES_LIMIT = 200` 定数を追加。`fetchAllOpen` が上限に達したとき stderr に警告を出力するようになった

### Fixed

- リカレンスタスク完了時、期限超過タスクで再作成 due が過去日付になるバグを修正。`nextDueCatchUp` で曜日・周期を保持したまま「今日より後」になるまで周期を進める方式（`MAX_RECUR_CATCHUP_ITERATIONS = 3660` ガード付き）。周期スキップが発生した場合は完了メッセージに表示する (2026-07-13)
- `runArchive`: `sub === 'list' || sub === 'list'` の重複条件をシングル条件に修正（コードクローンバグ, 🔴-1）
- `runArchive search`: グローバル変数 `REPO_OWNER`/`REPO_NAME` を引数 `owner`/`repo` に修正（🔴-2）
- `runLabel add/delete/rename`: 引数なし呼び出しで TypeError クラッシュしていたのを、Usage メッセージ + `exit 1` で適切にガードするよう修正（🔴-3）
- `runView`: 引数なしで呼んだとき `undefined.startsWith` で TypeError クラッシュしていたのを、Usage メッセージ + `exit 1` で修正（🔴-4）
- `runMain` default 分岐: 英字タイトルによるエラー時のメッセージに「コマンドと混同を避けるため英字タイトルは add 明示必須」の根拠を追記（🟡-9）

### Changed

- `todo.md`: `add` コマンドの説明に「英字タイトルを add なしで渡すとエラー」の挙動を明示（🟡-9）

### Refactored

- **Phase 3 — コードレビュー指摘 🟡-2〜🟡-7 対応（2026-05-19）**:

  **🟡-2: `parseBody` を `parseBodyObj` のラッパーに変更**
  - `parseBodyObj`（オブジェクト返却版）を `parseBody` の前に移動し、`parseBody` をそのラッパーとして実装。フィールド追加時の二重修正を防止。`dependsOn` フィールドが `parseBody` でも拾われるようになった（以前は `parseBodyObj` にのみ存在）。出力フォーマット（`KEY=VALUE\n...`）は後方互換のため不変。

  **🟡-3: `removeLabelIfPresent` ヘルパを新設**
  - 12 箇所に散在していた `try { removeLabel } catch(e) { if (e.status !== 404) throw e }` パターンを `removeLabelIfPresent(octokit, owner, repo, issue_number, name)` ヘルパへ統合。`execRemoveLabels` もヘルパのループ呼び出しで実装。

  **🟡-4: M/D 正規化を `normalizeDue` に吸収**
  - `M/D` → `YYYY-MM-DD` 変換ロジックが 5 箇所にコピペされていたのを `normalizeDue` 内に吸収。呼び出し側のコピペを全削除。`validateDue` は引き続き `M/D` 形式を許容し、`normalizeDue` 通過後は `YYYY-MM-DD` に統一される。

  **🟡-5: `todo.sh` の `counts` ロジックを `_todo_fetch_counts` 関数に共通化**
  - `counts` サブコマンドと自動キャッシュ更新で重複していた gh issue list + jq クエリを `_todo_fetch_counts` bash 関数に抽出。GTD ラベル名を `_GTD_LABELS` 変数に一元化。

  **🟡-6: 集計関数 `today()` を `renderToday()` にリネーム**
  - ローカル変数 `today`（YYYY-MM-DD 文字列）との名前衝突を解消。ラッパー関数 `today_fn()` を削除。`runToday` および内部 CLI ディスパッチャーを直接 `renderToday()` 呼び出しに変更。

  **🟡-7: `execMoveGtd` のエラー throw を `apiErr` 経由に統一**
  - `execMoveGtd` の `throw new Error(...)` を `throw apiErr(...)` に変更（`_msgWritten` フラグにより `runMain.catch` での二重表示を防止）。`runMove` の無用な try/catch + exit(1) ラッパーを削除し、エラーを上位に伝播させるシンプルな設計に変更。

  - 10 件の新規テスト追加（Phase 3 検証）。既存 615/628 PASS → 625/638 PASS（+10 件、既知 13 失敗は変化なし）

- **Phase 2 — `buildBody` をオブジェクト引数化（🟡-1, 最大保守性負債解消）**: 10 引数 positional API（`buildBody(due, recur, project, estimate, actual, desc, activate, before, reviewedAt, dependsOn)`）をオブジェクト引数 + デフォルト値分割代入の形式（`buildBody({ due, recur, ..., dependsOn })`）に変更。`parseBodyObj` の戻り値と完全対称になり、`buildBody({ ...issue, desc: newDesc })` のような差分更新が自然に書けるようになった。
  - 内部 12 箇所の呼び出しを差分更新パターンに統一: `runAdd` / `runDone`（actual 更新・recur 再作成）/ `runEdit` / `runDue`（clear・通常）/ `runDesc` / `runRecur` / `runLink` / `runTemplate` / `runBulk done` / `runReviewSomeday` / `weekly-project-audit`
  - `issue.xxx || ''` の OR 連鎖を全箇所で除去（`fetchAndParseIssue` が常に空文字を返すため冗長だった）
  - `runTemplate` の引数欠落バグ（9 引数しか渡しておらず `dependsOn` が undefined だった）を併せて修正
  - CLI `build-body` サブコマンドの positional 引数 API は後方互換のため維持（内部で新形式に変換）
  - 47 件の新規テスト追加（buildBody/parseBodyObj 対称性・round-trip・差分更新・デフォルト値・CLI 互換）
  - 効果: 今後 body メタフィールドを追加する際の修正箇所が 12 箇所 → 1 箇所に縮約。位置ずれ事故リスクも消失

---

## [v2.1.0] - 2026-04-26

### Added

#### GitHub Sub-issue Integration
- `--project N` now automatically registers the created issue as a GitHub sub-issue via the REST API (`POST /repos/.../issues/N/sub_issues`)
- `/todo link X N` also registers the sub-issue relationship in addition to writing `project: #N` to the body
- `/todo migrate sub-issue [--dry-run]` — bulk-register existing `project: #N` issues as GitHub sub-issues (idempotent; 422 already-registered issues are skipped)

#### Project Management
- `/todo promote-project <#>` — promote an existing issue to a project (removes GTD labels, adds `📁 project`)
- `/todo unlink <#>` — remove sub-issue relationship and `project: #N` body line from a child issue
- `/todo weekly-project-audit` — scan all projects, detect missing next actions and stale (30+ day) projects, auto-write `reviewed_at` to stale project bodies
- `/todo list` project section now shows `reviewed_at` age ("最終レビュー: N日前") and ⚠️ badges for next-missing or stale projects
- `project` label is now managed separately from `GTD_LABELS`

#### Tickler File (Activate / Before / Promote)
- `--activate <date>` option on `add` and `edit` — set a future date on which the issue is automatically promoted from inbox to next
- `--before <Nd>` option on `add` and `edit` — automatically calculate activate as N days before `--due`
- When both `--activate` and `--before` are given, the earlier date wins
- `/todo promote` — elevate all issues whose activate date has arrived to next
- `daily-review` now calls `promote` automatically

#### Someday Review Management
- `/todo review-someday <#>` — record today as `reviewed_at` in the issue body for a someday task
- `/todo list someday` — issues with `reviewed_at` older than 30 days (or unset) are shown with ⚠️ at the top of the list
- Weekly review Step 5 shows ⚠️-flagged issues first and prompts `review-someday` recording

#### Waiting Activation
- `/todo edit <#> --activate <date>` and `/todo activate <#> <date>` — set the date when a waiting issue should automatically be promoted to next
- Waiting issues with an activate date are promoted to next on `daily-review`

#### Estimation
- `--estimate <time>` option on `add` and `edit` — record estimated work time (e.g., `2h`, `1h30m`, `30m`)
- `/todo list` shows `⏱Nh` next to estimated issues
- `/todo list --no-estimate` — filter to show only issues without estimates
- `/todo stats` shows estimated total and count for next tasks
- `/todo dashboard` shows today's total estimated time
- `/todo report` includes estimate vs. actual analysis section

#### Task Dependencies
- `--depends-on <#>` option — when the specified issue is completed with `/todo done`, the dependent issue is automatically promoted to next

#### List Filters
- `--no-due` filter — show only issues without a due date
- `--no-estimate` filter — show only issues without an estimate

#### Mobile Support (SH_MODE / MCP_MODE)
- `todo.sh` now auto-detects the execution environment
- **SH_MODE** (default): runs `todo-engine.js` locally via Node.js
- **MCP_MODE**: when `~/.claude/todo.sh` is absent (e.g., iOS Claude Code), maps commands directly to GitHub MCP

### Changed

#### Daily Review Enhancements
- **Step 0 (new)**: shows the previous day's "1 action" and asks for a follow-up
- **Step 3.5 (new)**: shows the top 3 next actions without a due date
- **Step 3.7 (new)**: shows the top 3 next actions without an estimate, with a split suggestion for large tasks
- **Inbox 2-minute rule**: for each inbox item, asks "Can you do this in 2 minutes? (y/n/skip)" — answering `y` marks it as done immediately

#### Weekly Review Enhancements
- **Step 4** replaced with `weekly-project-audit` (full project scan instead of manual review)
- **Step 5 (Someday)**: ⚠️-flagged items shown first; prompts `review-someday` recording

#### done Command
- After completing a project's child task, the command now shows candidate next tasks for the same project

### Internal

- `todo.md`: 176 → 283 lines (+107)
- `todo-engine.js`: 2,673 → 3,567 lines (+894)
- `todo.sh`: 33 → 44 lines (+11; Windows Git Bash TZ compatibility + TODO_TZ env var support)
- `tests/run-tests.sh`: 383 → 423 assertions (+40)
- `tests/scenarios.md`: 850 → 1,348 lines (+498; covers activate/before/promote, someday reviewed_at, sub-issue phase 1/3, mobile scenarios 36–40)

---

## [v2.0.0] - 2026-04-15

Initial public release. Three-layer architecture: `todo.md` (Claude slash command) + `todo-engine.js` (Node.js core engine) + `todo.sh` (launcher).

Core features: GTD 6-category management, 30+ commands, priority/context/recurrence, bulk operations, templates, weekly review, dashboard, reports, security rules (8 protections).
