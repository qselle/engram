# Engram

**A cognitive memory fabric for multi-agent systems.**

Engram is an open-source context database that goes beyond storage and retrieval. Instead of organizing files and searching by similarity, Engram models *understanding* — structured cognitive artifacts with relationships, contradictions, and confidence — enabling agents to think together instead of passing notes.

---

## The Problem

AI agents today are isolated thinkers. Each one builds context from scratch, does its work, and discards everything. When agents collaborate, they serialize full conversation histories and hope the other side figures out what matters. This approach:

- **Wastes context windows** — agents drown in irrelevant information
- **Loses structure** — relationships, causality, and confidence are flattened into raw text
- **Creates silent divergence** — two agents can hold contradictory beliefs indefinitely with no detection
- **Prevents real collaboration** — agents coordinate through text dumps, not shared understanding

Existing solutions (RAG pipelines, vector databases, even filesystem-based context stores like OpenViking) optimize *retrieval* — they help agents find information faster. But finding information is not the same as understanding it.

## The Idea

**What if the database understood what agents are saying, not just what it sounds like?**

Engram is a **structured cognitive layer** between agents. Agents don't write "records" — they emit cognitive artifacts: observations, decisions, hypotheses, questions. The system understands these as first-class types, tracks their relationships, detects contradictions, and synthesizes compressed worldviews on demand.

Think of it as shared working memory for a team of agents.

## Core Concepts

### Thoughts, Not Documents

Every piece of knowledge in Engram is a **Thought** — a typed, structured cognitive artifact:

| Type | Description | Example |
|------|-------------|---------|
| `observation` | Something an agent noticed or learned | "The API returns 429 errors after 100 req/s" |
| `decision` | A choice that was made, with reasoning | "Using retry with exponential backoff because the rate limit is transient" |
| `hypothesis` | An unverified belief | "The rate limit might be per-IP, not per-API-key" |
| `question` | Something unresolved | "Should we cache responses to reduce API calls?" |
| `contradiction` | A detected conflict between thoughts | "Agent A says limit is per-IP, Agent B's test shows it's per-key" |

Each Thought carries:
- **Author** — which agent produced it
- **Confidence** — how certain the agent is (0.0 to 1.0)
- **References** — links to other Thoughts this one relates to
- **Status** — `active`, `superseded`, `resolved`, `decayed`
- **Metadata** — timestamps, tags, topic, arbitrary key-value pairs

### Automatic Relationship Detection

When an agent emits a Thought, Engram doesn't just store it. An LLM layer runs at **write time** to:

1. **Classify** the thought type (if not explicitly provided)
2. **Extract entities** — what topics, systems, or concepts does this relate to?
3. **Link** to existing related Thoughts in the graph
4. **Detect contradictions** — does this conflict with anything already known?

This means the graph of knowledge builds itself as agents work.

### Context Synthesis

When an agent needs context, it doesn't search — it asks for a **synthesized view**:

> "What does the system know about the payments API?"

Instead of returning 50 raw thoughts, Engram compresses the knowledge graph into a coherent summary:
- Key decisions and their reasoning
- Active hypotheses and open questions
- Flagged contradictions that need resolution
- Confidence-weighted facts

The agent gets *understanding*, not search results.

### Contradiction Detection

When Agent A believes X and Agent B believes not-X, Engram:
1. Detects the conflict automatically at write time
2. Creates a `contradiction` Thought linking both
3. Surfaces it when either agent (or any agent) asks for context on that topic
4. Tracks resolution — when a contradiction is resolved, the losing belief is marked `superseded`

No more silent divergence between agents.

## Architecture

```
                    ┌─────────────────────┐
                    │    MCP Interface     │
                    │  (Go MCP SDK)        │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   Cognitive Engine   │
                    │                     │
                    │  ┌───────────────┐  │
                    │  │  LLM Layer    │  │
                    │  │  (Claude API) │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ Graph Builder │  │
                    │  │ & Synthesizer │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ Contradiction │  │
                    │  │   Detector    │  │
                    │  └───────────────┘  │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   Storage Layer     │
                    │   (SQLite + JSON)   │
                    └─────────────────────┘
```

### Components

1. **MCP Interface** — Exposes Engram as an MCP server. Any MCP-compatible agent can connect and use Engram's tools. Built with the official `modelcontextprotocol/go-sdk`.

2. **Cognitive Engine** — The brain. Processes incoming thoughts, builds the knowledge graph, detects contradictions, and synthesizes context views.

3. **LLM Layer** — Uses Claude API at write time for classification, entity extraction, relationship detection, and contradiction detection. Uses Claude at read time for synthesis and summarization.

4. **Storage Layer** — SQLite with JSON columns for flexible thought metadata. Recursive CTEs for graph traversal. WAL mode for concurrent reads. Simple, zero-ops, fast enough for MVP.

## MCP Tools

Engram exposes these tools via MCP:

### `engram_think`

Emit a cognitive artifact into the shared memory.

```json
{
  "content": "The payments API rate limits at 100 req/s per API key",
  "type": "observation",
  "confidence": 0.9,
  "topic": "payments-api",
  "references": ["thought-uuid-123"],
  "metadata": { "source": "load-test-results" }
}
```

Returns: the created Thought with auto-detected relationships and any triggered contradictions.

### `engram_attend`

Get a synthesized context view for a topic or task.

```json
{
  "topic": "payments-api",
  "max_tokens": 500,
  "include_contradictions": true
}
```

Returns: a compressed, coherent summary of everything known about the topic — not raw thoughts, but synthesized understanding.

### `engram_conflicts`

Surface unresolved contradictions.

```json
{
  "topic": "payments-api",
  "status": "unresolved"
}
```

Returns: list of contradiction Thoughts with links to the conflicting beliefs.

### `engram_resolve`

Resolve a contradiction.

```json
{
  "contradiction_id": "thought-uuid-456",
  "resolution": "Confirmed via testing: rate limit is per API key, not per IP",
  "winner": "thought-uuid-789"
}
```

Marks the contradiction as resolved, supersedes the losing belief, and updates confidence scores.

### `engram_query`

Structured query over the thought graph (for advanced use).

```json
{
  "author": "agent-researcher",
  "type": "decision",
  "topic": "payments-api",
  "status": "active",
  "since": "2026-03-19T00:00:00Z"
}
```

Returns: matching Thoughts with their relationships.

## Data Model

### Thoughts Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | TEXT (UUID) | Primary key |
| `type` | TEXT | observation, decision, hypothesis, question, contradiction |
| `content` | TEXT | The thought content |
| `author` | TEXT | Agent identifier |
| `confidence` | REAL | 0.0 to 1.0 |
| `status` | TEXT | active, superseded, resolved, decayed |
| `topic` | TEXT | Primary topic/domain |
| `metadata` | JSON | Arbitrary key-value pairs |
| `created_at` | DATETIME | When the thought was emitted |
| `updated_at` | DATETIME | Last modification |

### References Table (Graph Edges)

| Column | Type | Description |
|--------|------|-------------|
| `source_id` | TEXT | FK to Thoughts |
| `target_id` | TEXT | FK to Thoughts |
| `relation` | TEXT | supports, contradicts, supersedes, elaborates, answers |
| `created_at` | DATETIME | When the link was created |

### Entities Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | TEXT (UUID) | Primary key |
| `name` | TEXT | Entity name (e.g., "payments-api") |
| `type` | TEXT | system, concept, person, etc. |

### Thought-Entity Join Table

| Column | Type | Description |
|--------|------|-------------|
| `thought_id` | TEXT | FK to Thoughts |
| `entity_id` | TEXT | FK to Entities |

## Why Not Vectors?

Traditional RAG and vector databases find information by semantic similarity — "this text sounds like that text." This fails for agent collaboration because:

1. **Similarity ≠ relevance.** An agent asking "what did we decide about auth?" needs decisions, not every sentence that mentions auth.
2. **No structure.** Vectors flatten everything into a point in space. You lose types, relationships, confidence, and causality.
3. **No contradiction detection.** Two contradictory statements can have high similarity scores.
4. **Black-box retrieval.** You can't explain why something was or wasn't retrieved.

Engram uses **structured metadata + LLM-powered classification + graph relationships** instead. It understands *what kind* of knowledge it's storing and *how pieces relate*. When we need fuzzy matching, the LLM provides it at write/read time — no embedding index required.

## Comparison with OpenViking

| Aspect | OpenViking | Engram |
|--------|-----------|--------|
| **Paradigm** | Filesystem (files & directories) | Cognitive (thoughts & relationships) |
| **Storage** | Documents with tiered summaries (L0/L1/L2) | Typed cognitive artifacts with confidence |
| **Retrieval** | Directory-recursive search | Structured query + LLM synthesis |
| **Relationships** | Implicit (directory hierarchy) | Explicit (typed graph edges) |
| **Contradictions** | Not detected | First-class, auto-detected |
| **Context delivery** | Tiered loading (summary → full doc) | Synthesized worldview per topic |
| **Write-time intelligence** | Session-end memory extraction | Real-time classification & linking |
| **Vectors** | Yes (directory-level) | No (structured + LLM instead) |

OpenViking is a better-organized RAG. Engram is a shared brain.

## Roadmap

### v0.1 — Foundation (current)
- [x] Project design and architecture
- [ ] Go project scaffolding with MCP server
- [ ] SQLite storage layer with thought graph schema
- [ ] `engram_think` — emit and classify thoughts
- [ ] `engram_attend` — basic context synthesis
- [ ] `engram_conflicts` — contradiction detection
- [ ] `engram_resolve` — contradiction resolution
- [ ] `engram_query` — structured graph queries

### v0.2 — Intelligence
- [ ] Confidence decay over time (unreinforced beliefs fade)
- [ ] Automatic reinforcement (repeated observations increase confidence)
- [ ] Causal chain tracking (A caused B, which caused C)
- [ ] Active context push (notify agents of relevant new thoughts)

### v0.3 — Scale
- [ ] PostgreSQL backend option
- [ ] Multi-session support
- [ ] Agent authentication and namespaces
- [ ] Compression — continuous distillation of raw thoughts into principles

### v0.4 — Ecosystem
- [ ] Web UI for visualizing the thought graph
- [ ] Prometheus metrics for observability
- [ ] Plugins for popular agent frameworks
- [ ] Benchmarks vs. OpenViking and traditional RAG

## Tech Stack

- **Language:** Go
- **MCP SDK:** [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk)
- **Storage:** SQLite (via `modernc.org/sqlite` — pure Go, no CGO)
- **LLM:** Claude API via [Anthropic Go SDK](https://github.com/anthropics/anthropic-sdk-go)
- **License:** Apache 2.0

## Getting Started

> Coming soon — v0.1 is under active development.

```bash
# Clone the repository
git clone https://github.com/qmusic/engram.git
cd engram

# Build
go build -o engram ./cmd/engram

# Run the MCP server
./engram serve

# Or configure in your MCP client
{
  "mcpServers": {
    "engram": {
      "command": "./engram",
      "args": ["serve"]
    }
  }
}
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache 2.0 — see [LICENSE](LICENSE) for details.
