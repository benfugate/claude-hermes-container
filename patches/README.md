# Local patches to upstream claude-hermes

Applied in order by the Dockerfile (`git apply`) on top of the pinned `upstream/`
submodule. If a submodule bump conflicts with one, the image build fails. Rebase
the patch onto the new upstream, or delete it if upstream fixed the issue.

## 0001-thread-intent-and-turn-timeout.patch

**Thread hire/fire keywords hijacked ordinary chat.** `classifyThreadIntent`
matched `fire|remove|delete|kill|hire|spawn|deploy` anywhere in a guild message
under 200 chars, even inside other words. "…then I could remove hdhomerun from
channels" was answered with `❌ hdhomerun — not found`, `❌ from — not found`, …
and never reached Claude. Now:

- the verb must open the message (a single greeting word such as "hey," may come first);
- English verbs must be whole words ("Firewalla" is not "fire");
- a fire that names no existing thread in the channel goes to Claude as chat.

**Per-turn timeout is configurable.** `CLAUDE_TIMEOUT_MS` was a hardcoded 5 min,
and `sessionTimeoutMs` in settings.json is dropped by `parseSettings`. It now reads
`HERMES_TURN_TIMEOUT_MS` (the image sets 20 min).
