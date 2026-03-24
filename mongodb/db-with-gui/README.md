# 🍃 MongoDB + Mongo Express

Runs MongoDB alongside **Mongo Express** — a lightweight, web-based MongoDB admin interface.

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

---

## 🖥️ Mongo Express — Web GUI

| Parameter        | Value                  |
|------------------|------------------------|
| URL              | http://localhost:8081  |
| Username (HTTP)  | `admin`                |
| Password (HTTP)  | `password`             |

Mongo Express uses HTTP Basic Auth as a security layer in front of the UI. Enter the credentials above when your browser prompts you.

---

## 📂 Data Persistence

| Volume         | Contents               |
|----------------|------------------------|
| `mongodb_data` | MongoDB data files     |

The volume persists across restarts and is only removed with `docker compose down -v`.

---

## 📝 Notes

- **Start order:** Mongo Express waits for MongoDB's health check before starting.
- **Restart policy:** Both services use `unless-stopped`.
- **Basic Auth:** `ME_CONFIG_BASICAUTH_USERNAME` / `ME_CONFIG_BASICAUTH_PASSWORD` protect the Mongo Express UI with HTTP Basic Auth — separate from the MongoDB credentials.
- **Connection URL:** Mongo Express connects to MongoDB via the service name `mongodb` on the shared `mongo_network`.
