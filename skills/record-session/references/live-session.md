# Assist an ongoing session

## Establish the session

Use the user's requested outputs: notes, questions, wiki context, external research, or a dashboard. A request for one output does not select all modes.

Identify the Recorder, ongoing Recording, and whether this session started it. Track successor Recording identifiers when continuous capture rolls over. Resolve capture and assistance deadlines separately from the request. State the interpretation at startup. Use the timer established by the capture procedure for an explicit recording duration. If a shared Recording makes the interpretation consequential, clarify before scheduling its stop. State a finite monitoring window when none is given. Use host-supported cancellation and waits. A skill cannot promise background work after the host ends its execution.

Keep one reader and one coordinator. They can be the same agent. Use existing native workers when available. Otherwise perform bounded work sequentially and explain the resulting update pace.

## Read efficiently

Read with `read_transcript`, the Recording identifier, and a bounded `wait` within the schema's limit. `wait` catches up to audio observed at call time. It does not wait for future speech.

Follow the continuation position returned for a long response. Reread from the start of the unsaved region and replace its provisional view. A fixed overlap can miss earlier corrections. Compare text and speaker changes, not just the highest timestamp. Periodically reconcile kept runs. Read without a speaker filter to retain provisional lines.

Pace subsequent reads with the host's wait facility. Start with roughly 10 seconds between reads and slower reads during silence. These are tuning defaults, not latency guarantees. If waits are unavailable, offer explicit refreshes rather than a busy loop.

Use `wait_for_transcription_events` for kept-run lifecycle and source-change events. Preserve its returned cursor and drain `more`. On `missed` or `begunAgain`, reconcile the Recording and run list. Deduplicate replayed work by source and operation. It is not a live-text subscription. A local event-file watcher requires an existing host adapter and the correct local store. A remote MCP connection supplies no filesystem access.

Show stale or incomplete coverage when the result says `behind this call` or `not followed here`. An empty read is not proof that the meeting ended.

## Dispatch bounded work

Batch meaningful new material. Start a worker only for an independent question or artifact that merits its cost.

| Worker | Input | Result |
|---|---|---|
| Wiki lookup | Topic or unresolved question, source window | Relevant prior knowledge with citations |
| Web research | Public question within authorized scope | Answer, URLs, date, uncertainty |
| Dashboard | Current session state and revision | Updated requested local artifact |

Give each task a session identifier, task identifier, input revision, evidence references, allowed output, and completion condition. Request a compact result. Merge results only if their source revision still applies. Cancel or replace obsolete tasks.

Keep one task active per role initially. Coalesce new input while it runs. Use a bounded queue. Limit research by unresolved questions rather than every noun spoken. Share summaries and relevant excerpts instead of the whole conversation.

For a dashboard, keep rendering separate from reasoning. Update a small state document and reuse the renderer when available. Mark provisional statements and show freshness. Keep output local unless publication is requested. Temporary content requires a verified nonpersistent display path; otherwise provide only the current conversational answer.

## Finish or recover

When capture ends, wait within the session's remaining budget for kept runs. Reconcile provisional notes against the final evidence. Report incomplete finalization if it remains pending.

Leave wiki filing to its designated writer. Do not race the background ingester. A live dashboard is not the canonical wiki.

On disconnect, mark the view stale and retry with backoff within the session's limit. After restart, resolve the Recording and kept runs again. Treat cursors as hints until the server confirms continuity.

At the stop condition, stop owned workers and report capture state, unresolved work, and artifact paths. Stop recording only when the user's instruction includes it. Preserve a minimal checkpoint only when persistence is permitted.

Keep source references for derived artifact items. On censorship, removal, or changed evidence, invalidate affected items and pending tasks. Reconcile the artifact before accepting late worker results. After assistance ends, saved copies receive no further updates unless a runtime explicitly maintains them.
