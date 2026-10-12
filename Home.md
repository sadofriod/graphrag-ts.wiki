# GraphRAG Usage Guide

# graphrag-ts

[中文说明](中文‐Home)

`graphrag-ts` is a TypeScript GraphRAG implementation for Markdown corpora. It builds a knowledge graph in PostgreSQL with pgvector and answers questions using hybrid retrieval and source evidence. Current source and package metadata are at [v0.1.12](https://github.com/sadofriod/graphrag-ts/tree/v0.1.12).

## What it does

- Ingests Markdown, extracts entities, relationships, and claims, and detects hierarchical communities with Leiden clustering.
- Supports full and incremental builds. Content hashes skip unchanged documents; changed or removed documents are pruned, and fingerprinted community summaries are reused when their source facts have not changed.
- Combines vector, keyword, and graph/community retrieval, then generates answers from bounded evidence.
- Provides a TypeScript library API and an MCP server. The optional browser showcase is a local demo, not an authentication layer.

See the [architecture guide](https://github.com/sadofriod/graphrag-ts/blob/main/docs/architecture.md), [English user guide](https://github.com/sadofriod/graphrag-ts/blob/main/docs/en-US.md), and [MCP guide](https://github.com/sadofriod/graphrag-ts/blob/main/integrations/mcp/README.md) for implementation and configuration details.

## Run with Docker Compose

The Compose stack runs PostgreSQL with pgvector and the MCP service. It does not include model servers; configure reachable chat and embedding endpoints in `.env` first.

```bash
cp .env.example .env
# Set the database password and COMPOSE_RAG_* model endpoints in .env.
docker compose up -d --build
curl http://127.0.0.1:3000/healthz
```

Connect an MCP client to `http://127.0.0.1:3000/mcp`. For the optional browser showcase, configure the models and run:

```bash
docker compose --profile showcase up -d --build --wait
```

Then open `http://127.0.0.1:8080`. The server binds to host loopback by default. Do not expose the showcase or treat a workspace ID as an authentication credential.

## MCP workflow

The current MCP tools are:

- `submit_index_job(workspace_id, path)` to enqueue Markdown from the configured input directory.
- `remember_text(workspace_id, text)` to explicitly index supplied text.
- `get_index_job(workspace_id, job_id)` to inspect an indexing job.
- `query_graph(workspace_id, query)` for hybrid retrieval from the workspace's latest published snapshot.
- `query_graph_global(workspace_id, query, community_level)` for corpus-wide Map-Reduce retrieval.

Use the same lowercase workspace ID for every operation on a corpus. IDs default to `default` for backward compatibility. Each workspace has independent jobs and snapshots; a build is published only after it succeeds, so queries continue using the prior snapshot while indexing runs. Workspace IDs route data but do not authorize users; enforce identity-to-workspace access at the gateway when serving untrusted users.

## Library API

The package is `@ashes_born/graph-rag-ts`. The root entry exports `injectGraphRAG`, `GraphRAGRetrievalService`, `startBuild`, `startIncrementalBuild`, `buildRAG`, `buildIncrementalRAG`, `deleteRAGDocument`, and `createBuildRegistry`. Incremental utilities are also available from `@ashes_born/graph-rag-ts/incremental`; custom model adapters are available from `@ashes_born/graph-rag-ts/adapter`.

The library requires Bun, PostgreSQL with pgvector, and compatible chat and embedding endpoints. Configure database and `RAG_*` model settings before building or retrieving. See the [English guide](https://github.com/sadofriod/graphrag-ts/blob/main/docs/en-US.md) for setup and API examples.

## Development checks

```bash
pnpm install
pnpm run db:generate
pnpm test
pnpm typecheck
```

The unit tests stub the database client and model loader; they do not require live PostgreSQL or LLM endpoints. MCP package development and Docker validation commands are documented in the [MCP guide](https://github.com/sadofriod/graphrag-ts/blob/main/integrations/mcp/README.md).

---

[中文说明](中文‐Home)