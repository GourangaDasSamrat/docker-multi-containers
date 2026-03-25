# 🪟 Microsoft SQL Server — Database Only

Runs a Microsoft SQL Server container (Developer Edition — free for development/testing) with a named volume for persistent data.

---

## ⚠️ Password Requirements

SQL Server enforces a strong password policy. The SA password **must** meet all of the following:

- At least 8 characters
- Contains uppercase letters, lowercase letters, digits, and symbols

The default password in this compose file is `Admin@password1`. Change it to something equally strong before use.

---

## 🚀 Start

```bash
docker compose up -d
```

> SQL Server takes ~30–60 seconds to fully initialise on first start. The health check will poll until it's ready.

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

Create a database interactively:

```sql
CREATE DATABASE mydb;
GO
```

---

## 📂 Data Persistence

Data is stored in the named Docker volume **`mssql_data`** (mapped to `/var/opt/mssql`). It survives `docker compose down` and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **ACCEPT_EULA:** Must be set to `Y` to accept Microsoft's End-User License Agreement.
- **MSSQL_PID:** Set to `Developer` for a full-featured, free development edition. Other options: `Express`, `Standard`, `Enterprise` (require licences).
- **Restart policy:** `unless-stopped`.
- **Health check:** Uses `sqlcmd` to run `SELECT 1`. The `-C` flag trusts the self-signed certificate used in recent SQL Server images.
- **Architecture:** The official SQL Server image supports `linux/amd64`. On Apple Silicon (M1/M2/M3), use `platform: linux/amd64` or the Azure SQL Edge image as an alternative.
