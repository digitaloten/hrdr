# A pty test can skip itself although the machine has ptys

Raised 2026-12-27.

**Open:** `pty_available` (`apps/hrdr/tests/common/mod.rs`) opens one pty and
takes any error for "no pty here". Outside CI, `skip_for_want_of_a_pty` then
returns early, the test is green without having run, and the note blames a
Landlock sandbox. On a Mac (macOS 26.7.1, arm64, 7c2754e8) this hit one of the
14 `tui_pty` tests in a release run and in 2 of 30 parallel reruns, and in none
of 5 runs with `--test-threads=1`. The other tests got their pty in the same
run. The cause of the failed open is not known.

**What it takes:** print the error of `openpty`, to learn the cause. Then skip
only for the error a sandbox gives, or try again a few times first, so that a
passing failure does not turn into a green test.
