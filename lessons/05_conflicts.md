# 05_conflicts — コンフリクトを体験して解消

## ゴール
- 同じ行の変更競合を解消できる

## 手順（2 人以上でやると実感しやすい）
1. `docs/cities.txt` を作る（A さん）
```bash
printf "Osaka\nTokyo\nKyoto\n" > docs/cities.txt
git add docs/cities.txt
git commit -m "Add cities list"
git push
```
2. 同じファイルの同じ行をそれぞれ別の内容に変更（A/B 両者）→コミット。  
3. 先に push した人の後に push した側でリジェクト発生。  
4. 後者は
```bash
git pull --rebase
# <<<<<<< 等の競合印を編集して解消
git add docs/cities.txt
git rebase --continue
git push
```

## 検収ポイント
- 競合印を編集して解消できた
- 履歴が整っている（`git log --graph`）