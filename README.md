# 保险商城智能顾问系统

这是一个结合产品目录和保险条款检索的保险商城演示项目。用户可以浏览医疗险、重疾险、寿险和意外险，也可以在顾问页面用自然语言咨询产品、比较保障范围和追问条款。系统把产品筛选交给后端查询，把保障责任解释建立在检索到的条款段落上。

## 功能概览

| 功能 | 实现 |
| --- | --- |
| 保险产品目录 | PostgreSQL 预置 12 个演示产品。FastAPI 提供产品列表和候选筛选接口，顾问可按险种、最低保费上限等条件调用同一业务层。 |
| 多轮顾问对话 | LangGraph 路由结合当前提问、上一轮工作流和最近一条可展示的助手回复。简单寒暄由规则处理，保险咨询交给绑定业务工具的顾问 Agent。 |
| 保险条款问答 | MinerU 解析 PDF，Milvus 负责产品范围内的向量与 BM25 混合召回和重排，PostgreSQL 提供带章节路径的父块正文。 |
| 流式回复与历史会话 | FastAPI 通过 SSE 推送回复片段。PostgreSQL Checkpointer 按会话保存消息状态，页面支持创建、切换、重命名、删除会话以及查看历史。 |

公开版以产品查询、条款检索和多轮顾问对话为主要演示场景。投保页展示交互流程，理赔咨询和人工接入在 Agent 中保留为提示节点。会话使用固定演示账号及 `x-user-id` 请求头，运行环境为本机。

## 系统架构

```mermaid
flowchart LR
    UI["React / Ant Design 商城与顾问"] --> API["FastAPI API"]
    API --> Graph["LangGraph 意图路由与对话"]
    Graph --> Advisor["顾问 Agent"]
    Graph --> Store["PostgreSQL Checkpointer"]
    Advisor --> Products["候选产品查询"]
    Advisor --> Retrieval["保险条款检索"]
    Products --> PG["PostgreSQL 产品与条款父块"]
    Retrieval --> Milvus["Milvus 向量与 BM25 子块索引"]
    Retrieval --> PG
    API -->|SSE| UI
```

[意图路由源码](agent-service/app/agents/intent_router.py) · [LangGraph 编排源码](agent-service/app/agents/orchestrator.py) · [业务工具源码](agent-service/app/agents/tools.py) · [流式会话源码](agent-service/app/modules/chat/service.py)

## 条款检索流程

1. **解析与分块。** 导入脚本从产品目录读取条款文件名。MinerU 解析 PDF，管线整理 Markdown 章节结构，按章节保存父块，再切出保留标题路径的子块。
2. **分别存储。** PostgreSQL 保存父块、条款文件名与章节路径。Milvus 为子块建立向量与 BM25 索引，并记录 `product_id` 和 `parent_id`。
3. **召回与排序。** 顾问工具按 `product_id` 限定检索范围，结合语义相似度和关键词匹配召回子块，再使用 DashScope `gte-rerank-v2` 重排。
4. **回填上下文。** 检索器按结果顺序去重父块 ID，从 PostgreSQL 读取父块正文与章节路径，交给顾问作为条款解释的依据。

父子分块让索引可以匹配到较短的具体段落，同时给顾问提供当前章节的完整上下文。Ollama 中的 `qwen3-embedding:0.6b` 用于生成向量。 [导入管线](agent-service/app/rag/pipeline.py) · [检索器](agent-service/app/rag/retriever.py)

## 本地运行

需要 Docker Compose、Python 3.14、uv 和 Node.js。运行顾问需要 DeepSeek 凭据。构建条款索引还需要 MinerU、Ollama 和 DashScope 重排配置。

### 1. 配置并启动依赖服务

在新的本地检出目录中执行以下 PowerShell 命令。已有本地配置时可以继续使用。

```powershell
Copy-Item deploy/.env.example deploy/.env
Copy-Item agent-service/.env.example agent-service/.env
Copy-Item deploy/milvus/user.example.yaml deploy/milvus/user.yaml
```

| 配置文件 | 需要填写的内容 |
| --- | --- |
| `deploy/.env` | 设置本地 PostgreSQL 和 MinIO 密码。使用重排时，将 `MILVUS_USER_CONFIG` 设为 `./milvus/user.yaml`。 |
| `agent-service/.env` | 让 `DB_PASSWORD` 与 `POSTGRES_PASSWORD` 保持一致。填写 `DEEPSEEK_API_KEY`。需要构建条款索引时填写 `MINERU_TOKEN`，按需配置 `DASHSCOPE_API_KEY` 和相关模型设置。 |
| `deploy/milvus/user.yaml` | 在 `credential.dashscope_apikey.apikey` 填写自己的 DashScope 密钥供 Milvus 重排使用。 |

```powershell
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d
```

首次初始化 PostgreSQL 数据卷时会加载产品目录、演示账号及顾问服务表结构。 [Docker Compose 配置](deploy/docker-compose.yml) · [数据库初始化](deploy/postgres/init)

### 2. 启动后端和前端

在一个终端从仓库根目录执行。

```powershell
Set-Location agent-service
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8001
```

在另一个终端从仓库根目录执行。

```powershell
Set-Location frontend
npm ci
npm run dev
```

| 入口 | 地址 |
| --- | --- |
| 商城与顾问 | <http://localhost:5173> |
| Swagger UI | <http://127.0.0.1:8001/docs> |
| 健康检查 | <http://127.0.0.1:8001/health> |

### 3. 构建条款知识库

将具备本地使用权限的条款 PDF 放入 `agent-service/data/raw/kb/`。文件名需与产品目录的 `clause_name` 字段匹配。当前导入脚本会遍历产品目录，运行前需准备对应的 PDF。条款 PDF 由使用者在本地准备。

启动 Ollama，拉取嵌入模型，再从 `agent-service/` 执行导入。

```powershell
ollama pull qwen3-embedding:0.6b
uv run python -m scripts.ingest_rag
```

## 演示路径

1. 在商城浏览不同险种，核对产品列表与详情卡片。
2. 打开智能顾问，新建会话并提问“想先了解医疗险，有哪些产品可以比较？”
3. 完成条款索引后，在同一会话追问“刚提到的那款，条款中对等待期是怎么写的？”
4. 切换会话再返回，查看历史消息和上下文是否保留。

## API 入口

| 方法与路径 | 用途 |
| --- | --- |
| `GET /health` | 服务健康检查。 |
| `GET /api/v1/products` | 查询产品列表。 |
| `GET /api/v1/products/candidates` | 按险种和保费条件查询候选产品。 |
| `GET /api/v1/chat-threads`、`POST /api/v1/chat-threads` | 查询和创建会话。 |
| `PATCH /api/v1/chat-threads/{thread_id}`、`DELETE /api/v1/chat-threads/{thread_id}` | 重命名或删除会话。 |
| `GET /api/v1/chat-threads/{thread_id}/messages` | 获取历史消息。 |
| `POST /api/v1/chat` | 传入 `thread_id` 与 `message`，接收 SSE 事件。 |

本地演示的会话与聊天接口使用 `x-user-id: 1`，对应数据库中的虚构演示账号。 [API 路由源码](agent-service/app/modules)

## 目录结构

```text
agent-service/
  app/agents/      意图路由、顾问 Agent 与工具
  app/modules/     产品、会话与对话服务
  app/rag/         文档解析、父子分块与检索
  app/infra/       数据库及 LangGraph Checkpointer
  scripts/         条款索引导入
frontend/          React 与 Ant Design 商城和顾问界面
deploy/            Docker Compose、数据库初始化与配置模板
```
