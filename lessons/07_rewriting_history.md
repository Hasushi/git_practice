# 07_rewriting_history — amend / reset / revert

## ゴール
- 履歴の書き換えと安全な取り消しの違いを理解

## ポイント
- **共有ブランチ（main / MR ブランチ）では `rebase` や `reset --hard` は避け、`revert` を使う。**

## 手順
1. 直前コミットのメッセージ修正
```bash
git commit --amend -m "Better message"
```
2. 直前コミットの取り消し（安全）
```bash
git revert HEAD
```
3. 履歴を巻き戻す（破壊的・ローカルのみ）
```bash
git reset --hard HEAD~1
```

## 検収ポイント
- `revert` と `reset` の違いを説明できる