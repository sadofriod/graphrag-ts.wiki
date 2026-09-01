# GraphRAG Usage Guide

## 1. What this repository is for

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

## 2. Practical GraphRAG workflow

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
  \"entities\": [...],
  \"edges\": [...],
  \"reconcileEvery\": 20,
  \"rebuild\": false
}

POST /api/rag/retrieve
{
  \"query\": \"summarize the core risks in this corpus\",
  \"topK\": 5
}
```

This makes `graphrag-ts` a practical backend GraphRAG engine rather than only a local reference script.

## 3. Why GraphRAG is useful here

The strength of this repository is evidence-grounded retrieval:

- chunks and entities are extracted from Markdown documents
- communities and relationships are discovered in the graph
- retrieval mixes vector, keyword, and graph expansion signals
- final answers are assembled with evidence, improving explainability

## 4. Advantages and trade-offs

### Advantages

- clear TypeScript code structure and easy extension
- PostgreSQL + pgvector as the storage core
- deterministic fallback logic when model output is unstable
- strong separation between indexing, retrieval, and service integration
- suitable for enterprise or multi-tenant knowledge-base scenarios

### Trade-offs

- not a full SaaS product with UI and auth layer
- requires real database and model deployment
- still needs tuning for production corpora and workloads
- smaller surface area than a monolithic commercial GraphRAG platform

## 5. Comparison with mainstream repositories

| Project | Best fit | Main trade-off |
| --- | --- | --- |
| `graphrag-ts` | reference GraphRAG engine and backend integration | lacks turn-key product UI |
| AutoFlow | product-centric knowledge base | more opinionated app workflow |
| GitNexus | code intelligence and repo context | narrower domain focus |
| BrowseGraph | browser-native, local-first graph | less enterprise backend depth |

Overall, this repository is best when teams want to understand GraphRAG deeply and embed it into their own backend stack without adopting a heavyweight platform.

---

[中文说明](/sadofriod/graphrag-ts/wiki/%E4%B8%AD%E6%96%87-Home)