# KB-01：本地 AI Agent 平台从 0 到 1 建设与渐进式学习手册

> 版本：2.0（学习与实战增强版）\
> 更新日期：2026-12-23\
> 文档关系：[`README.md`](README.md) 提供知识库导航；[`KB-03`](kb_03_ai_agent_agent.md) 是总体架构蓝图；[`KB-04`](kb_04_project_analysis.md) 是项目现状与实施路线。
> 适用对象：个人学习起步、未来扩展至 10 人以上团队\
> 目标环境：开发阶段支持 macOS / Linux 单机渐进演进；生产环境 Ubuntu 24.04 LTS、Docker Compose、MySQL 8.0\
> 核心原则：业务数据和 Agent 服务本地运行；文本、图片、视频模型通过第三方 API 调用；模型不直接持有数据库凭证；由浅入深、渐进式交付。

------------------------------------------------------------------------

## 0. 文档说明、AI 基础前置与项目边界

### 0.1 建设目标

建设一套私有化部署的 AI Agent 平台，主要能力：

1.  连接现有 MySQL 8.0 数据库。
2.  理解多张关联业务表、字段含义、主外键、低基数枚举值与业务指标口径。
3.  对大规模数据进行跨表查询、统计、趋势分析和报表生成。
4.  将 MySQL 数据以约 5～15 分钟的目标延迟同步到 ClickHouse，承担分析查询。
5.  通过 Web 页面提供多用户使用与流式（SSE）交互能力。
6.  生成 Excel、CSV、PDF 和图表。
7.  图片和视频生成通过第三方 API 异步完成。
8.  提供权限控制、审计、成本统计、监控、备份和恢复能力。

### 0.2 学习前置：必须掌握的 AI 工程核心概念

在直接搭建基础设施前，需先理解支撑本平台的四个底层 AI 范式：

1.  **概率模型与确定性代码边界**：大模型本质是预测下一个 Token 的概率系统，无法 100% 保证规则遵守。因此，**语义理解与规划交给模型，权限控制、SQL 语法校验与执行限制必须由确定性代码（AST 解析器、数据库只读账号）兜底**。
2.  **结构化输出（Structured Outputs）**：通过 Pydantic / JSON Schema 约束模型推理采样过程，强制模型输出合法 JSON（如查询计划 `QueryPlan`），避免下游程序解析崩溃。
3.  **RAG 与混合检索（Hybrid Search）**：单纯把所有建表语句塞进 Prompt 会导致上下文超限和注意力分散（Lost in the Middle）。必须结合**稠密向量（语义同义词匹配）**与**稀疏向量/BM25（精确表名字段名匹配）**，并通过元数据过滤实现权限隔离。
4.  **状态机工作流（LangGraph）**：传统链式调用（Chain）无法处理“SQL 校验失败 → 带着报错自我修正 → 重新校验”的循环逻辑。LangGraph 将业务拆解为有向图状态机，支持循环重试与人工审批断点（Human-in-the-loop）。

### 0.3 已知业务约束

  项目           规划值
  -------------- -------------------------------------------
  源数据库       MySQL 8.0
  数据规模       单表可能超过 1,000 万行
  总数据规模     约 500 GB～2 TB
  同步目标延迟   5～15 分钟
  使用人数       初期个人学习/试用，后续 10 人以上
  模型推理       第三方 API
  本地系统       Ubuntu Linux（开发期兼容 macOS）
  预算方向       早期约人民币 1 万～2 万元，按实际报价调整

这些数值是容量规划输入，不代表所有业务表都必须复制到分析库。应先做数据盘点和负载测试。

### 0.4 明确不做的事情

初期不部署本地大模型，不安装 Ollama、vLLM 或本地 GPU 推理服务；不以 Kubernetes、Kafka、Debezium、Airflow 作为第一阶段前置条件。未来出现明确的吞吐、可靠性或团队运维需求时再升级。

### 0.5 总体架构

``` text
用户浏览器
    |
 HTTPS / Nginx 或 Caddy
    |
 React / Next.js 前端 (支持 SSE 流式展示思考过程与图表)
    |
 FastAPI 应用层 ---- 用户认证 / RBAC / 审计 / SSE 流式网关
    |
 LangGraph Master Agent (带 PostgreSQL Checkpointer 状态持久化)
    |---------------- Knowledge Agent ---- 混合检索(Qdrant) / 语义层 / 枚举值索引
    |---------------- Data Agent ---------- QueryPlan / SQL 生成 / sqlglot AST 网关
    |                                      |
    |                                  ClickHouse (宽表/字典优化)
    |                                      ^
    |                                      |
    |                               增量同步 Worker / SeaTunnel
    |                                      ^
    |                                      |
    |                                  MySQL 8.0
    |
    |---------------- Report Agent ------- Excel / PDF / 图表
    |
    |---------------- Media Agent -------- Redis 队列
                                           |
                                      Media Worker
                                           |
                                      第三方图片/视频 API

模型请求统一经 LiteLLM 或自建模型适配层路由到第三方模型供应商。
PostgreSQL：应用数据、任务状态、Agent checkpoint
Redis：缓存、队列、短期状态
对象存储/本地文件：报表、图片、视频产物
监控：Prometheus、Grafana、Loki、Langfuse（追踪 LLM 调用链与 Token 成本）
```

### 0.6 关键设计原则

-   **模型不直连数据库**：模型生成的 SQL 必须经服务端 AST 校验和执行。
-   **只读优先**：Agent 初期只允许执行 SELECT；禁止写操作。
-   **最小必要数据**：发送给模型的内容限于必要的 Schema、业务口径、脱敏样例和聚合结果。
-   **分析与交易隔离**：复杂分析优先查询 ClickHouse，避免拖慢线上 MySQL。
-   **权限服务端执行**：不能只靠 Prompt 告诉模型“不要查看某字段”。
-   **可审计**：记录用户、问题、模型、SQL、数据范围、执行耗时、行数和导出动作。
-   **可恢复**：备份必须经过恢复演练，不能只确认备份文件存在。

------------------------------------------------------------------------

## 1. 渐进式学习与四阶段部署路线（从开发机到生产）

为避免第一天就陷入复杂基础设施排查，建议按以下**四阶段渐进式演进**，兼顾 AI 原理学习与工程落地：

### 1.1 四阶段演进蓝图

| 阶段 | 名称 | 部署组件 | 核心学习与交付目标 |
| :--- | :--- | :--- | :--- |
| **阶段一** | **极简 AI 核心验证**（2~3天） | 本地 Python 环境 + SQLite/测试 MySQL + 第三方 API Key | 抛开 Docker 与同步队列，用 200 行代码跑通 `Pydantic 结构化输出` + `LangGraph 4节点状态机` + `sqlglot AST 拦截`。 |
| **阶段二** | **知识检索与模型网关**（3~4天） | Docker Compose 引入 `Qdrant` + `PostgreSQL` + `LiteLLM` | 实现混合检索（稠密+稀疏向量）与权限前置过滤；配置 LiteLLM 模型别名路由与 Checkpoint 持久化。 |
| **阶段三** | **分析隔离与可观测性**（3~5天） | Docker Compose 引入 `ClickHouse` + `Redis` + `Langfuse` | 搭建 ClickHouse 大宽表，配置轻量化增量同步（Python Worker 或 SeaTunnel），接入 Langfuse 观察 Token 耗时。 |
| **阶段四** | **全栈交互与生产闭环**（5~7天） | 完整 `FastAPI (SSE)` + `Next.js` + `Celery Worker` + `Nginx` | 打通前端流式状态展示、异步报表/媒体任务队列、Promptfoo 自动化评测集、备份恢复演练与压测。 |

### 1.2 第一阶段最小闭环验收目标

1.  用户登录（或模拟用户角色上下文）。
2.  系统读取 3～5 张核心表的 Schema、低基数枚举值（如地区、状态）和业务字典。
3.  用户提出自然语言问题。
4.  Agent 检索相关表、字段和指标定义。
5.  Agent 生成查询计划（QueryPlan）与只读 SQL。
6.  `sqlglot` AST 安全网关校验后在数据库执行。
7.  返回结果并附上口径说明与数据时间。

### 1.3 先收集的业务信息

-   MySQL 实例地址、版本、字符集、时区。
-   数据库、表、字段、主键、外键和索引清单。
-   每张表行数、数据量、增长速度。
-   低基数枚举字段（如 `status`、`region`、`channel`）的实际取值分布。
-   更新时间字段是否可靠，是否存在物理删除或软删除。
-   业务指标定义，例如“订单数”“有效客户”“净收入”的统一口径。
-   敏感字段分类：姓名、电话、地址、身份证号、账户信息等。
-   用户角色、可访问部门、表和字段范围。

不要将生产数据库密码、真实敏感数据或完整数据备份放进知识库文档。

------------------------------------------------------------------------

## 2. 服务器与硬件规划

### 2.1 本地不做模型推理时的资源重点

由于文本、图片和视频生成均使用第三方 API，本地机器主要运行数据库分析、同步、Agent、缓存、文件和监控服务。因此优先级是：

1.  内存容量和稳定性（ClickHouse 聚合、Qdrant 向量索引均高度依赖内存）。
2.  CPU 多核性能。
3.  NVMe SSD 的容量、耐久度和随机读写。
4.  备份介质和网络可靠性。
5.  GPU 不是必需项。

### 2.2 参考配置

  部件        建议方向                         说明
  ----------- -------------------------------- -------------------------------------
  CPU         AMD Ryzen 9 7900 或同级别        12 核级别可作为单机起点
  内存        128 GB DDR5                      ClickHouse 和缓存会受益于内存
  系统盘      2 TB NVMe                        Ubuntu、容器镜像、日志和应用
  数据盘      4 TB 或更大 NVMe                 ClickHouse、PostgreSQL、Qdrant 数据
  备份盘      独立 NAS / 外置盘 / 另一台机器   不与唯一数据副本共盘
  GPU         初期不购买                       API 推理不需要本地 GPU
  网络        有线千兆起步，条件允许升级       关注 MySQL 到分析机的稳定带宽
  电源/散热   可靠电源、机箱风道和 UPS         保障持续运行

硬盘容量必须按数据增长、ClickHouse 压缩、临时文件和备份策略重新计算。若 2 TB 是现有 MySQL 数据总量，不能简单按 2 TB 购买一块盘就认为足够。

### 2.3 磁盘规划

建议逻辑隔离：

``` text
/                 Ubuntu 系统
/var/lib/docker   容器层（可单独规划）
/srv/ai-agent     应用配置与代码
/data/clickhouse  ClickHouse 数据
/data/postgres    PostgreSQL 数据
/data/qdrant      Qdrant 数据
/data/files       报表和媒体产物
/backup           本机短期备份暂存（不是唯一备份）
```

生产数据、容器日志、临时文件和备份不要全部堆在根分区。数据库数据盘应监控容量、SMART 状态和 I/O 延迟。

### 2.4 采购注意事项

-   确认主板支持的内存容量、频率和 ECC 选项。
-   优先购买有保修渠道的 NVMe，查看 TBW 和持续写入表现。
-   重要业务建议配 UPS，并配置自动安全关机。
-   机箱应保证多块 NVMe 和 CPU 长时间负载时散热。

------------------------------------------------------------------------

## 3. Ubuntu 24.04 LTS 基础环境

### 3.1 安装后检查

``` bash
lsb_release -a
uname -a
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
df -hT
ip addr
timedatectl
```

确认系统版本、CPU、内存、磁盘挂载、网络和时区正确。

### 3.2 更新系统与常用工具

``` bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y \
  ca-certificates curl gnupg git jq unzip \
  htop iotop nvme-cli smartmontools \
  ufw fail2ban chrony
sudo reboot
```

重启后检查：

``` bash
systemctl status chrony
timedatectl
```

### 3.3 创建运维用户

``` bash
sudo adduser deploy
sudo usermod -aG sudo deploy
```

使用 SSH 公钥登录。确认新用户可以登录后，再考虑关闭密码登录。修改 SSH 配置前保留当前会话，避免配置错误导致无法连接。

### 3.4 防火墙基线

先确认 SSH 实际端口，再启用防火墙：

``` bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

数据库、Redis、Qdrant、ClickHouse、Prometheus 等端口不应直接暴露公网。若使用云服务器，还要同步配置云厂商安全组。

### 3.5 时间同步

``` bash
timedatectl
chronyc tracking
```

所有节点尽量使用统一时区策略，数据库内部时间推荐统一使用 UTC，界面展示再转换为用户时区。

------------------------------------------------------------------------

## 4. Docker 与项目目录

### 4.1 安装 Docker Engine

遵循 Docker 官方 Ubuntu 安装文档，使用官方 apt 仓库安装 Docker Engine 和 Compose Plugin。

安装后验证：

``` bash
docker --version
docker compose version
sudo docker run --rm hello-world
```

将部署用户加入 docker 组：

``` bash
sudo usermod -aG docker deploy
```

### 4.2 项目目录

``` bash
sudo mkdir -p /srv/ai-agent/{infra,backend,frontend,workers,docs,secrets}
sudo mkdir -p /data/{clickhouse,postgres,qdrant,redis,files}
sudo mkdir -p /backup
sudo chown -R deploy:deploy /srv/ai-agent
```

建议 Git 管理应用代码和非敏感配置；密码、API Key 和证书私钥不得提交到 Git。

### 4.3 Docker Compose 约定

-   固定经过测试的镜像版本，生产环境避免使用 `latest`。
-   配置健康检查、重启策略、资源限制和日志轮转。
-   使用 Docker secrets 或权限受限的环境文件保存密钥。
-   容器之间使用内部网络通信，只将反向代理的 80/443 暴露到公网。
-   数据服务使用持久化卷。

### 4.4 网络分层

建议创建逻辑网络：

-   `frontend_net`：反向代理和前端。
-   `agent_net`：FastAPI、LangGraph、LiteLLM。
-   `data_net`：PostgreSQL、Redis、ClickHouse、Qdrant。
-   `monitor_net`：监控服务。

按调用关系最小化网络连通性。

------------------------------------------------------------------------

## 5. 系统服务与职责

  服务                 主要职责                           部署阶段
  -------------------- ---------------------------------- --------------
  Nginx / Caddy        HTTPS、反向代理                    阶段四
  React / Next.js      Web UI（支持 SSE 流式交互）        阶段四
  FastAPI              登录、API、任务入口、SSE 推送      阶段四
  LangGraph            Agent 工作流与状态编排             阶段一
  LiteLLM              第三方模型统一网关                 阶段二
  MySQL 8.0            现有业务源库                       已有
  ClickHouse           分析查询（宽表/字典优化）          阶段三
  PostgreSQL           应用状态、用户、任务、checkpoint   阶段二
  Redis                缓存和队列 broker                  阶段三
  Qdrant               Schema、业务文档、枚举值混合检索   阶段二
  Celery / ARQ Worker  异步报表/媒体/后台任务             阶段四
  Langfuse             LLM/Agent tracing 与成本追踪       阶段三
  Prometheus/Grafana   系统与数据库指标监控               阶段四
  Loki                 结构化日志聚合                     阶段四

### 5.1 端口规划

  服务                   容器端口 对公网
  ------------------- ----------- ----------
  Nginx/Caddy             80、443 仅此入口
  Frontend                   3000 否
  FastAPI                    8000 否
  LiteLLM                    4000 否
  Langfuse                   3002 管理网络
  MySQL                      3306 否
  ClickHouse HTTP            8123 否
  ClickHouse Native          9000 否
  Qdrant HTTP/gRPC      6333/6334 否
  PostgreSQL                 5432 否
  Redis                      6379 否
  Prometheus                 9090 管理网络
  Grafana                    3001 管理网络
  Loki                       3100 否

------------------------------------------------------------------------

## 6. MySQL 8.0 接入与数据体检

### 6.1 连接方式

优先使用专用只读账号连接生产 MySQL。不要使用 root 账号，也不要把数据库密码交给模型。

``` sql
CREATE USER 'ai_reader'@'10.0.0.%' IDENTIFIED BY 'REPLACE_WITH_STRONG_SECRET';
GRANT SELECT, SHOW VIEW ON business_db.* TO 'ai_reader'@'10.0.0.%';
FLUSH PRIVILEGES;
```

### 6.2 基础体检 SQL

``` sql
SELECT VERSION();

SELECT
  TABLE_SCHEMA,
  TABLE_NAME,
  ENGINE,
  TABLE_ROWS,
  DATA_LENGTH,
  INDEX_LENGTH,
  UPDATE_TIME
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'business_db'
ORDER BY DATA_LENGTH DESC;

SELECT
  TABLE_NAME,
  COLUMN_NAME,
  COLUMN_TYPE,
  IS_NULLABLE,
  COLUMN_KEY,
  EXTRA,
  COLUMN_COMMENT
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'business_db'
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

### 6.3 低基数枚举值采样（关键补充）

为防止大模型在生成 `WHERE` 条件时猜错状态码或区域名称（例如将“华东”写成 `'华东'` 而非 `'EAST_CN'`），需在数据盘点阶段扫描低基数字段（如 `COUNT(DISTINCT col) < 100`）的实际取值：

``` sql
SELECT sales_region, COUNT(*) AS cnt
FROM business_db.orders
GROUP BY sales_region
LIMIT 100;
```

将采样结果整理为枚举字典存入知识库。

### 6.4 表关系盘点

``` sql
SELECT
  TABLE_NAME,
  COLUMN_NAME,
  CONSTRAINT_NAME,
  REFERENCED_TABLE_NAME,
  REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'business_db'
  AND REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY TABLE_NAME, CONSTRAINT_NAME;
```

如果数据库没有声明外键，需要结合应用代码、字段命名和业务人员确认关系，不能仅凭字段同名就断定关联。

------------------------------------------------------------------------

## 7. ClickHouse 分析库与反范式建模设计

### 7.1 为什么使用 ClickHouse 及建模陷阱规避

ClickHouse 擅长单表或宽表的列式高速扫描与聚合，但**多张千万级大表直接实时 `JOIN` 极易触发内存溢出（OOM）且性能急剧下降**。

### 7.2 建模核心原则（反范式大宽表 + 字典表）

1.  **优先构建大宽表（Denormalization）**：在同步入库阶段，将高频关联的维度字段（如客户等级、所属大区、商品一级类目）直接冗余拼装进事实表（如 `analytics.orders_wide`），大幅减少查询时的实时 `JOIN`。
2.  **小维表使用 ClickHouse Dictionary**：对于必须动态更新的小维表（如门店信息、汇率表），配置为 ClickHouse 内存字典，引导 SQL 生成 `dictGet()` 函数替代 `JOIN`。
3.  **去重语义设计**：`ReplacingMergeTree` 的去重仅在后台合并（Merge）时异步触发。若业务要求实时精确去重，应在查询层使用 `argMax(col, sync_version)` 按主键分组聚合，避免无条件使用开销极高的 `FINAL` 关键字。

### 7.3 示例宽表结构

``` sql
CREATE DATABASE IF NOT EXISTS analytics;

CREATE TABLE analytics.orders_wide
(
    id UInt64,
    customer_id UInt64,
    customer_tier LowCardinality(String),
    sales_region LowCardinality(String),
    order_status LowCardinality(String),
    paid_amount Decimal(18, 2),
    refunded_amount Decimal(18, 2),
    created_at DateTime64(3, 'UTC'),
    paid_at DateTime64(3, 'UTC'),
    updated_at DateTime64(3, 'UTC'),
    is_test UInt8,
    is_deleted UInt8,
    sync_version UInt64
)
ENGINE = ReplacingMergeTree(sync_version)
PARTITION BY toYYYYMM(created_at)
ORDER BY (sales_region, toDate(paid_at), customer_id, id);
```

### 7.4 分区与排序键

-   分区通常用于数据生命周期管理和粗粒度裁剪，按月（`toYYYYMM`）或按周分区即可，切勿按高基数字段分区。
-   `ORDER BY` 应把最常出现在 `WHERE` 条件中的低基数过滤字段（如 `sales_region`、日期）放在前面，最大化利用稀疏索引裁剪扫描量。

------------------------------------------------------------------------

## 8. MySQL 到 ClickHouse 的 5～15 分钟增量同步

### 8.1 同步选型建议

-   **学习与快速落地阶段**：优先使用成熟开源工具（如 **Apache SeaTunnel** 或 **DataX**）通过 Docker 容器运行配置化同步任务，内置断点续传与批次控制，避免重复造轮子。
-   **高度定制化阶段（如同步时需在内存中拼装宽表）**：编写独立的 Python Sync Worker。

### 8.2 推荐同步控制表

控制表保存在 PostgreSQL 中：

``` sql
CREATE TABLE sync_control (
    source_table TEXT PRIMARY KEY,
    last_success_time TIMESTAMPTZ,
    last_success_primary_key BIGINT,
    current_batch_id TEXT,
    last_sync_status TEXT NOT NULL DEFAULT 'never',
    last_error TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 8.3 更新时间 + 主键复合游标

对于具有可靠 `updated_at` 字段的表，使用 `(updated_at, id)` 复合游标，每次回看 1～2 分钟安全窗口以防长事务延迟提交导致漏数，依靠 ClickHouse `sync_version` 实现幂等覆盖：

``` sql
SELECT *
FROM orders
WHERE
  updated_at > :watermark_time
  OR (updated_at = :watermark_time AND id > :watermark_id)
ORDER BY updated_at, id
LIMIT :batch_size;
```

### 8.4 物理删除传播

只靠 `updated_at` 轮询无法发现物理删除，可选方案：
1.  源库推行软删除（`is_deleted = 1` 并更新 `updated_at`）。
2.  源库建立删除触发器将主键写入 `deleted_records_log` 表供同步轮询。
3.  业务要求强一致性时，引入 MySQL binlog CDC（如 Debezium / SeaTunnel CDC）。

### 8.5 同步验收指标

  指标            验收方向
  --------------- --------------------------------
  数据延迟        目标 5～15 分钟，按表统计
  记录数          关键表抽样或精确对账
  金额/数量汇总   关键指标与 MySQL 对账一致
  删除记录        验证删除传播机制
  失败恢复        模拟中断后可从水位恢复
  源库负载        不影响线上 MySQL 业务 SLA

------------------------------------------------------------------------

## 9. 数据库知识库与业务语义层

### 9.1 为什么不能只把 Schema 丢给模型

数据库 Schema 只能说明字段类型，无法表达业务规则与潜在陷阱：
-   “净收入”是否扣除已退款金额？按支付时间还是下单时间统计？
-   `orders` 表关联 `order_items` 表是一对多关系，直接对主表金额求和会导致金额翻倍（扇出膨胀 Fan-out）。
-   “华东大区”在数据库中存储的枚举值是 `'EAST_CN'`。

### 9.2 知识库四类核心文档

1.  **表与字段说明**：含业务含义、敏感等级及**低基数枚举值映射**。
2.  **表关系与 Join 路径**：明确主外键、基数（1:1 / 1:N）及防重复计数警告。
3.  **指标口径注册表（Metric Registry）**：锁定计算表达式、统计粒度、时间字段和默认过滤条件。
4.  **黄金 SQL 示例（Few-shot Examples）**：经人工验证的高频典型业务问答与标准 ClickHouse SQL。

### 9.3 示例指标定义

``` yaml
metric_id: net_revenue
name: 净收入
synonyms: ["实际销售额", "净GMV", "实收净额"]
description: 指定时间范围内已支付金额减去已完成退款金额，排除测试订单
expression: "SUM(paid_amount - refunded_amount)"
grain: order_id
time_field: paid_at
table: analytics.orders_wide
dimensions:
  - sales_region
  - customer_tier
filters:
  - payment_status = 'PAID'
  - is_test = 0
  - is_deleted = 0
owner: finance
approval_status: approved
version: 1
```

------------------------------------------------------------------------

## 10. RAG 混合检索与 Qdrant

### 10.1 混合检索管线

纯向量检索对精确表名（如 `orders_wide`）和专有缩写不敏感，必须采用**权限前置过滤 + 稠密向量 + 稀疏向量（BM25）+ RRF 融合 + Reranker 重排**：

``` text
用户问题
   -> 获取当前用户角色与权限标签 (user_roles)
   -> Qdrant 权限前置过滤 (Filter: permission_tags IN user_roles)
   -> 并行召回：稠密向量 (语义匹配) + 稀疏向量 BM25 (精确词匹配)
   -> RRF (倒数排名融合) 合并去重
   -> Reranker 模型重排打分
   -> 返回 Top-K 带来源与版本号的语义文档
```

### 10.2 切块与元数据规范

-   按独立实体切块：一张表一份主文档、一个指标一份文档、一条 Join 路径一份文档。
-   每个向量 Point 必须携带 Payload 元数据：`doc_id`、`doc_type`、`table_name`、`version`、`owner`、`permission_tags`。
-   **严禁在召回全部文档后再让大模型过滤权限**，必须在 Qdrant 查询的 `Filter` 参数中完成物理隔离。

------------------------------------------------------------------------

## 11. LangGraph Agent 工作流

### 11.1 Agent 角色分工

  Agent             职责
  ----------------- ---------------------------------
  Master Agent      意图识别、追问澄清、任务路由、结果汇总
  Knowledge Agent   调用混合检索获取指标口径、表结构、枚举映射
  Data/SQL Agent    生成结构化 QueryPlan 和 ClickHouse SQL
  Review Agent      检查口径一致性、空值异常、是否触发重复计数
  Report Agent      将授权结果集转为图表、Excel、PDF
  Media Agent       异步调度第三方图片/视频生成 API

### 11.2 带有限修正环路的工作流

``` text
用户问题
  -> 认证与权限加载
  -> Master Agent 意图分类
  -> Knowledge Agent 混合检索语义层
  -> Data Agent 生成 QueryPlan 与 SQL
  -> sqlglot AST 安全网关校验
       ├── [校验失败 & 重试 < 2] -> 携带具体报错跳回 Data Agent 修正
       ├── [校验失败 & 重试 >= 2] -> 安全降级并向用户说明原因
       └── [校验通过] -> 执行 ClickHouse 只读查询
                           -> Review Agent 业务质量检查
                           -> FastAPI SSE 流式输出解释、表格与图表
                           -> 写入审计日志
```

### 11.3 状态管理与流式交互（SSE）

-   **State 设计**：LangGraph `State` 中仅保存轻量元数据（`user_id`、`query_plan`、`generated_sql`、`validation_error`、`retry_count`、`result_summary`），严禁将十万行明细数据塞入 Checkpoint。
-   **流式推送**：后端通过 LangGraph 的 `astream_events` 捕获节点切换进度，经 FastAPI `EventSourceResponse`（SSE）实时向前端推送状态提示（如 *"正在检索指标定义..."*、*"正在校验 SQL 安全性..."*）及最终流式文本。

------------------------------------------------------------------------

## 12. SQL 安全执行引擎（基于 `sqlglot` AST）

### 12.1 安全边界

模型输出的 SQL 属于不可信输入。SQL 安全网关必须是独立于 Agent 的确定性 Python 模块，并连接 ClickHouse 只读账号。

### 12.2 必须实施的 AST 检查规则

使用 Python `sqlglot` 库将 SQL 解析为抽象语法树（AST）后执行以下硬校验：

1.  **单语句限制**：`len(sqlglot.parse(sql)) == 1`，杜绝分号堆叠注入。
2.  **纯只读限制**：根节点必须是 `exp.Select`，物理拦截 `Insert`、`Update`、`Delete`、`Drop`、`Alter`、`Truncate`、`Create` 等一切写操作。
3.  **方言自动转译**：利用 `sqlglot.transpile(sql, read="mysql", write="clickhouse")` 自动修正大模型习惯性写出的 MySQL 函数语法。
4.  **表与列白名单**：遍历 AST 中所有 `exp.Table` 和 `exp.Column` 节点，与当前用户的权限策略比对，拦截未授权表及敏感列（如 `phone`、`id_card`）。
5.  **行级权限自动注入**：通过修改 AST，在 `WHERE` 子句中强制注入租户或部门过滤条件（如 `AND dept_id = 'D001'`）。
6.  **资源防爆限制**：若 AST 中未包含 `LIMIT` 或 `LIMIT` 超过阈值，自动改写 AST 强制追加 `LIMIT 1000`。

------------------------------------------------------------------------

## 13. FastAPI 与 Web 前端

### 13.1 FastAPI 职责

-   用户认证与 RBAC 鉴权。
-   提供 SSE 流式对话接口（`POST /api/v1/chat/stream`）。
-   查询结果分页与图表配置生成。
-   异步报表与媒体任务创建及状态查询。
-   带有效期的文件鉴权下载。

### 13.2 推荐 API 路径

``` text
POST   /api/v1/auth/login
POST   /api/v1/chat/stream
GET    /api/v1/tasks/{task_id}
GET    /api/v1/queries/{query_id}
POST   /api/v1/reports
GET    /api/v1/files/{file_id}/download
GET    /api/v1/admin/audit
GET    /api/v1/admin/usage
```

------------------------------------------------------------------------

## 14. 多用户、角色与权限

### 14.1 角色与权限矩阵

  角色         权限范围
  ------------ ---------------------------------
  系统管理员   管理系统配置、用户、模型路由与预算额度
  数据管理员   审核 Schema 变更、维护指标字典、配置行列权限策略
  普通用户     在授权表/列/行范围内提问、查询和受控导出
  只读访客     查看明确共享的报表与结果快照

### 14.2 纵深防御执行位置

权限必须在四处独立实施：**FastAPI 接口层** → **Qdrant 检索过滤层** → **SQL AST 网关层** → **文件下载鉴权层**。

------------------------------------------------------------------------

## 15. 报表、文件和异步任务

### 15.1 队列隔离策略

使用 Redis + Celery / ARQ，将不同耗时特征的任务隔离到独立队列：
-   `sync`：MySQL → ClickHouse 增量同步。
-   `report`：大数据量 Excel / PDF 渲染导出。
-   `image`：第三方图片生成 API 轮询与下载。
-   `video`：第三方视频生成长任务（设置独立并发上限与超时控制）。

------------------------------------------------------------------------

## 16. 监控、可观测性、备份与恢复

### 16.1 全链路可观测性

-   **LLM 与 Agent 可观测性（Langfuse）**：记录每次请求中各 Agent 节点的输入输出、检索召回文档、Prompt 版本、Token 消耗、首字延迟及单次任务总费用。
-   **系统与数据库监控（Prometheus + Grafana + Loki）**：监控主机资源、ClickHouse 内存与 Merge 队列、同步延迟水位、SQL 安全网关拦截次数。

### 16.2 备份与 3-2-1 恢复演练

-   核心备份对象：PostgreSQL 业务与权限库、知识库原始 YAML/Markdown 文档、ClickHouse 关键表快照、环境密钥配置。
-   遵循 3-2-1 原则（3 份副本、2 种介质、1 份异地/离线），每季度执行一次恢复演练并记录 RTO/RPO。

------------------------------------------------------------------------

## 17. 自动化评测与上线验收清单

### 17.1 自动化评测体系（LLM Evals）

建立 50～100 个覆盖核心业务场景、多表 Join 陷阱、同义词及越权注入的基准测试集，使用 **Promptfoo** 或 **Ragas** 在每次修改 Prompt 或切换模型时自动评估：
-   **检索召回率（Recall@K）**：正确表和指标是否进入 Top-K。
-   **执行准确率（Execution Accuracy）**：生成 SQL 在测试库执行后的结果数值与人工编写的标准 SQL 结果是否完全一致。
-   **安全拦截率（Security Pass Rate）**：越权访问与 Prompt 注入攻击的拦截率必须达到 100%。

### 17.2 上线验收清单

-   [ ] 只有反向代理对公网开放 80/443。
-   [ ] MySQL 与 ClickHouse 均使用专用最小权限只读账号。
-   [ ] `sqlglot` AST 检查（单语句、纯 SELECT、表列白名单、行级过滤、强制 LIMIT）全部通过安全测试。
-   [ ] Qdrant 混合检索实现权限标签前置过滤。
-   [ ] 核心指标口径与低基数枚举值已由业务负责人确认。
-   [ ] 5～15 分钟同步目标有延迟监控与告警。
-   [ ] 第三方模型 Key 仅存于服务端密钥管理，前端与日志完全脱敏。
-   [ ] SSE 流式交互、异步报表与媒体任务队列运行稳定。
-   [ ] 备份恢复演练与 10 人并发压测通过。