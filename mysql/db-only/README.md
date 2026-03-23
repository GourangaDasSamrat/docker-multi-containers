# 🐬 MySQL — Database Only

Runs a single MySQL container with a named volume for persistent data storage.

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

| Parameter     | Value            |
|---------------|------------------|
| Host          | `localhost`      |
| Port          | `3306`           |
| Database      | `mydb`           |
| Username      | `admin`          |
| Password      | `password`       |
| Root Password | `rootpassword`   |

### Connection String

```
mysql://admin:password@localhost:3306/mydb
```

### Connect via mysql CLI

```bash
docker exec -it mysql mysql -u admin -ppassword mydb
```

Connect as root:

```bash
docker exec -it mysql mysql -u root -prootpassword
```

---

## 📂 Data Persistence

Data is stored in the named Docker volume **`mysql_data`**. It survives `docker compose down` and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Restart policy:** `unless-stopped` — auto-restarts on system reboot.
- **Health check:** Uses `mysqladmin ping` to verify the server is accepting connections before declaring the container healthy.
- **Root vs. user:** `MYSQL_ROOT_PASSWORD` sets the `root` superuser password. `MYSQL_USER` / `MYSQL_PASSWORD` create a non-root user with access to `MYSQL_DATABASE`.
- **Custom init scripts:** Mount `.sql` files into `/docker-entrypoint-initdb.d/` to run them on first start.
