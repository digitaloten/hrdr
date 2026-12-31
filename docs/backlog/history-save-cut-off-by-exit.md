# Leaving hrdr can cut off the last save of the input history

Raised 2026-12-27.

**Open:** `persist_history` (`crates/hrdr-app/src/history.rs`) hands the write
to a thread that nobody waits for. When the process ends in the middle of it,
the newest entry is not in the history file and the temporary file
`.history.hrdr-tmp-<pid>-<n>` stays beside it. Seen as leftovers of a test run
on a Mac (7c2754e8): two such files, of 32 and 0 bytes, whose processes were
gone. That the exit is the reason was found by reading, not tried.

**What it takes:** wait for the writer for a short, bounded time on a clean
exit, with a test that records an entry and leaves at once. A killed process
still leaves its file, so removing old ones at the start may be worth it too.
