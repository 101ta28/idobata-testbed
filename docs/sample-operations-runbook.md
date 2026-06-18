# 運用ランブックサンプル

この文書は、idobata を運用するチーム向けのサンプルランブックです。

## 日次確認

- 管理画面にログインできるか
- 参加者画面が表示できるか
- API が応答しているか
- 投稿数、エラー数、問い合わせ件数に急な変化がないか
- AI API や GitHub API のエラーが増えていないか

## 起動

```bash
docker compose up -d
```

サービスをビルドし直す場合:

```bash
docker compose up --build -d
```

## 停止

```bash
docker compose down
```

データボリュームも削除する場合:

```bash
docker compose down -v
```

注意: `-v` を付けると MongoDB、PostgreSQL、ChromaDB のデータが削除されます。実行前にバックアップ要否を確認してください。

## ログ確認

全体:

```bash
docker compose logs -f
```

いどばたビジョン API:

```bash
docker compose logs -f idea-backend
```

いどばた政策 API:

```bash
docker compose logs -f policy-backend
```

管理画面:

```bash
docker compose logs -f admin
```

## 主要サービス

| サービス | 役割 | 既定ポート |
| --- | --- | --- |
| `frontend` | いどばたビジョン参加者画面 | `5173` |
| `admin` | 管理画面 | `5175` |
| `idea-backend` | いどばたビジョン API | `3000` |
| `policy-frontend` | いどばた政策参加者画面 | `5174` |
| `policy-backend` | いどばた政策 API | `3001` |
| `mongo` | いどばたビジョン DB | `27017` |
| `postgres-policy` | いどばた政策 DB | `5433` |
| `python-service` | 埋め込み・検索支援 | `8000` |
| `nginx` | リバースプロキシ | `80`, `443` |

## 障害対応: 画面が表示されない

1. 対象サービスのコンテナが起動しているか確認します。
2. `docker compose logs -f <service>` でエラーを確認します。
3. `.env` の API URL と CORS 設定を確認します。
4. ブラウザの開発者ツールで API エラーを確認します。
5. 直近のデプロイや環境変数変更を確認します。

## 障害対応: AI 応答が返らない

1. `OPENROUTER_API_KEY` または `OPENAI_API_KEY` が設定されているか確認します。
2. API キーの利用制限、残高、レート制限を確認します。
3. バックエンドログで外部 API エラーを確認します。
4. 利用モデル名やエンドポイント設定が変更されていないか確認します。

## 障害対応: GitHub Pull Request が作成されない

1. `policy-backend` のログを確認します。
2. GitHub App の ID、Installation ID、秘密鍵ファイルを確認します。
3. 対象リポジトリ名とベースブランチを確認します。
4. GitHub App の権限を確認します。
5. GitHub 側の障害やレート制限を確認します。

## バックアップ方針

TODO: 本番環境に合わせて記載してください。

最低限確認する対象:

- MongoDB のデータ
- PostgreSQL のデータ
- ChromaDB のデータ
- `.env` 以外の設定ファイル
- GitHub 上の政策文書リポジトリ

## セキュリティ確認

- `.env` を Git にコミットしない
- GitHub App 秘密鍵を公開しない
- 管理者パスワードを強いものにする
- 初期管理ユーザー作成 API の扱いを確認する
- CORS の許可オリジンを本番ドメインに限定する
- ログに個人情報や API キーが出ていないか確認する
