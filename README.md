# Middleware Infrastructure

这是一个基于 Docker Compose 构建的本地开发环境基础设施项目。它集成了常用的中间件服务，旨在为开发者提供一个快速、统一且易于管理的后端开发支撑环境。

## 🚀 包含的服务

该项目通过 [docker-compose.yml](file:///Users/hingfaattam/workspace/trae_workspace/middleware/docker-compose.yml) 编排了以下服务：

| 服务名称 | 镜像版本 | 外部端口 | 说明 |
| :--- | :--- | :--- | :--- |
| **MySQL** | `mysql:8.0` | `3306` | 关系型数据库，包含自定义配置和初始化脚本 |
| **Redis** | `redis:7` | `6379` | 高性能缓存/持久化数据库，已开启 AOF |
| **MongoDB** | `mongo:7.0.32` | `27017` | NoSQL 文档型数据库 |
| **Nacos** | `nacos/nacos-server:v3.2.0` | `8848` | 服务注册与配置中心（单机模式） |
| **Elasticsearch** | `elasticsearch:7.17.0` | `9200` | 分布式搜索引擎 |
| **Kibana** | `kibana:7.17.0` | `5601` | ES 可视化分析平台 |
| **Kafka** | `apache/kafka:3.7.0` | `9092` | 分布式消息队列 |
| **RabbitMQ** | `rabbitmq:4-management` | `5672` / `15672` | 消息中间件（AMQP / Web 管理界面） |
| **Zookeeper** | `zookeeper:3.7.0` | `2181` | 分布式协调服务 |

## 📂 项目结构

```text
.
├── mysql/
│   ├── conf.d/          # MySQL 自定义配置文件 (my.cnf)
│   └── init/            # MySQL 自动初始化脚本 (init.sql)
├── redis/
│   └── redis.conf       # Redis 自定义配置文件
├── data/                # 自动创建的服务数据持久化目录 (已忽略 git)
└── docker-compose.yml   # Docker 编排定义文件
```

## 🛠 快速开始

### 1. 前置要求
- 已安装 [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- 已安装 [Docker Compose](https://docs.docker.com/compose/install/)

### 2. 启动所有服务
在项目根目录下执行：
```bash
docker-compose up -d
```

### 3. 停止并删除容器
```bash
docker-compose down
```

### 4. 访问服务
- **MySQL**: `localhost:3306` (用户: `root`, 密码: `12345678`)
- **Redis**: `localhost:6379`
- **MongoDB**: `localhost:27017` (用户: `root`, 密码: `12345678`)
- **Nacos**: `http://localhost:8848/nacos`
- **Elasticsearch**: `http://localhost:9200`
- **Kibana**: `http://localhost:5601`
- **RabbitMQ**: `http://localhost:15672` (用户: `admin`, 密码: `12345678`)

## 📝 配置说明

- **MySQL**: 配置文件 [my.cnf](file:///Users/hingfaattam/Projects/Trae/middleware/mysql/conf.d/my.cnf) 已针对 Mac 开发环境进行了优化（如 `lower_case_table_names=1`）。
- **Redis**: 配置文件 [redis.conf](file:///Users/hingfaattam/Projects/Trae/middleware/redis/redis.conf) 开启了 AOF 持久化，并限制最大内存为 512MB。
- **持久化**: 所有服务的数据均映射到本地 `./data` 目录下，确保容器重启后数据不丢失。
