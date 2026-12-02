# Setup notes

Decisions about ugudlado-profile's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md` and `docs/architecture.md` follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees.
- The old `AGENTS.md` body (agentmemory memory plane, scratchpad slots, `.worktrees/`) was replaced: the shared block now covers memory (Basic Memory), worktrees (`.tmp/`) and model tiers.
- Skills are pinned in `skills-lock.json`. `commit-group` (from `ugudlado/skills` `utils/`) and `find-skills` (from `vercel-labs/skills`) were already in the lockfile and are kept.

## Known gaps (not filled on purpose)

- `.claude/settings.json` still enables the retired `agentmemory` plugin and its marketplace; remove it when the owner agrees.
- No CI and no link checker; it is a single Markdown file.
- The README's TODO comment about linking Valet is still open.
