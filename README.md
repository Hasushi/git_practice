# Git_Practice — 研究室 Git ハンズオン

**対象**: Git/GitLab をほぼ初めて触る人  
**目的**: 「個人でコミットできる」「ブランチを切って MR（Merge Request）で main に取り込める」「簡単な CI を動かせる」ようになる。

---

## 進め方（例）
- **Day 1 (90–120 分)**: レッスン 01〜04（セットアップ〜MR まで）  
- **Day 2 (90–120 分)**: レッスン 05〜10（コンフリクト〜簡単 CI）

> すべてこのリポジトリで実施します。受講者は **自分用ブランチ `user/<ID>`** を最初に作成し、その中で練習してください。

---

## 事前準備
- Git をインストール（Windows: Git for Windows / macOS: Xcode Command Line Tools / Linux: 各ディストリ）
- 研究室の GitLab にアカウント作成（管理者が用意でも可）
- SSH 鍵作成して GitLab に登録（HTTP で PAT 利用でも可）

---

## レッスン一覧
1. 01_setup — Git と GitLab の準備（ユーザー設定・SSH・クローン）  
2. 02_first_commit — はじめてのコミットとプッシュ  
3. 03_branch_and_merge — ブランチ作成とローカルマージ  
4. 04_remote_and_mr — リモートへプッシュして MR を作成  
5. 05_conflicts — コンフリクトを体験して解消する  
6. 06_gitignore_and_cleanup — .gitignore と履歴のお掃除  
7. 07_rewriting_history — amend / reset / revert の使い分け  
8. 08_collab_flow_gitlab — Issues / MR / Review / 保護ブランチ  
9. 09_tags_releases — タグとリリースノート  
10. 10_ci_intro — 最小の GitLab CI を動かす

**ボーナス**  
- 11_large_files_lfs — 大きいファイルと Git LFS（任意）  
- 12_tools_and_ide — VS Code など GUI クライアント（任意）

---

## このリポジトリの使い方
- 受講者は `user/<ID>` というブランチ（例: `user/2025-hash`）を作成して練習します。
- 各レッスンは `lessons/XX_*.md` を参照。指示通りにファイルを作成・編集・コミットしてください。
- 完了チェック: 各レッスン末尾の「検収ポイント」を満たしていれば OK。

---

## チームの基本ルール（例）
- `main` は保護（直 push 禁止）、**MR 経由でのみ更新**。
- MR にはわかりやすいタイトル・説明、関連 Issue を記載。
- 1 コミット = 1 変更のまとまり。コミットメッセージは「動詞の現在形 + 短い説明」（例: `Add hello exercise`）。
- バイナリや大容量は原則コミットしない（必要なら LFS を検討）。

---

## よく使うコマンド（超要約）
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git clone <SSH_URL>
git checkout -b user/<ID>
git status
git add <path>; git commit -m "message"; git push -u origin user/<ID>

git pull --rebase
git merge <branch>
git log --oneline --graph --decorate
```