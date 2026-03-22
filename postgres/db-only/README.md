# 🐘 PostgreSQL — Database Only

Runs a single PostgreSQL container with a named volume for persistent data storage.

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
| Port      | `5432`       |
| Database  | `mydb`       |
| Username  | `admin`      |
| Password  | `password`   |

### Connection String

```
postgresql://admin:password@localhost:5432/mydb
```

### Connect via psql (CLI)

```bash
docker exec -it postgres psql -U admin -d mydb
```

---

## 📂 Data Persistence

Data is stored in the named Docker volume **`postgres_data`**. It survives `docker compose down` and is only removed with `docker compose down -v`.

To inspect the volume:

```bash
docker volume inspect postgres_data
```

---

## 📝 Notes

- **Restart policy:** `unless-stopped` — the container auto-restarts on Docker daemon restart or system reboot.
- **Health check:** The container is marked healthy only when `pg_isready` succeeds, ensuring dependent services wait for a fully-initialized database.
- **Changing credentials:** Edit the `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` environment variables before the first run. Changing them after the volume is initialised has no effect without re-initialising.
- **Custom init scripts:** Mount `.sql` or `.sh` files into `/docker-entrypoint-initdb.d/` to run them automatically on first start.
