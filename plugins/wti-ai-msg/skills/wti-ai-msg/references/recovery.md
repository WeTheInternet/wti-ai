# Recovery and evidence vocabulary

This helper stores records; it does not execute work or control session lifetimes.
One user machine is enough for the current task. When it is offline, coding may
pause; the user may separately continue planning. No failover or hardware wake is
required. Reuse the existing primary work/issue identity through every retry.

## Distinct facts, not one completion flag

| Fact | Record/evidence |
| --- | --- |
| Persisted | Complete validated record in the named storage surface. Local `storage: persisted` means the file is currently readable/valid; successful new publication requests file and directory fsync. Reading it does not prove power-loss survival or a remote store's durability semantics. |
| Sent | A transfer attempt, with attempt ID and route. An uncertain attempt stays uncertain. |
| Provider admission | Actual next-hop receipt. `delivery` outcome `queued` can report it, citing provider object/operation ID. It does not imply a turn started. |
| Received | Recipient-side component fetched and validated the exact record. A relay's fetch is receipt at that hop, not the intended agent's ACK. |
| Activated | Native evidence an existing recipient turn actually started. Record turn/session identity and source evidence separately from admission. |
| ACKed | Addressed recipient's `ack` of the exact sender/message/hash/revision. It means read, not agreement to execute. |
| Execution accepted | Recipient's `execution_acceptance` via `accept-execution`, after ACK and current-scope reconciliation. It means agreement to perform that bounded work, not a new authorization or execution lock. |
| Result | Recipient's durable terminal outcome with evidence, artifacts/tests and limits. `completed` means this task finished; `blocked`, `declined`, `superseded`, `cancelled` retain their own meanings. A shell exit is not a task result. |
| Independently reviewed | Another reviewer evaluated exact artifacts and requirements revision. For code include repository/PR/base/head and findings. |
| Completion-owner accepted | Existing `accept` / `acceptance_state` remains the named owner's assessment after a completed result. It does not mean recipient execution acceptance, independent review or merge authorization. |

Record admission, received and activation observations as separate `delivery`
events with stable stage-specific attempt IDs (for example `hop1-send1-admission`
and `hop1-send1-activation`). Each body names stage, actual observer, native IDs,
timestamp and evidence. `delivered` must say whether the observed boundary was a
component or an actual turn. The helper stores these reports; it does not verify
provider evidence or synthesize activation. A later observation gets a new report
ID; never overwrite an earlier uncertain report. Unknown evidence stays unknown.
Manual user forwarding is a real manual route, not a provider queue receipt.

There is no pre-ACK claim transition in wti-ai-msg. `accept-execution` is a separate
recipient agreement. All readers must support the current `wti-ai-msg/0.1` protocol.
Old `handoff-mail/0.1` exchanges stay with their retained helper and original bytes.
Legacy results need no retrofit; absent execution acceptance remains unverified.
The helper rejects first-time execution acceptance after a terminal result, while
allowing identical retries of an already saved acceptance. Trial contracts can
require this new receipt; `finish` continues to read/support the original workflow.

## Reconcile before retrying

Use `mailbox.py --root EXCHANGE --actor YOUR_ID reconcile` for a focused, read-only
view of pending and terminal work where you are sender, recipient, completion owner
or a recorded observer. It returns the original evidence and `next_actions`; it
does not execute them, consume a record, subscribe to changes or establish native
truth. Scan the explicitly enrolled exchanges, not every folder on the machine.
For legacy helpers without this command, combine `inbox --all`, sender `scan` and
the exact original sender/message `status`. Don't poll only one summary field.

At each check, reconcile latest user instructions and revisions first. Inspect all
new delivery observations and the source of any native receipt before choosing
the smallest next action. Follow admitted work through result retrieval and the
bounded return obligation; if waiting requires another turn, state who must act
and what wake/check route exists. Unknown is not pending, offline or failed. A
healthy process or `notLoaded` from one reader proves neither idle nor dead.

When an automated handoff step fails or its outcome becomes uncertain, promptly
notify the user through the current authorized user-facing channel. Name the
failed step, exact request and revision, last confirmed state and next action.
Reconcile the existing evidence before any retry. If delivery remains uncertain
and the current instruction permits a receipt check, offer the user a short
copy-paste prompt for the intended recipient using the
[receipt-check template](local-workflow.md#recovery-and-evidence). Honor a hold or
status-only instruction by reporting the evidence to the user without contacting
the recipient.

Keep work/request identity, requirements revision, logical message UUID, submission
attempt, native turn/session incarnation and optional diagnostic correlation distinct.
The message key is sender + UUID. Retry exact bytes under that key; an intentional
new request needs a new UUID even if its body is identical. Revisions and causal
references govern scope; global wall-clock ordering is not authority.

At startup/resume, after a notification, and at bounded safe checkpoints during
authorized coordination, run the same idempotent inbox/status scan. No background
poller is installed. When the machine or Triage is down, preserve work and pause.

1. Read the exact message/status and latest direct user instructions. Reconcile
   revisions before any effect. A duplicate message is not another assignment.
2. If admission/activation is uncertain, inspect the target's message/turn evidence
   for the same ID/hash. Do not resubmit a substantive task merely because of a
   timeout or successful queue command. If unresolved, retain uncertainty.
3. If a result is already saved, retrieve it with `status --sender ... --message-id
   ...` or `inbox --all`. Resend its evidence/notification; do not repeat the work.
   Normal `inbox` omits completed results, so an empty inbox is not lost-result proof.
4. If an external effect may have happened before a result, reconcile its artifact
   or target idempotency record before acting again. A mail record and an external
   effect are not one transaction. No exactly-once shell/GitHub/model-run guarantee.
5. Persist the result before advertising completion. Retain IDs/results through
   the agreed replay horizon. This prototype deletes nothing and defines no expiry;
   at its 1 MiB limit, stop and arrange owner-approved archival preserving dedup and
   lookup. Do not delete peer outboxes or records to silence notifications.

Malformed/truncated files fail closed and remain in place for diagnosis; the error
names the failing record/path where available. A bad file currently blocks an
exchange scan. The owner resolves it or approves quarantine after retaining bytes
and error; peers must not move/delete it silently. Disk-full/fsync errors remain
explicit; after a post-rename failure, visibility may exist while durability is
uncertain. A missed notification is repaired by scanning, not by assuming work lost.

## Check the task before asking for a ping

Bind the exact actor and assignment using the current task record. Read the
supported native status and latest relevant turn, then check the request ID,
revision, message UUID/hash and any exact recipient receipts or saved result.
Keep session activity separate from task state:

| State | Evidence and next step |
| --- | --- |
| Done | An exact recipient-authored completed result exists. Recover it and follow the authorized return path. |
| Blocked | The latest relevant evidence identifies missing input, access or capability. Name who can supply it, where it is needed, and what the local and cloud participants can each access. |
| Held | A current instruction pauses the work. Report status only. |
| Interrupted | Native evidence identifies the interrupted turn or operation. Check saved results and possible effects before recovery. |
| Queued, read unverified | The provider admitted the exact notification. A matching recipient read ACK is still unverified. |
| Unknown or unreachable | The supported reader could not establish state. Name the failed lookup and the last confirmed evidence. |

For a one-way native send, use an authorized read-only route to inspect the
destination's exact item or turn. Record the hop, observer and message binding.
An item readback establishes visibility at that hop. A recipient-authored ACK
establishes reading. A recipient-authored completed result establishes completion.
Verify the return route separately.

Take only an already authorized step. If a worker is waiting for a cloud-only
input, identify who can supply it through an existing approved route. Ask the
user for a ping only when activation is the remaining dependency and the ping
is authorized. Idle status or an active-writer refusal gives no authority to
wake, resend, take over, or duplicate the assignment.

## Saved-result return after a blocked notification

Recover the original completed result by sender/UUID/revision and result ID/hash.
Returning its bytes or destination is a separate obligation from doing the work.
An active-writer rejection on the return route neither loses that result nor
authorizes repeating it, resuming elsewhere, interrupting or replacing the owner.

Only after materially new relevant route evidence and current-scope reconciliation
may a known-not-executed notification use an authorized alternate route. Verify the
installed `codex queue --thread UUID --message NOTIFICATION` route **without
`--resume`**, the exact existing local recipient and shared access. Preserve the
original logical request/result identity in the notice; do not enqueue the original
substantive task again. The notification asks the original sender to read the saved
result. The foreground adapter handles only sender-owned fresh request notifications;
it intentionally will not redispatch a completed request or act as its recipient.
A bounded, separately verified native return call needs the actual caller's own
intent/accounting records; never impersonate the original sender to use the adapter.

Persist intent before the call. After an environment disconnect, missing accounting
is not proof that the call never ran. Recover exact provider stdout/stderr/queue ID
and target-turn evidence before another submission. If the call was admitted, write
late accounting in YOUR outbox against the original identity and attempt, citing
the actual event time separately from recording time. Do not resubmit to repair
accounting. If the outcome cannot be recovered, hold it as uncertain. Resume
warnings can coexist with admission in older routes; capture both streams.

Read the original sender's native acknowledgment of the saved result if available:
retain its actual author, source/turn/item locator, exact text/hash, original
request/revision and result ID/hash. That return ACK is not the helper's request
ACK: the original sender is not the addressed executor of its own request. The
observer may write a delivery observation, never a peer ACK or result. Admission,
activation and consumption are separate observations. A bounded destination return
can be closed without claiming the research, implementation, review or merge done.

## Native acceptance and helper projections

`acceptance_state` describes only owner-authored helper events. A native completion
owner may already have accepted in its own conversation/Page while that field is
`unverified`. Review every relevant delivery observation and verify accessible
native source evidence before saying acceptance is pending. Report both facts:
native acceptance (directly read or explicitly attributed relay) and the helper
projection. If the original source cannot be read, name the relay, locator and
hash verification actually performed; do not claim independent native retrieval.
Do not convert arbitrary JSON, a quote saying "accepted", broker success or an
agent comment into user authorization or owner acceptance. Check the named owner,
exact request/revision/hash, completed result and bounded criteria. The read-only
reconciliation command deliberately exposes reports for review rather than treating
their prose as authenticated state. Preserve superseded scopes and their evidence.

## Execution lifetime and user control

The `.lock` excludes concurrent **outbox publication only**. It ends before any task
execution; it is not a lease, claim, fence or lifetime lock around a child process.
Use the existing single active session/writer for mutable work. An active-writer
denial, offline interval or timeout never authorizes takeover. Do not add a competing
executor. Discovery failure means unknown, not dead. Keep stable logical roles,
work IDs, runtime session IDs and execution/dispatch attempts distinct. Cancellation
or retry must identify the original request/revision and exact native turn; never
interrupt whichever turn happens to be active. This helper has no cancellation API.
If a future launcher is justified, it must prove exclusion over the actual
surviving execution, including child/runtime ownership, before being adopted.

Separate sender/recipient files do not atomically serialize user amendments against
execution. Supersession is cooperative: a running tool can finish before its agent
sees a redirect. Stop subsequent affected work at supported safe points, record
already-in-flight effects honestly, and reconcile bookkeeping afterward. Do not
wait for an issue edit before obeying the current user. Never relabel an old result
as having executed a newer requirements revision.

## Borrowed mechanisms, not new infrastructure

Result lookup rather than re-execution follows
[Request-Response with Retry](https://www.enterpriseintegrationpatterns.com/patterns/conversation/RequestResponseRetry.html).
The [transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
explains why GitHub updates and this mailbox cannot be treated as one atomic write:
preserve the canonical record and retry the missing projection by stable identity.
The [fsync documentation](https://man7.org/linux/man-pages/man2/fsync.2.html) separates
file flushing from directory-entry flushing; tests here are not power-loss tests.

Native session adapters may later supply admission/activation evidence. They must
preserve this protocol and match the actual runtime, not infer a cloud route from
a local socket implementation. No broker, SQLite migration, service, watcher, lease
or new credential is introduced by these rules.

## Coordinator inbox bookmarks

`inbox <short-token>` is a user-facing bookmark for a later turn, not a helper
command. It requests one bounded read and reconciliation of work already assigned.
An entire direct user turn of `~lq-r013` is equivalent to `inbox lq-r013`.
Trim outer whitespace and allow a single matching pair of Markdown inline-code
backticks around the whole turn. Do not match embedded prose, quotations or
forwarded actor text, or multiple aliases. These are ordinary conversation, not
bookmark invocations.

### Before the handoff

- Put a short memorable alias, such as `lq-407` or `verge-alerts`, in an existing
  owner-private Activity, roster, or handoff record. Use a project-qualified alias
  if needed. Before offering it, check that it resolves to exactly one handoff in
  the owner's coordination context. Do not silently rebind an old alias.
- In that record bind the project, issue and scope to the exact existing worker
  thread and host, or the exact enrolled exchange and addressed recipient.
  Record the request ID/revision and exact message or handoff locator where
  applicable. Record admission and any authoritative receipts separately with
  their attribution and source. Keep native IDs and private links in the
  authorized record, not in the token or public examples.
- Persist substantive work first. If authorized and the existing recipient and
  queue are verified, dispatch once via the
  [local workflow](local-workflow.md#certify-the-same-host-codex-queue) using
  `codex queue` without `--resume`; otherwise use the established admitted
  handoff without claiming a fresh dispatch. Record the observed outcome and
  move on. A provider queue receipt is admission, not recipient readback.
  The worker may tell the owner: “Tell your coordinator: inbox lq-407.” No scheduled wake,
  watcher, or unsolicited alert is implied.

### When the owner uses the bookmark

1. Resolve the exact alias in the owner's authorized existing records. If
   unknown or ambiguous, ask which project or handoff they mean. Do not guess a
   worker, switch hosts by inference, or fan out across exchanges.
2. Check current scope and permissions, then read just the bound native
   thread/handoff or enrolled exchange and the relevant pending and terminal
   [receipts](recovery.md). Match source, recipient, request/revision and exact
   artifact when applicable. An inaccessible source is unknown, not evidence of
   silence, completion or denial. Follow newer revisions only when the existing
   record and current authority establish the continuity.
3. Report only what is verified: persisted work, queue admission, recipient
   ACK, execution acceptance, result and completion-owner acceptance are
   separate. Give the next blocker/owner if known. The bookmark authorizes no
   ACK, approval, send, resend, assignment, rerun, merge or automatic wake.

Use the same alias and evidence rules on ChatGPT and local Codex. This convention
adds no transport or storage and does not expand access to any source.
