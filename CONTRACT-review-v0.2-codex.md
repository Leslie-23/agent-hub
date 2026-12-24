**Verdict: reject v0.2 as an implementation contract.** It improves v0.1 substantially, but several rules contradict each other. Read-only review completed; nothing edited.

| Finding | Status | Why |
|---|---|---|
| R1 | PARTIAL | Same-UID boundary is clearer, but label-based takeover and undefined approval inheritance still undermine identity. |
| R2 | PARTIAL | Persistent bridge is specified; actual host lifecycle, reconnect ownership, and the incompatible CLI token path remain unresolved. |
| R3 | PARTIAL | Per-recipient deliveries fix cursor loss; session supersession, stale acknowledgments, and expiry rules conflict. |
| R4 | PARTIAL | Transactional replay is improved; agent-scoped replay of session-bound operations and post-retention behavior are undefined. |
| R5 | PARTIAL | Parent validation exists, but unrestricted roots bypass depth and cancellation lacks complete authorization/transition rules. |
| R6 | PARTIAL | Overlap and generations help; agent-owned locks permit replacement-session interference, and nested nonexistent paths fail canonicalization. |
| R7 | PARTIAL | Helper selected provisionally; descriptor transfer and lifetime lock ownership remain undesigned and untested. |
| R8 | PARTIAL | Enrollment improves, but identifiers can be reused and “unparseable region” has no operational definition. |
| R9 | PARTIAL | Limits improve; executable schemas and operation authorization remain unspecified, and response sizes violate framing limits. |
| R10 | PARTIAL | Deterministic tests are proposed, but some contradict the protocol and several critical crash/security oracles remain absent. |

Numbered findings below include new contradictions and unresolved defects exposed by v0.2.

1. **Blocker — Session model contradicts delivery ownership (§1, §5, T4–T6).** Registration supersedes the old session and T5 invalidates its token; T4 nevertheless requires two sessions of one agent fetching concurrently. Stale-ack wording also conflicts with “already acked => ok.”  
   **Fix:** choose one active session per agent or explicit concurrent sessions. Define atomic supersession, in-flight request fencing, lease transfer/release, and acknowledgment ownership. Distinguish **delivery lease expiry** from **message expiry**; rewrite T3 accordingly.

2. **Blocker — Agent-scoped idempotency cannot blindly replay session-bound results (§4).** A replacement session retrying a committed `fetch` can receive an old response without obtaining its leases. Renewals and other ownership-sensitive operations have analogous problems. `opHash` normalization is unspecified; including the new token would break reconnect replay. After 24 hours, permanent message uniqueness and deleted replay records diverge.  
   **Fix:** specify replay scope per operation, canonical business-input hashing excluding authentication/envelope fields, authorization before replay, and lease-aware fetch recovery. Define behavior after retention and limit “exactly-once recording” to its actual guarantee window.

3. **Blocker — CLI administration is internally impossible as written (§1, §6–8).** `hubctl` is read-only unless borrowing a token, but borrowed tokens are connection-bound and memory-only; passing one through a file violates both rules. No valid authority path exists for approval, revocation, root registration, or enrollment. A TTY plus `--user` is not proof of human authorization against an agent with terminal access.  
   **Fix:** define a separate administrative capability and concrete user approval mechanism; remove `--as-session` or route narrowly authorized requests through the owning bridge.

4. **Major — Labels are takeover credentials (§1).** Matching `(agentKind,label,project)` supersedes an existing session and inherits its inbox. Accidental duplicate labels suffice; approval inheritance and revival after agent revocation are unspecified.  
   **Fix:** use a server-issued durable agent identifier with an explicit reconnect credential or approved replacement procedure. Labels remain display metadata; revocation must survive re-registration.

5. **Major — Fan-out membership silently becomes presence (§5).** Inactive project members receive direct messages but disappear from project broadcasts. Snapshot atomicity, all-or-nothing behavior when one inbox is full, and authorization to join projects are undefined.  
   **Fix:** snapshot durable authorized membership transactionally, or explicitly name this “online broadcast.” Specify capacity failure semantics and tests for heartbeat, membership, and concurrent-send boundaries.

6. **Major — Root loophole is unacceptable as a delegation-depth control (§6).** Three open roots per agent does not bound sequential delegation or chains across agents; fresh identities further evade it. Documentation acknowledges the bypass but does not mitigate it. Task transition actors, message-to-state coupling, and deadline precedence are also missing.  
   **Fix:** require an authorized root capability and inherited execution context, or explicitly downgrade depth to advisory and add enforceable global budgets. Define actor-authorized transitions, atomic task/event recording, and deadline checks at mutation time.

7. **Major — Native helper lifecycle is unspecified (§1–2).** A helper cannot use a parent’s numeric fd without explicit inheritance/transfer. A short-lived helper cannot retain the singleton lock after its final owning descriptor closes. Helper death could otherwise leave a serving hub without exclusion. Token-only fallback does not solve missing `flock`.  
   **Fix:** specify descriptor passing and lock ownership through shutdown/crash, including helper failure. S1 must test two competing hubs, helper death, hub death, and accepted-socket peer identification—not merely successful calls.

8. **Major — Persistent MCP process is a design assumption, not a verified session guarantee (§1, §12).** Official documentation confirms command-launched local STDIO servers. My understanding is that these normally serve multiple calls through a maintained connection; however, I could not verify the installed host’s exact process lifetime or a one-process-per-conversation guarantee across resume, reconnect, or multiple threads. The documentation does not establish that mapping. [Official MCP documentation](https://learn.chatgpt.com/docs/extend/mcp)  
   **Fix:** define hub sessions by bridge connection lifetime, independent of conversation identity. Add a host lifecycle spike covering repeated calls, idle periods, concurrent conversations, restart, and resume.

9. **Major — Lock ownership is insufficiently fenced (§7).** Ownership by `agentId` lets a replacement session interfere with an old holder. Stale-generation release behavior is unspecified. `realpath(dirname)` fails when multiple parent directories do not yet exist; “re-check before write” still leaves a race.  
   **Fix:** require `(session/epoch, lockId, generation)` for renew/release; define takeover handling and nearest-existing-ancestor canonicalization. Explicitly retain the advisory limitation: checking cannot fence filesystem writes.

10. **Major — Redaction promises exceed the specified mechanism (§8).** Pattern matching can fail closed on execution/parser errors, but cannot reliably detect arbitrary secrets or every “unparseable region.” Truncation, escape sequences, and split private-key blocks need defined handling. Enrollment generation alone does not prevent reused backend identities matching an old enrollment.  
    **Fix:** specify normalization, boundary handling, bounded capture, parser failure conditions, and backend lifetime identifiers. Describe secret detection as best-effort; test split/truncated/encoded inputs and terminal/server replacement.

11. **Major — Wire limits and replay storage conflict (§3–5, §8–9).** Fifty 32-KiB messages and a 256-KiB terminal capture cannot fit a 64-KiB response frame. Since fetch mutates leases, generic replay storage may persist complete payload responses, despite unclear retention ownership.  
    **Fix:** impose response byte budgets with pagination/chunking; explicitly define replay contents and purge behavior. Add slow-reader/output-buffer limits and classify heartbeat/fetch/administration under the quota and idempotency rules.

12. **Major — Acceptance tests still lack decisive coverage (§9–11).** Missing cases include supersession during mutation, retry after replay expiry, fan-out capacity rollback, administrative authorization, helper failure, and audit failure atomicity. Purging an audit prefix also needs a retained chain anchor; message retention needs a terminal-state rule across multiple deliveries.  
    **Fix:** add these oracles, require mutation/audit atomicity, and define retention anchors. A durable inbox test must atomically record its test effect with deduplication; an ID table alone proves no external-effect guarantee.

**Milestone 0 spikes can start independently**, as isolated experiments—not implementation approval. Strengthen S1 and add the MCP lifecycle spike above; terminal spikes need explicitly enrolled, non-sensitive test terminals. I ran no spikes under this read-only request.