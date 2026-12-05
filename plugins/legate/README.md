# Legate plugin for Claude Code

One install gives Claude Code three things:

- **The Legate connector.** Hand work to your team's agent, see what the team handed off and who it waits on, answer its questions, and review Playbooks, from any session.
- **Playbook suggestions.** When what you type fits one of the team's Playbooks, Claude offers to hand it to Legate, in one line, before it starts. Matching runs on your machine against a cached list of Playbooks, with no model call. By default a clear match (with the kind of link it expects, or one of its phrases) is handed off without asking, and Claude tells you so you can stop it; turn that off per Playbook or for all of them.
- **Playbook capture.** When a session ends, a redacted summary goes to your team's Legate, which drafts a Playbook when the work looks like something the team will hand off again. Nobody's Playbooks change until a teammate adds the draft.

## Install

In Claude Code:

```
/plugin marketplace add TeaCup404/legate-plugin
/plugin install legate@legate
```

Claude Code asks for your team's Legate URL (default `https://legate.legatehq.dev`). Then:

1. Run `/mcp`, pick `plugin:legate:legate` and choose **Authenticate**. Sign in with GitHub and click **Allow**.
2. Run `/legate:login` once, so captured sessions are sent as you. It opens the same GitHub sign-in.

`/legate:login status` shows who this machine is signed in as. `/legate:backfill [days]` sends your past sessions (default 90 days) so Legate can find work you repeat right away; it drafts no Playbooks. Then ask Claude "what work do I repeat?" and it uses the connector's `find_habits`. Captured sessions are logged in `~/.config/legate/capture.log`, and the last one sent is in `~/.config/legate/last-capture.json`.

Two sign-ins are needed because Claude Code keeps the connector's token to itself, so hooks cannot use it. Both are the same Legate sign-in, as the same person. The `legate` CLI shares the second one.

## What leaves your machine

Playbooks are drafted only from sessions in GitHub repos the team agent can work on. The rest, including sessions in folders outside any GitHub repo (sent as `_local/<folder>`), are kept as your own private encounters for finding your habits, unless you turn that off (ask Claude to set the connector's `capture_settings` to off). A summary holds your own prompts, tool names, the first line of each shell command, and repo-relative paths, with anything that looks like a credential replaced by `[redacted]`. Never file contents, tool output, or Claude's replies.

Set `LEGATE_CAPTURE=off` to pause capture, and `LEGATE_MATCH=off` to stop Playbook suggestions. The cached Playbook list is `~/.config/legate/playbooks.json`; it refreshes at the start of a session and hourly.

## Codex

The same plugin folder works in Codex for Playbook suggestions (no capture: Codex sessions are reported with the connector's `log_session`). Add the marketplace with `codex plugin marketplace add TeaCup404/legate-plugin`, install `legate` from `/plugins`, and trust its hooks in `/hooks`. Connect the Legate connector in Codex too, and sign the plugin in once with `node <plugin folder>/bin/legate.mjs login` (Codex tells you the path the first time). Disable or uninstall the plugin with `/plugin`.

## For maintainers

`bin/legate.mjs` is generated from `packages/cli/src/plugin.ts` by `node scripts/build-plugin.mjs`. Do not edit it by hand: the test suite fails when it is out of date.

Bump `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` whenever the bundle, hooks or commands change. `claude plugin update` compares versions, so without a bump installed copies keep the old bundle.
