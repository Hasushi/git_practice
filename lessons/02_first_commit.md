# 02_first_commit — はじめてのコミットとプッシュ

## ゴール
- 変更を作成し、ステージング→コミット→プッシュの流れを理解

## 手順
1. ファイルを作成
```bash
mkdir -p docs
echo "# はじめてのコミット" > docs/hello.md
echo "" >> docs/hello.md
echo "- お名前: <Your Name>" >> docs/hello.md
```
2. ステージ & コミット
```bash
git add docs/hello.md
git commit -m "Add hello exercise"
```
3. プッシュ
```bash
git push
```
4. 履歴を眺める
```bash
git log --oneline --graph --decorate -n 10
```

## 検収ポイント
- `docs/hello.md` がリモートでも確認できる
- ログに自分のコミットが見える