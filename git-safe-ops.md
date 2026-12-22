---
name: git-safe-ops
description: 危険な git 操作（push / force push / reset --hard / 履歴改変 filter-branch・filter-repo / リポジトリ削除 / 自動コミット・自動 push の設定）を安全に行うためのチェックリスト。git add -A による機密混入、ブランチ・リポジトリ・アカウントの取り違え、履歴改変の事故、push 前後の検証漏れを防ぐ。「リモートに反映」「force push」「履歴を消す」「リポジトリを削除」「自動で push」「git で公開」などの操作をする前に必ず使う。
---

# git-safe-ops — 危険な git 操作の安全チェックリスト

## Overview

破壊的・外向きの git 操作は、実行前の確認・実行・実行後の検証を **1セット** にして初めて安全になる。このスキルは、実際に起きた事故（`git add -A` での機密混入、ブランチ取り違え、`filter-branch` の暴発、force push の沼）を防ぐためのチェックリスト。

## When to Use

次のいずれかをするときに必ず発動する：

- `git push`（特に新規リモートへの初回 push）、`git push --force` / `--force-with-lease`
- `git reset --hard`、`git rebase`（既存履歴の書き換え）
- 履歴改変：`git filter-branch` / `git filter-repo`
- リポジトリ削除（`gh repo delete` 等）、`.git` の削除
- 自動コミット・自動 push の仕組み作り（スクリプト＋スケジューラ／フック）
- 公開リポジトリへの push、可視性が不明なリモートへの反映

## チェックリスト

### A. 実行前（確認）

1. **対象を明示する** — 操作する「ブランチ・リポジトリ・アカウント・ファイル」を宣言する。複数リポジトリ／GitHub アカウント／同名ファイル（複数の CLAUDE.md 等）がある環境では取り違えを防ぐため特に徹底。
   - `git branch --show-current` / `git remote -v` / `git rev-parse --show-toplevel`
2. **何がステージ・送信されるかを事前確認する** — 推測でコミットしない。
   - `git status` / `git add -An`（dry-run）/ `git diff --stat`
3. **機密混入をチェックする** — `.env` / `*.local.json` / `credentials` / `*.key` / 認証情報が含まれないか。
   - `git add -An | grep -iE '\.env|secret|credential|\.key|local\.json'`
   - 除外されているか：`git check-ignore -v <path>`（`.gitignore` に入っているか確認）
4. **`git add -A` を使わない** — 未追跡の新規ファイル（機密）を巻き込む。`git add -u`（追跡済みの変更のみ）か、`git add <path>` でパスを明示する。
5. **破壊操作なら復元可能性を担保する** — force push / 履歴改変 / 削除の前に、元に戻せる状態を確保：リモートが無傷か、バックアップ／別ブランチ退避があるか。
6. **可視性を確認する** — リモートに上げる前に Private か確認（`gh repo view --json visibility`）。環境固有情報・個人情報は Public に上げない。

### B. 実行

7. **コミットはファイルを明示**してステージ（`git add <path>`）。一括が必要な初回でも、4・3 で機密除外を検証してから。

#### コミットの正準形（実事故から確定）

**`git add <列挙> && git commit ...` と書かない。** 3点を守る:

**① 対象は `git status --short` から導く（手で列挙しない）**

`.gitignore` 対象のファイルは `git status --short` に**現れない**。導出すれば、
「無視対象を誤って `git add` に渡す」ことが**構造的に起きない**——
`git check-ignore` を人が思い出す必要がなくなる（3 の確認は残すが、依存しない）。

**② `add` と `commit` を分け、間で staged を実測する**

```
git add <paths>; echo "add exit=$?"
git diff --cached --name-only
```

**なぜ `&&` で繋がないか（実測）**: `git add` に**無視対象のパスが1つでも混ざると exit 1 になり、
かつ他の正当なファイルも含めて 1件も stage されない**（隔離リポジトリで実測）。
`&&` で繋ぐと**この失敗が `git commit` を丸ごとスキップ**する。
さらに後続へ確認コマンドを `;` で並べていると、それは**前のコミット**を表示するため、
出力だけ見ると成功しているように読める。

**③ コミット前に HEAD を控え、後で「変わったこと」を確かめる**

```
BEFORE=$(git rev-parse HEAD)
git commit -m "..."
git rev-parse HEAD; echo "before=$BEFORE"
```

`git log -1` の表示が**もっともらしい**（ハッシュも変更一覧も出る）ため、
**直前の HEAD を覚えていないと成功と区別できない**。控えておけば記憶に依存しない。

> **実事故の例**: `git add ...triage.json ... && git commit ...` を実行したところ、
> triage が `.gitignore` 対象で `git add` が exit 1 → `&&` が切れて commit に到達せず、
> 後続の `git log -1` が**前のコミット**を表示した。
> 直前のハッシュを覚えていたため気づけたが、**気づけたこと自体が再現性に乏しい**。
> 同型の失敗（コマンド連鎖が途中で切れ、未コミットのまま「コミットしました」と報告する寸前になった）は他でも起きている。

8. **履歴改変・force push・削除は最終手段**。代替（`.git` 作り直し、`git revert`、新規リポジトリ作成）を先に検討する。`filter-branch` は安易に使わない。force push がどうしても必要な場合は `--force` ではなく `--force-with-lease` を使う（リモートに未知のコミットがあれば失敗して他者の作業を守れる）。
9. **破壊的・外向き操作はユーザーの承認を得てから**実行する（「破壊的操作の実行前確認」ルールに従う）。

### C. 実行後（検証）

10. **結果を必ず検証する** — 推測で「成功した」と言わない。
    - 何が commit されたか：`git show --stat HEAD` / `git log --oneline -3`
    - **HEAD が動いたか**：B の③（コミット前に控えた値との比較）。`git log -1` の出力は
      失敗時も**前のコミット**を出すので、それ単体では成功の証拠にならない
    - 機密が入っていないか：`git ls-files | grep -iE '\.env|local\.json|credential'`（空が正常）
    - リモート反映：`git status -sb`（ahead/behind なし）/ `gh api repos/<owner>/<repo>/commits` で実際に届いたか確認
11. **機密が混入していたら即是正** — `.gitignore` に追加 → `git rm --cached` で追跡解除 →（必要なら）履歴から削除を検討。

## よくある失敗（実例ベース）

| 失敗 | 原因 | 対策 |
|---|---|---|
| 機密ファイルを push | 自動スクリプトの `git add -A` | `git add -u` ＋ `.gitignore` で除外、事前 dry-run |
| 履歴改変で実体ファイル消失 | `filter-branch` をブランチ状態未確認で実行 | A-1 で状態確認、復元可能性を担保、代替を先に検討 |
| 別リポジトリに対して操作 | 対象を確認せず実行 | A-1 で対象を明示。`gh` は `--repo` を明示 |
| 「push できた」が未反映 | ローカル認識だけで判断 | C-10 でリモート側を独立確認 |

## 関連ルール

- プロジェクト／利用環境のルールファイルに「破壊的操作の実行前確認」「実行後の検証と対象の明示」「git 操作での機密混入防止」を定めておき、本チェックリストと併用する。

## 関連スキル

- 本スキルは git 系の破壊的操作の安全ゲートを担う。
- 入口：危険な git 操作（push、force push、履歴改変、リポジトリ削除等）の直前。
- 出口：チェックを通した git 操作。git 以外の破壊的操作は destructive-ops-check、機密ファイルの取り扱いは env-secret-handling が担う。

---

## 汎用化にあたっての要確認

- 実事故の例は、元の利用環境で起きた事故を日付と内部台帳の参照を除いて保持した。数値・挙動（exit 1 で全体が stage されない等）は実測に基づく記述である。
- 元の「関連ルール」は特定のルールファイル（ホーム／グローバルの設定ファイル）を名指ししていたため、一般形に置き換えた。
- 元の「クラスタ連携」節は「関連スキル」に置き換えた（destructive-ops-check／env-secret-handling は本セットに同梱）。
