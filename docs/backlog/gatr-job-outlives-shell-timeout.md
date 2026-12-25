# A build under `gatr` outlives the shell tool's default timeout

Raised 2026-12-21; logged for discussion, not a decided change.

**Open:** in a 2026-12-21 headless run, a foreground
`gatr job -- cargo clippy …` was killed at the shell tool's default 300 s
("command timed out after 300s; process killed") while it waited for or ran a
build; the model then re-ran it. `templates/shell.md` already says a command
that may wait on a lock runs in the background, and the model did not follow it.

The background has the same trap (2026-12-26, hrdr 0.34.0): a chain of three
`gatr perf` commands ran with `background: true` and the `timeout_secs` of 3600
the model chose. Each may wait 30 minutes for the lock, so the chain was killed
before the third had started. The time a command waits for a lock counts against
its timeout.

**What it takes:** owner discussion with options: a longer default timeout for
commands that start with `gatr`, the timeout error suggesting
`background: true`, or leave it to the prompt.

**Options:** a longer default timeout for commands that start with `gatr`, the
timeout error suggesting `background: true`, or leave it to the prompt. For the background case: have `templates/shell.md` ask for one background command per lock wait instead of a chain, or start the timeout when the lock is taken.

**Recommendation (not an answer):** have the timeout error suggest
`background: true` and keep the default timeout — `templates/shell.md` already
says a command that may wait on a lock runs in the background.

**Evidence:** shell tool default timeout, `templates/shell.md` background/lock
guidance; headless run log.
