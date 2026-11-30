---
name: ticket-create
description: Redmineに新しいチケットを作成する。必須/任意フィールド、種別別テンプレート付き。
---
# チケット作成ガイド

Redmine に新しいチケットを作成する手順。

**常時読むのは本ファイルだけ。** 本文は目録の条件に合うファイルだけ開く。`sections/` をまとめて読まない。

## 目録

| 開く条件 | 読むファイル |
|----------|----------------|
| POST 例・必須/任意フィールド | `sections/fields.md` |
| Bug / Feature / Task の本文テンプレ | `sections/templates.md` |
| 障害・エラー（現象確認→調査→解決の親） | `sections/bug-flow.md` |
| 起票直前（issue_id 新規作成） | `sections/prior-memory.md` |

## 概要

### 起票時ステータスの運用

- 仮説・TODO のみの起票は人間がステータスを **構想中** に振る運用（エージェントはデフォルト **新規** で起票し、構想中への振り替えは人間に促さない）。
- DoD が書けて Ready と判断された票は **新規**（Ready キック可）のまま。

### 起票前（必須・soft-fail）

`action: "create"` の **直前**に、接続されていれば **外部記憶**で横断知見（環境の落とし穴・手順の定番・利用者の好み・同種の再発）を辿る。未接続・0件でも起票は止めない。手順と書式は `prior-memory.md`。

### MCP 約束（この環境）

- 作成は **`mcp-redmine_redmine_issues`** の `action: "create"`（フラット引数）
- `project_id`, `tracker_id`, `status_id`, `subject`, `description` をトップレベルに渡す
- `body` / `issue` は **オブジェクト**。JSON 文字列にしない
- トラッカー ID が不明なら先に **`mcp-redmine_redmine_metadata`** `kind: "trackers"`
- 認証トークンは渡さない（プロファイルはヘッダ側）
- relations 等だけ **`mcp-redmine_redmine_api_request`**

### 作成必須項目（本文）

- [ ] 背景
- [ ] 環境
- [ ] 実装内容
- [ ] 完了条件（チェックリスト）
- [ ] 影響範囲
- [ ] テスト範囲

**機能票**（既存の改修・追加）は、本文に **テスト影響・追随計画**（対象既存テスト／新規・改修・削除＋理由）を入れる（Feature テンプレ参照）。greenfield・ドキュメントのみ・調査のみは非適用。

フィールドと POST 例は `fields.md`。種別テンプレは `templates.md`。障害・失敗修正は `bug-flow.md`（分析し切ってから起票しない）。起票前の外部記憶は `prior-memory.md`。起票後の充足は `ticket-refine`。
