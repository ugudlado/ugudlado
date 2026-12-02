# Working on ugudlado-profile (for agents)

ugudlado-profile is the owner's GitHub profile repository (`github.com/ugudlado/ugudlado`): a single `README.md` that GitHub renders at the top of the profile page (bio, links, skills and a table of indie projects). There is no code, build or test. [README.md](README.md) is the product itself.

## Commands

| What | Command |
| --- | --- |
| Lint | none |
| Types | none |
| Tests | none |
| Build | none |
| Dev | none (preview the Markdown on GitHub) |

## Read before you change

- **What it is for and its constraints:** [PRODUCT.md](PRODUCT.md).
- **How it's built:** [docs/architecture.md](docs/architecture.md).
- **Decisions, upkeep log and known gaps:** [docs/setup-notes.md](docs/setup-notes.md).

## Rules

- There is no CI and nothing to run. Check that Markdown renders and every link resolves before you push.
- Keep the README factual and current: do not invent employers, dates or metrics, and change the project table only for repos that exist. Valet is private, so it is listed without a link until it goes public (a TODO comment at the bottom of the README says so).
- The profile is public: no secrets, private repo details or personal data beyond what is already in the README.
- Pushing to the default branch (`main`) updates the live profile page at once.

<!-- shared-rules:start v=246e2137 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section, so each one works on its own without user-global instructions. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Memory

- Shared memory is **Basic Memory** (MCP server `basic-memory`, project `memory`), used by Claude Code, Codex, pi and Hermes on every machine, so work can move between agents.
- Before starting, search it for this repo (`bm_search`, then `bm_read` or `bm_context`). Recent sessions from other agents are there.
- Save durable facts, decisions and preferences with `bm_write` into `<repo>/notes/` (the git repo's name; a worktree counts as its repo), or `global/notes/` when they aren't tied to one repo. Read first and update an existing note instead of adding a near-duplicate. Session notes are captured automatically; don't write them by hand.
- Decisions and known gaps about this repo's own setup also go in `docs/setup-notes.md`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest.

### How work is done

- A change that ends in a PR follows the `develop` skill. The development skills (`explorer`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`) live in `ugudlado/agent-skills` (`~/code/agent-skills`); improve them there, not in a copy.
- New projects, setup gaps, security reviews and upkeep (PR triage, green checks, branch cleanup) follow Hawkeye's `skills/project-setup` skill.
- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored). Repo scratch files go in `.tmp/` too.
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- The repo is self-sufficient: the rules, plugins and MCP servers it needs are declared in it (`AGENTS.md`, `.claude/settings.json`, `.mcp.json`), not in user-global config. `AGENTS.md` is the one instruction file every agent reads; there is no `CLAUDE.md`.
- Skills are installed per repo with `npx skills` and pinned in `skills-lock.json` (committed); `.agents/skills/` and the `.claude/skills/<name>` links are git-ignored. After cloning, and in each new `.tmp/<slug>` worktree (both folders are git-ignored), restore them with `npx -y skills@1.10.0 install -a claude-code codex -y`. Never install skills globally (`-g`).

### Working rules

- When a constraint is ambiguous (units, types, API shape), state your assumption before building.
- Before a destructive or scope-expanding change (deleting files or branches, changing tracked config), say why and check there isn't a smaller fix.
- Check versions, libraries and external APIs in their docs or on the web, not from memory. Before planning tests, check the test tooling is actually installed.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
- Flag a security issue outside the task's scope; don't fix it silently.
- If you don't know, say so and say how you'd find out.
- In a sandbox, `gh` and `git push` can fail with a TLS error (`x509: OSStatus -26276`), and tests that bind a local port fail when port binding is blocked. Re-run those outside the sandbox before calling it a bug.

### Communication

- Short by default, conclusions first. No filler. Don't play down technical risk.
- Disagree when you have a reason, and say how sure you are. When something is unclear, ask one focused question.

### Models

- **Opus drives**: it orchestrates, plans, scopes, integrates and makes the decisions.
- **Fable reviews**: plans before implementation, and code and PRs before merge.
- **Smaller models execute**: Sonnet by default, Haiku for mechanical edits, Opus for judgment-heavy execution (cross-cutting refactors, tricky merges, subtle debugging). The driver checks their result (runs the checks, reads the diff) before committing.
<!-- shared-rules:end -->
