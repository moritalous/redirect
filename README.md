# redirect

短縮URLのように、`https://go.bedrock.day/<パス>` へのアクセスを任意のURLへ転送する静的サイトです。
サーバー側で HTTP の 301 / 302 を返します。転送ルールは `_redirects` に書くだけで、コードはありません。

```
https://go.bedrock.day/yahoo  →  301  →  https://www.yahoo.co.jp/
```

## ファイル構成

| ファイル | 役割 |
|---|---|
| `_redirects` | 転送ルール本体。ここを編集する |
| `index.html` | ルート（`/`）に表示する一覧ページ。`noindex` 付き |

## 転送を追加・変更する

1. `_redirects` に 1 行追加します。書式は次のとおりです（区切りは空白）。

   ```
   /<パス>  <転送先URL>  <ステータスコード>
   ```

   例:

   ```
   /docs    https://example.com/docs    301
   /survey  https://example.com/form    302
   ```

2. 必要なら `index.html` の一覧にもリンクを足します（任意）。
3. `main` ブランチに push します。自動でデプロイされ、通常は 1〜2 分で反映されます。

```bash
git pull --rebase
git add _redirects index.html
git commit -m "Add /docs redirect"
git push
```

### ステータスコードの使い分け

- **301**: 恒久的な転送。ブラウザや検索エンジンがキャッシュするため、転送先を後から変える可能性があるものには使わないでください。
- **302**: 一時的な転送。転送先を変更する可能性があるもの（イベントの申込フォームなど）はこちらを使います。

### 書式の注意

- パスは `/` から始めます。
- 転送先は `https://` から始まる完全な URL を書きます。クエリ文字列も含められます。
- ルールの上限や詳しい記法は、Cloudflare の公式ドキュメント「Redirects」を参照してください。
- `_redirects` はリポジトリの公開内容に含まれます。転送先URLに、秘密にしたい情報（トークンなど）を含めないでください。

## 動作確認

デプロイ後、ステータスコードと転送先を確認します。

```bash
curl -I https://go.bedrock.day/<パス>
```

`HTTP/2 301`（または `302`）と `location: <転送先URL>` が返れば成功です。

## デプロイの仕組み

```
GitHub (main へ push)
   └─ Cloudflare Workers Builds が検知してデプロイ
        └─ Cloudflare Workers の静的アセットとして配信
             └─ カスタムドメイン go.bedrock.day で公開
```

- ホスティングは Cloudflare の Workers（静的アセット）です。GitHub Pages では HTTP のステータスコードを指定できないため、こちらを使っています。
- ビルドコマンドはありません。リポジトリのファイルがそのまま配信されます。
- 配信ドメインは Cloudflare ダッシュボードの Workers & Pages にあるこのプロジェクトの **ドメイン** で設定しています。

## トラブルシューティング

### push しても反映されない

Cloudflare のダッシュボードで、このプロジェクトの **デプロイ** タブに最新のコミットが出ているかを確認します。

- **出ていない**: GitHub との連携が切れている可能性があります。**設定 → ビルド** に「Git アカウントから切断されています」と出ていれば、**管理** から再接続してください。GitHub の **Settings → Applications → Cloudflare Workers & Pages** で、このリポジトリへのアクセスが許可されているかも確認します。
- **失敗している**: デプロイのログでエラー内容を確認します。

### `git push` が拒否される

リモートに手元にないコミットがあります。`git pull --rebase` で取り込んでから、もう一度 push してください。

### 転送が 404 になる

- `_redirects` のパスが正しいか、ファイル名に拡張子が付いていないかを確認します。
- デプロイが完了しているかを確認します。

## ライセンス

[LICENSE](LICENSE) を参照してください。
