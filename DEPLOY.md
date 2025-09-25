# Local Deployment Guide — MongoDB + MinIO + Omniboard

This guide helps you start a minimal stack locally using Docker Compose:
- MongoDB for experiment metadata
- MinIO (S3-compatible) for raw data
- Omniboard connected to MongoDB

---

## Prerequisites
- Linux distribution (preferably Ubuntu 22.04) with sudo access
- Docker >= 24 and Docker Compose v2 installed (https://docs.docker.com/engine/install/)
- at least 2 GB of free disk space probably more depending on the size of the data you want to store

---

## Project Layout
```
DataManagementTool/
├─ .env
├─ docker-compose.yml
└─ README.md (this file)
```

---

## 1) Edit the `.env` file
Edit the file with strong passwords that you are going to use. Leave sacred as it will
```dotenv
# MongoDB (root account for initial setup)
MONGO_ROOT_USER=admin
MONGO_ROOT_PASSWORD=mongo_admin_password
MONGO_DB=sacred

# MinIO (S3 + console)
MINIO_ROOT_USER= minio_admin_user
MINIO_ROOT_PASSWORD= minio_admin_password

# Host port for Omniboard (internal port is 9000)
OMNIBOARD_HOST_PORT=9004
```

---

## 2) Edit `docker-compose.yml`
The data for minio and mongo will be saved in the folders specified in `volumes` (outside the docker). If the folders were already existing with data in it
```yaml
services:
  mongo:
    image: mongo:6
    container_name: mongo
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_ROOT_USER}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_DB}
    ports:
      - "27017:27017"
    volumes:
      - /home/user/data/mongo_data:/data/db

  minio:
    image: quay.io/minio/minio:latest
    container_name: minio
    restart: unless-stopped
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    ports:
      - "9000:9000"   # S3 API
      - "9001:9001"   # Web console
    volumes:
      - /home/user/data/minio_data:/data # Change this path to your desired host directory - here the minio_data folder will be located in /home/user folder

  omniboard:
    image: vivekratnavel/omniboard:latest
    container_name: omniboard
    restart: unless-stopped
    depends_on:
      - mongo
    ports:
      - "${OMNIBOARD_HOST_PORT}:9000"
    command: [
      "--mu",
      "mongodb://${MONGO_ROOT_USER}:${MONGO_ROOT_PASSWORD}@mongo:27017/?authSource=admin&authMechanism=SCRAM-SHA-1",
      "${MONGO_DB}"
    ]

volumes:
  mongo_data:
  minio_data:
```

---

## 3) Start the docker container without MinIO
Linux:
```bash
sudo docker compose up -d # or docker-compose up -d
sudo docker ps
```

Windows:
```powershell
docker compose --profile minio up -d # or docker-compose up -d
docker ps
```

## 3) Start the docker container with MinIO
Linux:
```bash
sudo docker compose --profile minio up -d # or docker-compose up -d
sudo docker ps
```

Windows:
```powershell
docker compose up -d # or docker-compose up -d
docker ps
```


### URLs
- MongoDB: mongodb://localhost:27017 (authenticate with root)
- MinIO (S3 API): http://localhost:9000
- MinIO Console: http://localhost:9001
- Omniboard: http://localhost:${OMNIBOARD_HOST_PORT} (default 9004)

---

## 4) (Recommended) Create an app-specific MongoDB user
```bash
docker exec -it mongo mongosh -u ${MONGO_ROOT_USER} -p ${MONGO_ROOT_PASSWORD} --authenticationDatabase admin
# inside mongosh:
use ${MONGO_DB}
db.createUser({
  user: "sacred_rw",
  pwd:  "change_me",
  roles: [ { role: "readWrite", db: "${MONGO_DB}" } ]
})
```
Then update Omniboard to use this user (edit `docker-compose.yml` and restart only Omniboard):
```yaml
command: [
  "--mu",
  "mongodb://sacred_rw:change_me@mongo:27017/?authSource=${MONGO_DB}&authMechanism=SCRAM-SHA-1",
  "${MONGO_DB}"
]
```
Restart:
```bash
docker compose up -d omniboard
```

---

## 5) Backups (quick examples - Linux only)
### MongoDB
#### Edit the mongo_dump.sh file:
```bash
#!/bin/bash

# Dumps root repository
BASE_DIR="/home/user/mongodumps/dump" # change to where you want to store

# Timestamp (ex: 2025-07-07)
DATE_STR=$(date +%Y-%m-%d)

# Destination folder
OUT_DIR="$BASE_DIR/$DATE_STR"

# Execute the dump
/usr/bin/mongodump --host 0.0.0.0 --port 27017 \
  --username "$MONGO_ROOT_USER" \
  --password "$MONGO_ROOT_PASSWORD" \
  --authenticationDatabase admin \
  --out="$OUT_DIR"

# Keep only the last 3 dumps
cd "$BASE_DIR"
ls -dt */ | tail -n +4 | xargs -d '\n' rm -rf
```
#### Make the file executable 
```bash
chmod +x /chemin/vers/script.sh
```
#### Edit crontab
```bash
crontab -e
```
Add the following line (modify with the correct path) - here it executes mongo_dump.sh every day at 2am and saves the logs in a cron.log file
```
0 2 * * * bash /home/user/project/mongodumps/mongo_dump.sh >> /home/user/project/mongodumps/cron.log 2>&1
```
---

## 6) Cleanup
```bash
docker compose down
# docker compose down -v  # also removes volumes (deletes data)
```

---

## Troubleshooting
- Omniboard cannot connect? Check the --mu URI (authSource, host, port) and that MongoDB is reachable.
- Port conflict? Change OMNIBOARD_HOST_PORT or MinIO mappings in docker-compose.yml.
- S3 SDKs: use the endpoint http://localhost:9000 with MinIO credentials.

