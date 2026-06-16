# Logseq MCP — Agent Instructions

## Project

MCP server that reads all Logseq graphs into memory and exposes structured
read/write access via the Model Context Protocol.

## Stack

- Runtime: **Bun** (not Node.js — use `bunx`, `bun run`, etc.)
- Language: **TypeScript** (strict mode)
- Server: `@modelcontextprotocol/sdk`

## Architecture

- On startup, scan configured graph directories, load all pages/blocks into an
  in-memory graph structure.
- Expose resources (pages, blocks, properties) and tools (create/update/query)
  via MCP.
- Keep it minimal: single package, flat structure.

## Commands (to be confirmed once tooling is added)

| Command | Purpose |
|---------|---------|
| `bun run dev` | Start server in watch mode |
| `bun run build` | Compile TS → JS |
| `bun test` | Run tests (once test runner is set) |
| `bun run lint && bun run typecheck` | Pre-commit verification |

## Conventions

- Prefer `Bun.file()` and `Bun.write()` over `fs.promises`.
- Use `zod` for MCP argument validation.
- All graph state lives in a single `GraphStore` class held by the server.
