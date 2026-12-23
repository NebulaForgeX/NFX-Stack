# NFX-Stack

[中文](README.md)

<div align="center">
  <img src="image.png" alt="NFX-Stack" width="200">
</div>

The NebulaForgeX data plane. Identity, Edge, News, and Storages get Postgres, Redis, Kafka, MinIO, and OTLP from here. Do not start a second copy inside those repos. Products connect at `NAS_IP:host port` and do **not** join a shared Docker network. A process uses a compose service name only when it lives in the same file (Kafka UI → `kafka:9092`).

This repo does **not** run Traefik. HTTP/HTTPS ingress is [NFX-Edge](https://github.com/NebulaForgeX/NFX-Edge), which owns host 80/443. These ports stay on a trusted LAN. Bind the LAN IP from `.env` (for example `192.168.1.64`). Do not publish `0.0.0.0` to the internet.

## Host ports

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

## Start order

`./start.sh` reads the root `.env`, skips `docker-compose.example.*`, and runs `up` in this order:

1. mysql → 2. mongodb → 3. postgresql → 4. redis → 5. kafka → 6. rabbitmq → 7. minio → 8. centrifugo → 9. otel → 10. opensearch → 11. temporal → 12. mailpit

Before `up` it chowns data directories. It does **not** create a Docker network, and there is no shared network named `nfx-stack`. chown uids: Grafana **472**, Prometheus **65534**, Loki **10001**, OpenSearch **1000**. Otherwise `sudo docker` creates `root:root` directories and the non-root process inside the image keeps restarting.

Data paths belong in the NFX-Stack `.env`: `MYSQL_DATA_PATH`, `MONGO_DATA_PATH`, `POSTGRESQL_DATA_PATH`, `REDIS_DATA_PATH`, `KAFKA_DATA_PATH`, `RABBITMQ_DATA_PATH`, `MINIO_DATA_PATH`, plus the Prometheus / Loki / Grafana / OpenSearch / Temporal (`TEMPORAL_POSTGRES_DATA_PATH`) / Mailpit `*_DATA_PATH` keys. `STORAGES_VOLUME_*` is not a Stack path. Those are NFX-Storages object volumes. Replace the `/home/kali/repo` placeholders with real NAS directories.

Temporal is one server shared by dev and secure, isolated by namespace: `nfx-identity-dev`, `nfx-news-dev`, `nfx-storages-dev` and the matching `*-secure` ones, created automatically by `temporal-init` (7-day retention). Products connect to `NAS_IP:10026` with their own `TEMPORAL_NAMESPACE`; workflows and workers stay in the product repos. It runs its own `postgres:16` instead of reusing the instance on 10004. `NUM_HISTORY_SHARDS` is fixed at 512 and cannot change after the database is created.

Mailpit is the fake SMTP server for dev: set `EMAIL_SMTP_HOST=NAS_IP` and `EMAIL_SMTP_PORT=10028` in a product's dev env and leave `EMAIL_SMTP_USER` / `EMAIL_SMTP_PASSWORD` empty (Go `net/smtp` won't send credentials over a plaintext connection). Mail shows up in the web UI on 10029 and is never delivered. Secure keeps using real SMTP.

On a CPU without AVX, do not raise MongoDB past 4.4. This repo pins `mongo:4.4`. The OpenSearch password must pass zxcvbn, and it applies only the first time the data directory is initialized.

```bash
cd /volume1/Projects/NebulaForgeX/NFX-Stack
cp .example.env .env
./start.sh
./start.sh ps
./start.sh logs
```

After a port or password change: `./start.sh down && ./start.sh`. `down` stops containers and leaves the bind-mounted data in place.

Full detail: [NFX-Documentation chapter 3](https://github.com/NebulaForgeX/NFX-Documentation/blob/main/books/en/chapter-03-nfx-stack-deployment.md).
