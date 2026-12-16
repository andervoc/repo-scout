# repo-scout

An agent skill that searches GitHub for public repositories aligned with the project you are building: prior art, reference implementations, libraries.

It reads your project (README, manifest, current task), builds a few varied queries, searches with the `gh` CLI (or the REST API), filters stale/unlicensed/forked repos, checks the READMEs, and reports a ranked table.

## Install

Claude Code:

```bash
git clone https://github.com/andervoc/repo-scout ~/.claude/skills/repo-scout
```

Other agents: point them at [`SKILL.md`](SKILL.md); it is plain Markdown with no dependencies beyond `gh` (optional).

## Use

Ask your agent: "use repo-scout to find projects similar to this one", or "has anyone built X?".

## License

MIT
