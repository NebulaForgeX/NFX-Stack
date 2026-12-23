# NFX-Stack

<div align="center">
  <img src="image.png" alt="NFX-Stack" width="200">
</div>

## 中文

NebulaForgeX 的数据面。Identity、Edge、News、Storages 的 Postgres、Redis、Kafka、MinIO、OTLP 都连这里，不要在那些仓里再起一套。产品通过局域网 `NAS_IP:宿主机端口` 连接，**不**加入共享 Docker 网络。同一份 compose 里的进程（例如 Kafka UI → `kafka:9092`）才用服务名。

本仓 **不**跑 Traefik。HTTP/HTTPS 入口是 [NFX-Edge](https://github.com/NebulaForgeX/NFX-Edge)，只占主机 80/443。这些端口只给受信 LAN，绑定 `.env` 里的局域网 IP（例如 `192.168.1.64`），不要对公网开 `0.0.0.0`。

### 宿主机端口

从 **10000** 起连续排列，到 **10029** 为止，新服务从 10030 往后排。产品客户端默认连加粗的那几个。

| 服务 | 数据 / API | UI |
|------|------------|-----|
| MySQL | **10000** | 10001 phpMyAdmin |
| MongoDB | 10002 | 10003 mongo-express |
| PostgreSQL | **10004** | 10005 pgAdmin |
| Redis | **10006** | 10007 RedisInsight |
| Kafka EXTERNAL | **10008** | 10009 Kafka UI |
| RabbitMQ AMQP | 10010 | 10011 Management |
| MinIO S3 | **10012** | 10013 Console（必须 path-style） |
| Centrifugo | 10014 | 同端口 Admin |
| Jaeger | — | 10015 |
| OTLP gRPC / HTTP | **10016** / 10017 | Collector health 10018 |
| Collector Prometheus / Prometheus / Loki | 10019 / 10020 / 10021 | Grafana 10022 |
| OpenSearch | 10023 HTTPS | 10024 Dashboards HTTP |
| Dozzle（容器实时日志，属 otel） | — | 10025 |
| Temporal | **10026** gRPC | 10027 UI |
| Mailpit | **10028** SMTP | 10029 UI / REST API |

`KAFKA_ADVERTISED_LISTENERS` 用 `KAFKA_INTERNAL_HOST_IP` + `KAFKA_EXTERNAL_PORT`。宿主机上的 Kafka 客户端必须能解析到这个 IP。

### 启动顺序

`./start.sh` 读根目录 `.env`，跳过 `docker-compose.example.*`，按这个顺序 `up`：

1. mysql → 2. mongodb → 3. postgresql → 4. redis → 5. kafka → 6. rabbitmq → 7. minio → 8. centrifugo → 9. otel → 10. opensearch → 11. temporal → 12. mailpit

脚本在 `up` 之前做 chown，**不**创建 Docker 网络，也没有名为 `nfx-stack` 的共享网络。chown 的 uid：Grafana **472**、Prometheus **65534**、Loki **10001**、OpenSearch **1000**。否则 `sudo docker` 建成 `root:root`，容器里的非 root 进程会一直 Restarting。

数据路径写在 NFX-Stack 自己的 `.env`：`MYSQL_DATA_PATH`、`MONGO_DATA_PATH`、`POSTGRESQL_DATA_PATH`、`REDIS_DATA_PATH`、`KAFKA_DATA_PATH`、`RABBITMQ_DATA_PATH`、`MINIO_DATA_PATH`，以及 Prometheus / Loki / Grafana / OpenSearch / Temporal（`TEMPORAL_POSTGRES_DATA_PATH`）/ Mailpit 的 `*_DATA_PATH`。`STORAGES_VOLUME_*` 不属于这里，那是 NFX-Storages 的对象卷。模板里的 `/home/kali/repo` 必须改成 NAS 上的真实目录。

Temporal 是 dev 与 secure 共用的一套服务端，隔离靠 namespace：`nfx-identity-dev`、`nfx-news-dev`、`nfx-storages-dev` 和对应的 `*-secure`，由 `temporal-init` 自动创建（retention 7 天）。产品用 `NAS_IP:10026` 加自己的 `TEMPORAL_NAMESPACE` 连接，workflow 和 worker 留在产品仓。它自带一个独立的 `postgres:18`，不复用 10004 那个实例。`NUM_HISTORY_SHARDS` 固定 512，建库后不能改。

Mailpit 是 dev 的假 SMTP：产品 dev env 写 `EMAIL_SMTP_HOST=NAS_IP`、`EMAIL_SMTP_PORT=10028`，`EMAIL_SMTP_USER` / `EMAIL_SMTP_PASSWORD` 留空（明文连接上 Go `net/smtp` 不肯发账号），邮件在 10029 的网页里看，一封都不会真的发出去。secure 继续用真实 SMTP。

无 AVX 的 CPU 不要把 MongoDB 升过 4.4，本仓固定 4.4 系列（当前 `mongo:4.4.30`，4.4 的最后一版补丁）。OpenSearch 密码要过 zxcvbn，而且只在数据目录第一次初始化时生效。

```bash
cd /volume1/Projects/NebulaForgeX/NFX-Stack
cp .example.env .env
./start.sh
./start.sh ps
./start.sh logs
```

改端口或密码之后：`./start.sh down && ./start.sh`。`down` 停容器，bind 的数据目录还在。

详细信息见 [NFX-Documentation 第三章](https://github.com/NebulaForgeX/NFX-Documentation/blob/main/books/zh/chapter-03-nfx-stack-deployment.md)。

---

## English

The NebulaForgeX data plane. Identity, Edge, News, and Storages get Postgres, Redis, Kafka, MinIO, and OTLP from here. Do not start a second copy inside those repos. Products connect at `NAS_IP:host port` and do **not** join a shared Docker network. A process uses a compose service name only when it lives in the same file (Kafka UI → `kafka:9092`).

This repo does **not** run Traefik. HTTP/HTTPS ingress is [NFX-Edge](https://github.com/NebulaForgeX/NFX-Edge), which owns host 80/443. These ports stay on a trusted LAN. Bind the LAN IP from `.env` (for example `192.168.1.64`). Do not publish `0.0.0.0` to the internet.

### Host ports

Sequential from **10000**. It ends at **10029**; new services continue from 10030. Product clients use the bold ports.

| Service | Data / API | UI |
|---------|------------|-----|
| MySQL | **10000** | 10001 phpMyAdmin |
| MongoDB | 10002 | 10003 mongo-express |
| PostgreSQL | **10004** | 10005 pgAdmin |
| Redis | **10006** | 10007 RedisInsight |
| Kafka EXTERNAL | **10008** | 10009 Kafka UI |
| RabbitMQ AMQP | 10010 | 10011 Management |
| MinIO S3 | **10012** | 10013 Console (path-style required) |
| Centrifugo | 10014 | admin on the same port |
| Jaeger | — | 10015 |
| OTLP gRPC / HTTP | **10016** / 10017 | collector health 10018 |
| Collector Prometheus / Prometheus / Loki | 10019 / 10020 / 10021 | Grafana 10022 |
| OpenSearch | 10023 HTTPS | 10024 Dashboards HTTP |
| Dozzle (live container logs, part of otel) | — | 10025 |
| Temporal | **10026** gRPC | 10027 UI |
| Mailpit | **10028** SMTP | 10029 UI / REST API |

`KAFKA_ADVERTISED_LISTENERS` uses `KAFKA_INTERNAL_HOST_IP` + `KAFKA_EXTERNAL_PORT`. Kafka clients on the host must resolve that IP.

### Start order

`./start.sh` reads the root `.env`, skips `docker-compose.example.*`, and runs `up` in this order:

1. mysql → 2. mongodb → 3. postgresql → 4. redis → 5. kafka → 6. rabbitmq → 7. minio → 8. centrifugo → 9. otel → 10. opensearch → 11. temporal → 12. mailpit

Before `up` it chowns data directories. It does **not** create a Docker network, and there is no shared network named `nfx-stack`. chown uids: Grafana **472**, Prometheus **65534**, Loki **10001**, OpenSearch **1000**. Otherwise `sudo docker` creates `root:root` directories and the non-root process inside the image keeps restarting.

Data paths belong in the NFX-Stack `.env`: `MYSQL_DATA_PATH`, `MONGO_DATA_PATH`, `POSTGRESQL_DATA_PATH`, `REDIS_DATA_PATH`, `KAFKA_DATA_PATH`, `RABBITMQ_DATA_PATH`, `MINIO_DATA_PATH`, plus the Prometheus / Loki / Grafana / OpenSearch / Temporal (`TEMPORAL_POSTGRES_DATA_PATH`) / Mailpit `*_DATA_PATH` keys. `STORAGES_VOLUME_*` is not a Stack path. Those are NFX-Storages object volumes. Replace the `/home/kali/repo` placeholders with real NAS directories.

Temporal is one server shared by dev and secure, isolated by namespace: `nfx-identity-dev`, `nfx-news-dev`, `nfx-storages-dev` and the matching `*-secure` ones, created automatically by `temporal-init` (7-day retention). Products connect to `NAS_IP:10026` with their own `TEMPORAL_NAMESPACE`; workflows and workers stay in the product repos. It runs its own `postgres:18` instead of reusing the instance on 10004. `NUM_HISTORY_SHARDS` is fixed at 512 and cannot change after the database is created.

Mailpit is the fake SMTP server for dev: set `EMAIL_SMTP_HOST=NAS_IP` and `EMAIL_SMTP_PORT=10028` in a product's dev env and leave `EMAIL_SMTP_USER` / `EMAIL_SMTP_PASSWORD` empty (Go `net/smtp` won't send credentials over a plaintext connection). Mail shows up in the web UI on 10029 and is never delivered. Secure keeps using real SMTP.

On a CPU without AVX, do not raise MongoDB past 4.4. This repo pins the 4.4 line (currently `mongo:4.4.30`, its last patch). The OpenSearch password must pass zxcvbn, and it applies only the first time the data directory is initialized.

```bash
cd /volume1/Projects/NebulaForgeX/NFX-Stack
cp .example.env .env
./start.sh
./start.sh ps
./start.sh logs
```

After a port or password change: `./start.sh down && ./start.sh`. `down` stops containers and leaves the bind-mounted data in place.

Full detail: [NFX-Documentation chapter 3](https://github.com/NebulaForgeX/NFX-Documentation/blob/main/books/en/chapter-03-nfx-stack-deployment.md).
