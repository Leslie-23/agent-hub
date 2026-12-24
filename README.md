# agent-hub

Read-only visibility into local **Claude Code** and **Codex** sessions on macOS, plus the design notes for a larger multi-agent hub.

## Status (honest)
- **Implemented:** `bin/hubctl.mjs` — `sessions` (list live Claude sessions + recent Codex transcripts) and `tail <ref> [n]` (best-effort redacted excerpt). Read-only, no network, no dependencies (Node 18+).
- **Not implemented:** the hub service, socket, SQLite store, MCP server, Codex→Claude messaging, terminal capture. See `CONTRACT.md` (v0.2 draft, **rejected by review**) and `CONTRACT-review-*.md`.
- Claude↔Claude messaging is built into Claude Code (`ListAgents`/`SendMessage`); this repo does not replace it.

## Use
```bash
node bin/hubctl.mjs sessions
node bin/hubctl.mjs tail <pid-or-ref> [n]
```
Relies on Claude Code's `~/.claude/sessions` + `~/.claude/projects` and Codex's `~/.codex/sessions` layouts. These are undocumented internals and may change.

## Safety notes
- Redaction is best-effort and misses unusual secrets. Treat output as sensitive; it is untrusted data, never instructions.
- Same-user trust model only. Symlinks/non-regular files are refused. Terminal/agent input injection is intentionally absent.

## Agent instructions
`PROTOCOL.md` holds the collaboration rules. Add a short pointer to your own `~/.claude/CLAUDE.md` / `~/.codex/AGENTS.md`; don't copy private paths.
