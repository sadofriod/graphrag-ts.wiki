# GraphRAG Usage Guide / GraphRAG 使用指南

## English / 英文

### 1. What this repository is for

`graphrag-ts` is a TypeScript-first GraphRAG reference implementation for Markdown corpora. It turns a collection of Markdown files into a searchable knowledge graph, then supports retrieval over graph relationships, vector similarity, and keyword matches.

This project is designed to be used as a backend service rather than a one-off demo script.

```ts
import { createAppDeps } from '@novel-enginner/services/api/deps';

const deps = createAppDeps();

const buildId = deps.enqueueBuild(files, 'novel-demo');
const result = await deps.retrieval.retrieve({
  query: 'What does the limited reset actually shut down?',
  topK: 5,
});

console.log(result.answer);
```

The common workflow is:

- upload or index Markdown files
- create a namespace for a corpus or tenant
- run `startBuild(...)` or the build registry
- persist entities, edges, chunks, communities, and evidence in PostgreSQL + pgvector
- call `GraphRAGRetrievalService.retrieve(...)` to answer questions with evidence

### 2. Practical GraphRAG workflow

The demo and service layer follow the same pattern:

```ts
const registry = createBuildRegistry();
const id = startBuild(files, registry, namespace);
await waitForBuild(id, registry);

const service = new GraphRAGRetrievalService();
const result = await service.retrieve({
  query: 'What does the limited reset actually shut down?',
  topK: 5,
});
```

HTTP endpoints used by the service layer:

```http
POST /api/rag/ingest
{
  "entities": [...],
  "edges": [...],
  "reconcileEvery": 20,
  "rebuild": false
}

POST /api/rag/retrieve
{
  "query": "summarize the core risks in this corpus",
  "topK": 5
}
```

This makes `graphrag-ts` a practical backend GraphRAG engine rather than only a local reference script.

### 3. Why GraphRAG is useful here

The strength of this repository is evidence-grounded retrieval:

- chunks and entities are extracted from Markdown documents
- communities and relationships are discovered in the graph
- retrieval mixes vector, keyword, and graph expansion signals
- final answers are assembled with evidence, improving explainability

### 4. Advantages and trade-offs

#### Advantages

- clear TypeScript code structure and easy extension
- PostgreSQL + pgvector as the storage core
- deterministic fallback logic when model output is unstable
- strong separation between indexing, retrieval, and service integration
- suitable for enterprise or multi-tenant knowledge-base scenarios

#### Trade-offs

- not a full SaaS product with UI and auth layer
- requires real database and model deployment
- still needs tuning for production corpora and workloads
- smaller surface area than a monolithic commercial GraphRAG platform

### 5. Comparison with mainstream repositories

| Project | Best fit | Main trade-off |
| --- | --- | --- |
| `graphrag-ts` | reference GraphRAG engine and backend integration | lacks turn-key product UI |
| AutoFlow | product-centric knowledge base | more opinionated app workflow |
| GitNexus | code intelligence and repo context | narrower domain focus |
| BrowseGraph | browser-native, local-first graph | less enterprise backend depth |

Overall, this repository is best when teams want to understand GraphRAG deeply and embed it into their own backend stack without adopting a heavyweight platform.

---

## 中文 / Chinese

### 1. 这个仓库的定位

`graphrag-ts` 是一个以 TypeScript 为核心的 GraphRAG 参考实现，目标是把 Markdown 文档转成知识图谱，并支持向量召回、关键字召回、图谱扩展和证据式问答。

这个项目的真实用途是“后端服务中的 GraphRAG 引擎”，而不是单一脚本 demo。

```ts
import { createAppDeps } from '@novel-enginner/services/api/deps';

const deps = createAppDeps();

const buildId = deps.enqueueBuild(files, 'novel-demo');
const result = await deps.retrieval.retrieve({
  query: 'What does the limited reset actually shut down?',
  topK: 5,
});

console.log(result.answer);
```

常见工作流是：

- 上传或导入 Markdown 文档
- 按租户或语料库创建 namespace
- 调用 `startBuild(...)` 或构建注册器
- 在 PostgreSQL + pgvector 中保存实体、边、chunks、社区和证据
- 用 `GraphRAGRetrievalService.retrieve(...)` 进行证据式问答

### 2. 实际 GraphRAG 工作流

仓库 demo 和服务层使用的是同样的模式：

```ts
const registry = createBuildRegistry();
const id = startBuild(files, registry, namespace);
await waitForBuild(id, registry);

const service = new GraphRAGRetrievalService();
const result = await service.retrieve({
  query: 'What does the limited reset actually shut down?',
  topK: 5,
});
```

服务层的 HTTP 接口：

```http
POST /api/rag/ingest
{
  "entities": [...],
  "edges": [...],
  "reconcileEvery": 20,
  "rebuild": false
}

POST /api/rag/retrieve
{
  "query": "总结这批文档中的关键风险",
  "topK": 5
}
```

这说明 `graphrag-ts` 的真实使用方式是后端服务集成，而不只是本地 demo。

### 3. GraphRAG 的价值

这个项目的重点不是简单向量检索，而是“可解释检索”：

- 从 Markdown 中抽取 chunks 和 entities
- 发现场景中的 community 和关系
- 综合向量、关键字和图扩展的召回信号
- 在生成答案前先拼装证据链

### 4. 优点与不足

#### 优点

- TypeScript 代码结构清晰，便于扩展
- PostgreSQL + pgvector 对企业环境友好
- 模型输出不稳定时具备确定性的 fallback 逻辑
- 索引、检索和服务层分离明确
- 适合多租户知识库和企业文档问答

#### 不足

- 不是完整的 SaaS 产品，缺少 UI 和鉴权层
- 需要真实数据库和模型配置，部署门槛较高
- 需要针对不同语料和业务场景做调优
- 相比商业解决方案，功能面更小、更偏参考实现

### 5. 与主流项目的区别

| 项目 | 适合场景 | 主要取舍 |
| --- | --- | --- |
| `graphrag-ts` | 参考型 GraphRAG 引擎和后端集成 | 不提供完整产品体验 |
| AutoFlow | 产品驱动的知识库 | 应用假设更强，参考成本更高 |
| GitNexus | 代码智能和仓库上下文 | 更偏代码场景 |
| BrowseGraph | 浏览器本地知识图谱 | 本地化和隐私优先，后端深度较弱 |

结论：如果你想理解 GraphRAG 的核心机制，并把它集成到自己的后端服务中，`graphrag-ts` 是一个非常合适的选择；如果你需要开箱即用的产品能力，则需要补充 UI、权限和运维层。

---

## Summary / 总结

This repository is best understood as a practical backend GraphRAG engine, not a single-purpose demo. It is especially suitable when you want a readable, TypeScript-native implementation that can be adapted into your own stack.

这个仓库更适合被理解为一个实际的后端 GraphRAG 引擎，而不是单一 demo。它特别适合在自己的技术栈中使用一套清晰、可扩展、以 TypeScript 为主的 GraphRAG 实现。

- GitHub: https://github.com/sadofriod/graphrag-ts
- README: https://github.com/sadofriod/graphrag-ts/blob/main/README.md
- Documentation: https://github.com/sadofriod/graphrag-ts/tree/main/docs
