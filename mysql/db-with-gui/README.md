# 🐬 MySQL + phpMyAdmin

Runs MySQL alongside **phpMyAdmin** — a widely used web-based MySQL administration tool.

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

| Parameter     | Value           |
|---------------|-----------------|
| Host          | `localhost`     |
| Port          | `3306`          |
| Database      | `mydb`          |
| Username      | `admin`         |
| Password      | `password`      |
| Root Password | `rootpassword`  |

### Connection String

```
mysql://admin:password@localhost:3306/mydb
```

### Connect via mysql CLI

```bash
docker exec -it mysql mysql -u admin -ppassword mydb
```

---

## 🖥️ phpMyAdmin — Web GUI

| Parameter | Value                  |
|-----------|------------------------|
| URL       | http://localhost:8080  |
| Username  | `admin`                |
| Password  | `password`             |

phpMyAdmin is pre-configured to connect to the MySQL container automatically via the `PMA_HOST`, `PMA_USER`, and `PMA_PASSWORD` environment variables — no manual server registration needed.

---

## 📂 Data Persistence

| Volume       | Contents              |
|--------------|-----------------------|
| `mysql_data` | MySQL database files  |

The volume persists across restarts and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Start order:** phpMyAdmin waits for the MySQL health check before starting.
- **Restart policy:** Both services use `unless-stopped`.
- **Root access in phpMyAdmin:** Log in as `root` / `rootpassword` to manage all databases.
