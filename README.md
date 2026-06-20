# 匠の技 — TAKUMI CRAFT LP

伝統建築大工の事業用ランディングページ。

## ブランチ構成

| ブランチ | 用途 | デプロイ先 |
|---------|------|-----------|
| `main` | 本番 | Xserver |
| `develop` | 検証・プレビュー | GitHub Pages |
| `feature/*` | 作業用 | — |

## ローカルでの確認

```bash
# ファイルをブラウザで直接開く
open index.html

# またはローカルサーバーで起動
python3 -m http.server 8000
```

## デプロイ手順

### 検証環境 (GitHub Pages)
`develop` ブランチにプッシュすると自動デプロイ。

### 本番 (Xserver)
`main` ブランチのファイルをFTPまたはSSHでアップロード。
