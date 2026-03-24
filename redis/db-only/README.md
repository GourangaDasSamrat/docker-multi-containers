# 🔴 Redis — Database Only

Runs a single Redis container with password authentication and AOF (Append-Only File) persistence enabled.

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

## 🔌 Connection Details

| Parameter | Value        |
|-----------|--------------|
| Host      | `localhost`  |
| Port      | `6379`       |
| Password  | `password`   |

### Connection String (URL format)

```
redis://:password@localhost:6379
```

### Connect via redis-cli

```bash
docker exec -it redis redis-cli -a password
```

Example commands:

```bash
SET greeting "Hello, Docker!"
GET greeting
```

---

## 📂 Data Persistence

Data is persisted using **AOF (Append-Only File)** mode (`--appendonly yes`), stored in the named volume **`redis_data`**. AOF provides the best durability guarantee — every write is logged.

The volume survives `docker compose down` and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Password auth:** Enabled via `--requirepass password`. All clients must authenticate before issuing commands.
- **AOF persistence:** `--appendonly yes` logs every write command. On restart, Redis replays the log to restore the dataset.
- **Restart policy:** `unless-stopped`.
- **Health check:** Uses `redis-cli ping` with the password to confirm the server is ready.
- **Disabling persistence:** Remove `--appendonly yes` from the `command` field to run Redis in in-memory mode (data lost on restart).
