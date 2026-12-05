---

description: Sign in to Legate with GitHub so your sessions reach your team as you
argument-hint: "[status]"
allowed-tools: Bash(node:*)
---

The user ran `/legate:login $ARGUMENTS`.

If the arguments say `status`, run this with the Bash tool:

```sh
node "${CLAUDE_PLUGIN_ROOT}/scripts/legate.mjs" status
```

Otherwise run:

```sh
node "${CLAUDE_PLUGIN_ROOT}/scripts/legate.mjs" login
```

Show the user the result in one or two sentences. If it printed a sign-in URL, tell them to finish in the browser (sign in with GitHub, then click Allow) and that `/legate:login status` checks it. Do not open or fetch the URL yourself.
