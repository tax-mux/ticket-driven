# UI 編集の検証（Playwright＋スクショ添付）

画面・CSS・レイアウト・フロントの見た目／操作に触れる変更では、通常のテスト計画に加え **必須**:

1. **Playwright** で対象画面を開き、チケットの意図（DoD）どおりかを確認する  
   - プロジェクトに Playwright がある → それを使う  
   - 無い → `npx playwright` 等で最小スクリプト／codegen でも可（インストール自動化はしない）
2. **スクリーンショット**を撮る（意図が分かる1枚以上。前後比較があるなら before/after）
3. スクショを **チケットに添付**する（下記）。添付なしで UI チケットを Resolved にしない
4. 完了ノートに `UI確認: Playwright OK — 添付 {ファイル名}` を1行

**添付できないとき（例外・必須）:** 環境障害・秘密画面・ツール不能など、どうしても添付できない場合だけ、完了／進行ノートに次を **理由つきで明記**する（理由なしの省略は不可）。

```
UI証拠なし: {具体的な理由} — 代替: {コードパス／ログ／Playwright テキスト結果など}
```

評価側（`ticket-evaluate`）は添付空かつこの行が無い → **不合格**。行があり理由が具体的なら **条件付き合格** の候補（推測の満額合格にはしない）。

テスト範囲の書き方例:

```
## テスト範囲
- [ ] Playwright: 一覧に検索結果が出る
- [ ] スクショをチケットに添付する
- 手順: `npx playwright test ...` または一時スクリプトで page.goto → expect → screenshot
```

## スクショのチケット添付（mcp-redmine）

本線は **`redmine_issues` の `attachment_paths`**。MCP サーバ（コンテナ）が読めるパスだけが有効。認証は mcp-redmine のプロファイルが担う（API キーをスキルやコマンド引数に書かない）。

### 手順

1. ホストの共有ディレクトリへ置く（チケット番号のサブフォルダ推奨）:

```bash
mkdir -p ~/work/develop/attach/tmp-{ISSUE_ID}
cp ./path/to/shot.png ~/work/develop/attach/tmp-{ISSUE_ID}/
```

ホスト `~/work/develop/attach` はコンテナの **`/attach`** にマウントされている前提（ログイン時の `~/compose/start-stack.sh` がディレクトリ作成とマウント検証を行う）。

2. `redmine_issues` で添付（パスは **コンテナ側**）:

```json
{
  "action": "update",
  "issue_id": "{ISSUE_ID}",
  "notes": "UI確認: Playwright OK — 添付 shot.png — {何を見た}",
  "attachment_paths": ["/attach/tmp-{ISSUE_ID}/shot.png"]
}
```

`create` でも同じ `attachment_paths` が使える。複数枚は配列で渡す。差し替えは `delete_attachment_ids` で旧添付を消してから再添付。

### 禁止（古いやり方）

- **`attachment_base64`**（廃止）
- ホスト絶対パスをそのまま渡す（例: `/Users/.../artifacts/*.png`。コンテナから見えない）
- `docker cp` して **`/tmp/attach`** 経由（再起動で消える・非推奨）
- PNG をエージェントコンテキストへ `read` / `base64` で流し込む（添付手段ではない。コンテキスト爆発の原因）
- MCP 接続中に「バイナリ不可だから helper 必須」と決めつけること

### フォールバック（MCP 非接続時のみ）

```bash
./tools/redmine_helper.sh attach <issue_id> ./path/to/shot.png 'UI確認: {何を見た}'
```

`REDMINE_API_KEY` が必要。MCP が使えるときは使わない。
