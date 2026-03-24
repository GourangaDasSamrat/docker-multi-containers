# 🍃 MongoDB — Database Only

Runs a single MongoDB container with authentication enabled and a named volume for persistent data.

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
| Port      | `27017`      |
| Username  | `admin`      |
| Password  | `password`   |
| Auth DB   | `admin`      |

### Connection String (MongoDB URI)

```
mongodb://admin:password@localhost:27017/mydb?authSource=admin
```

### Connect via mongosh (CLI)

```bash
docker exec -it mongodb mongosh -u admin -p password --authenticationDatabase admin
```

Switch to your database:

```js
use mydb
```

---

## 📂 Data Persistence

Data is stored in the named Docker volume **`mongodb_data`** (mapped to `/data/db`). It survives `docker compose down` and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Authentication:** Enabled by default via `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`. The `admin` user is a superuser with access to all databases.
- **Initial database:** `MONGO_INITDB_DATABASE` creates a database named `mydb` on first start.
- **Health check:** Uses `mongosh --eval "db.adminCommand('ping')"` to confirm the server is ready.
- **Restart policy:** `unless-stopped`.
- **Custom init scripts:** Mount `.js` or `.sh` files into `/docker-entrypoint-initdb.d/` to seed data on first start.
