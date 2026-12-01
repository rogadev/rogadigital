# orc-pack provenance

- Pack version: 2.5.1 (released)
- Source repo: rogadev/orc-pack (https://github.com/rogadev/orc-pack)
- Source commit: 8fd6ea1 (tag v2.5.1)
- Scope: project (.claude/)
- Installed: 2026-12-01
- Fallow: 3.43.1, the global CLI already on this machine (signature verified by fallow itself). It was not re-vetted in this install and is not a dependency of this repo.

## 2026-12-01 install (v2.5.1)
- Copied all 49 kit files under `skills/` and `agents/` (10 skills with their references, 17 agents). `check-install.mjs`: RESULT: PASS.
- Replaced the repo's own `skills/orc/SKILL.md` (no `pack:` marker, last changed 2026-07-20, recoverable from git history) with the pack's. Its project facts (the "engineer" title rule, quality bars, Astro 7 and Svelte 5 stack rules, design rules, the support recipient address rule, `dev` to `main` PR format, model and task conventions) were already in `CLAUDE.md`, so nothing was moved. Two items live only in the old file: pass copy-heavy units to `/copywriting`, and give the `api/` functions the deepest verification.
- Kept the repo's own `agents/review-*.md`, `skills/deep-review/`, `skills/auditfix/`, `skills/copywriting/`, `skills/writing-benchmark-notes/`: none shares a pack name.
- Formatter: `.prettierignore` already lists `.claude/`, so no ignore was added.
- Retired the repo's own `skills/next/` (2026-12-01): the pack's `/orc` and `/do` cover picking and building the next issues. `/orc` ranks by the priority labels but does not set `status: in-progress`, so that label is now applied by hand; `commands/issue.md` says so.
