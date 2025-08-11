# 11_large_files_lfs — 大きいファイルと Git LFS（任意）

> 管理者に **Git LFS が有効化** されているか確認してから実施。

```bash
git lfs install
git lfs track "*.bin"
echo "*.bin filter=lfs diff=lfs merge=lfs -text" >> .gitattributes
git add .gitattributes
git commit -m "Track .bin with LFS"
```
- LFS はストレージを消費します。必要最小限の拡張子だけを対象に。