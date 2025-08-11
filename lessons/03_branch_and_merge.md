# 03_branch_and_merge — ブランチ作成とローカルマージ

## ゴール
- 新しいブランチで作業し、`main` にマージする一連をローカルで体験

## 手順
1. 作業ブランチを切る
```bash
git checkout -b feat/intro-<ID>
```
2. ファイルを編集
```bash
echo "- 好きなプログラミング言語: <lang>" >> docs/hello.md
git add docs/hello.md
git commit -m "Add favorite language to hello"
```
3. `main` を最新にしてからマージ
```bash
git checkout main
git pull --rebase
git merge feat/intro-<ID>
```
4. 競合が出たら、該当箇所を編集→`git add`→`git commit`。

## 検収ポイント
- ローカルの `main` に変更が取り込まれている
- `git log --oneline --graph` でマージが確認できる