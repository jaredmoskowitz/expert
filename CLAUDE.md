# CLAUDE.md

## What this is

Expert: a Claude Code plugin that rewrites vague user prompts through domain-expert personas ("profiles") before Claude acts. A SessionStart hook injects a translation-engine prompt plus profile Markdown into context. See AGENTS.md for the full contract.

## Tech stack

- Pure Markdown + one bash script. Runtime needs only `bash` and `python3` (used for JSON escaping).
- Deliberately dependency-free: no package.json, requirements.txt, build step, or CI. Do not add any.

## Commands

No install/build/lint tooling exists. Checks that do exist:

```bash
bash -n hooks-handlers/session-start.sh        # shell syntax check
bash hooks-handlers/session-start.sh | jq empty # validate hook JSON (uses data/expert-mode.txt; missing = off)
claude plugin marketplace add jaredmoskowitz/expert # or a local path, for manual testing
claude plugin install expert@expert-local       # marketplace name is "expert-local"
```

Manual test: `/expert on`, start a **new** session, send a vague and a precise message, confirm translation vs pass-through.

## Key paths

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` — keep `name`/`version`/`description` in sync.
- `commands/expert.md` — `/expert on|off|<profile>`; writes mode to `data/expert-mode.txt` (creating `data/` if needed).
- `hooks/hooks.json` → `hooks-handlers/session-start.sh` — builds `additionalContext`; contains the `ENGINE_PROMPT` heredoc.
- `profiles/<slug>.md` — one persona each (data-ml, database, frontend, security, systems, testing, trading). Fixed sections: `# Title`, `**Identity:**`, `## Domain Knowledge`, `## Translation Rules`, `## Domain Signals (for auto-selection)`.
- `context/<cwd-basename>.md` — optional per-project context (e.g. `context/predickt.md`).
- `docs/` — design spec and plan; not loaded at runtime. `demo-script.sh` + `demo.tape` (VHS) regenerate `demo.gif`.

## Env vars

None of its own. The hook relies on `CLAUDE_PLUGIN_ROOT`, set by Claude Code.

## Gotchas

- The hook must print **only valid JSON** on stdout; any stray output or a broken heredoc breaks session start for every user with mode enabled.
- `data/expert-mode.txt` is untracked runtime state (in `.gitignore`), written by `/expert`. A missing or empty file means `off`; the hook and `commands/expert.md` must both keep that default.
- Mode values: `off`, `auto`, or an exact profile basename. Hook and `commands/expert.md` must agree on these.
- Mode changes take effect on the **next** session, not the current one.
- Project context matches on `basename $(pwd)` only.
- No license is declared in any manifest and there is no `LICENSE` file; don't link one from the README unless a license is actually added.
- No network calls, telemetry, or secrets in `context/` files.
