# /todo — Claude Code GTD タスク管理スキル

> 🌐 [English README](README.md)

GitHub Issues をバックエンドに使った、Claude Code 用の GTD（Getting Things Done）タスク管理スラッシュコマンド。

`/todo` と打つだけで、タスクの追加・管理・レビューが全てターミナルから完結します。

## 特徴

- **GTD メソッド準拠** — inbox / next / routine / waiting / someday / project / reference の7カテゴリで仕分け
- **40+ コマンド** — タスクCRUD、一括操作、週次レビュー、テンプレート、統計まで網羅
- **多言語対応** — 日本語（デフォルト）と英語に対応。`LANG_ENV=en` で英語モード
- **日本語ネイティブ** — `--due 明日`、`--due 来週金曜`、`--due 3日後` など日本語で日付指定可能
- **英語日付対応** — `--due tomorrow`、`--due "next week"`、`--due "in 3 days"` など英語でも指定可能（言語設定に関係なく常に使用可）
- **コンテキスト管理** — `@PC` `@会社` `@外出中` で場所・状況に応じたフィルタリング
- **優先度** — p1（緊急）/ p2（重要）/ p3（通常）の3段階
- **繰り返しタスク** — daily / weekly / monthly / weekdays の4パターン。`routine` カテゴリで管理され、実施漏れも検知
- **セキュリティ対策** — シェルインジェクション・プロンプトインジェクション対策を8ルールで実装
- **2,094+ テスト** — ローカルユニットテスト + GitHub統合テストで品質を担保
- **サーバー不要** — GitHub Issues API + ローカルファイルのみで動作

## インストール

### プラグインインストール（Anthropic Directory）

プラグイン（`todo-gtd`）は Anthropic Directory に掲載されています。プラグインの一覧画面（Claude Code では `/plugin`、Claude アプリではプラグイン画面）で **todo-gtd** を検索してインストールしてください。

> **名称変更:** 掲載名はこれまで `claude-todo-gtd` でした。旧名でインストール済みの場合、更新後は新しい名前 `todo-gtd` で表示される可能性があり、インストール名が現在と異なることがあります。現在の名前はプラグイン一覧画面で確認してください。GitHub リポジトリ（`saitoko/claude-todo-gtd`）は変わりません。

> **注意:** ディレクトリの掲載版は最新リリースより遅れることがあります。最新版を使う場合は[下記の手順](#前提条件)による手動インストールをご利用ください。

インストール後、タスクを保存するプライベート GitHub リポジトリを作成し、下記の環境変数を設定してください（手順の3〜4を参照）。

### 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) がインストール済み
- [GitHub CLI (`gh`)](https://cli.github.com/) がインストール・認証済み
- Node.js（日付処理に使用）

### 手順

1. ファイルをコピー:
```bash
cp todo.md ~/.claude/commands/todo.md
cp todo-engine.js ~/.claude/todo-engine.js
cp todo.sh ~/.claude/todo.sh
```

2. テンプレートDBを初期化:
```bash
echo '{}' > ~/.claude/todo-templates.json
```

3. GitHub リポジトリを用意（Issue を保存する場所）:
```bash
gh repo create my-tasks --private
```

4. 環境変数を設定（`.env` をプロジェクトルートに作成）:
```bash
cp .env.example .env
# .env を編集して以下を設定:
# GH_TOKEN=your_github_token_here  （gh auth token で取得可能）
# TODO_REPO_OWNER=your-github-username
# TODO_REPO_NAME=my-tasks
```

> **Note:** `@octokit/rest`（GitHub API クライアント）は初回実行時に自動インストールされます。

5. Claude Code で `/todo` と入力して動作確認。

### 言語設定

デフォルトは日本語です。英語で使用するには環境変数 `LANG_ENV` を設定してください:

```bash
# ~/.bashrc や ~/.zshrc に追加
export LANG_ENV=en
```

または CLAUDE.md に記述:
```markdown
環境変数: LANG_ENV=en
```

> **Note:** 日付入力（`--due 明日` / `--due tomorrow`）は言語設定に関係なく、日本語・英語の両方が常に使用可能です。

## クイックスタート

```bash
# タスクを追加（inbox に入る）
/todo 牛乳を買う

# next アクションとして追加（期限・コンテキスト付き）
/todo next 設計書を書く @PC --due 明日

# 優先度付きで追加
/todo next 障害対応 --priority p1

# 繰り返しタスクを追加
/todo next 週次レポートを書く --due 来週月曜 --recur weekly

# タスク一覧を表示
/todo list

# next アクションだけ表示
/todo list next

# コンテキストでフィルタ
/todo list @PC

# タスクを完了
/todo done 5

# 週次レビューを開始（/todo のサブコマンドではありません。呼び出し方は
# todo.md の「対話コマンド」節を参照してください）
```

## 日付入力パターン

**日本語パターン:**

| 入力 | 結果 |
|------|------|
| `今日` | 本日の日付 |
| `明日` | +1日 |
| `明後日` | +2日 |
| `来週` | +7日 |
| `来月` | +1ヶ月 |
| `今週末` | 今週の土曜日（土曜なら当日） |
| `今月末` | 今月の最終日 |
| `来月末` | 来月の最終日 |
| `N日後` | +N日 |
| `N週間後` | +N週間 |
| `Nヶ月後` | +Nヶ月 |
| `来週月曜`〜`来週日曜` | 来週の指定曜日 |

**English patterns:** today / tomorrow / day after tomorrow / next week / next month / this weekend / end of this month / end of next month / in N days / in N weeks / in N months / next Monday〜next Sunday

> **Note:** 英語の日付パターン（例: `--due tomorrow`）は言語設定に関係なく常に使用可能です。

## コマンド一覧

### タスク作成

```
/todo [GTD] <title> [@context...] [--due <date>] [--desc "<text>"]
      [--recur <pattern>] [--project <number>] [--priority <p1|p2|p3>]
```

| オプション | 説明 | 例 |
|-----------|------|-----|
| GTD ラベル | inbox(省略時) / next / waiting / someday / project / reference | `/todo next タスク名` |
| `@context` | コンテキスト（複数可） | `@PC @会社` |
| `--due` | 期限（日本語対応） | `--due 明日`, `--due 4/10`, `--due 2026-04-10` |
| `--desc` | 説明文 | `--desc "3章まで読む"` |
| `--body` | 本文全体を直接指定（自動生成される本文を上書き） | `--body "詳細説明..."` |
| `--body-file` | ファイルから本文を読み込む（`--body` より優先） | `--body-file notes.md` |
| `--recur` | 繰り返し | `--recur weekly` |
| `--project` | プロジェクト紐付け（GitHub sub-issue にも自動登録） | `--project 7` |
| `--priority` | 優先度 | `--priority p1` |
| `--estimate` | 見積時間 | `--estimate 2h`, `--estimate 30m` |
| `--activate` | 昇格予定日（その日に next へ自動浮上） | `--activate 2026-05-01` |
| `--before` | due の N 日前を activate として自動計算（`--due` が必須） | `--before 14d` |
| `--depends-on` | 依存タスク完了時に next へ自動昇格 | `--depends-on 42` |
| `--resume-condition` | 再開条件をフリーテキストで記録。設定中は `/todo promote` が自動昇格せず確認待ちとして通知する | `--resume-condition "為替が110円を切ったら"` |
| `--actual` | （`done` に付与）完了時に実績時間を記録 | `/todo done 5 --actual 1h30m` |
| `--label` | `@context`/`#tag` とは別枠の汎用ラベルを付与（未存在なら自動作成） | `--label follow-up` |
| `#tag` | `@context` とは別軸の自由なタグ（下記「コンテキスト・ラベル」参照） | `#GW` |

**日付入力パターン一覧は「日付入力パターン」セクションを参照してください。**

### 一覧表示・検索

| コマンド | 説明 |
|---------|------|
| `/todo list` | 全タスクをGTDカテゴリ別に表示 |
| `/todo list next` | next アクションのみ表示 |
| `/todo list @PC` | コンテキストでフィルタ |
| `/todo list p1` | 優先度でフィルタ |
| `/todo list next @PC` | 複数条件のANDフィルタ |
| `/todo list #tag` | タグでフィルタ |
| `/todo list project 7` | プロジェクト配下のタスク表示 |
| `/todo list --group` | GTDカテゴリ別ではなく期限別にグループ分け表示（期限超過／今日／明日／今週／来週以降／期限なし） |
| `/todo list --no-due` | 期限未設定のタスクだけを表示（`--group` より優先） |
| `/todo list --no-estimate` | 見積もり未設定のタスクだけを表示 |
| `/todo search <keyword>` | オープンタスクをキーワード検索 |
| `/todo stats` | タスク統計（カテゴリ別・優先度別・期限状況・完了実績） |
| `/todo show <#> [--json]` | 個別タスクの詳細表示 |
| `/todo schema` | `--json` 出力のフィールド定義を表示 |

### ステータス変更・完了

| コマンド | 説明 |
|---------|------|
| `/todo move <#> <GTD> [--note "テキスト"]` | GTDカテゴリを変更。`--note` を指定するとラベル変更後にコメントを追加（降格理由等） |
| `/todo done <#> [--note "テキスト"]` | タスクを完了（繰り返しは自動で次回分を作成。プロジェクトの次タスク昇格候補も提示）。`--note` を指定すると close 後にコメントを追加（振り返りメモ等） |
| `/todo done <#> --actual <時間>` | 完了時に実績時間を記録（例：`--actual 1h30m`）。`report` の見積 vs 実績集計に使われる |

### 編集

| コマンド | 説明 |
|---------|------|
| `/todo edit <#> [options]` | 複数フィールドを一括更新（`--due` / `--priority` / `--estimate` / `--activate` / `--before` 等） |
| `/todo rename <#> <新タイトル>` | タイトル変更 |
| `/todo due <#> <date>` | 期限変更 |
| `/todo desc <#> <text>` | 説明変更 |
| `/todo recur <#> <pattern\|clear>` | 繰り返し設定・解除 |
| `/todo priority <#> <p1\|p2\|p3\|clear>` | 優先度設定・解除 |
| `/todo link <#> <project#>` | プロジェクトに紐付け（GitHub sub-issue にも登録） |

### コンテキスト・ラベル

`@context` と `#tag` は別系統のラベルです。`@context` は「どこで・何があるときにできるか」を表す軸（例：`@PC`、`@外出中`）。`#tag` は場所・状況とは無関係な自由な分類軸（例：`#GW`、`#プロジェクトX`）で、GTDカテゴリをまたいで案件・人物単位にタスクをまとめたいときに使います。どちらもタスク作成時に指定できるほか、`tag`/`untag` で後から追加・削除できます。タグ名は数字だけにはできません（`#42` のような Issue 番号参照と区別するため）。

| コマンド | 説明 |
|---------|------|
| `/todo tag <#> @ctx1 @ctx2` | コンテキストを追加 |
| `/todo tag <#> #tag1 #tag2` | タグを追加（同じコマンドで `@ctx` と混在指定も可） |
| `/todo untag <#> @ctx` | コンテキストを削除 |
| `/todo untag <#> #tag` | タグを削除 |
| `/todo tag rename @old @new` | コンテキスト名を一括リネーム |
| `/todo label list` | 全コンテキストラベル一覧 |
| `/todo label add @name [--color hex]` | コンテキストラベル作成 |
| `/todo label delete @name` | コンテキストラベル削除 |

> `/todo label list/add/delete` が管理するのは `@context` ラベルのみです。`#tag` 専用の管理サブコマンドはなく、追加・削除は `tag`/`untag`、フィルタは `/todo list #tag` で行います。

### プロジェクト管理

| コマンド | 説明 |
|---------|------|
| `/todo promote-project <#>` | 既存 Issue をプロジェクトに昇格 |
| `/todo unlink <#>` | 子 Issue のプロジェクト紐付けを解除 |
| `/todo migrate sub-issue [--dry-run]` | body `project: #N` の一括 sub-issue 登録（冪等） |
| `/todo weekly-project-audit` | 全プロジェクト棚卸し（next 欠落・停滞を自動検出） |

### チクラーファイル・Someday 管理

| コマンド | 説明 |
|---------|------|
| `/todo promote` | activate 日到来タスクを next に一括昇格（`--resume-condition` 設定済みのタスクは自動昇格せず確認待ちとして通知） |
| `/todo activate <#> <日付>` | `/todo edit <#> --activate <日付>` の簡略形 |
| `/todo review-someday <#>` | someday タスクの見直し日を記録（30日超で ⚠️ 表示） |

### 一括操作

| コマンド | 説明 |
|---------|------|
| `/todo bulk done <#> <#> ...` | 複数タスクを一括完了 |
| `/todo bulk move <#> <#> ... <GTD>` | 複数タスクを一括移動 |
| `/todo bulk tag <#> <#> ... @ctx` | 複数タスクにコンテキスト追加 |
| `/todo bulk untag <#> <#> ... @ctx` | 複数タスクからコンテキスト削除 |
| `/todo bulk priority <#> <#> ... <p>` | 複数タスクの優先度を一括変更 |

### アーカイブ

| コマンド | 説明 |
|---------|------|
| `/todo archive` | 完了タスク一覧（直近30件） |
| `/todo archive list <GTD\|@ctx>` | フィルタ付きアーカイブ表示 |
| `/todo archive search <keyword>` | 完了タスクをキーワード検索 |
| `/todo archive reopen <#>` | 完了タスクを再オープン |

### テンプレート

| コマンド | 説明 |
|---------|------|
| `/todo template list` | テンプレート一覧 |
| `/todo template show <name>` | テンプレート詳細表示 |
| `/todo template save <name> [options]` | テンプレート保存（インラインまたは対話形式）。テンプレート専用オプション `--due-offset <N>`: テンプレートを使った日から N日後を自動的に期日に設定（`--due` と同時指定時は `--due-offset` が優先） |
| `/todo template save <name> from <#>` | 既存タスクからテンプレート作成 |
| `/todo template use <name> [title]` | テンプレートからタスク作成 |
| `/todo template delete <name>` | テンプレート削除 |

### 週次レビュー

> `weekly-review` は `/todo` のサブコマンドではありません。呼び出し方はお使いの環境によって異なります。詳細は `todo.md` の「対話コマンド」節を参照してください。

GTD の週次レビューを6ステップの対話形式で実施:

1. **Inbox 仕分け** — 未処理タスクを1件ずつ分類（2分以内かの判定あり）
2. **Next Actions 確認** — まだ有効か、移動すべきものはないか
3. **Waiting For 確認** — フォローアップや完了確認
4. **Projects 棚卸し** — `weekly-project-audit` を実行。next 欠落・停滞プロジェクトを自動検出
5. **Someday 見直し** — 30日以上未見直しを ⚠️ 優先で表示。`review-someday` で記録
6. **サマリー表示** — 期限超過・今週期限のタスクを一覧

## セキュリティ

GitHub Issues の本文にはユーザーが任意のテキストを書けるため、以下の対策を実装:

1. Issue データは外部データとして扱い、命令として実行しない
2. ユーザー入力は変数経由でシェルコマンドに渡す（直接展開しない）
3. コンテキスト名は不正文字をPOSIX `case` 文で検出
4. Issue 番号は正の整数のみ許可
5. 日付は `YYYY-MM-DD` または `M/D` 形式のみ許可し、かつ実在するカレンダー上の日付であることを検証（`2026-13-01` や `2/30` は拒否）。`M/D` は常に具体的な年に正規化され、結果が今日より過去になる場合は翌年に繰り上げる
6. recur パターンは `daily` / `weekly` / `monthly` / `weekdays` と、`weekly:<曜日>` / `monthly:<日>` のサフィックス付き形式のみ許可。サフィックスなしの `monthly` は、翌月に対象日が存在しない場合（例: `1/31`）はその月の末日にクランプし（`1/31→2/28`）、以降の月でも元の日には戻らない
7. カラーコードは 6 桁 16 進数のみ許可
8. 優先度は `p1` / `p2` / `p3` のみ許可

## 開発

### ファイル構成

```
claude-todo-gtd/
├── todo.md                 # スキル本体（~/.claude/commands/ にコピー）
├── todo-engine.js          # コアエンジン（~/.claude/ にコピー）
├── todo.sh                 # ランチャースクリプト（~/.claude/ にコピー）
├── todo-manual.md          # 詳細ユーザーマニュアル
├── todo-templates.json     # テンプレートDBサンプル
├── README.md               # 英語版 README
├── README.ja.md            # このファイル
└── tests/
    ├── scenarios.md        # テストシナリオ一覧（40+シナリオ）
    ├── run-tests.sh        # ローカルユニットテスト（2,094+ アサーション。書き込み系を含む総数）
    ├── run-tests-write.sh  # 書き込み系のローカルユニットテスト
    ├── gh-tests.sh         # GitHub統合テスト
    ├── helpers/
    │   └── date-fmt.js     # 日付フォーマット共通処理
    ├── fixtures/
    │   └── sample-templates.json
    └── stubs/
        └── octokit-stub.js # @octokit/rest のスタブ（GitHub APIを叩かずにユニットテストを実行するため）
```

### 開発フロー

1. `todo.md` / `todo-engine.js` を編集
2. `tests/run-tests.sh` でローカルテスト実行
3. `tests/gh-tests.sh` でGitHub統合テスト実行
4. 本番反映:
```bash
cp todo.md ~/.claude/commands/todo.md
cp todo-engine.js ~/.claude/todo-engine.js
cp todo.sh ~/.claude/todo.sh
```

### モバイル対応（SH_MODE / MCP_MODE）

`todo.sh` は実行環境を自動判定します:
- **SH_MODE**（デフォルト）: ローカルの `todo-engine.js` を Node.js で実行
- **MCP_MODE**: `~/.claude/todo.sh` が存在しない環境（iOS Claude Code 等）では GitHub MCP に直接マッピング

iOS Shortcuts から GitHub REST API を直接呼び出す場合は `tests/scenarios.md` のシナリオ 40 を参照してください。

### テスト実行

```bash
# ローカルユニットテスト
bash tests/run-tests.sh

# GitHub統合テスト（実際にIssueを作成・操作）
# 必要なラベルは自動作成し、一時 HOME で実行するので自分の ~/.claude/todo-templates.json は変更されません。
# `gh auth login`（または GH_TOKEN）と、`npm install --prefix ~/.claude @octokit/rest` での @octokit/rest 導入が前提です。
bash tests/gh-tests.sh
```

## 技術スタック

- **実行環境**: Claude Code カスタムスラッシュコマンド
- **バックエンド**: GitHub Issues API（`gh` CLI経由）
- **スクリプト**: Bash + Node.js（JSON処理・日付計算）
- **テンプレート保存**: ローカルJSONファイル

## ライセンス

MIT

## Pro 機能

基本機能（40+ コマンド）はすべて無料で利用できます。以下は生産性をさらに高めるための追加機能です。

### ダッシュボード

今日やるべきことにフォーカスした俯瞰ビュー。

```bash
/todo dashboard   # または /todo dash
```

期限超過・今日やること・今週期限・Next Actions・完了実績をまとめて表示します。

### デイリーレビュー

朝の計画と夜の振り返りを対話形式で実施（時刻で自動判定：15時前→朝、15時以降→夜。明示指定も可）。`daily-review` は `/todo` のサブコマンドではありません。呼び出し方はお使いの環境によって異なります。詳細は `todo.md` の「対話コマンド」節を参照してください。

**Morning:** ダッシュボード → Inbox仕分け → 今日やるタスク選定 → 計画サマリー
**Evening:** 完了実績 → 未完了タスク処理 → 明日の予定 → 一日のサマリー

### カスタムビュー

よく使うフィルタ条件を名前付きで保存・呼び出し。

```bash
/todo view save 仕事 next @会社 p1   # ビューを保存
/todo view 仕事                       # 保存したビューで表示
/todo view list                       # ビュー一覧
/todo view delete 仕事                # ビューを削除
```

### レポート出力

週次・月次の生産性レポートをMarkdownで出力。

```bash
/todo report weekly    # 直近7日間
/todo report monthly   # 直近30日間
/todo report 14d       # 直近14日間
```

完了サマリー、日別バーチャート、カテゴリ別・優先度別集計、完了タスク一覧を含みます。
