# Foreground local workflow

Use this only for an existing, authorized `codex/local/<UUID>` recipient whose
access to this exact exchange and helper has been verified. It does not create a
session, guess a remote endpoint, install a service or poll with a model. Canonical
roles/assignments stay in the existing hubs. The operator supplies the route; this
is not a new registry. Keep each logical message in ONE declared exchange.

`dispatch.py` is an optional adapter around `mailbox.py`; both use `wti-ai-msg/0.1`.
A scan gives state-derived next actions without consuming any records. Each command
reads a fresh exchange snapshot; dispatch rechecks immediately before recording
intent. This is cooperative reconciliation, not an atomic scope/execution fence.
It writes only its own sender's `delivery` records, and never writes peer ACKs,
results or completion acceptance. A relay acting for another sender uses its own
delivery record through `mailbox.py`; the dispatcher deliberately supports only
the sender's own messages. Never clear `CODEX_THREAD_ID` to impersonate a sender.

## Certify the same-host Codex queue

A ChatGPT coordinator can use this route only through an authorized executor on
the computer that owns the recipient's session, running under the correct
Codex account. A host-aware read must match the existing UUID, host and workspace.
A different machine, an unrelated daemon, or a session name alone is not proof.
Recheck after changing the host, account, session or CLI build.

1. Check the installed `codex --version` and `codex queue --help`. For the first
   live proof, queue one explicitly authorized, fresh nonce-only ping from the
   verified workspace. Use the verified binary and exact UUID. Do not use
   `--resume`, change modes or touch the target terminal:
   ```bash
   /ABS/verified/codex queue --thread UUID --message 'Bot(Coordinator, Dot): Echo ACK <fresh nonce> only.'
   ```
2. Record the explicit queue receipt as admission. Independently read the
   recipient's exact native thread for the ping and its fresh nonce echo. The
   echo proves delivery to that session; it does not prove wake from offline,
   behavior under a different active writer, or support on another host. If
   admission or readback is uncertain, do not retry or switch to resume.
3. Keep the evidence in the private role/route record: exact host and session,
   CLI version, date, no-resume, queue receipt and recipient-authored ACK. Keep
   real IDs and receipts out of skill packages. Prefer the adapter below for
   substantive work: persist the assignment first and queue its locator. If
   the shared exchange is not verified, use an authorized, reachable private
   handoff as the durable source and queue only a concise notice or reference
   in the existing session. Never let a queue receipt stand in for a mailbox ACK,
   execution acceptance, or result.

A connector refusal explicitly due to an active writer is not evidence that
Codex's separate queue is unavailable. Do not retry the refused connector,
circumvent a policy denial, or send a second copy of work whose admission is
uncertain. No queue mode guarantees activation or installs a watcher.

## Read, select, dispatch once

1. At sender startup/resume or a requested handoff, scan only the named exchange.
   Use `mailbox.py reconcile` for incoming/outgoing/owned/observed work, including
   terminal returns; `inbox` alone hides completed messages. See [recovery](recovery.md).
2. Reconcile the current user instruction and request revision. For an eligible
   message, confirm the intended existing session, installed CLI path, target cwd,
   current observed state, shared-file access and separately verified queue-without-resume
   compatibility. Read-only native session tools or
   an authorized coordinator's supported host-aware reader can supply that observation. Do not
   substitute a stale directory entry or `notLoaded` for idle/offline evidence.
   Unknown stays deferred. A known busy existing owner may receive queued input
   through the verified non-resuming route; do not take over or interrupt it.
3. Pass the exact sender, UUID and hash from scan to `once`. This submits ONE
   `codex queue --thread <UUID> --message <notification>` using argv, WITHOUT `--resume`,
   the existing session's model and no `--remote`, config changes or credentials.
   The notification names the exact outbox, message UUID and hash. Read the
   request ID and full payload from that record.
   This can consume quota by starting a turn. It requires authorization for the
   particular existing recipient; a skill does not grant that authority.
4. Scan again when the recipient responds or at a later authorized reconciliation.
   Read its actual outbox; completed work remains recoverable even after lost
   notifications. Observe native activation independently if a supported reader is
   available. Inspect native return/owner evidence as well as helper fields.
   File receipts demonstrate recipient processing but do not invent a
   native provider/turn receipt. The completion owner reviews and explicitly
   `accept`s; the dispatcher never does that automatically.

Commands below are templates; use actual absolute paths and discovered identities.
No daemon, timer, hook, skill install or permissions grant is required to load the
skill by path. No automatic scanning happens while nobody invokes the helper.
Both commands also accept `WTI_AI_MSG_DIR` as the existing exchange directory when
`--root` is omitted. An explicit `--root` overrides it; neither form creates the
directory, proves shared access or grants permissions.

```bash
python3 /ABS/skills/wti-ai-msg/scripts/dispatch.py --root EXCHANGE --actor SENDER scan
python3 /ABS/skills/wti-ai-msg/scripts/dispatch.py --root EXCHANGE --actor SENDER once --message-id UUID --message-sha256 SHA256 --preflight-file /ABS/preflight.json --codex /ABS/installed-codex --cwd /ABS/existing-target-cwd --scope-current
python3 /ABS/skills/wti-ai-msg/scripts/mailbox.py --root EXCHANGE --actor RECIPIENT reconcile
python3 /ABS/skills/wti-ai-msg/scripts/mailbox.py --root EXCHANGE --actor OWNER status --sender SENDER --message-id UUID
python3 /ABS/skills/wti-ai-msg/scripts/mailbox.py --root EXCHANGE --actor OWNER accept --sender SENDER --message-id UUID --text 'Verified exact result against the named criteria; evidence ...'
```

Preflight JSON lives outside the exchange (which contains only actor `*.md`
outboxes). It is an operator-authored observation, not authentication. Required
fields, with a real timezone timestamp no older than five minutes:

```json
{
  "recipient": "codex/local/RECIPIENT-UUID",
  "state": "idle",
  "observed_at": "2026-11-08T16:00:00+00:00",
  "source": "supported thread reader actually used",
  "reference": "saved exact reader evidence; current route and scope checked",
  "shared_exchange": "/var/tmp/gpt/exchanges/EXCHANGE",
  "queue_without_resume_evidence": "exact installed-version/route compatibility evidence, independently checked"
}
```

`--scope-current` attests that the caller reconciled scope. The code cannot see
conversations, validate the operator's route assertion or enforce latest-user-instruction
priority. A v0.2.0 preflight lacking `queue_without_resume_evidence` must be refreshed;
do not copy a claim from this example. A stale-read race can
still happen after preflight; recipient rechecks remain mandatory. The adapter
holds its dispatch lock across the queue subprocess, not the recipient's eventual
model/tools. It is not an execution lease or a guarantee of exactly-once effects.

## Recovery and evidence

Before queueing, the adapter fsyncs an `intent` delivery record in the existing
sender outbox. It holds a separate sender-owned `.dispatch.lock` until queue returns
or the 20-second client timeout expires. A crash even before actual submission
leaves uncertainty: availability is sacrificed rather than risking duplicate work.
Concurrent invocations fail or observe the retained intent. A saved provider reply
has a separate event. Disk-full before intent prevents queue; after queue, intent
still prevents a blind retry. Do not delete intent/lock/history to force another send.

If saving a provider reply fails, the command exits nonzero and includes
`recovery_evidence` in its JSON stderr: exact actor/message/hash, request revision,
recipient, original attempt ID, outcome and delivery body with lossless provider
streams. Preserve that output privately. `storage: unverified` means accounting
may be absent or may have been replaced before a later fsync failed. Read the
existing outbox first. Once storage is available, the original sender may append
only the missing delivery record using that same attempt ID/body. Decode
`recovery_evidence.body` as a JSON string and write its exact UTF-8 bytes to a
private file without adding a newline. Pass that path to
`mailbox.py delivery --body-file PATH` with the saved attempt ID and outcome.
An identical retry is idempotent. If the record still exceeds the outbox limit,
retain the evidence privately and report accounting as blocked. Do not rerun
queue, create a new message or fabricate receipt.
The fallback itself is not durable unless the caller retains it; a process/host
failure can still leave only the original intent for reconciliation.

An explicit `Queued message ... for thread ...` reply records admission. Exit zero
or empty stderr proves neither activation nor ACK. Older `--resume` routes can fail
to resume while queue succeeds. v0.2.1 does not request resume. An active-writer error
or unknown reply preserves raw evidence (including timeout streams as base64)
and requires reconciliation; absence of a receipt is NOT proof of non-admission.
The command sends no cancellation or interruption to the target.

After a timeout, promptly report uncertainty. Keep the original request ID,
revision, message UUID/hash and uncertain attempt. Reconcile independently of
the send call with read-only `reconcile` / exact-message `status` and any already
accessible provider or recipient evidence. A later idle observation leaves the
attempt uncertain. The durable request remains available for the recipient to
read at a safe boundary even if the optional wake is unverified.

Report written mail, provider queue admission, a native turn starting, read-ACK,
execution acceptance and completion separately. Use recipient-authored evidence
bound to the original sender, recipient, request ID/revision and message UUID/hash
for read, acceptance or completion as applicable. Older revisions, other UUIDs
and observer reports leave those stages unverified for this message. A late
exact ACK establishes reading while the original attempt, queue admission and
activation retain their own evidence.

Follow the latest direct user instruction before taking any action. For
status-only, hold or “do not message” instructions, report from read-only
evidence and skip queueing, waking and receipt prompts or relays. An ACK for
superseded scope remains evidence of reading that revision.

If receipt remains uncertain and current instructions permit a receipt query,
tell the user plainly and offer one short prompt for the intended existing
recipient. Fill every placeholder with
the exact record and a recipient-accessible locator (not a sender-local path for
remote chat):

```text
At a safe boundary, check message UUID from SENDER, request REQUEST rev REVISION, at REACHABLE_LOCATOR. Confirm whether you read it or already saved a result; return that result if present. Do not restart work or resend it.
```

This asks for receipt clarification, not another assignment or automatic retry.
Keep the original ID/body and uncertainty until recipient evidence arrives. A
user-relayed prompt is a fallback, not proof of delivery or permission to interrupt.

`scan` exposes persistence, provider admission, activation observations, recipient
ACK, execution agreement, result and owner acceptance separately. Its `next_action`:

| Value | Meaning |
| --- | --- |
| eligible_for_preflight | No recorded send/ACK/result; scope still needs human/agent reconciliation |
| deferred_unknown | `once` preflight could not establish current state; request unchanged |
| reconcile_scope | Higher request revision exists; don't execute the old scope |
| reconcile_delivery_no_resend | Some delivery/intent evidence exists; inspect target/provider first |
| await_result | Recipient ACK exists; no repeat execution notification |
| recover_saved_result | Read saved result, delivery/native evidence and actual outcome; never redispatch work |
| accepted | Owner acceptance already saved; no repeat work |

There is deliberately no timed retry or force flag. For uncertain or admitted
submissions, inspect the exact target/message ID, provider evidence and saved
results. If a notification is still needed and the user authorizes a re-ping,
use one verified route to the exact recipient that supports safe deduplication
of the notification. Reference the same mailbox UUID/hash and request ID/revision
and record the retry as a separate attempt while retaining the original uncertainty.
Send only a reminder to check the durable mail. Idle status alone cannot justify
a replay. If safe re-notification is unavailable, report the blocked retry and
the remaining uncertainty. The
foreground adapter does not automate this exceptional recovery. A new scope
gets a new message/revision only under current authority.
For an already-completed request's return notification and late own accounting,
follow [saved-result recovery](recovery.md#saved-result-return-after-a-blocked-notification).
Do not interpret `recover_saved_result` or helper `unverified` as proof that a native
completion-owner acceptance is absent.

To attach a native activation observation, use `observe-activation --message-id UUID
--evidence-file /ABS/activation.json` with the common `--root`/`--actor` arguments.
Required fields: `recipient`, `message_id`, `message_sha256`, `source`, `turn_id`,
`observed_at` (timezone required), `detail`. Bind the exact notification to the
observed native turn; a later unrelated turn is insufficient. The helper validates
binding and records the observer's assertion, not the external truth. It cannot
manufacture a recipient ACK or convert native replies into peer-authored files.
Keep native-only replies as attributed external evidence when no peer outbox exists.

## Smallest writable scope

In addition to [mailbox write scope](write-scope.md), `once` needs create/read/write/
flock on `SENDER_FILENAME.dispatch.lock` in the same exchange. It keeps this stable
lock inode; never replace or unlink an in-use lock. The mailbox still needs its
own `.lock`, random `.mail-*` files, replace of its OWN outbox and directory fsync.
`scan` only reads. `observe-activation` uses the mailbox's normal write footprint.
Prefer approval of the exact command, not a broad peer-writable directory grant.
No chmod, ACL change, socket access or permission expansion is performed by it.
Same-UID ownership is cooperative. See [environment](environment.md).

The supported queue behavior is documented in
[Codex developer commands](https://learn.chatgpt.com/docs/developer-commands#codex-queue).
Actual local compatibility must be established separately for the selected install
and recipient; older source experiments and labels are not universal route evidence.

For a coordinator alias in an owner turn, see [inbox bookmarks](recovery.md#coordinator-inbox-bookmarks).
