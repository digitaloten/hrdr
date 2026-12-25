# A watch on a repeating event ends after the first one

Raised 2026-12-26 (hrdr 0.34.0).

**Open:** a background `shell` command with `type: "watch"` wakes the session
once, when it exits. For an event that repeats, such as messages from another
program's mailbox command, the model has to start the same watch again after
every wake. When it forgets, nothing says so: the session goes idle, looks
healthy and hears nothing until something else wakes it.

**Evidence:** one session on 2026-12-25 and 26 started the same listener 46
times. Once it did not, after a wake where it went on with other work. Twelve
messages then waited unread for more than ten minutes, among them the one that
cancelled a job it had queued, and it queued that job again.
`ShellCommandType::Watch`; the background section of `templates/shell.md`, which
does not mention watches that must be started again.

**Options:**

1. A `repeat: true` on a watch: hrdr starts the command again after each exit
   with status 0 and wakes the model with each output. It needs a stop on
   failure, a minimum interval, and `agent_cancel` to end it.
2. The wake message of a finished watch says that the watch has ended, and gives
   the call that starts it again.
3. A nudge at the end of a turn, like the one for unfinished TODOs, when a watch
   that was started at least twice before is no longer running.

**Recommendation (not an answer):** option 1, since it takes the step out of the
model's hands; option 2 is a small change that helps until then.
