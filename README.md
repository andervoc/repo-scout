# repo-scout

An agent skill that searches GitHub for public repositories aligned with the project you are building: prior art, reference implementations, libraries.

It reads your project (README, manifest, current task), builds a few varied queries, searches with the `gh` CLI (or the REST API), filters stale/unlicensed/forked repos, checks the READMEs, and reports a ranked table.

## Install

Claude Code (plugin):

```
/plugin marketplace add andervoc/repo-scout
/plugin install repo-scout@repo-scout
```

Claude Code (manual): copy `skills/repo-scout/` to `~/.claude/skills/repo-scout/`.

Codex: `.codex-plugin/plugin.json` points at `skills/`. Gemini CLI / Qwen Code: `gemini-extension.json` (the CLI auto-discovers `skills/`), e.g. `gemini extensions install https://github.com/andervoc/repo-scout`.
**These two manifests follow the format other published skills use; I have not run them on those CLIs.**

Any other agent (Cursor, Copilot, Windsurf, ...): paste the body of [`skills/repo-scout/SKILL.md`](skills/repo-scout/SKILL.md) into its rules file (`AGENTS.md`, `.cursor/rules/`, `.github/copilot-instructions.md`). It is plain Markdown; the only tool it uses is `gh` (optional).

## Use

Ask your agent: "use repo-scout to find projects similar to this one", or "has anyone built X?".

## Example

Run on a clinic-management project, it returned (abridged): `matheusmongarde/pulse` (MIT, open-source clinic system with Pix deposits), `masslight/ottehr` (open-source EHR with telemedicine), and flagged `RenatoKR/SIGTAP` as GPL-3.0, so not safe to copy into a closed product.

## License

MIT
