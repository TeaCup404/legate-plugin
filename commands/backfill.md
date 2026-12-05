---

description: Send your past Claude Code sessions to Legate so it can find work you repeat
argument-hint: "[days, default 90]"
allowed-tools: Bash(node:*)
---

The user ran `/legate:backfill $ARGUMENTS`.

Run this with the Bash tool (pass the number of days only if the user gave one):

```sh
node "${CLAUDE_PLUGIN_ROOT}/scripts/legate.mjs" backfill $ARGUMENTS
```

It sends a redacted summary of each past session, split into jobs, and drafts no Playbooks. Tell the user the result in one or two sentences. If it worked, offer to look for habits now with the Legate connector's `find_habits` tool.
