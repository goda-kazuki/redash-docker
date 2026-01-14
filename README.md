# Redash Docker

RedashをDockerで構築するための設定ファイル群です。

## 必要条件

- Docker
- Docker Compose

## セットアップ

### 1. 環境変数の設定

`.env.example` をコピーして `.env` を作成し、シークレットキーを設定してください：

```bash
cp .env.example .env
```

以下の値を変更してください：
- `REDASH_SECRET_KEY` - ランダムな文字列
- `REDASH_COOKIE_SECRET` - ランダムな文字列
- `POSTGRES_PASSWORD` - PostgreSQLのパスワード（2箇所）

シークレットキーの生成例：
```bash
openssl rand -base64 32
```

### 2. 起動

```bash
docker compose up -d
```

初回起動時にデータベースの初期化が自動で行われます。

### 3. アクセス

- http://localhost - Nginx経由（推奨）
- http://localhost:5000 - 直接アクセス

初回アクセス時に管理者アカウントを作成してください。

## Docker コマンド

### 基本操作

```bash
# 起動
docker compose up -d

# 停止
docker compose down

# 再起動
docker compose restart

# 状態確認
docker compose ps
```

### ログ確認

```bash
# 全サービスのログ
docker compose logs -f

# 特定サービスのログ
docker compose logs -f server
docker compose logs -f postgres
```

### メンテナンス

```bash
# イメージの更新
docker compose pull
docker compose up -d

# コンテナに入る
docker compose exec server /bin/bash
docker compose exec postgres psql -U postgres

# データベースのバックアップ
docker compose exec postgres pg_dump -U postgres postgres > backup.sql

# データベースのリストア
cat backup.sql | docker compose exec -T postgres psql -U postgres postgres

# 不要なDockerリソースの削除
docker system prune -f
```

### データの完全削除

```bash
# コンテナとボリュームを削除（データも消える）
docker compose down -v
```

## サービス構成

| サービス | 説明 |
|---------|------|
| server | Redash Webサーバー |
| scheduler | スケジュールタスク管理 |
| scheduled_worker | スケジュールクエリ用ワーカー |
| adhoc_worker | アドホッククエリ用ワーカー |
| worker | periodic/emails/defaultキュー用ワーカー |
| redis | キャッシュ・キュー管理 |
| postgres | データベース |
| nginx | リバースプロキシ |

## 参考

- [Redash公式ドキュメント](https://redash.io/help/)
- [Redash GitHub](https://github.com/getredash/redash)
- [Redash Setup Scripts](https://github.com/getredash/setup)