# 01_setup — Git と GitLab の準備

## ゴール
- Git のユーザー名/メールを設定できる
- SSH 鍵を作成し、GitLab に登録できる
- リポジトリをクローンできる

## 手順
1. **Git の確認**
```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
2. **SSH 鍵を作る（推奨: ed25519）**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
# 既定保存でOK。パスフレーズは推奨（空でも可）
```
- 公開鍵の内容をコピー（mac: `pbcopy < ~/.ssh/id_ed25519.pub`、Win: `clip < ~/.ssh/id_ed25519.pub`）し、**GitLab > User Settings > SSH Keys** に登録。

3. **クローン**
```bash
git clone git@<your-gitlab-host>:<group-or-user>/Git_Practice.git
cd Git_Practice
git status
```

4. **練習用ブランチを作る**
```bash
git checkout -b user/<ID>
git push -u origin user/<ID>
```

## 検収ポイント
- `git config --global -l` に名前/メールが入っている
- `ssh -T git@<your-gitlab-host>` が成功する
- `git branch` に `user/<ID>` が存在し、リモート追跡済み