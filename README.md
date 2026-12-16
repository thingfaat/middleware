# Middleware Infrastructure

这是一个基于 Docker Compose 构建的本地开发环境基础设施项目，集成了常用的中间件服务，为后端开发提供快速、统一、易管理的支撑环境。所有服务共享同一个 bridge 网络 `dev-net`，容器间可通过服务名互相访问。

## 🚀 包含的服务

| 服务名称 | 镜像版本 | 容器名 | 外部端口 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL** | `postgres:18` | `postgres18` | `127.0.0.1:5432` | 通用关系型数据库 |
| **MySQL** | `mysql:8.0` | `mysql8` | `3306` | 关系型数据库，含自定义配置 |
| **Redis** | `redis:7` | `redis7` | `6379` | 高性能缓存，已开启 AOF，限制 512MB |
| **MongoDB** | `mongo:7.0.32` | `mongo7` | `27017` | NoSQL 文档型数据库，强制认证 |
| **Nacos** | `nacos/nacos-server:v3.2.0` | `nacos` | `8848` / `8080` | 服务注册与配置中心（单机模式） |
| **Sentinel** | `bladex/sentinel-dashboard:latest` | `sentinel` | `8858` | 流量控制与熔断降级仪表盘 |
| **Elasticsearch** | `elasticsearch:7.17.0` | `elasticsearch` | `9200` / `9300` | 分布式搜索引擎（单节点） |
| **Kibana** | `kibana:7.17.0` | `kibana` | `5601` | ES 可视化分析平台 |
| **Kafka** | `apache/kafka:3.7.0` | `kafka` | `9092` | 分布式消息队列（KRaft 模式） |
| **RabbitMQ** | `rabbitmq:4-management` | `rabbitmq4` | `5672` / `15672` | 消息中间件（AMQP / Web 管理界面） |
| **Zookeeper** | `zookeeper:3.7.0` | `zookeeper` | `2181` | 分布式协调服务 |
| **RustFS** | `rustfs/rustfs:1.0.0-beta.12` | `rustfs` | `9000` / `9001` | S3 兼容对象存储（含 Web 控制台） |

## 📂 项目结构

```text
.
├── docker-compose.yml       # Docker 编排定义文件
├── mysql/
│   └── conf.d/              # MySQL 自定义配置文件 (my.cnf)
├── redis/
│   └── redis.conf           # Redis 自定义配置文件
├── mongo/                   # MongoDB 自定义配置（当前为空）
├── nacos/                   # Nacos 自定义配置（当前为空）
├── data/                    # 服务数据持久化目录 (已 gitignore)
└── .env                     # 本地环境变量（已 gitignore）
```

## 🛠 快速开始

### 1. 前置要求

- 已安装 [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- 已安装 [Docker Compose](https://docs.docker.com/compose/install/)

### 2. 按需启动

所有服务使用 `restart: "no"`。Docker 重启或容器异常退出后需手动启动。以下命令在本目录运行。

```bash
docker compose up -d postgres    # 只启动 PostgreSQL
docker compose ps postgres
docker compose stop postgres
```

首次初始化使用内置的 `postgres` 数据库，不额外创建业务库或同名的 `root` 库。已有数据目录会保留原有数据库和账号，重建容器不会重置凭据。

- 本机 JDBC 地址为 `jdbc:postgresql://127.0.0.1:5432/postgres`，同网络容器使用 `postgres:5432`。
- PostgreSQL 18 将数据保存在 `./data/postgres` 下，挂载到 `/var/lib/postgresql`。
- 其他服务也可按名称启动，如 `docker compose up -d redis`。不指定服务会启动所有服务，包括 PostgreSQL。

```bash
docker compose up -d  # 启动全部默认服务
```

### 3. 查看运行状态

```bash
docker compose ps -a
```

### 4. 停止并删除所有容器（包括 PostgreSQL）

```bash
docker compose down
```

### 5. 访问服务

| 服务 | 地址 | 凭据 |
| :--- | :--- | :--- |
| **PostgreSQL** | `127.0.0.1:5432` | 用户 `root`，密码 `12345678`（首次初始化） |
| **MySQL** | `localhost:3306` | 用户 `root`，密码 `12345678` |
| **Redis** | `localhost:6379` | 密码 `12345678` |
| **MongoDB** | `localhost:27017` | 用户 `root`，密码 `12345678` |
| **Nacos** | `http://localhost:8848/nacos` | - |
| **Sentinel** | `http://localhost:8858` | 用户 `sentinel`，密码 `sentinel` |
| **Elasticsearch** | `http://localhost:9200` | 已关闭安全认证 |
| **Kibana** | `http://localhost:5601` | - |
| **RabbitMQ** | `http://localhost:15672` | 用户 `admin`，密码 `12345678` |
| **Kafka** | `localhost:9092` | - |
| **Zookeeper** | `localhost:2181` | - |
| **RustFS** | `http://localhost:9001`（Console）/ `localhost:9000`（S3） | AccessKey `rustfsadmin`，SecretKey `12345678` |

## 📝 配置说明

- **MySQL**: [my.cnf](mysql/conf.d/my.cnf) 针对 Mac 开发环境优化（`lower_case_table_names=1`），字符集 utf8mb4，时区 `+8:00`，开启慢查询日志（阈值 2s），`skip-name-resolve` 跳过域名解析。
- **Redis**: [redis.conf](redis/redis.conf) 开启 AOF 持久化，限制最大内存 512MB，`allkeys-lru` 淘汰策略。`protected-mode no` 仅限本地开发，不适用于生产。
- **MongoDB**: 以 `--auth` 强制开启认证。
- **Nacos**: 单机模式（`MODE=standalone`），使用内嵌 derby 数据库。
- **Sentinel**: 基于社区镜像 `bladex/sentinel-dashboard`（Sentinel 1.8.6），流量控制与熔断规则通过 Nacos 持久化（`SENTINEL_GROUP`），默认账密 `sentinel/sentinel`。
- **Elasticsearch**: 单节点（`discovery.type=single-node`），JVM 堆内存 512MB，关闭 xpack 安全认证。
- **Kafka**: KRaft 模式（broker + controller 合并），无 Zookeeper 依赖。
- **RustFS**: S3 兼容对象存储，单存储区，数据持久化到 `data/rustfs`。容器以非 root 用户（UID/GID `10001:10001`）运行，启动时由 `rustfs-permission` 辅助服务自动修正数据目录所有权。`RUSTFS_UNSAFE_BYPASS_DISK_CHECK=true` 仅限本地开发。
- **持久化**: 所有服务数据映射到本地 `./data` 目录，容器重启或重建后数据不丢失。

## ⚠️ 注意

- 本项目仅供本机开发，部分服务使用固定开发密码，严禁用于生产环境。
