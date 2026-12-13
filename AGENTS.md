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
- Keep the README factual and current: do not invent employers, dates or metrics, and change the project table only for repos that exist. A private project is listed without a link until it goes public (a TODO comment at the bottom of the README says so).
- The profile is public: no secrets, private repo details or personal data beyond what is already in the README.
- Pushing to the default branch (`main`) updates the live profile page at once.

<!-- shared-rules:start v=2a2a7c56 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section: how this codebase is documented and changed. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest. `AGENTS.md` is the repo's only agent instruction file; there is no `CLAUDE.md`.

### Changing the code

- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored).
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
<!-- shared-rules:end -->
