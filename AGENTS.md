# AGENTS.md

lmok is a standalone CLI host (C++, tree-sitter) for lmscript/lmcode: linting, facts, index, autofix and refactor.

## Relationships

```repo-map
repo: lmctl-ai/lmok
depends_on: lmctl-ai/lmcode-cpp, lmctl-ai/tree-sitter-lmcode, lmctl-ai/tree-sitter-lmscript, lmctlhq/lmctl-mono
dependents: lmctl-ai/tree-sitter-lmcode
# lmctl-ai/lmcode declares tests for lmctl-ai/lmok in its own map.
```

## Repository guidance

- Start with `durable-memory/index.md`, then load only the chapters a task needs.
- Build and test: see `durable-memory/02-build-run-test.md`; the full suite is `./test.sh`.
- Current status and next steps: `durable-memory/18-ci-status.md`.
- CI workflow: `.github/workflows/ci.yml` (native jobs per OS). Tests under `tests/` must run on Windows too: close SQLite connections and file handles, and use `encoding='utf-8'`.
- No secrets, transcripts or emoji in durable-memory notes. The index is hand-maintained here (no npm tooling); add a row for each new chapter.
