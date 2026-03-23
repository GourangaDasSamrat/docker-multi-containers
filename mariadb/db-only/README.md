# 🦭 MariaDB — Database Only

Runs a single MariaDB container with a named volume for persistent data. MariaDB is a community-developed, MySQL-compatible relational database.

> **Port note:** This compose file maps MariaDB to host port `3307` (instead of the default `3306`) to avoid conflicts if MySQL is also running. Change it to `3306:3306` if you aren't running MySQL simultaneously.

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

Connect as root:

```bash
docker exec -it mariadb mariadb -u root -prootpassword
```

---

## 📂 Data Persistence

Data is stored in the named Docker volume **`mariadb_data`** (mapped to `/var/lib/mysql`). It survives `docker compose down` and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Health check:** Uses MariaDB's built-in `healthcheck.sh` script, which verifies both connectivity and InnoDB initialisation.
- **Restart policy:** `unless-stopped`.
- **MySQL compatibility:** MariaDB is a drop-in replacement for MySQL — most MySQL clients, drivers, and ORMs connect to it without modification.
- **Custom init scripts:** Mount `.sql` or `.sh` files into `/docker-entrypoint-initdb.d/` to run them on first start.
