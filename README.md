# SigNoz Docker 部署包

自包含的 SigNoz Docker Compose 部署包。默认资源配置面向生产环境单机单实例、4 核 CPU / 8GiB 内存的专用主机，保留独立目录和端口参数化能力。

当前固定版本为 SigNoz `v0.155.0`、Collector `v0.166.0`、ClickHouse 和 Keeper `26.11.21.36`，核对日期为 2026-12-16。SigNoz 使用最新正式版，ClickHouse 和 Keeper 使用最新 stable 版。Collector 按正式版版本号选择 `v0.166.0`，发布时间更晚的 `v0.144.20` 是维护分支。该组合与 Foundry 默认版本不同，详见[兼容性验证报告](reports/latest-version-compatibility-2026-12-16.md)。

本配置用于全新部署。保留原有目录复制、实例 `.env`、`docker compose up -d`、SQLite 和多实例端口配置，协调服务改为 ClickHouse Keeper。无需安装 Foundry。

> 已有 ZooKeeper 实例不能直接套用本配置启动。Keeper 使用新的 `data/keeper/`，现有 ClickHouse 数据也不能直接搭配空 Keeper 使用。本次不包含旧数据转换或原地升级流程，也不会清除旧数据。

## 目录结构

```
signoz-docker/
├── docker-compose.yaml                     # Docker Compose 主文件（参数化）
├── otel-collector-config.yaml              # OpenTelemetry Collector 配置
├── .env.instance-a                         # 实例 A 示例配置
├── .env.instance-b                         # 实例 B 示例配置
├── common/                                 # 共享配置文件
│   ├── keeper/
│   │   └── keeper.yaml                     # ClickHouse Keeper 配置
│   ├── clickhouse/
│   │   ├── config.xml                      # ClickHouse 主配置
│   │   ├── users.xml                       # ClickHouse 用户和单查询资源配置
│   │   ├── resources.xml                   # 4C8G 单实例服务器资源配置
│   │   ├── system-logs.xml                 # ClickHouse 系统日志保留配置
│   │   ├── custom-function.xml             # ClickHouse 自定义函数
│   │   ├── cluster.xml                     # ClickHouse 集群配置
│   │   └── user_scripts/                   # ClickHouse UDF 脚本目录
│   └── signoz/
│       └── otel-collector-opamp-config.yaml
├── data/                                   # 运行时自动创建
│   ├── clickhouse/                         # ClickHouse 时序数据
│   ├── signoz/                             # SigNoz 元数据（SQLite）
│   └── keeper/                             # ClickHouse Keeper 状态数据
└── README.md
```

## 前置条件

- Docker Engine >= 20.10
- Docker Compose V2 (`docker compose` 命令)
- 服务器可访问 GitHub（`init-clickhouse` 启动时需从 GitHub Releases 下载二进制文件）
- 本部署包默认按单实例 4 核 CPU / 8GiB 内存分配资源，使用本地 SSD 或具备足够 IOPS 的云盘
- 主机不同时部署业务应用或其他数据库，实际承载能力需按写入量、指标基数和查询负载验证

## 服务组成

| 服务 | 镜像 | 说明 |
|------|------|------|
| init-clickhouse | `clickhouse/clickhouse-server:${CLICKHOUSE_TAG}` | 初始化脚本（一次性） |
| keeper | `clickhouse/clickhouse-keeper:${KEEPER_TAG}` | ClickHouse 协调服务 |
| clickhouse | `clickhouse/clickhouse-server:${CLICKHOUSE_TAG}` | 时序数据库 |
| signoz | `signoz/signoz:${VERSION}` | SigNoz 主服务（Web UI + API） |
| otel-collector | `signoz/signoz-otel-collector:${OTELCOL_TAG}` | OpenTelemetry 数据收集器 |
| signoz-telemetrystore-migrator | `signoz/signoz-otel-collector:${OTELCOL_TAG}` | 数据库迁移工具（一次性） |

所有镜像版本均通过 `.env` 配置，未设置时使用 compose 文件中的默认值。

## 暴露端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8080 | HTTP | SigNoz Web UI |
| 4317 | gRPC | OTLP gRPC Receiver（接收 Traces/Metrics/Logs，需 Bearer Token） |

## 快速开始

```bash
# 1. 将整个目录复制到服务器
scp -r signoz-docker/ user@server:/opt/signoz-docker/

# 2. 为每个实例创建独立目录，配置 .env
cp -r /opt/signoz-docker /opt/instance-a
cp /opt/instance-a/.env.instance-a /opt/instance-a/.env

# 3. 在 .env 中分别设置随机 JWT_SECRET 和 OTLP_AUTH_TOKEN，然后启动
# 每个密钥独立生成，可使用 openssl rand -hex 32
cd /opt/instance-a && docker compose up -d

# 4. 访问 Web UI 并创建首个账号和组织
# http://<server-ip>:8080
```

首次启动后需在 Web UI 创建首个账号和组织，Collector 才会通过 OpAMP 启用数据接收管线。仅看到容器已启动或 SigNoz 健康检查通过，不代表 OTLP 已经可以接收数据。完成初始化后等待 Collector 配置生效，再开始上报。

## 环境变量说明

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `COMPOSE_PROJECT_NAME` | Docker Compose 项目名 | `signoz` |
| `INSTANCE` | 实例标识，用于容器名/卷名/网络名前缀 | - |
| `SIGNOZ_PORT` | SigNoz Web UI 端口 | `8080` |
| `OTLP_GRPC_PORT` | OTLP gRPC 接收端口 | `4317` |
| `OTLP_AUTH_TOKEN` | OTLP gRPC 上报认证密钥，必须独立于 JWT_SECRET，客户端使用同一值 | 无，缺失或为空时拒绝启动 |
| `JWT_SECRET` | JWT 签名密钥，必须在 `.env` 中设置并使用随机强密钥 | 无，缺失时拒绝启动 |
| `VERSION` | SigNoz 镜像版本 | `v0.155.0` |
| `OTELCOL_TAG` | OTel Collector 镜像版本 | `v0.166.0` |
| `CLICKHOUSE_TAG` | ClickHouse 镜像版本（与 Keeper 配套，更新前验证兼容性） | `26.11.21.36` |
| `KEEPER_TAG` | ClickHouse Keeper 镜像版本（与 ClickHouse 配套） | `26.11.21.36` |

## 4C8G 单实例资源配置

默认配置直接随 `docker compose up -d` 生效，无需额外的 Compose 文件或启动参数。生产主机只运行一套实例。下面的内存为容器硬上限，实际使用量随负载变化。

| 服务 | 容器内存上限 | 进程内部控制 |
|------|--------------|--------------|
| ClickHouse | 4GiB | 服务内存跟踪阈值 3GiB，给未跟踪分配和容器其他开销留出空间 |
| Collector | 1280MiB | `GOMEMLIMIT=800MiB`，内存保护软阈值 800MiB、硬阈值 1000MiB |
| SigNoz | 1GiB | `GOMEMLIMIT=768MiB` |
| Keeper | 384MiB | 容器限制 |
| 常驻服务合计 | 6784MiB，约 6.63GiB | 8GiB 主机剩余约 1.38GiB，供系统、Docker 和文件缓存使用 |

一次性初始化容器限制为 256MiB，迁移容器限制为 1GiB。初始化完成后 ClickHouse 才启动，迁移完成后 SigNoz 和 Collector 才启动，因此这些容器不会全部在启动高峰同时运行。已退出容器保留在 Compose 中不会继续占用运行内存。

`GOMEMLIMIT` 是 Go 运行时软目标。ClickHouse 服务阈值、后台合并阈值和 Collector 内存保护也不能保证进程 RSS 始终低于对应数值，最终由容器内存上限兜底。容器的 `memswap_limit` 与 `mem_limit` 相等，在支持相应 cgroup 控制的主机上禁止这些容器使用交换空间，超限仍可能被 OOM 终止。

### ClickHouse 查询和后台任务

`common/clickhouse/resources.xml` 覆盖主配置中的上游默认值。`common/clickhouse/users.xml` 控制默认用户的查询资源。

- 默认单查询内存预算为 1GiB。同一用户的查询及写入设置 2GiB 的合计内存跟踪阈值，服务设置 3GiB 的跟踪阈值。部分 SigNoz Trace SQL 会显式设置 `max_memory_usage=10000000000` 并覆盖单查询默认值，因此 1GiB 不能视为所有查询的严格上限。用户及服务的总预算仍参与内存控制，最终还有 4GiB 容器限制。
- 默认单查询执行线程数为 2，写入线程数为 1。SigNoz 的当前及旧版 Metrics Explorer 路径均通过环境变量将查询线程数从 8 调整为 2。查询显式指定设置时仍可能覆盖 profile 默认值，这些设置也不限制整个 ClickHouse 进程的线程总数。
- 服务最多 8 个并发 SELECT，总查询上限为 32，为仪表盘并发、Distributed 内部查询、写入和管理请求留出空间。达到限制时请求可能被拒绝，不能将其理解为自动排队。
- 聚合、排序达到各自 256MiB 阈值后，可采用外部处理并使用数据盘临时空间。JOIN、某些聚合函数和其他操作仍可能达到内存上限而报错。
- mark cache 限制为 256MiB，未压缩块缓存为 64MiB，表达式编译缓存为 16MiB。这些缓存按需使用。
- 合并及 mutation 使用 4 个后台工作线程。`background_merges_mutations_concurrency_ratio=8` 允许调度最多 32 个任务，满足建表时默认空闲任务阈值 20 的校验，不会创建 32 个工作线程。后台合并和 mutation 的内存软阈值为 768MiB，运行中的任务仍可能超过该值。

磁盘必须为外部聚合、排序、后台合并和保留期清理留出空间。缩小缓存和后台并发可能增加磁盘访问、查询延迟或合并积压，部署后需要观察。

CPU 使用相对权重分配，ClickHouse、Collector、SigNoz、Keeper 的 `cpu_shares` 分别为 2048、1024、512、256。它们在 CPU 竞争时发挥作用，无竞争时服务可利用空闲 CPU。SigNoz 和 Collector 的 Go 并行执行上限为 2，ClickHouse 默认查询线程数不限制整个进程只能使用 2 核。

### ClickHouse 系统日志保留

`common/clickhouse/system-logs.xml` 通过 `config.d` 覆盖主配置，为已启用的 ClickHouse 系统日志设置 TTL。

| 系统日志表 | 保留时间 |
| --- | --- |
| `query_log`、`trace_log`、`query_thread_log`、`query_views_log` | 7 天 |
| `part_log`、`metric_log`、`asynchronous_metric_log` | 7 天 |
| `opentelemetry_span_log`、`processors_profile_log` | 7 天 |
| `crash_log` | 30 天 |

TTL 使用日期字段计算，按日历日过期，后台合并异步清理，无法保证到期立即释放空间，也不是磁盘容量硬上限。`opentelemetry_span_log` 的 TTL 写在自定义 engine 表达式中。业务 Logs、Traces、Metrics 的保留期继续由 SigNoz 单独管理。本次保持系统指标采集频率、日志级别、文件日志轮转及查询 profiling 设置不变。

更新现有部署时，重新创建 ClickHouse 容器以加载新增挂载，再检查实际表结构。已有表及升级后留下的 `query_log_0` 等历史表需要单独核实，不能仅凭配置文件认定已有数据已受 TTL 管理。对历史数据执行 TTL 修改或清理前，确认备份与保留要求。本配置不包含历史数据清理脚本。

```bash
# 仅针对现有实例更新 ClickHouse 容器，会造成短暂数据库不可用
docker compose up -d --no-deps --force-recreate clickhouse

# 检查当前及历史系统日志表的建表语句和 TTL
docker compose exec clickhouse clickhouse-client --query \
  "SELECT name, create_table_query FROM system.tables WHERE database = 'system' AND position(name, '_log') > 0 ORDER BY name FORMAT Vertical"
```

### Collector 内存保护

所有数据管线将 `memory_limiter` 放在首位，每秒检查内存。超过软阈值后会拒绝部分数据并返回可重试错误，超过硬阈值还会触发垃圾回收。应用端应确认 OpenTelemetry SDK 或上游 Collector 已配置重试，持续超载、重试耗尽或进程 OOM 仍可能丢失数据。

普通 batch 调整为 5000 条、最大 6000 条，保持原有 10 秒超时。meter batch 调整为 5000 条、最大 6000 条，保持 1 秒超时。批次大小按条数计算，大日志和带有大量属性的 span 仍可能造成内存尖峰。批次缩小可能增加 ClickHouse 的写入次数及 parts 数量，需要结合实际负载观察。

原有 APM 维度、`dimensions_cache_size=100000` 和直方图行为保持不变，没有新增采样或数据过滤。高基数维度和元数据缓存仍可能使 Collector 达到内存保护阈值，不能仅靠限制容器内存解决持续增长的负载。

### 生产使用和验收

- 优先让常用仪表盘查询最近 15 分钟至 1 小时，避免多个长时间范围的大查询同时刷新。
- 可将 Logs、Traces 保留期从 7 天起步，Metrics 从 15 天起步，再按查询需求和磁盘容量调整。本次配置未修改保留期，也未删除数据。缩短保留期会清理超期历史数据，执行前确认业务需求和备份。
- 在代表性的高峰写入与仪表盘查询同时发生时观察至少一个完整业务高峰。CPU 持续饱和、磁盘等待升高、查询频繁触发内存限制、Collector 拒收或合并积压持续增长，都表示需要降低负载或扩容。
- 可用 `docker compose stats --no-stream` 查看组件占用，用 `docker compose ps -a` 和日志检查 OOM、重启、`MEMORY_LIMIT_EXCEEDED`、`TOO_MANY_SIMULTANEOUS_QUERIES` 及 Collector 拒收错误。仅有空闲内存快照不能证明容量足够。

```bash
# 查看各服务的容器资源占用
docker compose stats --no-stream

# 查看数据库后台合并及 active parts
docker compose exec clickhouse clickhouse-client --query \
  "SELECT database, table, elapsed, memory_usage FROM system.merges"
docker compose exec clickhouse clickhouse-client --query \
  "SELECT database, table, count() AS active_parts FROM system.parts WHERE active AND database != 'system' GROUP BY database, table ORDER BY active_parts DESC LIMIT 20"
```

这是一套面向 4C8G 的初始预算，尚无生产负载测试结果，不能据此承诺特定吞吐量或所有查询都流畅。配置依据见 [ClickHouse 后台线程池](https://clickhouse.com/docs/operations/server-configuration-parameters/settings#background_pool_size)、[ClickHouse 外部聚合](https://clickhouse.com/docs/operations/settings/settings#max_bytes_before_external_group_by) 和 [Collector 内存保护](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/memorylimiterprocessor/README.md)。

## 多实例部署

以下能力保留用于开发、测试或独立主机部署。4C8G 生产主机只运行一份实例，不适用同机多份部署。

每个实例使用独立目录，拥有独立的容器、网络、数据和端口，互不干扰。

```bash
# 实例 A
cp -r /opt/signoz-docker /opt/instance-a
cp /opt/instance-a/.env.instance-a /opt/instance-a/.env
cd /opt/instance-a && docker compose up -d

# 实例 B
cp -r /opt/signoz-docker /opt/instance-b
cp /opt/instance-b/.env.instance-b /opt/instance-b/.env
cd /opt/instance-b && docker compose up -d
```

启动后：

- 实例 A: `http://<server-ip>:8080`
- 实例 B: `http://<server-ip>:8081`

### 自定义新实例

创建 `.env` 文件，确保端口和 `INSTANCE` 名称不与已有实例冲突：

```bash
COMPOSE_PROJECT_NAME=signoz-c
INSTANCE=signoz-c
SIGNOZ_PORT=8082
OTLP_GRPC_PORT=4337
OTLP_AUTH_TOKEN=<填写独立生成的随机上报密钥>
JWT_SECRET=<填写随机强密钥>
VERSION=v0.155.0
OTELCOL_TAG=v0.166.0
CLICKHOUSE_TAG=26.11.21.36
KEEPER_TAG=26.11.21.36
```

## 常用运维命令

```bash
# 查看服务状态
docker compose ps

# 查看日志
docker compose logs -f signoz
docker compose logs -f otel-collector

# 停止服务
docker compose down

# 停止并清除所有数据（会丢失所有数据！）
docker compose down && rm -rf data/

# 后续版本更新需先核对上游兼容性和数据升级要求，再修改 .env 版本变量
docker compose pull && docker compose up -d
```

## 向 SigNoz 发送数据

OTLP 仅启用 gRPC，HTTP receiver 和 4318 端口映射均已移除。Traces、Metrics 和 Logs 共用 gRPC 入口，每次上报均校验 Bearer Token。

### 服务端认证密钥

在部署实例的 `.env` 中设置 `OTLP_AUTH_TOKEN`。两份 `.env.instance-*` 示例故意留空，部署前使用 `openssl rand -hex 32` 生成并填入独立密钥，避免复用 `JWT_SECRET`。Compose 在变量缺失或为空时拒绝运行，不提供默认密钥。真实密钥及包含真实密钥的 `.env` 文件不得提交到 Git。

### 应用端配置

以下为支持 OpenTelemetry 标准环境变量的 SDK 配置。将地址替换为内网地址，将密钥替换为服务端相同的 `OTLP_AUTH_TOKEN`，并通过应用的密钥管理或部署环境注入。

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://<collector-private-ip>:4317
export OTEL_EXPORTER_OTLP_INSECURE=true
# OTLP_AUTH_TOKEN must already be injected into the application's environment.
# Percent-encode the space between Bearer and the token for SDK header parsing.
export OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer%20${OTLP_AUTH_TOKEN:?Set OTLP_AUTH_TOKEN}"
```

若 SDK 使用代码配置 gRPC metadata，直接设置 `authorization` 为 `Bearer <真实密钥>`，此时空格保持原样。若已设置 `OTEL_EXPORTER_OTLP_TRACES_*`、`OTEL_EXPORTER_OTLP_METRICS_*`、`OTEL_EXPORTER_OTLP_LOGS_*` 或代码中的单信号端点、协议、headers 配置，需同步检查，避免覆盖公共配置。不同 SDK 对环境变量的支持存在差异，接入时应确认三类信号均上报成功。

### 内网访问与更新

当前按可信内网部署，gRPC 未启用 TLS，Token 和遥测数据在网络上传输时未加密。端口映射默认仍监听所有宿主机接口，应通过云安全组或适用于 Docker 端口发布的防火墙规则限制 4317 仅供业务内网访问，实例 B 对应 4327。跨公网或不可信网络接入前必须增加 TLS 或使用受保护隧道。

启用认证前先准备客户端的 Token 配置，安排客户端与 Collector 的同步切换。未携带 Token 或 Token 错误的上报都会被拒绝，升级及轮换密钥时可能短暂中断上报，需确认客户端重试及队列配置。

```bash
# Run from the deployed instance directory after setting .env and client credentials.
# Recreating the collector briefly interrupts ingestion.
docker compose up -d --no-deps --force-recreate otel-collector
```

本配置使用单个共享 Token。轮换时更新服务端 `.env`、客户端密钥，并重新创建 Collector 容器。认证方式参考 [Bearer Token 扩展文档](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/bearertokenauthextension/README.md)。

## 项目对接兼容性

### 应用遥测上报

OTLP gRPC 的数据协议及容器内端口 4317 保持不变。宿主机端口继续由实例 `.env` 控制，实例 A 使用 4317，实例 B 使用 4327。

- gRPC 接收 Traces、Metrics 和 Logs，三类信号均要求 Bearer Token。
- OTLP HTTP 已关闭，原先使用 4318/4328 或 `/v1/traces`、`/v1/metrics`、`/v1/logs` 的客户端必须改用 gRPC。
- 原有 gRPC 客户端需要新增认证 metadata 或 headers 配置，缺少 Token 时上报会被拒绝。支持对应环境变量的 SDK 可通过部署配置完成调整。
- Web UI 端口、管理和查询 REST API 的访问方式、反向代理入口及 OpAMP 内部地址不受本次 OTLP 修改影响。

### 管理和查询 REST API

从 v0.128.0 到 v0.155.0 有破坏性变化。直接调用 SigNoz REST API 的脚本或项目需要按当前 API 文档调整。

| 原接口 | 当前接口或处理方式 |
|--------|--------------------|
| `/api/v1/dashboards` 及其 CRUD 子路由 | `/api/v2/dashboards`，同时调整为 Dashboard V2 的 Perses 兼容结构 |
| `/api/v1/public/dashboards/{id}` | `/api/v2/public/dashboards/{id}`，组件查询路径也改为 panels/key |
| `GET /api/v2/metrics/dashboards` | `GET /api/v3/metrics/dashboards` |
| `GET /api/v1/rules`、`GET /api/v2/rules` | `GET /api/v3/rules` |
| `/api/v1/rules/{id}` 及规则创建接口 | 对应 `/api/v2/rules` 路由，创建、替换和测试请求使用 `schemaVersion: v2alpha1` 及新版字段 |
| `POST /api/v1/testRule` | `POST /api/v2/rules/test` |
| `/api/v1/explorer/views` | `/api/v2/saved_views`，按新版请求和响应结构调整 |

v0.143.0 起默认登录会话改为 opaque tokens。本部署显式设置 `SIGNOZ_TOKENIZER_PROVIDER=jwt` 并继续使用 `.env` 的 `JWT_SECRET`，保留原有 JWT 方式。全新部署仍需重新创建账号和 API Key。

新版 Collector 补充 AI span 映射、LLM 费用计算和日志规范化处理器。AI 框架原有消息属性可能被映射到标准 `gen_ai.*` 属性，依赖旧属性名的查询需要核对。保留原有 APM 维度和 Prometheus 自采集，也保留历史数据接收行为。批大小与内存保护按上文 4C8G 资源配置调整，未启用上游默认的 15 天过期数据过滤器。

v0.149.0 起日志 body 采用双写，新部署容量规划应给 Collector CPU/内存和 ClickHouse CPU/磁盘留出余量。

官方依据见 [v0.155.0 发布](https://github.com/SigNoz/signoz/releases/tag/v0.155.0)、[Collector v0.166.0 发布](https://github.com/SigNoz/signoz-otel-collector/releases/tag/v0.166.0)、[Foundry Compose 示例](https://github.com/SigNoz/foundry/blob/main/docs/examples/docker/compose/pours/deployment/compose.yaml)、[v0.143.0 变更](https://signoz.io/docs/operate/migration/upgrade-0-143/)、[v0.150.0 告警 API 变更](https://signoz.io/docs/operate/migration/upgrade-0-150/) 和 [v0.152.0 发布](https://github.com/SigNoz/signoz/releases/tag/v0.152.0)。

活动查询跟踪目录显式设置在 `/var/lib/signoz/active-queries`，随 SigNoz 数据挂载持久化，避免默认空路径导致初始化报错。

## 数据持久化

数据通过 bind mount 存储在当前目录下的 `data/` 子目录中（首次启动时自动创建）：

| 宿主机路径 | 容器路径 | 用途 |
|------------|----------|------|
| `./data/clickhouse/` | `/var/lib/clickhouse/` | ClickHouse 时序数据 |
| `./data/signoz/` | `/var/lib/signoz/` | SigNoz 元数据（用户、仪表盘、告警等） |
| `./data/keeper/` | `/var/lib/clickhouse-keeper` | ClickHouse Keeper 状态数据 |

复制 `data/` 备份前应先停止该实例，确保 SQLite、ClickHouse 和 Keeper 数据保持一致，复制完成后再启动。在线备份需使用各组件支持的一致性备份方式。多实例场景下每个实例目录都有自己独立的 `data/`，互不干扰。

> **注意**: 停止并删除数据请使用 `rm -rf data/`，不再需要 `docker compose down -v`。
