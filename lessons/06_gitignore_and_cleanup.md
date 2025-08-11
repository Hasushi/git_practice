# 06_gitignore_and_cleanup — .gitignore と掃除

## ゴール
- 不要ファイルをコミット対象から外す / 既存の追跡を解除できる

## 手順
1. `.gitignore` を作成し、OS/Editor のゴミやビルド成果物を除外
```bash
echo ".DS_Store" >> .gitignore
echo "node_modules/" >> .gitignore
echo "*.log" >> .gitignore
git add .gitignore
git commit -m "Add basic .gitignore"
```
2. 既に追跡中の不要物を除外
```bash
git rm -r --cached node_modules/ || true
git commit -m "Remove tracked build artifacts"
```

## 検収ポイント
- `git status` がクリーンで、ゴミが表示されない