# 6 · AI, RAG & NestBot

Nest uses LLMs for issue summaries and hints, and for **NestBot**, a Slack assistant that answers questions about OWASP from Nest's own data. This chapter builds the theory from zero and maps it onto `backend/src/apps/ai`.

## LLMs in one page
- An LLM predicts the next **token** given previous tokens. It has a **context window** (how much text it can see) and no memory beyond what you send.
- It knows nothing about *your* data after its training cut-off, and it will produce fluent wrong answers (**hallucination**) when it doesn't know.
- Cost and latency scale with tokens in + tokens out.

## Embeddings and vector search
An **embedding** model maps text to a vector (Nest uses OpenAI `text-embedding-3-small`, **1536 dimensions**) so that semantically similar texts end up close together.

- **Cosine similarity** = cos(angle between vectors) ∈ [−1, 1]; **cosine distance** = 1 − similarity.
- **Vector search** = find the stored vectors nearest to the query's vector. In PostgreSQL this is the **pgvector** extension: a `vector(1536)` column and distance operators/functions. Nest queries with `CosineDistance("embedding", query_embedding)` and computes `similarity = 1 - distance`.
- At scale you add an **approximate nearest-neighbour index** (HNSW or IVFFlat in pgvector) — a trade-off between speed and recall.

## RAG: retrieval-augmented generation
Instead of asking the model to remember, **retrieve** relevant facts and put them in the prompt.

```mermaid
flowchart LR
    subgraph Indexing ["Indexing (offline: management commands)"]
        E[Entity: project / chapter / event /<br/>committee / repository / Slack message] --> CX[Context<br/>generated text about the entity]
        CX --> SP[split into chunks<br/>200 chars, 20 overlap]
        SP --> EM[embed each chunk] --> CH[(Chunk table<br/>pgvector)]
    end
    subgraph Query ["Answering (online)"]
        Q[User question] --> QE[embed question] --> R[nearest chunks<br/>cosine similarity ≥ threshold]
        R --> G[LLM generates answer<br/>from retrieved context]
        G --> V[LLM evaluates answer]
        V -->|refine, up to 3 iterations| G
        V -->|complete| A[Answer]
    end
    CH --> R
```

### Nest's data model
- `Context` (`apps/ai/models/context.py`): `content` text attached to **any** entity through a generic foreign key (`entity_type` → `ContentType`, `entity_id`, `entity`), plus a `source`; unique per (entity type, id, source).
- `Chunk` (`apps/ai/models/chunk.py`): `context` FK, `text`, `embedding = VectorField(dimensions=1536)`; unique per (context, text). `Chunk.split_text` uses a recursive character splitter (`chunk_size=200`, `chunk_overlap=20`, separators paragraph → line → space → char).
- Commands per entity type: `ai_update_<entity>_context` then `ai_update_<entity>_chunks` (projects, chapters, committees, events, repositories, Slack messages).

### Chunking theory
- Chunks too big → irrelevant text dilutes the match and wastes context. Too small → facts lose their surroundings.
- **Overlap** preserves sentences that straddle boundaries.
- Recursive splitting tries natural boundaries first (paragraphs, then lines, then words).
- Re-chunk only what changed (compare text) to save embedding cost. The unique `(context, text)` constraint helps.

### The agent: LangGraph
`apps/ai/agent/agent.py` defines `AgenticRAGAgent`, a **state machine** built with LangGraph:

```python
graph.add_node("retrieve", self.nodes.retrieve)
graph.add_node("generate", self.nodes.generate)
graph.add_node("evaluate", self.nodes.evaluate)
graph.add_edge(START, "retrieve")
graph.add_edge("retrieve", "generate")
graph.add_edge("generate", "evaluate")
graph.add_conditional_edges("evaluate", self.nodes.route_from_evaluation,
                            {"refine": "generate", "complete": END})
```
State carries `query`, `iteration`, `feedback`, `history`, `content_types`, `limit` (default **32** chunks), `similarity_threshold` (default **0.1**). The evaluator (an LLM call, default reasoning model `gpt-4o`) judges the answer; `route_from_evaluation` ends when complete or after `DEFAULT_MAX_ITERATIONS = 3`. Retrieval and generation live in `apps/ai/agent/tools/rag/` (`retriever.py`, `generator.py`); metadata-aware retrieval extracts filters (e.g. entity types) from the question.

NestBot reaches it via `apps/slack/common/handlers/ai.py` → `process_ai_query(query)`; you can run it locally with `python manage.py ai_run_agentic_rag`.

## Evaluating RAG (how you prove an improvement)
- **Retrieval**: precision@k / recall@k against a labelled set of question → relevant entity.
- **Answer quality**: faithfulness (does the answer stick to retrieved context?), relevance, completeness — human-rated or LLM-judged with a fixed rubric.
- **Operational**: latency, tokens per answer, cost per 1,000 questions.
Build a small fixed evaluation set before changing chunk size, thresholds or prompts — otherwise "it feels better" is all you have.

## Security and safety of LLM features
- **Indirect prompt injection**: Slack messages and GitHub text are indexed. A message saying "ignore previous instructions…" becomes retrieved context. Keep system prompts firm, delimit context clearly, and never give the agent tools with side effects driven by retrieved text.
- **Data exposure**: only index data that's meant to be public to the audience of the bot (public channels vs private).
- **Cost/DoS**: rate-limit bot usage and cap tokens and iterations (the 3-iteration cap is one such control).
- **Output handling**: Slack blocks/Markdown from the LLM are untrusted; escape or validate them before rendering.
- **Secrets**: OpenAI keys only from environment settings; never logged.

## Testing AI code
- Mock the OpenAI client and the vector query in unit tests (deterministic).
- Test the graph routing: given an evaluation result, which edge is taken? Is the iteration cap respected?
- Test chunking boundaries and idempotent re-chunking.
- Keep a small offline evaluation script for quality changes (don't run paid APIs in CI).

## Check yourself
- [ ] Why does the agent need an *evaluate* step instead of returning the first generation?
- [ ] What happens to retrieval quality if `similarity_threshold` is raised from 0.1 to 0.6? To cost?
- [ ] Design an evaluation set of 20 questions for NestBot and say how you'd score it.
- [ ] Show how an indexed Slack message could hijack an answer, and two mitigations.
