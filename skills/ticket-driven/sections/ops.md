# Redmine MCP・ステータス・操作例

## ジャーナル（作業ログ）の読み方

- **正本:** チケット get 応答の **`journals`** 配列（各要素の `notes`）
- **取得:** `redmine_issues` action `get` + `include: ["journals"]`（再開・分割証拠は Tier 3）
- **書き込み:** `redmine_issues` `action: "update"` + `notes`（+ 必要なら `status_id` / `done_ratio`）。逃げ道として `redmine_api_request` PUT の `issue.notes` も可
- **禁止:** 作業リポジトリ内の `.ticket-driven/`、`journal.md`、`read_file` でジャーナルを探す
- **禁止:** 子の `parent_issue_id` 紐付けだけ／ローカルメモを分割証拠の代わりにする
- **補助:** 外部記憶は任意。未接続でも Redmine だけで完結する。接続していても Redmine の代わりにしない（不足分の get を先）

## ジャーナル（notes）最短例 — 分割証拠・着手・完了

**「ノート用ツールが無い」は誤り。** 分割証拠・着手・完了はすべて Redmine の `notes` で書く。ローカルファイルや親子ツリーだけでは HARD GATE を満たさない（スキル `sections/journal.md`）。

分割証拠（親）:

```json
{
  "action": "update",
  "issue_id": "{ID}",
  "notes": "分割: 機能構成→セッション完走\n- #{CHILD_ID}: 子題名A\n- #{CHILD_ID2}: 子題名B\n着手順: #{CHILD_ID} → #{CHILD_ID2}\n作業単位は子。親はハブ。"
}
```

分割不要（親・省略禁止）:

```json
{
  "action": "update",
  "issue_id": "{ID}",
  "notes": "分割不要: DoD=2個 / 中心ファイル目安=1成果 / 理由=単一スクリプト変更で1セッション完走"
}
```

着手（実装チケット＝子があるなら子）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 2,
  "notes": "着手: {概要}\n\n委任パック:\n- 作業単位: #{CHILD_ID}\n- DoD: ...\n- 影響範囲: ...\n- 検証: ...\n- 依存: なし\n- 禁止: 親実装 / 他子侵食 / 範囲外メタ"
}
```

レビュー提出（実装検証後。**先に `リファクタ検討:`**。進行中のまま解決しない）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 7,
  "notes": "リファクタ検討: 非該当 — 触ったソース最大 180行・ネスト3\nレビュー提出: 実装検証済み。ticket-evaluate 待ち。\n評価依頼: 実装 — #{CHILD_ID} — 先方:{識別名}"
}
```

`リファクタ検討:` は **必須**（`実施|見送り|非該当`。無ければ `ticket-eval-gate` がレビュー／評価依頼を止める。詳細は `refactor.md`）。  
`評価依頼:` 行は **別途評価エージェント定義時のみ**必須（未定義なら省略可。詳細は `request-eval.md`）。

`status_id` の **7** は本環境の「レビュー」目安。必ず `redmine_metadata` `kind: "issue_statuses"` で確認する。

計画評価依頼（split 直後・定義時。親または単一票）:

```json
{
  "action": "update",
  "issue_id": "{PARENT_OR_SINGLE}",
  "notes": "評価依頼: 計画 — #{ID} — 先方:{識別名} — 子: #a,#b"
}
```


評価不合格時の差し戻し（実装側。評価側は status を触らない）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 2,
  "notes": "差し戻し: 評価不合格 — {要約}. 進行中に戻して修正する。"
}
```

完了（評価合格後。**先に**必要なら `done_ratio`。順序は下記「done_ratio とステータス」）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "done_ratio": 100,
  "notes": "完了: {概要}\n検証:\n- [x] {DoD項目1} — 実行: `{コマンド}` → {n} pass / {m} fail\n- [x] {DoD項目2} — 添付: {ファイル名}\nクローズ監査: DoD全[x]=yes / 検証一致=yes / 親実装なし=yes / 範囲内=yes / 調査のみでない=yes / ステータス実体=yes / done_ratio実体=yes / 人手想定とブースト=yes / 評価済み=yes\nブースト: 想定{estimated_hours}h / 経過{h}h ≈ {倍率}x"
}
```

その直後に出口ステータスへ（レビュー→**解決** / **デプロイ待ち** / **デプロイ可**。同じ update にまとめても可。まとめるなら `done_ratio` と `status_id` を **同時**に送る）。

**出口判定（作業済後）**:
1. **コミットまたはプッシュが残る**（まだコミット依頼が無い） → **デプロイ待ち**（デプロイしない。**このセッションではデプロイ可へ上げない**）
2. **すでにデプロイ可**（ユーザーが移した／別途明示指示で遷移済み）→ **コミット依頼**として必要なら **commit＋push** → **対象リポのデプロイ** → 成功なら **解決**（**自己デプロイではない**）
3. **どれも残らない** → **解決**

残なし（解決。本環境目安 `status_id: 3`）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 3
}
```

コミットまたはプッシュ残（デプロイ待ち。本環境目安 `status_id: 9`）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 9,
  "notes": "デプロイ: 待ち — {未コミット／未push など1行}"
}
```

リリース経路（デプロイ可。本環境目安 `status_id: 10`）。**デプロイ可は自己デプロイではなく、指示を受けたもの**（#2859/#2869。キック＝コミット依頼）。未コミット／未push なら先に commit＋pushし、続けて **対象リポ**をデプロイする。

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 10,
  "notes": "デプロイ: 可 — コミット依頼（必要なら commit+push）→ 対象リポのデプロイ実行へ"
}
```

デプロイ成功後（解決）:

```json
{
  "action": "update",
  "issue_id": "{CHILD_ID}",
  "status_id": 3,
  "notes": "デプロイ完了 → 解決\n- commit/push: {sha or none}\n- 手順: `{deploy command}`\n- 成果物: {path or summary}"
}
```

ツール: `redmine_issues`。`add_note` action は無い。`status_id` は必ず `redmine_metadata` で確認する。

## 人手想定（`estimated_hours`）とブースト

**意味**: `estimated_hours` ＝ **エージェント無し・人手だけの想定工数（人時）**。エージェントが速い前提で短く見積もらない。`due_date` は期限日用であり、ブースト計算には使わない。

**いつ入れる**

| タイミング | 必須 |
|------------|------|
| create / refine | 実装チケットに設定（未設定なら refine で埋める） |
| split で子作成 | 各子に人手想定を付ける。親ハブにも機能全体の想定を推奨 |
| B 着手直前 | まだ null なら **着手ノートより先に** update で入れる |

create / update 例:

```json
{
  "action": "create",
  "project_id": "{プロジェクト}",
  "tracker_id": 2,
  "status_id": 1,
  "subject": "タイトル",
  "description": "説明",
  "estimated_hours": 8
}
```

```json
{
  "action": "update",
  "issue_id": "{ID}",
  "estimated_hours": 8,
  "notes": "精緻化: 人手想定 8h を estimated_hours に設定"
}
```

フラット引数で弾かれるときだけ `redmine_api_request` PUT の `issue.estimated_hours` に逃げる。

**ブースト行**（Resolved 直前の完了ノートに必須。`close-audit.md` と対）:

```
ブースト: 想定{estimated_hours}h / 経過{closed_on−created_on の h}h ≈ {倍率}x
```

- 経過は壁時計（小数可）。`経過 < 0.05h` なら `≈ —（経過極短・参考）` と書く
- 倍率は `想定 / 経過`（小数1桁目安）。spent_hours 手入力は要求しない

## Redmine MCP 呼び出しの約束（この環境）

- `redmine_issues`: **`list` / `get` / `create` / `update`**（フラット引数）。ジャーナルは update の `notes`
- relations・特殊 REST だけ **`redmine_api_request`**
- `issue` / `relation` / `body` / `query` は **オブジェクト**。JSON 文字列にしない
- `issue_id` は文字列（`"{ID}"`）。誤って `id` キーを使わない
- `get` の `include` は **文字列配列**（`["journals","attachments"]`）
- list のフィルタは **`query` オブジェクト**へ
- **一覧に description は無い**（件名で選び、本文は get）。`GET /issues.json` / `GET /projects.json` も同様
- `redmine_api_request` の `path` は **相対パスのみ**（`/issues/{ID}.json`）。フル URL は禁止
- 認証トークンは渡さない。MCP 非接続時は `./tools/redmine_helper.sh`（`REDMINE_API_KEY` 必須）
- **添付（画像等）**: 本線は `redmine_issues` の `attachment_paths`。ホスト `~/work/develop/attach/<subdir>/` に置き、コンテナパス `/attach/<subdir>/...` を渡す（詳細は `ui-verify.md`）。`attachment_base64`・ホスト直パス・`/tmp/attach`・コンテキストへの base64 流し込みは禁止。MCP 非接続時のみ `./tools/redmine_helper.sh attach`
- HTTP 不通時は Redmine / DB コンテナ起動を先に試す
- update の ACK（`ok` / `null` 風）だけで成功としない。必要なら直後に `get` して status / done_ratio / journals を確認

## 取得 Tier（コンテキスト節約）

Redmine get は **必要最小の `include`** に留める。一覧は常に Tier 0。

| Tier | 操作 | `include` | 使う場面 |
|------|------|-----------|----------|
| 0 | `list` | なし | 探索・重複チェック・Open 票の洗い出し |
| 1 | `get` | なし（description のみ） | 新規着手・精緻化・子 1 枚の実装（委任パック済み） |
| 2 | `get` | `["children"]` | 分割判定・子の特定・親ハブの構造確認 |
| 3 | `get` | `["journals"]` または `["journals","children"]` | 再開・クローズ監査・分割証拠（`分割:` / `分割不要:`）の確認 |

**運用ルール**

- 原則 **下位 Tier から**試し、情報が足りなければ 1 段だけ上げる
- **親ハブに実装着手しない**。親は Tier 2 まで。分割証拠が journal に無いときだけ Tier 3
- **委任パック＋description** で DoD・検証・依存が読めるなら、再開も Tier 1 でよい（詳細は `resume.md`）
- 外部記憶があっても **Tier 取得の前提にしない**（Redmine get が足りる）。要約はヒント程度
- **同一セッション**で同票を Tier 3 で再 get しない（既に読んだ journals を再利用）

Tier 1 の例:

```json
{ "action": "get", "issue_id": "{ID}" }
```

Tier 3 の例:

```json
{ "action": "get", "issue_id": "{ID}", "include": ["journals", "children"] }
```

ツール: `redmine_issues`

## ステータス（本環境の目安）

必ず `GET /issue_statuses.json`（または `redmine_metadata` `kind: "issue_statuses"`）で確認すること。

| 意味 | よくある ID | エージェント通常経路 |
|------|-------------|----------------------|
| 新規 | 1 | 可 |
| 進行中 | 2 | 可 |
| レビュー | 7 | **実装検証後・評価待ち**（LLM 評価用。フィードバックと混同しない） |
| デプロイ待ち | 9 | **コミットまたはプッシュが残る完了出口**（着手禁止・デプロイしない・実装キック対象外）。→デプロイ可は **ユーザー** または **別途明示指示を受けたエージェント** のみ |
| デプロイ可 | 10 | **リリース経路**（上記の遷移後。**コミット依頼**＝必要なら commit＋push → 対象リポのデプロイ。実装しない。自己デプロイではない。成功後に解決） |
| 解決 | 3 | **コミットもプッシュもデプロイも残らない完了出口**（レビュー経由、またはデプロイ可からのデプロイ成功） |
| フィードバック | 4 | 人からの差し戻し用（LLM 評価には使わない） |
| 終了 | 5 | **使わない**（権限外・誤用多発。人が閉じる） |
| 構想中 | 8 | 起票・構想のみ。着手禁止 |

標準遷移（エージェント）: `新規 → 進行中 → レビュー →（不合格なら進行中）→ 解決` / `→ デプロイ待ち` /（ユーザーまたは別途明示指示のエージェントが）`→ デプロイ可 →（commit+push 必要なら実行）→（デプロイ成功）→ 解決`。人の Feedback 経由あり。

**デプロイ待ち → デプロイ可**（#2859）: **(1) ユーザーがデプロイ可にする** / **(2) 別途エージェントが遷移の明示指示を受けて移す**。実装完了セッションやモニターが **独断で上げない**。デプロイ可→解決はデプロイ成功時。

## done_ratio とステータス（順序必須）

Redmine は **解決(3) のあと `done_ratio` が凍結**することが多い。逆順（先に解決→後から rate）は失敗する。

**正しい順序（どちらか）**

1. Open（新規1 / 進行中2）のまま `done_ratio` を設定 → その後 `status_id: 3`
2. **1回の update** で `done_ratio` と `status_id: 3`（および完了 `notes`）を同時送信

**禁止**

- 解決(3) のあとに `done_ratio` だけ更新しようとすること
- エージェント通常経路で **終了(5)** にすること（権限外・親集計の誤解の元。閉じるのは人）
- update の ACK（`ok: true` / 空 body / null 風）だけで成功とすること → **直後に `get`** し、意図した `status.id` と `done_ratio` を確認。違えばプロファイル／権限を疑い、直るまで Resolved 扱いにしない

親ハブ: 子を Resolved にするたびに、親がまだ Open のうち親の `done_ratio` を更新する（`after-split.md`）。親を完了出口へする直前も同様に rate→解決（デプロイもコミットも残らず）/ rate→デプロイ待ち（コミットまたはプッシュ残・依頼なし）/ rate→デプロイ可（リリース経路＝コミット依頼＋対象リポのデプロイ）。

## 最小操作例（api_request 逃げ道）

通常は上記の `redmine_issues` update を使う。relations 等で `api_request` が必要なときの PUT 例:

```json
{
  "method": "PUT",
  "path": "/issues/{ID}.json",
  "body": { "issue": { "notes": "着手: APIリトライ", "status_id": 2 } }
}
```

ツール: `redmine_api_request`

## 完了条件の書き方

悪い例: 「品質を高める」「堅牢にする」  
良い例: 「`scripts/ci.sh` が通る」「`brave_search.rs` に 429 リトライが入り最大3回」

## コミットと PR

ユーザーが明示したとき、またはチケット完了条件に含まれるときだけ行う。  
**明示例外（#2859/#2869）: ステータスがデプロイ可であることは、自己デプロイではなく、指示を受けたものである。** キック自体がコミット依頼。未コミット／未push なら commit＋push してよい（追加実装はしない）。続けて **対象リポジトリのデプロイ**を行う。

安全手順は Cursor ユーザールール／`git-*` スキルに従う。PR 本文に `Refs: #N` を入れる（子の場合は子 ID。親にも触れたら親も列挙可）。

## Redmine 主要ツール

| ツール | 用途 |
|---|---|
| `redmine_issues` | list / get / create / update（notes・status・done_ratio 含む） |
| `redmine_api_request` | relations 等の REST 逃げ道 |
| `redmine_current_user` | 認証ユーザー確認 |
| `redmine_list_profiles` | プロファイル名一覧 |
