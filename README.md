# Dependabot Review Skill (vibes.diy / TypeScript)

A [Claude Code][claude-code] skill that audits every open Dependabot npm PR in the
[vibes.diy][vibes] monorepo and produces a single consolidated report with merge verdicts. Tuned
for **pnpm workspaces**, **Vite/Vitest**, **React 19**, **Cloudflare Workers**, and **Fireproof**.

[claude-code]: https://docs.anthropic.com/en/docs/claude-code
[vibes]: https://vibes.diy

## Overview

Run the skill at the root of the monorepo. It will:

1. Discover every open Dependabot PR via `gh pr list --author "app/dependabot"`.
2. Read `.github/dependabot.yml` once so it can flag PRs that violate ignore rules
   (`react` major hold, `drizzle-kit > 0.30.6`, etc.).
3. For each PR — fetch the diff, pull the changelog from GitHub Releases / `CHANGELOG.md` /
   `npm view`, grep the codebase for usage, and check workspace consistency
   (`pnpm dedupe --check` will fail single-workspace bumps).
4. Assign a verdict: `Merge`, `Verify`, `Investigate`, or `Hold`.
5. Print a consolidated report — summary table + per-PR details + grouped overall recommendation.
6. Optionally post each review back to its PR as a collapsible comment (with an idempotency marker
   so re-runs don't duplicate).

## Installation

```bash
git clone <this-repo> ~/.claude/skills/dependabot-review
```

## Usage

Inside a Claude Code session at the monorepo root:

```
/dependabot-review
```

Or any of these phrases:

- "review all open dependabot PRs"
- "which dependabot PRs are ready to merge"
- "audit our dep upgrades"
- "check dependabot"

No URLs needed — discovery is automatic.

## Output

```
Reviewed N open Dependabot PRs in <repo>.

| #   | Package | Bump | Type | Age | Verdict | Why |
| ... |         |      |      |     |         |     |

## Details
...per-PR sections (Bump Type, What Changed, Breaking Changes in This Codebase, Codebase Impact, Recommendation)...

### Merge now
- ...

### Verify, then merge
- ...

### Investigate
- ...

### Hold
- ...
```

Sort order: `Merge → Verify → Investigate → Hold`, oldest-first within each bucket. Security PRs
(CVE/GHSA mentioned in title or body) jump to the top of the table regardless of verdict.

## Posting comments to PRs

After the chat report, the skill asks once: "Post each review as a comment? (yes / no / selective)".
Comments use a collapsible `<details>` block with the verdict and one-line reason above the fold,
and include an invisible `<!-- dependabot-audit:v1 -->` marker so re-runs detect their own prior
comments and skip them.

Nothing is ever posted without explicit confirmation.

## Requirements

- [`gh`](https://cli.github.com/) CLI authenticated against the target repo
- [`pnpm`](https://pnpm.io/) — the skill assumes pnpm workspaces and reads `pnpm-workspace.yaml`
- A checkout of the monorepo (greps the codebase, reads `.github/dependabot.yml` and
  `pnpm-lock.yaml`)
- (Optional) `npm` on PATH for `npm view <pkg>` metadata when GitHub Releases are missing
- Network access to fetch from GitHub and the npm registry

## What it knows about vibes.diy

The skill is preloaded with context so its risk assessments are grounded:

- **Stack:** pnpm workspaces, Node 22+, TypeScript 6, Vite 7, Vitest 4, React 19, React Router 7,
  Cloudflare Workers (wrangler 4), Fireproof (`use-fireproof`, `@fireproof/*`).
- **Active workspaces:** `vibes.diy/*`, `call-ai/*`, `prompts/*`, `hosting/*`, `img-vibes/*`,
  `utils/*`. (`use-vibes/*` exists in `pnpm-workspace.yaml` but is inactive — bumps there are
  treated as low-impact.)
- **High-risk packages:** Fireproof core, React, the LLM-call surface, Cloudflare hosting, build
  tooling, schema tooling (`drizzle-kit`), validation (`zod`).
- **Hard constraints:** `dependabot.yml` ignore rules (`react`/`react-dom` major+minor,
  `@adviser/cement` major+minor, `zod` major, `vite` / `@vitejs/plugin-react` major,
  `drizzle-kit > 0.30.6`); `pnpm.overrides` (`sharp: 0.33.5`); `pnpm.patchedDependencies`
  (`drizzle-kit@0.31.8`).
- **CI gate:** `pnpm check` = format + build + test + lint, with `pnpm dedupe --check` enforcing
  no version splits across workspaces.
- **CDN caveat:** generated Vibe apps load runtime packages through esm.sh. Publishing
  `@vibes.diy/*` or `@fireproof/*` can leave bad URLs cached at the CDN — the skill flags this in
  its recommendation.

If you fork this skill for a different monorepo, the **"Codebase Context"** section at the bottom
of `SKILL.md` is the part to swap out.

## License

MIT — see [LICENSE](LICENSE).
