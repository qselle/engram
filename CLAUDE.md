# Engram

Cognitive memory fabric for multi-agent systems, exposed as an MCP server.

## Project Overview

Engram is a context database where agents emit structured cognitive artifacts (observations, decisions, hypotheses, questions) rather than raw documents. The system automatically classifies thoughts, builds a relationship graph, detects contradictions, and synthesizes compressed context views on demand.

## Tech Stack

- **Go** — all code is in Go
- **MCP SDK** — `github.com/modelcontextprotocol/go-sdk` (official Go SDK)
- **SQLite** — via `modernc.org/sqlite` (pure Go, no CGO required)
- **Claude API** — via `github.com/anthropics/anthropic-sdk-go` for write-time classification and read-time synthesis
- **License** — Apache 2.0

## Project Structure

```
cmd/engram/         — main entrypoint
internal/
  server/           — MCP server setup and tool handlers
  engine/           — cognitive engine (classification, linking, contradiction detection)
  store/            — SQLite storage layer (thoughts, references, entities)
  llm/              — Claude API client wrapper for classification and synthesis
  model/            — shared types (Thought, Reference, Entity, etc.)
```

## Key Commands

```bash
go build -o engram ./cmd/engram    # Build
go test ./...                       # Run all tests
go run ./cmd/engram serve           # Run MCP server
```

## Architecture Decisions

- **No vectors/embeddings** — we use structured metadata + LLM classification instead of vector similarity search. The LLM runs at write time to classify, extract entities, and detect contradictions.
- **SQLite for MVP** — simple, zero-ops, supports JSON columns and recursive CTEs for graph traversal. WAL mode for concurrent reads.
- **Pure Go SQLite** — use `modernc.org/sqlite` to avoid CGO dependency, making cross-compilation easy.
- **Write-time intelligence** — classification and contradiction detection happen when a thought is emitted, not at query time. This keeps reads fast.
- **MCP-first** — the primary interface is MCP tools. No REST API needed for MVP.

## MCP Tools

- `engram_think` — emit a thought (observation, decision, hypothesis, question)
- `engram_attend` — get synthesized context for a topic
- `engram_conflicts` — list unresolved contradictions
- `engram_resolve` — resolve a contradiction
- `engram_query` — structured query over the thought graph

## Coding Conventions

- Standard Go project layout
- Use `context.Context` throughout for cancellation
- Errors: wrap with `fmt.Errorf("operation: %w", err)` for context
- Tests: table-driven tests, use `testify` only if needed
- Naming: follow Go conventions (exported = PascalCase, unexported = camelCase)
- Keep packages focused — one responsibility per package
- No global state — pass dependencies via constructors

## SQLite Schema

Core tables: `thoughts`, `references`, `entities`, `thought_entities`. See README.md for full schema details.

## Development Notes

- The LLM layer (Claude API) is used for: thought classification, entity extraction, relationship detection, contradiction detection (write time), and context synthesis (read time)
- Keep LLM calls minimal and batched where possible to reduce latency
- All LLM operations should be behind an interface for testing with mocks
- The contradiction detector compares new thoughts against existing active thoughts on the same topic
