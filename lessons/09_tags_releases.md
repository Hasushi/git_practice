# 09_tags_releases — タグとリリース

## ゴール
- バージョンをタグで切り、リリースノートを書く

## 手順
```bash
git checkout main
git pull --rebase
git tag -a v0.1.0 -m "First practice release"
git push origin v0.1.0
```
- GitLab の Releases からノートを作成。変更点/既知の問題を記載。

## 検収ポイント
- `git tag -n` で注釈付きタグが見える
- リリースページが作成済み