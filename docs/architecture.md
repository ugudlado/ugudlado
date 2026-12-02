# ugudlado-profile: architecture

How ugudlado-profile is built. Keep it short and current; update it in the PR that changes it.

## Overview

One file, `README.md`, which GitHub renders on the owner's profile because the repository is named like the account (`ugudlado/ugudlado`). The project table inside it is hand-maintained.

## Layers and where code goes

There are no layers or code. Profile content goes in `README.md`. Agent instructions are in `AGENTS.md`; `.claude/settings.json` holds the Claude Code configuration for this repo.

## Data

None. No storage, schema or migrations.

## Integrations

Outbound links only: GitHub, LinkedIn, the blog (`maheshblog.in`) and shields.io badge images.

## Decisions

- Hand-written Markdown with no build step, so the page is exactly what is in the file.
- Private projects appear in the table without a link until they are public.
