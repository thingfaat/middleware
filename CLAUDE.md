# CLAUDE.md

## 项目概述

基于 Docker Compose 的本地开发环境中间件基础设施项目，集中编排常用中间件服务，为后端开发提供快速统一的环境支撑。项目根目录为 `/Users/hingfaattam/projects/trae_projects/middleware`。

## 核心文件

- [docker-compose.yml](docker-compose.yml) — 所有服务的编排定义（镜像、端口、卷、网络、环境变量）
- [mysql/conf.d/my.cnf](mysql/conf.d/my.cnf) — MySQL 自定义配置
- [redis/redis.conf](redis/redis.conf) — Redis 自定义配置
- [README.md](README.md) — 服务清单与快速开始文档

## 服务清单

| 服务 | 镜像 | 端口 | 备注 |
| :--- | :--- | :--- | :--- |
| PostgreSQL | postgres:18 | 127.0.0.1:5432 | 容器名 `postgres18`，首次初始化用户 `root`，密码 `12345678`，使用内置库 `postgres` |
| MySQL | mysql:8.0 | 3306 | 容器名 `mysql8`，root 密码 `12345678` |
| Redis | redis:7 | 6379 | 容器名 `redis7`，密码 `12345678`，已开启 AOF，`maxmemory 512mb` |
| MongoDB | mongo:7.0.32 | 27017 | 容器名 `mongo7`，`--auth` 强制认证，root/`12345678` |
| Nacos | nacos/nacos-server:v3.2.0 | 8848、8080 | 单机模式，配置了认证 token |
| Elasticsearch | elasticsearch:7.17.0 | 9200、9300 | 单节点，`xpack.security.enabled=false`，JVM 512m |
| Kibana | kibana:7.17.0 | 5601 | 依赖 elasticsearch |
| Kafka | apache/kafka:3.7.0 | 9092 | KRaft 模式（combined broker+controller） |
| RabbitMQ | rabbitmq:4-management | 5672、15672 | 管理界面 admin/`12345678` |
| Zookeeper | zookeeper:3.7.0 | 2181 | 允许匿名登录 |
| RustFS | rustfs/rustfs:1.0.0-beta.12 | 9000、9001 | S3 兼容对象存储，AccessKey `rustfsadmin` / SecretKey `12345678` |

所有服务位于自定义 bridge 网络 `dev-net`，容器间可通过服务名互相访问。

## 常用命令

```bash
docker compose up -d postgres  # 单独启动 PostgreSQL
docker compose up -d     # 启动所有服务
docker compose down      # 停止并删除容器
docker compose ps -a        # 查看运行状态
```

## 数据持久化

- 所有服务数据挂载到项目根目录 `./data/` 下（`data/` 已被 .gitignore 忽略，不入库）
- 数据目录：`data/postgres`、`data/mysql`、`data/redis`、`data/mongo`、`data/nacos`、`data/elasticsearch`、`data/kafka`、`data/rabbitmq`、`data/zookeeper`、`data/rustfs`
- 容器重建后数据保留

## 配置注意点

- **MySQL**：`lower_case_table_names=1` 针对 Mac 环境设置，时区 `+8:00`，字符集 utf8mb4，已开启慢查询日志（阈值 2s），`skip-name-resolve`
- **Redis**：`protected-mode no`、`bind 0.0.0.0`、`io-threads 4`，仅适合本地开发，不适用于生产
- **Nacos**：`MODE=standalone` 单机模式，自带内嵌 derby 数据库
- **RustFS**：S3 兼容对象存储，容器以非 root 用户（UID/GID `10001:10001`）运行，`rustfs-permission` 辅助服务启动时自动 chown 数据目录；`RUSTFS_UNSAFE_BYPASS_DISK_CHECK=true` 仅限本地开发
- 部分服务使用固定开发密码，严禁用于生产环境
- README 中提到的 `mysql/init` 初始化脚本目录当前为空，无 init.sql

## 环境约定

- `.env` 仅用于本地环境变量，不入库
- 本机为 macOS（Darwin），Docker Desktop 环境
- 所有服务使用 restart: "no"，按需手动启动
