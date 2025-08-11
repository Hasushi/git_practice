# 04_remote_and_mr — リモートへプッシュして MR を作成

## ゴール
- リモートブランチにプッシュし、GitLab で Merge Request（MR）を作れる

## 手順
1. MR 用ブランチ（例）
```bash
git checkout -b feat/profile-<ID>
echo "- 研究テーマ: <topic>" >> docs/hello.md
git add docs/hello.md
git commit -m "Add research topic to hello"
git push -u origin feat/profile-<ID>
```
2. GitLab で「Create merge request」を開く  
   - タイトル: `Add research topic to hello`
   - 説明: 変更理由・影響範囲
   -  reviewers/assignees を指定
3. レビュー指摘が来たら修正コミット→同ブランチに push すると MR に自動で反映。  
4. CI が通り、レビュー承認後に **Merge**。

## 検収ポイント
- MR が作成され、マージされた
- `main` に変更が反映されている