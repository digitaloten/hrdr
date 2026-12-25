# The main session's event log has no times

Raised 2026-12-26 (hrdr 0.34.0).

**Open:** no line of the main session's `.jsonl` event log says when it
happened. The order of events can be read, their distance cannot: how long the
session was idle, how long a tool call or a lock wait took, or whether a wake
came late. The format has a time already: `Record::Start`, `Error` and `End`
(`transcript_log.rs`) carry an optional `ts` in Unix seconds, and the delegation
worker writes them, so a sub-agent's log has times at its start, errors and end.
Nothing writes those records to the main session's log.

**What it takes:** `ts` on the other records, at least on tool, notice and turn
lines, optional when read as it is now, so that older logs still load. Check
whatever compares or replays lines.

**Evidence:** the 7,849 lines of one main session under 0.34.0, none with a
time. How long its message listener had been down could only be worked out from
another program's log.
