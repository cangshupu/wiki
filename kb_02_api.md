# KB-02：第三方大模型 API 接入、混合检索与评测手册

> 版本：2.0（模型分层路由与评估增强版）\
> 更新日期：2026-12-23\
> 文档关系：[`README.md`](README.md) 提供知识库导航；[`KB-03`](kb_03_ai_agent_agent.md) 是总体架构蓝图；[`KB-04`](kb_04_project_analysis.md) 是项目现状与实施路线。
> 适用架构：本地 Agent 平台 + 第三方模型 API\
> 核心原则：所有模型推理在第三方服务端完成；本地负责统一网关路由、结构化输出约束、混合检索编排、成本治理与自动化质量评测。

------------------------------------------------------------------------

## 0. 文档目标与适用范围

本手册说明如何为本地 AI Agent 平台接入并治理第三方大模型能力：

-   理解多模型能力分层（轻量模型 vs 推理模型 vs 向量/重排模型）。
-   通过 LiteLLM 构建统一模型网关与多供应商故障降级。
-   强制结构化输出（Structured Outputs）与流式响应（SSE）。
-   构建稠密 + 稀疏混合检索（Hybrid Search）与 Reranker 管线。
-   图片与视频生成 API 的异步状态机与 SSRF 防护。
-   基于 Ragas 与 Promptfoo 的自动化评测与成本治理。

本地不部署 Ollama、vLLM 或本地 GPU 推理。第三方模型 API 的型号、价格和区域可用性会随时间迭代，实施时需以供应商最新官方文档为准。

------------------------------------------------------------------------

## 1. 总体架构与模型能力分层

``` text
FastAPI / LangGraph (支持 SSE 流式事件推送)
       |
       +---- 文本/推理/Embedding/Reranker
       |              |
       |       LiteLLM 统一网关 (别名路由 / 限流 / 熔断 / 计费)
       |              |
       |       Provider Adapter
       |              |
       |   第三方模型 API (OpenAI / Anthropic / Gemini / 通义千问等)
       |
       +---- 图片/视频生成任务
                      |
                 Media Service
                      |
                  Redis 独立队列
                      |
                 Media Worker (状态机轮询 / Webhook)
                      |
              第三方媒体 API -> 安全下载(防SSRF) -> 私有存储
```

### 1.1 为什么必须使用统一模型网关

1.  **解耦业务代码与供应商**：Agent 代码只调用内部能力别名（如 `intent-fast`、`reasoning-strong`），切换供应商无需改动一行业务代码。
2.  **集中密钥与额度治理**：按用户、部门和任务类型统计 Token 成本与并发限流。
3.  **自动熔断与降级**：当主供应商出现 429 限流或 5xx 故障时，网关自动将流量切换至经过评测的备用模型。

### 1.2 模型能力分层策略（System 1 vs System 2）

现代大模型分为**低延迟指令模型**与**深度推理模型（Reasoning Models，自带思维链 CoT）**，应按任务复杂度精准匹配：

  任务阶段             推荐内部别名         模型能力特征                         典型应用场景
  -------------------- -------------------- ------------------------------------ --------------------------------------
  意图识别与追问       `intent-fast`        极低延迟、低成本                     判断用户问数据、导报表还是生成图片
  简单摘要与术语解释   `text-default`       均衡响应速度与语言表达               解释查询结果、压缩历史对话上下文
  复杂查询规划与 SQL   `reasoning-strong`   强逻辑推理、支持严格 JSON Schema     多表 Join 拆解、指标口径过滤条件规划
  语义向量化           `embedding-main`     支持中英文混合、高区分度             表结构、指标文档与枚举值向量索引
  检索候选重排         `reranker-main`      Cross-Encoder 交叉注意力打分         对混合检索召回的 Top-20 文档精排
  图片/视频生成        `media-image/video`  异步任务协议、高分辨率渲染           营销海报、数据演示视频生成

------------------------------------------------------------------------

## 2. 供应商选型与合规审查

### 2.1 业务驱动的评估维度

不要盲目迷信通用榜单，应使用本企业的真实业务数据集评估：

1.  **中文业务术语与隐喻理解**：能否准确识别“回款”、“核销”、“客单价”等本土业务词汇。
2.  **结构化输出（JSON Schema）遵循度**：在复杂嵌套结构下是否 100% 返回合法 JSON，不出现多余 Markdown 解释字符。
3.  **工具调用（Function Calling）稳定性**：多轮工具参数提取的准确率。
4.  **API 延迟（TTFT 首字时间）与速率限制（RPM/TPM）**。
5.  **企业数据隐私条款**：确认供应商 API 默认不将输入输出数据用于模型训练，支持零数据保留（Zero Data Retention）或企业合规协议。

### 2.2 选型评分权重参考

  评估项             权重示例 评分方法
  ---------------- ---------- ---------------------------------
  SQL 规划准确率          35% 50 题基准测试集执行结果比对
  业务理解与总结          20% 人工盲测评分
  延迟与稳定性            15% P95 响应时间与 429/5xx 报错率
  单位任务综合成本        15% 完成一次完整分析的平均总费用
  数据隐私与合规          15% 企业 API 协议条款审查

------------------------------------------------------------------------

## 3. API Key 与密钥安全管理

### 3.1 密钥铁律

-   API Key 仅保存在服务端环境变量或密钥管理服务中。
-   **严禁**出现在前端代码、浏览器网络请求、Git 仓库历史或应用日志中。
-   开发、测试与生产环境必须使用相互独立的 Key，并在供应商控制台设置月度硬预算上限（Hard Limit）与告警阈值。

### 3.2 环境变量配置模板

``` dotenv
# .env（权限设为 chmod 600，加入 .gitignore）
LITELLM_MASTER_KEY=REPLACE_WITH_STRONG_RANDOM_SECRET
OPENAI_API_KEY=REPLACE_WITH_PROVIDER_KEY
ANTHROPIC_API_KEY=REPLACE_WITH_PROVIDER_KEY
GEMINI_API_KEY=REPLACE_WITH_PROVIDER_KEY
ALIYUN_API_KEY=REPLACE_WITH_PROVIDER_KEY
```

### 3.3 密钥泄露应急响应

1.  立即在对应供应商控制台吊销（Revoke）泄露的 Key。
2.  生成新 Key 并更新服务端密钥配置，重启网关容器。
3.  通过供应商账单明细与网关审计日志排查异常调用时段与 IP。
4.  清理 Git 历史或 CI 日志中的残留记录。

------------------------------------------------------------------------

## 4. LiteLLM 统一模型网关配置实战

### 4.1 别名映射与故障降级配置

在 `config/litellm_config.yaml` 中将内部别名映射到真实供应商模型，并配置重试与备用路由（部署时请核对供应商最新模型 ID）：

``` yaml
model_list:
  - model_name: intent-fast
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
      timeout: 15

  - model_name: intent-fast
    litellm_params:
      model: gemini/gemini-2.5-flash
      api_key: os.environ/GEMINI_API_KEY
      timeout: 15

  - model_name: reasoning-strong
    litellm_params:
      model: anthropic/claude-3-7-sonnet-latest
      api_key: os.environ/ANTHROPIC_API_KEY
      timeout: 60

  - model_name: reasoning-strong
    litellm_params:
      model: openai/o3-mini
      api_key: os.environ/OPENAI_API_KEY
      timeout: 60

router_settings:
  routing_strategy: simple-shuffle
  num_retries: 2
  retry_after: 2
  fallbacks: [{"reasoning-strong": ["intent-fast"]}]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
```

### 4.2 网关部署安全基线

-   LiteLLM 容器仅绑定 Docker 内部网络（`agent_net`），不映射公网端口。
-   开启日志脱敏，避免将包含业务数据的完整 Prompt 打印到控制台标准输出。

------------------------------------------------------------------------

## 5. 结构化输出与流式调用实战

### 5.1 强制结构化输出（Structured Outputs）

在 Text-to-SQL 场景中，绝不让模型直接输出自由文本再靠正则截取 SQL。应使用 Pydantic 定义严格的输出契约，利用现代 API 的约束解码能力保证输出结构：

``` python
import os
from typing import List, Optional
from pydantic import BaseModel, Field
from openai import OpenAI

class TimeRange(BaseModel):
    field: str = Field(description="时间过滤字段名，如 paid_at")
    start_date: str = Field(description="开始日期 YYYY-MM-DD")
    end_date: str = Field(description="结束日期 YYYY-MM-DD")

class QueryPlanOutput(BaseModel):
    thought: str = Field(description="拆解用户意图、选择指标口径及防重复计数逻辑的推理过程")
    metric_ids: List[str] = Field(description="命中的标准指标 ID 列表")
    dimensions: List[str] = Field(description="分组维度字段列表")
    time_range: Optional[TimeRange] = None
    clickhouse_sql: str = Field(description="符合 ClickHouse 方言的只读 SELECT 语句")
    needs_clarification: bool = Field(description="当业务口径存在严重歧义时设为 true")
    clarification_question: Optional[str] = Field(description="需要向用户追问的具体问题")

client = OpenAI(
    base_url=os.environ["LITELLM_BASE_URL"],
    api_key=os.environ["LITELLM_MASTER_KEY"],
)

completion = client.beta.chat.completions.parse(
    model="reasoning-strong",
    messages=[
        {"role": "system", "content": "你是企业数据分析专家，严格依据提供的语义层定义生成查询计划。"},
        {"role": "user", "content": "统计今年第一季度华东大区各客户等级的净收入。"},
    ],
    response_format=QueryPlanOutput,
    temperature=0.0,
)

plan: QueryPlanOutput = completion.choices[0].message.parsed
print(plan.model_dump_json(indent=2))
```

### 5.2 流式输出（Streaming）处理

对于面向用户的最终分析结论总结，应启用 `stream=True`，通过 FastAPI SSE 实时逐字推送给前端，降低用户等待焦虑：

``` python
stream = client.chat.completions.create(
    model="text-default",
    messages=[{"role": "user", "content": "根据查询结果总结华东区销售趋势。"}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        yield delta
```

------------------------------------------------------------------------

## 6. Embedding 向量化与混合检索管线

### 6.1 为什么不能只用单一向量检索

-   **稠密向量（Dense Embedding）**：擅长捕捉语义相似性（如将“成交额”匹配到“净收入”），但对专有字段名（如 `sku_id_v2`）和精确状态码不敏感。
-   **稀疏向量（Sparse / BM25）**：擅长精确关键词与字段名匹配，弥补稠密向量的短板。

### 6.2 推荐的混合检索 + 重排漏斗

``` text
用户自然语言问题
   │
   ├──> 1. 权限前置过滤 (Qdrant Filter: user_roles 匹配 permission_tags)
   │
   ├──> 2. 双路并行召回：
   │       ├─ 稠密向量检索 (Top-15 语义相关文档)
   │       └─ 稀疏向量 BM25 检索 (Top-15 关键词精确匹配文档)
   │
   ├──> 3. RRF (倒数排名融合) 合并去重 -> 得到 Top-20 候选
   │
   ├──> 4. Reranker 交叉编码器精排 -> 筛选最相关的 Top-5 文档
   │
   └──> 5. 注入 Data Agent 上下文（附带文档版本号与来源 ID）
```

### 6.3 向量空间隔离铁律

更换 Embedding 模型或调整向量维度时，**严禁向旧 Collection 混写数据**。必须新建带版本号的 Collection（如 `semantic_layer_v2`），全量重建索引并通过离线召回率测试后，再通过别名原子切换。

------------------------------------------------------------------------

## 7. 图片与视频生成 API 异步接入规范

### 7.1 异步解耦架构

图片（耗时 5～30 秒）与视频（耗时 1～5 分钟）生成属于典型长耗时任务，**严禁在 Web HTTP 请求中同步阻塞等待**。

``` text
用户提交生成请求
  -> FastAPI 校验权限、内容安全与预算额度
  -> 生成唯一幂等键 (idempotency_key)，写入 PostgreSQL 任务表 (status=queued)
  -> 推送至 Redis 独立队列 (image_queue / video_queue)
  -> 立即返回 task_id 给前端
  -> Media Worker 消费任务，调用第三方媒体 API
  -> 通过 Webhook 回调或指数退避轮询获取任务状态
  -> 校验下载 URL 域名白名单（防 SSRF）并下载文件
  -> 校验文件头魔数（Magic Bytes）与大小，存入私有存储
  -> 更新任务状态为 succeeded，前端通过鉴权接口预览或下载
```

### 7.2 媒体安全与成本防线

1.  **防 SSRF 攻击**：下载第三方 API 返回的媒体链接时，必须校验 URL 域名是否在供应商白名单内，禁止访问内网 IP 段（如 `127.0.0.1`、`10.0.0.0/8`、`192.168.0.0/16`）。
2.  **幂等防重扣费**：网络超时重试前，必须先用 `provider_task_id` 查询供应商侧任务状态，确认未创建成功后再发起新请求，避免视频生成重复扣费。
3.  **独立配额控制**：为图片和视频设置独立的用户日/月生成次数上限与单任务最大分辨率/时长限制。

------------------------------------------------------------------------

## 8. 成本计量、熔断与故障恢复

### 8.1 精细化成本追踪

在 PostgreSQL `model_usage` 表中记录每次调用的 `request_id`、`user_id`、`agent_name`、`model_alias`、`actual_provider_model`、`prompt_tokens`、`completion_tokens`、`latency_ms` 与 `estimated_cost_usd`。

核心考核指标应是**单位业务产出成本**（如“每次成功数据分析的平均成本”），而非单纯看单次 Token 报价。

### 8.2 错误分类与退避策略

-   **`401 / 403`（鉴权/权限错误）**：立即失败并告警管理员，**禁止重试**。
-   **`429`（速率限制）与 `502 / 503 / 504`（供应商瞬时故障）**：采用**指数退避 + 随机抖动（Exponential Backoff with Jitter）**，最多重试 3 次；若仍失败则触发熔断，自动切换至备用模型。
-   **`400`（上下文超长或参数错误）**：触发上下文压缩（裁剪历史对话或减少召回文档数）后重试一次。

------------------------------------------------------------------------

## 9. 自动化评测体系与版本发布（LLM Evals）

### 9.1 为什么必须建立自动化评测

大模型对 Prompt 措辞高度敏感。修改一行 Prompt 解决了 A 问题的 SQL 语法错误，可能导致 B 问题的指标口径偏移。必须建立版本化的自动化回归评测流水线。

### 9.2 评测工具与核心指标

推荐使用开源评测框架 **Promptfoo** 或 **Ragas**，针对 50～100 个基准测试用例自动化跑分：

1.  **RAG 检索质量（Ragas）**：
    -   `Context Recall`：标准答案所需的表和指标是否全部被召回。
    -   `Context Precision`：召回的文档中无关噪音的比例。
2.  **Text-to-SQL 端到端准确率（Promptfoo）**：
    -   `Schema Compliance`：结构化输出 JSON 合规率（目标 100%）。
    -   `AST Security Pass`：恶意诱导生成写操作或越权表的拦截率（目标 100%）。
    -   `Execution Accuracy (EX)`：将模型生成的 SQL 与人工编写的黄金 SQL 同时在测试库运行，比对两者返回的数据结果集是否完全一致。

### 9.3 灰度发布流程

1.  新 Prompt 或新模型版本先在离线基准测试集跑分，准确率与延迟不低于线上基线方可进入下一阶段。
2.  在 LiteLLM 中配置 10% 流量灰度路由，通过 Langfuse 观察真实用户反馈与错误率。
3.  确认稳定后全量切换，保留一键回滚至上一版本配置的能力。

------------------------------------------------------------------------

## 10. 上线验收清单

-   [ ] 所有供应商 API Key 均由服务端管理，前端与日志零泄露。
-   [ ] 业务代码完全使用内部模型别名，支持不改代码切换供应商。
-   [ ] 结构化输出（QueryPlan）与流式响应（SSE）均经过异常边界测试。
-   [ ] 混合检索（稠密 + 稀疏 + Reranker）已集成用户角色前置过滤。
-   [ ] 图片与视频任务完全异步化，具备幂等防重扣费与 SSRF 域名白名单校验。
-   [ ] 成本计量、用户预算上限与供应商熔断降级机制已验证。
-   [ ] 50+ 题离线基准评测集已纳入代码变更验收流程。