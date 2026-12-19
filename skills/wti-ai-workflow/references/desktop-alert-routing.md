# Desktop alerts that return to an existing terminal tab

Use this for a real blocker where the operator needs to reach an existing
interactive terminal, not to wake a worker or approve an action. Send one
alert per request; routine progress belongs in the ledger. A click, tab focus,
user approval, and command start are four separate observations.

## Choose and verify the target

On GNOME/Ptyxis, first verify the current desktop session, application desktop
ID (for Ptyxis, `org.gnome.Ptyxis`), accessible window and unique operator-chosen
tab title. Query the existing application, not an arbitrary matching process.
Use its session-bus PID and AT-SPI frame/tab observations. Order tabs by distinct
visible positions, not accessibility object order. Match the selected tab to
the current window title. Stop for multiple plausible windows or tabs, unknown
or changing order, indistinguishable positions, or missing accessibility.
A label such as `Build agent` is a local choice, not a hardcoded global identity.

## Deliver, then verify focus

- In the verified GNOME session, use a desktop notification with Ptyxis's
  `desktop-entry` hint so a banner-body click activates the existing Terminal
  window across workspaces. Keep an explicit **Select target tab** action for
  when that same window is already active.
- Match notification callbacks to the exact returned notification ID. A
  `NotificationClosed` reason (including 2) is not proof of a click. For the
  banner path require a recent inactive-to-active transition for that same
  window and an active target window; for the explicit button require the
  matching action and active window. If that evidence is missing, stop.
- From the verified current tab, use only Ptyxis's accessible `page.next` or
  `page.previous` window actions. Move at most the measured distance. After
  each step re-check the same window, target identity, order, active state and
  predicted adjacent selection. Never wrap, click guessed coordinates, inject
  shell keystrokes, launch another terminal, or retarget to a similar title.
- Say the jump worked only when the expected tab is selected, its window title
  agrees, and that window is active. A notification acceptance, click, or
  opening an app is not verification. For other desktops or a failed check,
  leave a plain alert with the exact human-readable destination; never guess.

The successful native trial started on another GNOME workspace and another
tab, clicked the banner body, and verified that the existing Terminal window
became active and the intended CLI tab was selected. The operator confirmed
the jump. This does not prove the named action on every desktop or configuration.
A direct `codex://` link may open a Codex chat but does not prove it focused the
running terminal tab. Keyboard shortcut cycling and guessed tab IDs were not
reliable substitutes in the trial.

## Optional bounded permission wait

For an already authorized and observable pending permission request, arm an
on-demand timer keyed to a fresh validated request ID. Wait 30 seconds on a
monotonic clock. Disarm if its exact command starts or the request resolves
before the threshold; also close an already posted alert on that event.
Expire the alert and finish (90 seconds in the tested helper). Alert only if
the request is still pending, and never approve, resend, or start the command.
The 30-second wait and cancellation paths were checked locally; an automatic
hook for all permission prompts was **not** wired or verified. Use the supported
notification or permission surfaces; this procedure grants no extra access.
