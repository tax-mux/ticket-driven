# AGENTS.md — ticket-driven

## HARD GATE（必須）

- **カレントディレクトリと対になるプロジェクトを第一選択肢として考える**
  - デフォルトでは、作業中のカレントディレクトリが指すリポジトリ/プロジェクトを優先して判断する
  - 例: `$HOME/work/develop/[project-name]` → リポジトリ名 / Redmine プロジェクト識別子
- **文脈でプロジェクトを選択**
  - チケットのRedmineプロジェクト情報（またはチケット番号の所属）とカレントディレクトリを照合
  - チケットが既存の場合は `project_id` に従う
  - 新規チケット作成時はカレントディレクトリに対応するプロジェクトを優先
  - 判断が迷う場合は `ticket-refine` または `ticket-driven` スキルでワークフロー検証
- `issue_id` 未確定のままコード変更・コミット・PR しない
- 日常は最小フローで **自動完走**: 精緻化（要件充足）→ 分割判定 → 着手ノート → テスト計画（漏れ拾い） → 実装（リファクタ意識）→ テスト実行 → code-refactor 事後検討 → 完了ノート → Resolved
- 着手時に要件が不足、または完了条件が検証不能なら、確認せず `ticket-refine` してから実装（DoD があるだけではスキップしない。充足済みなら更新だけスキップ）
- 精緻化の直後に `ticket-split` を **機能構成→セッション完走** で判定する（1 PR の大きさでは判定しない。1セッションで収まる単一まとまりなら分割不要。粗い子は再分割。詳細は `skills/ticket-driven/SKILL.md`）

## Redmine プロジェクト

ローカル環境に合わせて埋める（秘密は `.env` / 環境変数のみ）。

| 項目 | 値 |
|------|-----|
| プロジェクト識別子 | `{your-redmine-project}` |
| プロジェクト名 | （Redmine 上の表示名） |
| APIキー | 環境変数 `REDMINE_API_KEY` に設定 |
| URL | `http://127.0.0.1:3000`（または自前 Redmine） |

## Git / リモート

| 項目 | 値 |
|------|-----|
| ホスティング | GitBucket / GitHub 等（環境依存） |
| URL | `http://{git-host}:{port}` または `https://github.com/{owner}/{repo}` |
| リポジトリ | `ticket-driven` |

## スキル配置

| 場所 | 用途 |
|------|------|
| `skills/<name>/SKILL.md` | 正本（Cursor / OpenCode / Hermes 共通） |
| `.cursor/skills/<name>` | Cursor プロジェクトスキル（正本への symlink） |
| `~/.cursor/skills/<name>` | Cursor 個人グローバル（正本への symlink） |
| `~/.agents/skills/<name>` | OpenCode 既定探索（正本への symlink。コピー禁止） |
| `~/.hermes/skills/software-development/<name>` | Hermes（正本への symlink。コピー禁止） |
| `~/.pi/agent/skills/<name>` | pi ホスト（正本への symlink。コピー禁止。compose は bind-mount） |
| `.opencode/opencode.jsonc` | OpenCode 登録（gitignore。example からコピー） |
| `.cursor/mcp.json` | Cursor MCP（gitignore。`.cursor/mcp.json.example` からコピー。**Redmine 必須**。外部記憶 MCP は任意）。秘密は `.env`） |
| `.env` | Cursor MCP 用秘密（gitignore。`.env.example` からコピー） |

コピーが残ったら `./tools/sync-skill-links.sh` で正本リンクに戻す。

Hermes の `agent.system_prompt` はスキルとは別のスナップショット。現行 TelosPVL ID（OpenCode `$HOME/.config/opencode/scripts/telospvl-boot-lib.js` と同じ）を取り込む:

```bash
hermes-sync-opencode-rules
```

実体は `$HOME/.hermes/scripts/sync-opencode-global-rules.py`。反映には Hermes の再起動が必要（再起動は自動化しない）。

スキル選択の索引（いつ→スキル）: `skills/navigation-protocol.md`

## スキル一覧

| スキル名 | 内容 |
|---------|------|
| `ticket-driven` | チケット駆動開発の全体ワークフロー |
| `ticket-create` | チケット作成 |
| `ticket-list` | チケット一覧取得 |
| `ticket-refine` | チケット精緻化（分割前の要件充足） |
| `ticket-relation` | チケット関連付け |
| `ticket-split` | チケット分割（機能構成→セッション完走） |
| `ticket-status` | ステータス別アクション |
| `ticket-update` | チケット更新 |
| `ticket-evaluate` | 実装を DoD 照合で点検し、評価をジャーナルへ追記 |
| （ticket-driven 内）`request-eval` | 別途評価エージェント定義時の計画/実装評価依頼（自己評価禁止） |
| `git-commit` | Gitコミット（依頼時。標準ルールと併用） |
| `git-pr` | PR作成（gh / GitBucket API） |
| `git-branch` | ブランチ操作 |
| `git-rebase` | リベース操作 |
| `git-diff` | diff確認・レビュー |
| `git-log` | ログ検索 |
| `code-refactor` | 実装中の予防＋600行超分割・ネスト5超浅化の事後検討 |

### Git スキルと Cursor 標準ルール

- コミット・PR の安全手順は Cursor ユーザールールが既定。
- `git-*` スキルは GitBucket API・本リポの命名/レビュー観点の補完。矛盾時はユーザー明示指示を優先。

## 優先度

| 優先度 | 定義 | 対応 |
|--------|------|------|
| 高 | 緊急・致命的な問題、即座に対応が必要 | 即座に対応 |
| 中 | 通常の開発タスク、計画通りに対応 | 計画通りに対応 |
| 低 | 改善提案、余裕のある対応 | 余裕のある対応 |

## チケット

| ID | 題名 | 種別 | 状態 | 優先度 | 作成日 |
|----|------|------|------|--------|--------|
| 2 | チケット駆動開発用AIエージェントスキル作成 | 機能 | 解決 | 通常 | 2026-07-28 |

## ワークフロー

### 着手前チェックリスト

1. リモートリポジトリが確保されているか確認（`git remote -v`）
   - 未確保の場合: チケットに「リポジトリ未作成」を登録し、保留にする
2. チケットの内容を確認
3. 要件が薄い、または完了条件が検証不能なら `ticket-refine` で充足する（DoD があるだけではスキップしない）
4. 精緻化の直後に `ticket-split` を **機能構成→セッション完走** で判定する（1セッションで収まる単一まとまりなら分割不要。粗い子は再分割）
5. UI・画面変更ならテスト計画に **Playwright 確認＋スクショ添付**を含める（添付は `redmine_issues` の `attachment_paths` → `/attach/...`。詳細は `ui-verify.md`）

### 実装中

6. 実装中は随時 `ticket-driven` のジャーナル記録テンプレートで更新
7. 開発タスクは必ずRedmineチケットで管理
8. 進捗は随時Redmineジャーナルに記録
9. 作業時間は必ずRedmineのタイムエントリーに記録する

### 完了時

10. **説明には必ずリモートリポジトリURLを記述**
11. **作業区切りごとにジャーナルにコメント**
12. **完了前は既存本文を直すだけ**（完了条件を `[x]`、リポジトリURLなど欠け埋め。薄いテンプレで説明を差し替えない）
13. **UI変更はスクショ添付済みであること**（`attachment_paths` → `/attach/...`。`ui-verify.md`）
14. **欠けを埋めてから解決**
15. **作業完了後のコミットと PR はユーザー依頼時、または完了条件に含まれるとき**

### デプロイ

1. ステージング環境で動作確認
2. 本番環境へデプロイ
3. 本番環境で動作確認
4. Redmineジャーナルにデプロイ完了を記録

## リリース管理

- バージョン番号: `semver` (メジャー.マイナー.パッチ)
- リリースノート作成: 完了条件・変更点・影響範囲を記載
- タグ作成: `git tag v{version}`
- リリースノートはRedmineドキュメントとして登録

## 緊急対応

- 障害発生時は優先度「高」で即座に対応
- 事後にチケット作成（背景に障害内容を記載）
- 原因調査後、根本対策を別途チケット化

## 進捗追跡

- 進捗率はタスク完了ごとに更新（0% → 25% → 50% → 75% → 100%）
- 完了条件のチェックリストは随時更新
- 完了条件のチェックボックスは完了時に [x] に変更
