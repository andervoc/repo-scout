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

Other agents: point them at [`skills/repo-scout/SKILL.md`](skills/repo-scout/SKILL.md); it is plain Markdown with no dependencies beyond `gh` (optional). Not tested outside Claude Code.

## Use

Ask your agent: "use repo-scout to find projects similar to this one", or "has anyone built X?".

## Example

Run on a clinic-management project, it returned (abridged): `matheusmongarde/pulse` (MIT, open-source clinic system with Pix deposits), `masslight/ottehr` (open-source EHR with telemedicine), and flagged `RenatoKR/SIGTAP` as GPL-3.0, so not safe to copy into a closed product.

## License

MIT
