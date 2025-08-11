# 10_ci_intro — 最小の GitLab CI を動かす

## ゴール
- 1 ジョブだけの最小パイプラインを動かす

## 手順
1. ルートに `.gitlab-ci.yml` を追加
```yaml
stages: [test]

echo_job:
  stage: test
  script:
    - echo "CI is working on $CI_PROJECT_PATH @ $CI_COMMIT_SHORT_SHA"
```
2. ブランチへコミット & プッシュすると、パイプラインが走ることを確認。

## 検収ポイント
- パイプラインが成功し、ログに echo の出力が見える