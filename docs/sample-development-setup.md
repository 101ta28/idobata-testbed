# 開発環境構築サンプル

この文書は、idobata をローカルで起動するための開発者向けサンプルです。

## 前提条件

- Docker Desktop または Docker Engine + Docker Compose
- Git
- Node.js 20 系
- npm

Docker Compose を使う場合、Node.js は主にローカルで lint や test を実行するために使います。

## リポジトリを取得する

```bash
git clone https://github.com/digitaldemocracy2030/idobata.git
cd idobata
```

## 環境変数を作成する

```bash
cp .env.template .env
```

`.env` には、少なくとも次の値を設定します。

共通:

- `OPENROUTER_API_KEY`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`

いどばたビジョン:

- `IDEA_FRONTEND_API_BASE_URL`
- `IDEA_CORS_ORIGIN`
- `ADMIN_API_BASE_URL`

いどばた政策:

- `GITHUB_APP_ID`
- `GITHUB_INSTALLATION_ID`
- `GITHUB_TARGET_OWNER`
- `GITHUB_TARGET_REPO`
- `GITHUB_BASE_BRANCH`
- `POLICY_FRONTEND_API_BASE_URL`
- `POLICY_CORS_ORIGIN`
- `DATABASE_URL`

Python service:

- `OPENAI_API_KEY`

## GitHub App 秘密鍵を配置する

いどばた政策で GitHub Pull Request 作成を使う場合は、GitHub App の秘密鍵を配置します。

```bash
mkdir -p policy-edit/backend/secrets
cp /path/to/downloaded-private-key.pem policy-edit/backend/secrets/github-key.pem
```

## 全サービスを起動する

```bash
docker compose up --build
```

バックグラウンドで起動する場合:

```bash
docker compose up --build -d
```

## 個別に起動する

いどばたビジョン関連:

```bash
docker compose up frontend idea-backend mongo admin
```

いどばた政策関連:

```bash
docker compose up policy-frontend policy-backend postgres-policy
```

## アクセス先

- いどばたビジョン参加者画面: http://localhost:5173
- いどばた政策参加者画面: http://localhost:5174
- 管理画面: http://localhost:5175
- いどばたビジョン API: http://localhost:3000
- いどばた政策 API: http://localhost:3001
- Python service: http://localhost:8000
- MongoDB: `localhost:27017`
- PostgreSQL: `localhost:5433`

## ログを確認する

```bash
docker compose logs -f
```

特定サービスだけを見る場合:

```bash
docker compose logs -f policy-backend
```

## 停止する

```bash
docker compose down
```

データも削除する場合:

```bash
docker compose down -v
```

## 品質チェック

ルートで実行:

```bash
npm run lint
npm run typecheck
npm run test
```

make を使う場合:

```bash
make lint
make format
make test
```

## よくあるトラブル

### ポートが使われている

`5173`, `5174`, `5175`, `3000`, `3001`, `5433`, `27017`, `8000` が他プロセスで使われていないか確認してください。

### フロントエンドから API に接続できない

`.env` の API URL と CORS 設定を確認してください。

- `IDEA_FRONTEND_API_BASE_URL`
- `POLICY_FRONTEND_API_BASE_URL`
- `ADMIN_API_BASE_URL`
- `IDEA_CORS_ORIGIN`
- `POLICY_CORS_ORIGIN`

### GitHub Pull Request が作成できない

次を確認してください。

- GitHub App が対象リポジトリにインストールされている
- `GITHUB_APP_ID` と `GITHUB_INSTALLATION_ID` が正しい
- `GITHUB_TARGET_OWNER` と `GITHUB_TARGET_REPO` が正しい
- `policy-edit/backend/secrets/github-key.pem` が配置されている
- GitHub App に Contents と Pull requests の権限がある
