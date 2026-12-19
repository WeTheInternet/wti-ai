# Clickable notifications from cloud agents

Use this for a completed, time-sensitive handoff or a blocker requiring the
operator, not routine updates. Report routine progress in the existing agent
ledger. Use the established coordinator or an already authorized notification
channel; do not contact the operator on a new channel or have workers ping
one another just to make an alert. One meaningful event gets one notification.

1. Record the exact blocked decision or ready-to-review artifact in the agent's
   own conversation. Give the operator one clear next action; keep personal
   details and privileged command text out of preview text.
2. For a cloud Codex agent, use the exact native conversation ID verified by a
   supported Codex thread read. Include a labeled link such as
   `[Open in Codex](codex://threads/<thread-id>?hostId=durable)`.
   Use `hostId=local` only for a verified native local Codex conversation, never
   as a guess or as a way to focus an existing terminal process. Do not relabel
   an arbitrary ChatGPT conversation ID as a Codex ID. When available, preserve
   a verified first-party HTTPS link as the fallback for clients that strip
   custom schemes. Do not fabricate an HTTPS link from a native ID.
3. A custom URI opens a conversation; it does not prove the user can reply to
   the running agent through the current client. When the app can display but
   cannot send to that session, say where to reply, or route through the
   coordinator carrying the original conversation link. Record delivery,
   opened destination, and recipient ACK separately.
4. Use a persistent, user-action notification only for a real stop that needs
   a decision, approval, or input. Other meaningful results can use a normal
   update. Deduplicate by request and decision revision, and clear only when
   resolved, not when merely clicked. If there is no supported alert surface,
   leave the tagged handoff in the authorized ledger and report that no
   clickable alert was sent.

**Different target:** A local CLI already running in a terminal may need the
[verified desktop alert route](desktop-alert-routing.md). A remote agent
cannot focus a local terminal on its own. Opening a Codex conversation in the
app is not the same as focusing the local tab.
