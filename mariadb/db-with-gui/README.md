# 🦭 MariaDB + phpMyAdmin

Runs MariaDB alongside **phpMyAdmin** — a widely used web-based database administration tool, fully compatible with MariaDB.

> **Port note:** MariaDB is mapped to host port `3307` and phpMyAdmin to `8082` to avoid conflicts if MySQL is running simultaneously. Adjust as needed.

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
| Port          | `3307`          |
| Database      | `mydb`          |
| Username      | `admin`         |
| Password      | `password`      |
| Root Password | `rootpassword`  |

### Connection String

```
mysql://admin:password@localhost:3307/mydb
```

### Connect via mariadb CLI

```bash
docker exec -it mariadb mariadb -u admin -ppassword mydb
```

---

## 🖥️ phpMyAdmin — Web GUI

| Parameter | Value                  |
|-----------|------------------------|
| URL       | http://localhost:8082  |
| Username  | `admin`                |
| Password  | `password`             |

phpMyAdmin is pre-configured to connect to MariaDB automatically — no manual server registration needed.

To log in as root (full access):

| Username | Password       |
|----------|----------------|
| `root`   | `rootpassword` |

---

## 📂 Data Persistence

| Volume         | Contents              |
|----------------|-----------------------|
| `mariadb_data` | MariaDB database files |

The volume persists across restarts and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Start order:** phpMyAdmin waits for MariaDB's health check before starting.
- **Restart policy:** Both services use `unless-stopped`.
- **MySQL compatibility:** phpMyAdmin works seamlessly with MariaDB — all standard MySQL management operations are supported.
