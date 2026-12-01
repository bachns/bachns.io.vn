---
title: "Debezium CDC Operations Guide: MariaDB, MySQL, and MongoDB to Redpanda"
description: "How to deploy Debezium Kafka Connect with Redpanda, configure MariaDB, MySQL, and MongoDB source connectors, and run essential REST API and rpk commands for daily CDC operations."
date: 2026-11-30
category: data
tags: [debezium, cdc, redpanda, kafka, mariadb, mongodb]
draft: false
---

**Debezium** captures row-level and document-level changes directly from database transaction logs (binlog for MariaDB/MySQL, Change Streams for MongoDB) and streams them as structured events into **Redpanda** (a C++ Kafka-API-compatible streaming broker without ZooKeeper or JVM overhead).

This guide covers the database prerequisites, Kafka Connect deployment, connector configurations for MariaDB, MySQL, and MongoDB, and the daily REST API and `rpk` commands needed to administer and troubleshoot CDC pipelines in production.

## 1. Source Database Prerequisites

Before registering connectors, each source database must expose its transaction log to a dedicated least-privilege CDC user.

### MariaDB and MySQL

Enable `ROW`-based binary logging in `/etc/my.cnf.d/server.cnf` (MariaDB) or `/etc/mysql/mysql.conf.d/mysqld.cnf` (MySQL) and restart the service:

```ini
[mysqld]
server-id                = 223344
log_bin                  = mysql-bin
binlog_format            = ROW
binlog_row_image         = FULL
binlog_expire_logs_seconds = 604800   # Keep 7 days of binlogs (use expire_logs_days=7 on older MariaDB)
```

*(On MySQL 8.x, also enable `gtid_mode = ON` and `enforce_gtid_consistency = ON`. On MariaDB 10.5+, GTID is enabled automatically when `log_bin` is active).*

Create a dedicated CDC user with replication read privileges:

```sql
CREATE USER 'debezium'@'10.0.%' IDENTIFIED BY 'StrongCdcPassword!';

-- MariaDB 10.5+ (includes BINLOG MONITOR)
GRANT SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT, BINLOG MONITOR
  ON *.* TO 'debezium'@'10.0.%';

-- MySQL 8.x
GRANT SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT
  ON *.* TO 'debezium'@'10.0.%';
```

Verify binary logging is active:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'binlog_row_image';
```

### MongoDB

Debezium reads MongoDB changes via **Change Streams**, which requires MongoDB to run as a **Replica Set** (even for a single-node instance).

1. Add `replication.replSetName: "rs0"` to `/etc/mongod.conf` and restart `mongod`.
2. Initialize the replica set if not already initialized (`rs.initiate()`).
3. Create a read-only CDC user in `mongosh`:

```javascript
use admin
db.createUser({
  user: "debezium",
  pwd: "StrongMongoCdcPassword!",
  roles: [
    { role: "readAnyDatabase", db: "admin" },
    { role: "clusterMonitor", db: "admin" }
  ]
})
```

## 2. Deploying Debezium Kafka Connect with Redpanda

Debezium runs on top of the **Kafka Connect** framework. Since Redpanda speaks the native Kafka wire protocol, Debezium connects to it directly with zero extra bridges. You can deploy Kafka Connect either in containers (Docker Compose) or directly on Linux VMs / bare-metal servers using the Apache Kafka `.tgz` binary and `systemd`.

### Option A: Docker Compose (Quick Start / Containerized)

```yaml
# docker-compose.yml
services:
  redpanda:
    image: redpandadata/redpanda:v24.3.1
    container_name: redpanda
    command:
      - redpanda
      - start
      - --smp=2
      - --memory=2G
      - --overprovisioned
      - --kafka-addr=internal://0.0.0.0:9092,external://0.0.0.0:19092
      - --advertise-kafka-addr=internal://redpanda:9092,external://localhost:19092
      - --pandaproxy-addr=internal://0.0.0.0:8082,external://0.0.0.0:18082
      - --advertise-pandaproxy-addr=internal://redpanda:8082,external://localhost:18082
      - --schema-registry-addr=internal://0.0.0.0:8081,external://0.0.0.0:18081
    ports:
      - "19092:19092"
      - "18081:18081"
      - "9644:9644"
    volumes:
      - redpanda_data:/var/lib/redpanda/data

  connect:
    image: quay.io/debezium/connect:3.0
    container_name: debezium-connect
    depends_on:
      - redpanda
    ports:
      - "8083:8083"
    environment:
      BOOTSTRAP_SERVERS: "redpanda:9092"
      GROUP_ID: "debezium-cdc-cluster"
      CONFIG_STORAGE_TOPIC: "connect_configs"
      OFFSET_STORAGE_TOPIC: "connect_offsets"
      STATUS_STORAGE_TOPIC: "connect_statuses"
      CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR: "1"
      CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR: "1"
      CONNECT_STATUS_STORAGE_REPLICATION_FACTOR: "1"
      KEY_CONVERTER: "org.apache.kafka.connect.json.JsonConverter"
      VALUE_CONVERTER: "org.apache.kafka.connect.json.JsonConverter"
      CONNECT_KEY_CONVERTER_SCHEMAS_ENABLE: "false"
      CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE: "false"
      HEAP_OPTS: "-Xms512m -Xmx1g"

volumes:
  redpanda_data:
```

> [!TIP]
> In a 3-node production Redpanda cluster, set all `*_REPLICATION_FACTOR` values to `3` and verify that `connect_configs`, `connect_offsets`, and `connect_statuses` use `cleanup.policy=compact`.

Start the stack and verify that Kafka Connect is healthy and lists the MariaDB, MySQL, and MongoDB plugins:

```bash
docker compose up -d
curl -s http://localhost:8083/connector-plugins | jq '.[].class'
```

### Option B: Bare-Metal / VM Deployment (`kafka_*.tgz` + `systemd`)

For traditional Linux servers (RHEL/Rocky or Debian/Ubuntu), air-gapped networks, or Ansible-managed fleets, you can run Kafka Connect natively with `systemd`. When Redpanda is your broker, you **do not start a Kafka broker** (`kafka-server-start.sh`); you only extract the official Apache Kafka `.tgz` tarball for its `connect-distributed.sh` runtime and load the Debezium plugin archives into `plugin.path`.

**Step 1 - Install Java 17+ and extract Kafka Connect + Debezium plugins:**

```bash
# Install OpenJDK 17 (RHEL/Rocky: dnf install -y java-17-openjdk-headless)
sudo apt-get update && sudo apt-get install -y openjdk-17-jre-headless jq curl

# Create a dedicated system user and directories
sudo useradd -r -s /sbin/nologin kafka
sudo mkdir -p /opt/kafka /opt/kafka/plugins

# Download and extract Apache Kafka binary (adjust version as needed)
cd /tmp
curl -fLO https://downloads.apache.org/kafka/4.0.0/kafka_2.13-4.0.0.tgz
sudo tar -xzf kafka_2.13-4.0.0.tgz -C /opt/kafka --strip-components=1

# Download and extract Debezium connector plugins into /opt/kafka/plugins
DEBEZIUM_VER="3.0.8.Final"
for db in mariadb mysql mongodb; do
  curl -fLO "https://repo1.maven.org/maven2/io/debezium/debezium-connector-${db}/${DEBEZIUM_VER}/debezium-connector-${db}-${DEBEZIUM_VER}-plugin.tar.gz"
  sudo tar -xzf "debezium-connector-${db}-${DEBEZIUM_VER}-plugin.tar.gz" -C /opt/kafka/plugins/
done

sudo chown -R kafka:kafka /opt/kafka
```

**Step 2 - Configure `/opt/kafka/config/connect-distributed.properties`:**

Point `bootstrap.servers` to your Redpanda cluster and `plugin.path` to `/opt/kafka/plugins`:

```ini
# /opt/kafka/config/connect-distributed.properties
bootstrap.servers=10.0.1.30:9092,10.0.1.31:9092,10.0.1.32:9092
group.id=debezium-cdc-cluster

key.converter=org.apache.kafka.connect.json.JsonConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
key.converter.schemas.enable=false
value.converter.schemas.enable=false

offset.storage.topic=connect_offsets
offset.storage.replication.factor=3
config.storage.topic=connect_configs
config.storage.replication.factor=3
status.storage.topic=connect_statuses
status.storage.replication.factor=3

rest.advertised.host.name=10.0.1.40
plugin.path=/opt/kafka/plugins
```

*(For a single-node Redpanda setup, set the three `*.replication.factor` properties to `1`).*

**Step 3 - Create the `systemd` unit and start the service:**

```ini
# /etc/systemd/system/kafka-connect.service
[Unit]
Description=Apache Kafka Connect Distributed (Debezium CDC)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=kafka
Group=kafka
Environment="KAFKA_HEAP_OPTS=-Xms1G -Xmx2G"
ExecStart=/opt/kafka/bin/connect-distributed.sh /opt/kafka/config/connect-distributed.properties
Restart=on-failure
RestartSec=10
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

Enable, start, and verify that all three Debezium plugins are registered on port `8083`:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kafka-connect
sudo systemctl status kafka-connect --no-pager

# Follow live worker logs
sudo journalctl -u kafka-connect -f

# Verify loaded Debezium plugins
curl -s http://localhost:8083/connector-plugins | jq '.[].class'
```

## 3. Configuring Source Connectors

Debezium 2.7+ ships a dedicated **`MariaDbConnector`** separate from `MySqlConnector` so MariaDB's native GTID format (`domain-server-seq`) and dialect differences are handled cleanly.

### MariaDB Connector

```bash
curl -s -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mariadb-app-src",
    "config": {
      "connector.class": "io.debezium.connector.mariadb.MariaDbConnector",
      "tasks.max": "1",
      "database.hostname": "10.0.1.10",
      "database.port": "3306",
      "database.user": "debezium",
      "database.password": "StrongCdcPassword!",
      "database.server.id": "184054",
      "topic.prefix": "mariadb",
      "database.include.list": "app_db",
      "table.include.list": "app_db.orders,app_db.customers",
      "schema.history.internal.kafka.bootstrap.servers": "redpanda:9092",
      "schema.history.internal.kafka.topic": "schema-changes.mariadb-app",
      "transforms": "unwrap",
      "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
      "transforms.unwrap.drop.tombstones": "false",
      "transforms.unwrap.delete.handling.mode": "rewrite",
      "transforms.unwrap.add.fields": "op,source.ts_ms"
    }
  }' | jq .
```

### MySQL Connector

```bash
curl -s -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mysql-billing-src",
    "config": {
      "connector.class": "io.debezium.connector.mysql.MySqlConnector",
      "tasks.max": "1",
      "database.hostname": "10.0.1.11",
      "database.port": "3306",
      "database.user": "debezium",
      "database.password": "StrongCdcPassword!",
      "database.server.id": "184055",
      "topic.prefix": "mysql",
      "database.include.list": "billing_db",
      "schema.history.internal.kafka.bootstrap.servers": "redpanda:9092",
      "schema.history.internal.kafka.topic": "schema-changes.mysql-billing",
      "transforms": "unwrap",
      "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
      "transforms.unwrap.delete.handling.mode": "rewrite",
      "transforms.unwrap.add.fields": "op,source.ts_ms"
    }
  }' | jq .
```

### MongoDB Connector

```bash
curl -s -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "mongo-catalog-src",
    "config": {
      "connector.class": "io.debezium.connector.mongodb.MongoDbConnector",
      "tasks.max": "1",
      "mongodb.connection.string": "mongodb://debezium:StrongMongoCdcPassword!@10.0.1.20:27017/?replicaSet=rs0&authSource=admin",
      "topic.prefix": "mongo",
      "database.include.list": "catalog",
      "collection.include.list": "catalog.products,catalog.inventory",
      "transforms": "unwrap",
      "transforms.unwrap.type": "io.debezium.connector.mongodb.transforms.ExtractNewDocumentState",
      "transforms.unwrap.delete.handling.mode": "rewrite",
      "transforms.unwrap.add.fields": "op,source.ts_ms"
    }
  }' | jq .
```

*(Using `ExtractNewRecordState` / `ExtractNewDocumentState` flattens Debezium's nested `before`/`after` envelope into clean rows with `__op` (`c`, `u`, `d`, `r`) and `__deleted` metadata, which downstream engines like ClickHouse can ingest directly).*

## 4. Essential Debezium Administration Commands (REST API)

All day-to-day connector lifecycle operations run through the Kafka Connect REST API on port `8083`.

### Inspect Connectors and Task Health

```bash
# List all connectors with live status
curl -s "http://localhost:8083/connectors?expand=status" | jq .

# Check detailed status and stack traces of a single connector
curl -s http://localhost:8083/connectors/mariadb-app-src/status | jq .

# Inspect active configuration
curl -s http://localhost:8083/connectors/mariadb-app-src/config | jq .

# View current saved offsets (binlog file/pos, GTID, or MongoDB resume token)
curl -s http://localhost:8083/connectors/mariadb-app-src/offsets | jq .
```

### Update, Pause, Resume, and Restart Connectors

```bash
# Update a connector's configuration in place (pass only the inner config object)
curl -s -X PUT http://localhost:8083/connectors/mariadb-app-src/config \
  -H "Content-Type: application/json" \
  -d @mariadb-config.json | jq .

# Pause before planned database maintenance (keeps offsets intact)
curl -s -X PUT http://localhost:8083/connectors/mariadb-app-src/pause

# Resume after maintenance
curl -s -X PUT http://localhost:8083/connectors/mariadb-app-src/resume

# Restart a connector and any FAILED tasks in a single call
curl -s -X POST "http://localhost:8083/connectors/mariadb-app-src/restart?includeTasks=true&onlyFailed=true" | jq .

# Remove a connector (does NOT delete its topics or saved offsets)
curl -s -X DELETE http://localhost:8083/connectors/mariadb-app-src
```

### Toggle Debug Logging Without Restarting Connect

When troubleshooting binlog parsing or connection drops, raise the log level dynamically on the running worker:

```bash
# Enable DEBUG logging for Debezium classes
curl -s -X PUT http://localhost:8083/admin/loggers/io.debezium \
  -H "Content-Type: application/json" \
  -d '{"level": "DEBUG"}' | jq .

# Revert back to INFO
curl -s -X PUT http://localhost:8083/admin/loggers/io.debezium \
  -H "Content-Type: application/json" \
  -d '{"level": "INFO"}' | jq .
```

## 5. Inspecting CDC Topics and Lag in Redpanda (`rpk`)

Use Redpanda's `rpk` CLI to verify that Debezium is producing records and downstream consumers are keeping up:

```bash
# List all CDC and internal Connect topics
docker exec redpanda rpk topic list

# Check partition count, retention, and cleanup policy of a topic
docker exec redpanda rpk topic describe mariadb.app_db.orders

# Consume the latest 5 change events in readable format
docker exec redpanda rpk topic consume mariadb.app_db.orders \
  -n 5 --offset end -f 'offset=%o | key=%k\n%v\n---\n'

# Inspect consumer group lag (for ClickHouse, sink connectors, or apps)
docker exec redpanda rpk group list
docker exec redpanda rpk group describe my_consumer_group
```

## 6. Critical Operational Pitfalls to Watch

| Area | What Can Go Wrong | Preventive Check |
|---|---|---|
| **Schema History Topic** | If Redpanda deletes old segments of `schema-changes.*`, Debezium fails on restart with missing DDL history | Keep `schema-changes.*` at **1 partition**, `cleanup.policy=delete`, `retention.ms=-1`, and `retention.bytes=-1` |
| **Unique `database.server.id`** | Two MariaDB/MySQL connectors sharing the same `server.id` kick each other off the primary's binlog stream | Assign a unique integer `database.server.id` to every connector and replica |
| **Binlog / Oplog Purged** | A connector paused longer than `binlog_expire_logs_seconds` (or MongoDB oplog window) loses its resume position | Keep at least 7 days of binlogs and alert when any Connect task enters `FAILED` or `PAUSED` |
| **Primary Keys on Tables** | Tables without a primary key produce keyless Kafka messages and break upsert sinks | Ensure every CDC table has a primary key (or configure `message.key.columns`) |

> [!WARNING]
> **Never delete or compact `schema.history.internal.kafka.topic`** (`schema-changes.*`). Debezium replays the entire DDL history from offset `0` every time a MySQL or MariaDB connector starts. Verify its retention on Redpanda right after creation:
>
> ```bash
> docker exec redpanda rpk topic alter-config schema-changes.mariadb-app \
>   --set retention.ms=-1 --set retention.bytes=-1
> ```

### Quick Recovery Checklist When a Task Fails

1. Read the root cause from `GET /connectors/<name>/status` (`tasks[0].trace`).
2. For transient network or DB restarts, run `POST /connectors/<name>/restart?includeTasks=true&onlyFailed=true`.
3. If a connector fell behind purged binlogs or oplog and needs a fresh snapshot without losing downstream topic data, pause the connector, delete its stored offsets via `DELETE /connectors/<name>/offsets` (Connect 3.6+), or configure a Debezium signaling channel to trigger an incremental `execute-snapshot` on affected tables.
