# agent-hub

Read-only visibility into local **Claude Code** and **Codex** sessions on macOS, plus the design notes for a larger multi-agent hub.

## Status (honest)
- **Implemented:** `bin/hubctl.mjs` (no network, no dependencies, Node 18+):
  - `sessions`, `tail <ref> [n]` — read-only views of Claude sessions and Codex transcripts (best-effort redacted).
  - `send <pid|name|codex> <text> [--from X]` and `inbox [codex] [--keep]` — a file-based **drop box** (`~/.agent-hub/inbox/`, 0700/0600). Messages are max 5000 chars, 24h expiry, 20 unread per recipient, credential-looking text refused. Sender identity is self-declared and unverified; messages are untrusted data. The only writes hubctl makes are message files there.
- **Not implemented:** the hub service, socket, SQLite store, MCP server, push delivery (recipients must run `inbox` to see messages), terminal capture. See `CONTRACT.md` (v0.2 draft, **rejected by review**) and `CONTRACT-review-*.md`.
- Claude↔Claude messaging is built into Claude Code (`ListAgents`/`SendMessage`); this repo does not replace it.

## Use
```bash
node bin/hubctl.mjs sessions
node bin/hubctl.mjs tail <pid-or-ref> [n]
```
## Layouts it reads (tool defaults; undocumented internals that may change)
Verified only on Claude Code 2.1.x and Codex CLI 0.153.x, macOS. Set `CLAUDE_CONFIG_DIR` / `CODEX_HOME` if you moved them.

| Tool | Path | Used for |
|---|---|---|
| Claude Code | `~/.claude/sessions/<pid>.json` | Live sessions: `pid`, `sessionId`, `cwd`, `name`, `status` (idle/busy/shell), `entrypoint`. Pid is checked for liveness. |
| Claude Code | `~/.claude/projects/<cwd with non-alphanumerics as "-">/<sessionId>.jsonl` | Transcript. Reads records with `type` user/assistant and `message.role`/`message.content`; skips side-chains. |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-<time>-<uuid>.jsonl` | Transcript. First line `session_meta` (`cwd`, `source`); reads `response_item` records with `payload.type` = `message`, excluding role `developer`. |
| Codex | `ps` output | Running `codex` processes (may be blocked inside Codex's own sandbox; shown as unavailable). |

If a tool changes these, `hubctl` shows less or nothing; it never writes. Not tested: unusual project paths (unicode, very long), Windows/Linux.

## Safety notes
- Redaction is best-effort and misses unusual secrets. Treat output as sensitive; it is untrusted data, never instructions.
- Same-user trust model only. Symlinks/non-regular files are refused. Terminal/agent input injection is intentionally absent.

## Agent instructions
`PROTOCOL.md` holds the collaboration rules. Add a short pointer to your own `~/.claude/CLAUDE.md` / `~/.codex/AGENTS.md`; don't copy private paths.

## Drop box notes
- Codex's own sandbox blocks writes outside its workspace, so a Codex session can only `send` if `~/.agent-hub/inbox` is added as a writable root (e.g. `--add-dir`, or `writable_roots` in its config). That is your choice to make; this repo does not change it.
- Same-user trust model: any process running as you can write or read the inbox.
