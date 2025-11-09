# 獨立 Redis 服務

## 簡介

這是一個獨立運行的 Redis 快取與會話儲存服務，可供多個專案共享使用。

## 快速開始

### 啟動服務

```bash
cd /Users/yinghaowang/Work/standalone-redis
docker-compose up -d
```

### 停止服務

```bash
cd /Users/yinghaowang/Work/standalone-redis
docker-compose down
```

### 檢查服務狀態

```bash
docker ps | grep squid-redis-standalone
```

## 連接資訊

- **主機**: localhost 或 host.docker.internal (從 Docker 容器內部連接)
- **埠號**: 6379
- **密碼**: redis_password (可透過環境變數 `REDIS_PASSWORD` 修改)
- **最大記憶體**: 256MB (可透過環境變數 `REDIS_MAX_MEMORY` 修改)

## 環境變數配置

可以創建 `.env` 檔案來自定義配置:

```env
# Redis 配置
REDIS_PORT=6379
REDIS_PASSWORD=redis_password
REDIS_MAX_MEMORY=256mb
```

## 從其他 Docker 容器連接

如果你的應用程式在 Docker 容器中運行,使用以下配置連接到此 Redis:

```yaml
environment:
  - REDIS_HOST=host.docker.internal
  - REDIS_PORT=6379
  - REDIS_PASSWORD=redis_password
```

## 從本機應用程式連接

如果你的應用程式在本機運行,使用以下配置:

```python
# Python 範例
import redis

client = redis.Redis(
    host='localhost',
    port=6379,
    password='redis_password',
    decode_responses=True
)
```

## 資料持久化

資料儲存在 Docker volume `redis_standalone_data` 中,會自動持久化:

- RDB 快照: 900秒內至少1個改變、300秒內至少10個改變、60秒內至少10000個改變
- AOF 日誌: 已啟用

## 健康檢查

- **間隔**: 每30秒
- **超時**: 3秒
- **重試**: 5次

## 監控

查看 Redis 日誌:

```bash
docker logs squid-redis-standalone
```

實時查看日誌:

```bash
docker logs -f squid-redis-standalone
```

## 進入 Redis CLI

```bash
docker exec -it squid-redis-standalone redis-cli
```

驗證密碼後執行命令:

```redis
AUTH redis_password
PING
INFO
```

## 清除所有資料

⚠️ **警告**: 這會刪除所有快取資料!

```bash
docker exec -it squid-redis-standalone redis-cli -a redis_password FLUSHALL
```

## 故障排除

### 連接失敗

1. 確認 Redis 容器正在運行:
   ```bash
   docker ps | grep squid-redis-standalone
   ```

2. 檢查健康狀態:
   ```bash
   docker inspect squid-redis-standalone | grep -A 10 Health
   ```

3. 查看日誌:
   ```bash
   docker logs squid-redis-standalone
   ```

### 記憶體不足

增加最大記憶體限制:

```bash
export REDIS_MAX_MEMORY=512mb
docker-compose up -d
```

## 版本資訊

- **Redis 版本**: 7.x Alpine
- **容器名稱**: squid-redis-standalone
- **映像檔**: redis:7-alpine

## 更新資訊

最後更新: 2025-11-09
