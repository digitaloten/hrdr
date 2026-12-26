# A background report delivered into a failed turn waits for the next wake

Raised 2026-12-26. Read in the code, not tested.

**Open:** `Agent::drain_background` marks a report delivered and puts it in the
history before the request is sent. If that request fails after its retries (a
network error, a stream timeout), the report stays in the history, but
`report_is_owed` is false, so nothing starts another turn. The model sees it
only at the next wake: a user message, a peer message, another report. A
repeating watch wakes the session again by itself; the report of a one-shot
watch or of a finished build can sit until somebody types.

**Seen 2026-12-26 (0.34.0):** a provider answered every request with 402
(balance used up) for about an hour. A repeating watch kept waking the session
and each turn failed, so its messages went into turns nobody answered, and no
turn was tried again until the next message after the provider was changed. From
outside the session looked healthy: its watch was still listening and nothing
was pending. The one message checked afterwards was still in the history, so
only the turn was missing. Asked for, in order of use: try again with growing
pauses or at the next event when the failure is not the prompt's fault (401,
402, 429, 5xx, no connection); a state that a watcher outside can read; the
number of missed wake-ups on recovery.

**What it takes:** decide whether a turn that fails right after taking in a
report is tried again later (with a limit, so that a provider that is down does
not start turns in a loop), or whether the user is told that a report is waiting
unread. A test with a provider that fails once.
