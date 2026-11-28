# 保险商城智能顾问系统

在线保险商城与智能顾问演示项目。前端使用 React、Vite 和 Ant Design，后端使用 FastAPI、LangGraph、PostgreSQL 和 Milvus，覆盖产品查询、条款检索和流式多轮咨询。

## 本地运行

在项目根目录复制配置模板，并将两处数据库密码设为同一个本地值。模型调用需要在后端配置里填入自己的 DeepSeek、DashScope 和 MinerU 凭据。Milvus 重排使用本地 YAML 中的 DashScope 密钥。

```powershell
Copy-Item deploy/.env.example deploy/.env
Copy-Item agent-service/.env.example agent-service/.env
Copy-Item deploy/milvus/user.example.yaml deploy/milvus/user.yaml
```

将 `deploy/.env` 里的 `MILVUS_USER_CONFIG` 改为 `./milvus/user.yaml`，填入本地 MinIO 密码和 Milvus 重排配置，再启动依赖服务。

```powershell
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d
```

后端需要 Python 3.14。在 `agent-service` 目录启动 FastAPI。

```powershell
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8001
```

在 `frontend` 目录启动前端，打开 http://localhost:5173 。

```powershell
npm ci
npm run dev
```

条款检索需预先构建知识库。准备与产品目录的条款文件名相符、具备本地使用权限的 PDF，放入 `agent-service/data/raw/kb/`。启动 Ollama 并准备 `qwen3-embedding:0.6b` 模型，然后在 `agent-service` 目录运行 `uv run python -m scripts.ingest_rag`。

前端默认使用固定演示用户，后端通过 `x-user-id` 识别演示会话。请在本机运行此版本。
