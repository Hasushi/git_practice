# Git チートシート（最小）

- 状態確認: `git status`
- 差分確認: `git diff`（ステージ前） / `git diff --staged`（ステージ後）
- 追加 & コミット: `git add <path>` → `git commit -m "msg"`
- ブランチ作成 & 乗り換え: `git checkout -b <branch>` / `git switch -c <branch>`
- リモートへ: `git push -u origin <branch>`
- 取り込み: `git pull --rebase`（きれいな履歴に）
- マージ: `git merge <branch>` / コンフリクトは該当ファイルを編集→`git add`→`git commit`
- 履歴閲覧: `git log --oneline --graph --decorate`
- 取り消し（安全）: `git revert <commit>`（共有ブランチで推奨）
- 取り消し（破壊的）: `git reset --hard <commit>`（**共有ブランチで禁止**）