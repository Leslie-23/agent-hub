# Agent Hub Contract v0.2 (DRAFT, author: Claude; reviewer: Codex). Nothing here is implemented.
Supersedes v0.1 (CONTRACT-v0.1.md, rejected; findings in CONTRACT-review-v0.1-codex.md). Finding numbers [R#] refer to that review.

## 0. Scope & explicit non-goals
- Threat model: same macOS user. OUT of scope: a hostile process running as the same UID (it can read the user's files, ptrace-adjacent tooling, and the DB). IN scope: accidents, buggy/looping agents, prompt-injected agents (untrusted content), other users, stale state, crashes. Consequence: tokens/permissions are anti-accident controls, not a sandbox. [R1]
- Hub never executes code, never types into terminals (v1 has no send_input), never grants permissions.

## 1. Identity & sessions [R1,R2,R7]
- Hub is Node (no native deps in core) + one tiny native helper `peerinfo` (Swift/C, ~50 lines, compiled to ~/.agent-hub/bin/peerinfo, 0700) used for: getsockopt(LOCAL_PEERPID) on accepted fds and flock. Decision to be validated by a spike (Milestone 0) before relying on it; fallback = no PID claims at all (token-only, weaker, documented).
- Connection = session. A client opens ONE long-lived connection per agent session (the stdio MCP bridge is that client for Codex/Claude MCP use; it is launched once per agent session and persists). Short-lived CLI callers use `hubctl`, which registers as `agentKind: cli` with read-only ops unless it presents a parent session's token via `--as-session` (token passed through a 0600 file path, never argv/env).
- `register {agentKind, label, cwd, project?, clientNonce}` -> `{agentId, sessionId, token}`. `agentId` is stable per (agentKind, label, project) and re-issued on re-register; `sessionId` is new each time. Token: 256-bit random, held in client memory only, hub stores SHA-256 + expiry (12h, renewable by heartbeat). Token is bound to the connection (fd) AND peer pid recorded at register; a request on a different connection with a valid token => `unauthenticated` + audit (no silent rebind). Reconnect after bridge restart = new `register` with same label; hub marks the old session `superseded`, new session inherits the agentId and its undelivered inbox. PID is only a liveness/audit hint (peer pid + process start time recorded); PID alone never restores or grants identity. [R1,R2]
- `agentKind` is a self-declared label, not proof (a same-UID process can claim `codex`). Hub shows it as `declaredKind`. Optional enrollment hardening: user runs `hubctl approve-agent <agentId>` once; unapproved agents get read-only + can send only `message.direct` to approved agents' inbox with `unverified:true` flag. Default policy for v1 = unapproved allowed for dev, flag surfaced on every message. [R1]
- Revocation: `hubctl revoke <sessionId|agentId>`; revoked tokens fail immediately.

## 2. Filesystem & lifecycle [R7]
- Order at startup: (1) create/validate ~/.agent-hub (lstat: real dir, owner==uid, mode 0700; no symlinks on the path); (2) take exclusive `flock` on hub.lock via helper (fail => "already running", exit 0); (3) only then handle stale socket: if agents.sock exists, lstat must be a socket owned by uid; unlink; bind with umask 077; verify 0600; (4) open SQLite (hub.db 0600; WAL/SHM follow; backups 0600).
- Lock/socket/db path types and owners validated each start. Graceful shutdown: stop accepting, drain, checkpoint WAL, unlink socket.

## 3. Transport, framing, resource limits [R9]
- NDJSON over the Unix socket. Max frame 64 KiB; read buffer cap 128 KiB per connection, connection closed on overflow/unterminated frame after 5 s idle mid-frame. Max 32 concurrent connections, 8 unauthenticated; unauthenticated connection must `register` within 5 s. Request timeout 10 s. UTF-8 validated; NUL rejected.
- Request `{v:"1.0", reqId (ULID, client), op, token?, params}`; response `{v, reqId, ok, result|error:{code,message,details?}}`.
- Executable schemas: all ops/params/results defined as JSON Schema in `~/.agent-hub/schema/*.json` (additionalProperties:false). Hub and MCP bridge both validate against the same files (Codex owns the schema files; Claude owns the hub). Field limits: id 26 chars, label<=64, project<=128, path<=1024, payload<=32 KiB serialized, arrays<=100.
- Per-session quotas: 20 msgs/min send, 60 reqs/min total, 500 queued undelivered per recipient (beyond => `recipient_full`).

## 4. Idempotency & atomicity [R4]
- Mutating ops require `idemKey` (client ULID). Table `idem(sessionId|agentId, idemKey, opHash, response, createdAt)`. In ONE SQLite transaction: apply mutation + insert idem row. Same key + same opHash => return stored response; same key + different opHash => `idempotency_conflict`. Keys retained 24 h; keys scoped to agentId (survive reconnect).
- `register` is excluded: it is not replayable; a retry creates a new session (old one superseded). Token never stored in plaintext or replay cache.
- Guarantee statement: hub provides exactly-once RECORDING and at-least-once DELIVERY. It cannot guarantee external side effects execute once; consumers dedupe on `deliveryId`/`messageId`. Test oracle = durable consumer inbox (consumer stores processed ids; after crash+restart each id processed exactly once by the inbox, never twice).

## 5. Messages & deliveries [R3]
- `messages(id ULID, fromAgent, project, type, taskId?, inReplyTo?, correlationId?, payload, requiresResponse, createdAt, expiresAt, hops, clientMsgId)` immutable. UNIQUE(fromAgent, clientMsgId) (clientMsgId = idemKey for send). Type enum as v0.1 plus `task.cancel`, `task.cancel_ack`, `lock.lost`. Unknown => reject. `from` is hub-set.
- `to`: `agent:<agentId>` or `project:<name>`. Project fan-out: hub snapshots the project's member set (agents with state active in that project) AT SEND TIME and creates one `delivery` per member (excluding sender). Later joiners do not receive it.
- `deliveries(deliveryId ULID, messageId, toAgent, seq (per-recipient monotonic), state: queued|leased|acked|expired|dead, leaseUntil, attempts, leasedBySession)`.
- `fetch {limit<=50}`: single transaction claims deliveries WHERE toAgent=me AND (state=queued OR (state=leased AND leaseUntil<now)) AND expiresAt>now ORDER BY seq, sets state=leased, leaseUntil=now+5min, attempts+1, leasedBySession=me. There is NO client cursor; redelivery of expired leases is by lease expiry, independent of pagination. `attempts>5` => dead (audited; sender gets system `task.failed` if task). [R3]
- `ack {deliveryId}`: only the recipient agent; valid if state=leased (any of its sessions, so a restarted bridge can ack) => acked; already acked => idempotent ok; stale (expired->re-leased to another session of same agent) => ok if still not acked else `not_leased`; unknown/other agent's => `not_found` (no existence leak). Expiry takes precedence: expired deliveries cannot be acked (`expired`).
- Concurrent fetches by two sessions of one agent: claim transaction guarantees disjoint sets.
- Ack != acceptance; acceptance = `task.accepted|rejected` message.
- Loop guards (exact): reject if replyDepth (walk inReplyTo, hub-computed, cycle => reject `reply_cycle`) > 8; sender>20 msgs/min; per (from,to,taskId) at most 3 `requiresResponse` messages without an intervening reply from `to` => `awaiting_response`. inReplyTo/taskId/project must reference rows the sender is authorized to see (sender or recipient of that message/task), else `not_found`.
- Secret screening: best-effort reject `possible_secret` (documented as defense-in-depth, not a guarantee).
- Presence: heartbeat 30 s; `inactive` >90 s; `gone` >10 min (locks released). Messages to inactive agents queue until expiry (default 24 h, max 7 d).

## 6. Tasks & delegation [R5]
- `tasks(taskId, rootTaskId, parentTaskId?, creator, assignee, project, scope(json), depth, state, deadline, instructionHash, createdAt)`.
- Root creation (no parent): allowed for any registered agent but flagged `origin: self|user`; `origin:user` only if created via `hubctl` run by the user interactively (TTY, `--user` confirmation). Depth for root = 0. Child creation: `parentTaskId` required for depth>0; hub verifies creator is the ASSIGNEE of the parent and parent state in {accepted,in_progress}; depth=parent.depth+1; >2 => `delegation_depth_exceeded`. Hub-side only; client-claimed depth ignored. An agent can still create roots to dodge depth: therefore roots by `origin:self` are rate-limited (3 open per agent) and shown to the user in `hubctl tasks`; this limitation is documented, not claimed solved.
- Scope inheritance: child.scope must be subset (paths under parent paths; project equal; allowedActions subset). Violation => `scope_violation`. `allowedActions` stays advisory to the receiver; receipt never expands permissions or approvals.
- Dedup: open task with same (creator, assignee, project, instructionHash) => `duplicate_task`.
- State machine (only these transitions, each atomic with a version check):
  requested -> accepted|rejected|cancelled|expired; accepted -> in_progress|cancelled|failed|expired; in_progress -> completed|failed|cancelled|expired; terminal states final.
- Cancellation: creator sends `task.cancel` (a REQUEST). Task moves to `cancel_requested` flag; receiver replies `task.cancel_ack` (task -> cancelled) or completes/fails first. Race rule: first terminal transition wins; later transitions return `task_closed`. Deadline: hub expiry sweep every 30 s.

## 7. Locks (advisory) [R6]
- Key = canonical path: for existing path realpath; for a non-existent path realpath(dirname)+basename; must be under a registered project root (registered by user via `hubctl add-root`, not by agents); case-insensitivity: key lowercased only if volume is case-insensitive (checked via statfs/test file). Directory lock covers its subtree (overlap rule: a lock conflicts if one key is a prefix-dir of the other and either is a write lock).
- Modes: read (shared), write (exclusive). No upgrade: release then acquire. TTL min 30 s, max 900 s. Owner-only renew/release (by agentId). Each acquisition gets a monotonically increasing `generation`; renew with stale generation => `lease_lost` and hub sends `lock.lost`. Expired lock may be taken by another agent; the former holder MUST re-check `generation` before write (cooperative; documented). Hard links/rename-replacement not tracked (documented limitation). Locks released when agent `gone`.

## 8. Terminals (phase 3, read-only, fail-closed) [R8]
- Adapters, each with its own identity key and capability matrix, none assumed to exist:
  - tmux: key = `tmux:<server socket>:<session_id>:<window_id>:<pane_id>` (+ pane_pid); capture via `capture-pane -p -S -N`. Scrollback yes. Best-supported.
  - Terminal.app: key = `terminal:<windowId>:<tabIndex>:<tty>` via AppleScript (requires user Automation permission; `contents`/`history` read). Tab identity unstable across reorder => re-verify tty before each read. Capability to be proven by spike.
  - VS Code integrated terminals: NOT readable via AppleScript. Needs a VS Code extension adapter (NEW; not the existing Plain Code Reader extension, which has no terminal code and a different purpose). Uses stable shell-integration API (`onDidStartTerminalShellExecution` + `execution.read()`); limitation: only captures commands run under shell integration, full-screen TUIs (like claude/codex) may yield little. Unsupported in v1 until a spike proves value; returns `unsupported`.
- Enrollment: explicit, user-performed, per terminal (`hubctl enroll-terminal` run INSIDE that terminal, or user confirms a hub-prompt), bound to adapter identity key + `enrollGeneration`. Revoked automatically when the key's pane_pid/tty/window changes, process exits, or after 8 h. `list_terminals` shows metadata only (never content) and only for enrolled terminals plus a count of unenrolled.
- `read_terminal`: defaults 200 lines, max 2000, max 256 KiB; adapter errors (`permission_denied`, `unsupported`, `truncated`) returned explicitly. Redaction runs BEFORE data leaves the adapter process; if redaction errors or detects an unparseable region => return `redaction_failed`, no content (fail-closed). Redaction rules: key/token patterns, high-entropy strings >=32 chars, `Authorization:` headers, .env-style assignments for names matching /key|token|secret|pass|cred/i, private key blocks. Captures are NOT stored by default (returned to the caller only; audited by size + hash). Busy-state is heuristic only and never used to authorize anything.
- No `send_input` in v1; `allowInputInjection` stays false.

## 9. Audit, retention, erasure [R10]
- audit(seq, ts, agentId, sessionId, op, targetId, outcome, errorCode, hash=SHA-256(prev_hash||canonical_row)). Detects accidental/partial tampering only. Audit rows contain metadata (ids, sizes, hashes), never payload bodies or terminal content.
- Retention: payload bodies purged 30 d after terminal state; idem rows 24 h; audit 180 d. Logical deletion = SQL delete + `PRAGMA secure_delete=ON`; physical erasure of WAL/backups is NOT guaranteed (WAL checkpointed+truncated nightly; backups excluded from payload backup or encrypted — decision pending). Logs never contain payloads.
- Transaction/crash boundaries: every mutating op = one SQLite transaction (journal_mode=WAL, synchronous=FULL); response is sent only after COMMIT.

## 10. Errors
bad_request, unauthenticated, forbidden, not_found, payload_too_large, rate_limited, recipient_full, possible_secret, idempotency_conflict, duplicate_task, delegation_depth_exceeded, scope_violation, task_closed, reply_cycle, awaiting_response, lock_held, lease_lost, not_leased, expired, unsupported, permission_denied, redaction_failed, internal.

## 11. Test plan (deterministic) [R10]
- Injectable clock + ULID source; hub exposes `--test-clock`. Fault injection points: before/after COMMIT, before response write, mid-fetch, mid-ack, startup after lock, during checkpoint.
- Required tests (each with oracle): (T1) crash after commit before response, client retries same idemKey => single message, same response. (T2) same idemKey different op => idempotency_conflict. (T3) fetch seq10, don't ack, lease expires => redelivered; ack after expiry => `expired`. (T4) two sessions of one agent fetch concurrently => disjoint sets. (T5) bridge restart: new register, old superseded, inbox preserved, old token fails. (T6) token used on a second connection => unauthenticated. (T7) project fan-out snapshot: late joiner gets nothing. (T8) depth: child by non-assignee rejected; depth 3 rejected; scope widening rejected. (T9) task cancel vs complete race: exactly one terminal state. (T10) locks: overlap matrix, new-file key, generation/lease_lost, expiry takeover. (T11) startup: stale socket recovered, live socket => exit, symlinked dir refused, wrong mode refused, lock taken before unlink. (T12) limits: oversize, unterminated frame, 33rd connection, rate limits, malformed UTF-8/NUL. (T13) redaction fixtures incl. fail-closed. (T14) audit hash chain verify + detects edit. (T15) retention purge + secure_delete check on payload bytes in db file (best-effort, documented).
- Milestone 0 (spikes, no product code): S1 helper reads LOCAL_PEERPID + flock from Node; S2 Terminal.app `contents/history` AppleScript read on one tab; S3 tmux capture-pane; S4 VS Code shell-integration read of a command run in terminal (note whether claude/codex TUI output is captured). Outcomes recorded in CONTRACT before Milestone 1.
- Milestone 1 (as before, with T1-T9, T11-T12, T14): two enrolled clients register, exchange durable message, fetch+ack, restart with no loss and no double-processing in the durable consumer inbox; perms enforced; ops audited.

## 12. Ownership
Claude: hub, SQLite schema/migrations, helper, lifecycle, delivery, audit, terminal adapters, VS Code adapter spike. Codex: JSON schemas, stdio MCP bridge (one persistent process per agent session; holds token in memory; reconnect logic), test harness T1-T15, independent security review. Both: change this contract only via review.

---
STATUS: Codex review of v0.2 = REJECT (3 blockers, 9 major; all 10 earlier findings PARTIAL). Spikes S1-S4 + MCP lifecycle spike may start. Full text: CONTRACT-review-v0.2-codex.md
