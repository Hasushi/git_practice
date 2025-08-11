# トラブルシューティング（よくある）

- `Permission denied (publickey).`  
  → SSH 公開鍵が GitLab に登録されていない / `ssh -T git@<host>` で疎通確認。

- `fatal: not a git repository`  
  → `.git` がないディレクトリで実行している。`git status` で確認。

- `non-fast-forward` / `rejected`  
  → リモートが進んでいる。`git pull --rebase` → 競合あれば解消 → 再 push。

- `detached HEAD`  
  → コミットハッシュを直接 checkout。`git switch -` で戻るか、ブランチ作成。

- コンフリクト解消の流れ  
  1) 該当ファイルの `<<<<<<<` `=======` `>>>>>>>` を編集  
  2) `git add` で解決印  
  3) `git commit` → `git push`