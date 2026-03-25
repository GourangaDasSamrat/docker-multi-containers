# 🪟 Microsoft SQL Server + Adminer

Runs Microsoft SQL Server (Developer Edition) alongside **Adminer** — a lightweight, single-file database management web UI that supports SQL Server (and many other databases).

---

## ⚠️ Password Requirements

SQL Server enforces a strong password policy. The SA password **must** meet all of the following:

- At least 8 characters
- Contains uppercase letters, lowercase letters, digits, and symbols

The default password in this compose file is `Admin@password1`.

---

## 🚀 Start

```bash
docker compose up -d
```

> SQL Server takes ~30–60 seconds to fully initialise on first start. Adminer waits for the health check to pass before becoming available.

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

| Parameter | Value               |
|-----------|---------------------|
| Host      | `localhost`         |
| Port      | `1433`              |
| Username  | `sa`                |
| Password  | `Admin@password1`   |
| Edition   | Developer (free)    |

### Connection String (ADO.NET)

```
Server=localhost,1433;Database=master;User Id=sa;Password=Admin@password1;TrustServerCertificate=True;
```

### Connect via sqlcmd (CLI)

```bash
docker exec -it mssql /opt/mssql-tools18/bin/sqlcmd \
  -S localhost -U sa -P 'Admin@password1' -C
```

---

## 🖥️ Adminer — Web GUI

| Parameter | Value                  |
|-----------|------------------------|
| URL       | http://localhost:8083  |

### Logging in to Adminer

1. Open http://localhost:8083
2. Fill in the login form:
   - **System:** `MS SQL` (select from dropdown)
   - **Server:** `mssql` *(Docker service name — not `localhost`)*
   - **Username:** `sa`
   - **Password:** `Admin@password1`
   - **Database:** *(leave blank to see all databases, or enter a specific one)*
3. Click **Login**.

> **Why `mssql` as the server?** Both containers share `mssql_network`, so Adminer reaches SQL Server by its service name.

---

## 📂 Data Persistence

| Volume       | Contents                |
|--------------|-------------------------|
| `mssql_data` | SQL Server data files   |

The volume persists across restarts and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Start order:** Adminer waits for SQL Server's health check before starting.
- **Restart policy:** Both services use `unless-stopped`.
- **ACCEPT_EULA:** Must be `Y` to accept Microsoft's End-User License Agreement.
- **Alternative GUI:** For a richer SQL Server experience, connect using [Azure Data Studio](https://azure.microsoft.com/en-us/products/data-studio) (free desktop app) pointed at `localhost:1433`.
- **Architecture:** The official SQL Server image supports `linux/amd64`. On Apple Silicon, add `platform: linux/amd64` to the `mssql` service.
