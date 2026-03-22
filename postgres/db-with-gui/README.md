# 🐘 PostgreSQL + pgAdmin 4

Runs PostgreSQL alongside **pgAdmin 4** — a full-featured web-based administration and development platform for PostgreSQL.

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

## 🖥️ pgAdmin 4 — Web GUI

| Parameter | Value                      |
|-----------|----------------------------|
| URL       | http://localhost:5050      |
| Email     | `admin@admin.com`          |
| Password  | `password`                 |

### Registering the server in pgAdmin

1. Open http://localhost:5050 and log in.
2. Right-click **Servers** → **Register** → **Server…**
3. **General** tab → Name: `postgres` (or any label you prefer)
4. **Connection** tab:
   - Host: `postgres` *(the Docker service name — not `localhost`)*
   - Port: `5432`
   - Maintenance DB: `mydb`
   - Username: `admin`
   - Password: `password`
5. Click **Save**.

> **Why `postgres` as the host?** Both containers share `pg_network`, so pgAdmin reaches the database container by its service name, not `localhost`.

---

## 📂 Data Persistence

| Volume          | Contents                    |
|-----------------|-----------------------------|
| `postgres_data` | PostgreSQL database files   |
| `pgadmin_data`  | pgAdmin settings & sessions |

Both volumes persist across restarts and are only removed with `docker compose down -v`.

---

## 📝 Notes

- **Start order:** pgAdmin waits for the `postgres` health check to pass before starting, preventing connection errors on first boot.
- **Restart policy:** Both services use `unless-stopped`.
- **Changing credentials:** Update environment variables before the first `docker compose up`. Changing them after volume initialisation has no effect on the database password without re-initialising.
