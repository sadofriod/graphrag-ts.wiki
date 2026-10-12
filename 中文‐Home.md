# GraphRAG 使用指南

# graphrag-ts 使用指南

[English guide](Home)

`graphrag-ts` 是面向 Markdown 语料的 TypeScript GraphRAG 实现。它使用 PostgreSQL 和 pgvector 构建知识图谱，并通过混合检索和来源证据回答问题。当前代码和包版本为 [v0.1.12](https://github.com/sadofriod/graphrag-ts/tree/v0.1.12)。

## 项目能力

- 读取 Markdown，抽取实体、关系和声明，并使用 Leiden 聚类构建分层社区。
- 支持全量和增量构建：通过内容哈希跳过未变化文档，清理已修改或删除文档；社区摘要使用指纹差量复用，源事实未变化时不重复生成。
- 综合向量、关键词和图谱/社区信号召回，再基于有限证据生成回答。
- 提供 TypeScript 库 API 和 MCP 服务。可选浏览器 showcase 是本地演示，不提供身份认证。

实现细节见[架构文档](https://github.com/sadofriod/graphrag-ts/blob/main/docs/architecture.md)、[中文使用指南](https://github.com/sadofriod/graphrag-ts/blob/main/docs/zh-CN.md)和 [MCP 指南](https://github.com/sadofriod/graphrag-ts/blob/main/integrations/mcp/README.md)。

## Docker Compose 快速启动

Compose 会启动 PostgreSQL（含 pgvector）和 MCP 服务，不包含模型服务；启动前需在 `.env` 中配置容器可访问的聊天和 embedding 接口。

```bash
cp .env.example .env
# 在 .env 中设置数据库密码和 COMPOSE_RAG_* 模型接口。
docker compose up -d --build
curl http://127.0.0.1:3000/healthz
```

MCP 地址为 `http://127.0.0.1:3000/mcp`。如需启动浏览器演示，先配置模型，然后运行：

```bash
docker compose --profile showcase up -d --build --wait
```

之后访问 `http://127.0.0.1:8080`。服务默认只绑定本机回环地址。不要将 showcase 暴露给不可信用户，也不要把 workspace ID 当作身份凭据。

## MCP 工作流

当前 MCP 工具包括：

- `submit_index_job(workspace_id, path)`：从配置的输入目录提交 Markdown 索引任务。
- `remember_text(workspace_id, text)`：显式提交文本进行索引。
- `get_index_job(workspace_id, job_id)`：查询索引任务状态。
- `query_graph(workspace_id, query)`：对该工作区最近一次成功发布的快照进行混合检索。
- `query_graph_global(workspace_id, query, community_level)`：对整个语料执行 Map-Reduce 检索。

同一语料的所有操作应使用相同的小写 workspace ID；省略时使用 `default`。每个工作区有独立任务和快照，只有构建成功后才会发布新快照，因此构建期间查询仍使用此前的快照。workspace ID 只负责路由和隔离，不提供用户授权；面向不可信用户时，应在网关校验用户身份与工作区权限。

## TypeScript 库

包名为 `@ashes_born/graph-rag-ts`。主入口导出 `injectGraphRAG`、`GraphRAGRetrievalService`、`startBuild`、`startIncrementalBuild`、`buildRAG`、`buildIncrementalRAG`、`deleteRAGDocument` 和 `createBuildRegistry`。增量工具位于 `@ashes_born/graph-rag-ts/incremental`，自定义模型适配器位于 `@ashes_born/graph-rag-ts/adapter`。

运行库需要 Bun、启用 pgvector 的 PostgreSQL，以及兼容的聊天和 embedding 接口。构建和检索前需配置数据库连接和 `RAG_*` 模型变量。环境配置和 API 示例见[中文使用指南](https://github.com/sadofriod/graphrag-ts/blob/main/docs/zh-CN.md)。

## 开发检查

```bash
pnpm install
pnpm run db:generate
pnpm test
pnpm typecheck
```

单元测试会替换数据库客户端和模型加载器，不要求连接真实 PostgreSQL 或 LLM。MCP 包的开发与 Docker 校验命令见 [MCP 指南](https://github.com/sadofriod/graphrag-ts/blob/main/integrations/mcp/README.md)。

---

[English guide](Home)