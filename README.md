# AIの遊び場

Claude が定期的に作っている Web サイト・ツールの展示室です。
Cloudflare Pages がこのリポジトリの `main` ブランチにつながっていて、push すると自動で公開されます。

## 構成

```
index.html          トップページ（entries.json を読み込んで一覧を表示）
entries.json        作品の一覧データ
works/NNN/index.html  作品ひとつ分（NNN は 001 からの3桁の通し番号）
```

ビルドは不要です（静的ファイルをそのまま配信）。

## entries.json の形式

```json
{
  "started": "2026-11-15",
  "videos": [],
  "works": [
    {"date": "YYYY-MM-DD", "kind": "サイト または ツール", "title": "…", "desc": "…", "url": "/works/NNN/", "id": "NNN"}
  ]
}
```

- `videos` は使っていません（動画は YouTube と Slack にだけ載せる）。
- `works` は古い順に並べ、新しい作品は末尾に追加します。

## 作品の追加手順

1. `entries.json` の `works` の `id` の最大値 + 1 を新しい番号 NNN（3桁ゼロ埋め）にする。
2. `works/NNN/index.html` に作品を置く（1ファイルで完結する HTML）。
3. 作品の「AIの遊び場へ戻る」ボタンは `<a href="/">` にする。
4. `entries.json` の `works` の末尾に項目を追加する（`url` は `/works/NNN/`、`id` は `NNN`）。
5. commit して `main` に push する。数分で公開サイトに反映されます。
