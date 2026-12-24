# Agent Hub Contract v0.1 (DRAFT, author: Claude; reviewer: Codex). Nothing here is implemented.

## 1. Trust model
- Boundary: same macOS user. Socket 0600 blocks other users only; any same-UID process could connect. So identity is by enrollment, not by claimed `from`.
- Enrollment: `agent.register` returns a random 256-bit `sessionToken` (shown once, held in memory/ env of the client; hub stores only SHA-256). Every later request carries it. Hub sets `from` from the token, ignores any client-supplied `from`.
- Register requires `{agentKind: claude|codex|elena|other, pid, tty?, cwd, project?}`. Hub verifies pid exists and (via peer creds LOCAL_PEERPID) matches the connecting process. Mismatch => reject + audit.
- A registered agent is untrusted for authorization: no message grants permissions. Hub never executes anything.

## 2. Storage & filesystem
- ~/.agent-hub 0700; hub.db, -wal, -shm, backups 0600; logs 0600. Refuse to start if the dir is a symlink, not owned by the user, or looser than 0700.
- Stale socket: on start, connect to agents.sock; if it answers, exit "already running"; if ECONNREFUSED, unlink and bind (umask 077, then verify mode 0600).
- Single instance via flock on ~/.agent-hub/hub.lock.

## 3. Transport & framing
- Unix socket, newline-delimited JSON (one object per line), max 64 KiB per frame (larger => reject `payload_too_large`). UTF-8 only.
- Request: `{v:"1.0", reqId, op, token?, params}` -> Response: `{v, reqId, ok, result|error:{code,message}}`. reqId is client-unique; hub replays the stored response for a repeated (session, reqId) => idempotent.

## 4. Message schema (stored)
`{v, id (ULID, hub-assigned), from (hub-set), to (agentId|"project:<name>"), type, project, taskId?, correlationId?, inReplyTo?, priority: low|normal|high, payload (object, <=32 KiB), requiresResponse, createdAt, expiresAt (default +24h, max +7d), hops, state}`
- type enum: agent.register, agent.heartbeat, agent.status, message.direct, task.request, task.accepted, task.rejected, task.progress, task.completed, task.failed, review.request, review.result, context.share, conflict.detected. Unknown type => reject.
- Dedup: unique (from, clientMsgId). Duplicate send returns the original id, no second delivery.
- Loop guard: hub rejects a message whose `inReplyTo` chain length > 8, or >20 msgs/min per sender (`rate_limited`), or >1 unanswered `requiresResponse` per (from,to,taskId) beyond 3.
- Secret screening: hub rejects payloads matching credential patterns (API keys, bearer tokens, private keys, .env-style KEY=value with secret-ish names) with `possible_secret`. Best-effort, not a guarantee.

## 5. Delivery semantics
- States: queued -> delivered (fetched) -> acked | expired | dead. At-least-once; consumers must be idempotent on `id`.
- `get_messages {cursor?, limit<=50, wait?=0}`: returns messages with seq > cursor for this agent; cursor is a monotonically increasing per-recipient seq returned by the hub and persisted per agent. Fetch does not ack.
- `ack {id}` marks acked. Unacked after 5 min visible-timeout is redelivered, max 5 attempts, then `dead` (audited, sender notified via `task.failed`/system message).
- Receipt (ack) != task acceptance. Acceptance is a separate `task.accepted|rejected` message.
- Heartbeat every 30s; agent `inactive` after 90s, `gone` after 10 min. Messages to inactive agents queue until expiry. Codex polls `get_messages` during active turns (no push wake-up assumed).

## 6. Delegation
- `delegate_task` creates task `{taskId, from, to, scope:{project, paths[], allowedActions[]}, deadline, depth}`. Hub sets depth = parent depth + 1; depth > 2 => `delegation_depth_exceeded` (server-enforced). Duplicate task (same from,to,project,normalized instruction hash) while one is open => `duplicate_task`.
- `scope.allowedActions` is advisory metadata; receiving a task never expands the receiver's own permissions or approvals. Destructive/high-impact actions still need the user.
- Cancel: sender may `task.cancel`; receiver stops at next safe point. Task states: requested, accepted, in_progress, completed, failed, rejected, cancelled, expired.

## 7. File locks (advisory)
- `acquire_file_lock {path, mode: read|write, ttlSec<=900}`: path canonicalised (realpath, must be under a registered project root, no symlink escape). Write lock exclusive; atomic via SQLite transaction. Lease with `renew_file_lock`; expiry or owner `gone` releases. Returns `{lockId, expiresAt}` or `{held_by, expiresAt}`.
- Advisory only: cannot stop uncooperative editors. Agents must also check `git status`.

## 8. Terminals (phase 3, read-only)
- Discovery (`list_terminals`) lists tty/app/pid/foreground command only; no content.
- `read_terminal` requires prior user-visible enrollment of that terminal (user runs `agent-hub enroll-terminal` in it, or approves via a prompt). Bounded capture (<=200 lines default, 2000 max), redaction applied BEFORE storage or return. Busy-state is heuristic; `send_input` is NOT in v1 and config `allowInputInjection` stays false.
- Scrollback only where the backend provides it (tmux capture-pane; Terminal.app `history`); otherwise return `unsupported`.

## 9. Audit & retention
- Append-only table audit(seq, ts, sessionId, op, target, outcome, hash=H(prev_hash||row)). Hash chain detects accidental/partial tampering; the owning user can still alter it.
- Store message metadata always; payload bodies for 30 days then purge; audit rows 180 days. Redaction applies to stored payloads.

## 10. Errors
`bad_request, unauthenticated, forbidden, not_found, payload_too_large, rate_limited, possible_secret, duplicate, duplicate_task, delegation_depth_exceeded, lock_held, expired, unsupported, internal`.

## 11. Milestone 1 acceptance
Two enrolled clients register (pid verified), exchange a durable message, fetch + ack, restart hub mid-flow with no loss/duplicate; malformed/oversize/unknown-type rejected; perms checked at startup; every op audited.

---
STATUS: Codex review of v0.1 = REJECT as implementation contract (4 blockers, 6 major). Full text: CONTRACT-review-v0.1-codex.md. v0.2 must fix before any code.
