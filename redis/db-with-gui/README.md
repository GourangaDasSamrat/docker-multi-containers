# 🔴 Redis + RedisInsight

Runs Redis alongside **RedisInsight** — Redis's official browser-based GUI for browsing keys, running commands, profiling, and more.

---

## 🚀 Start

```bash
docker compose up -d
```

## 🛑 Stop

```bash
docker compose down
```

To stop **and remove all data** (destructive):

```bash
docker compose down -v
```

---

## 🔌 Database Connection Details

| Parameter | Value        |
|-----------|--------------|
| Host      | `localhost`  |
| Port      | `6379`       |
| Password  | `password`   |

### Connection String

```
redis://:password@localhost:6379
```

### Connect via redis-cli

```bash
docker exec -it redis redis-cli -a password
```

---

## 🖥️ RedisInsight — Web GUI

| Parameter | Value                  |
|-----------|------------------------|
| URL       | http://localhost:5540  |

### Adding a Redis database in RedisInsight

1. Open http://localhost:5540
2. Click **Add Redis Database**
3. Fill in:
   - Host: `redis` *(Docker service name — not `localhost`)*
   - Port: `6379`
   - Password: `password`
4. Click **Add Redis Database** to confirm.

> **Why `redis` as the host?** Both containers share `redis_network`, so RedisInsight reaches Redis by its service name.

---

## 📂 Data Persistence

| Volume              | Contents                     |
|---------------------|------------------------------|
| `redis_data`        | Redis AOF / RDB data files   |
| `redisinsight_data` | RedisInsight settings & state |

---

## 📝 Notes

- **Start order:** RedisInsight waits for Redis to pass its health check before starting.
- **Restart policy:** Both services use `unless-stopped`.
- **AOF persistence:** Every write is appended to the log file; the dataset is fully restored on restart.
