# orc-pack provenance

- Pack version: 2.12.0 (released)
- Source repo: rogadev/orc-pack (https://github.com/rogadev/orc-pack)
- Source commit: 9e5a154 (tag v2.12.0)
- Scope: project (.claude/)
- Installed: 2026-12-01
- Fallow: 3.59.1, the global CLI already on this machine and the latest on npm on 2026-12-21 (signature verified by fallow itself). No dependency-vetter run covers this version, and it is not a dependency of this repo.

## 2026-12-28 update (v2.10.0 -> v2.12.0)

Applied by `/orc-review update`, which refreshed the pack before the profile. The update spans 2.11.0 and 2.12.0. Before copying, every installed pack file was compared with the v2.10.0 kit (`check-install.mjs` against the v2.10.0 tag): none differed, so there were no local edits to keep. Then every file under the v2.12.0 kit's `skills/` and `agents/` (tag v2.12.0, commit 9e5a154) was copied over the install. The review template moves from 7 to 9.

- Content changed (26):
  - agents/architecture-reviewer.md
  - agents/comment-reviewer.md
  - agents/dependency-vetter.md
  - agents/issue-auditor.md
  - agents/orc-updater.md
  - agents/quality-reviewer.md
  - agents/security-reviewer.md
  - agents/setup-auditor.md
  - agents/skill-vetter.md
  - agents/test-coverage-reviewer.md
  - agents/ui-reviewer.md
  - agents/verifier.md
  - skills/issues/SKILL.md
  - skills/orc-review/SKILL.md
  - skills/orc-review/references/lane-template.md
  - skills/orc-review/references/profile-template.md
  - skills/orc-review/references/setup.md
  - skills/orc-review/references/template-changes.md
  - skills/orc/SKILL.md
  - skills/orc/references/progress-bar.md
  - skills/shipcheck/SKILL.md
  - skills/triage/SKILL.md
  - skills/triage/references/investigate.md
  - skills/triage/references/report.md
  - skills/update-orc/SKILL.md
  - skills/update-orc/references/check-install.mjs
- Marker only, `pack: orc-pack@2.10.0` -> `pack: orc-pack@2.12.0` (9):
  - agents/fallow.md
  - agents/lint.md
  - agents/test.md
  - agents/typecheck.md
  - agents/usages.md
  - skills/do/SKILL.md
  - skills/fix/SKILL.md
  - skills/retro/SKILL.md
  - skills/tiedown/SKILL.md
- Added (4):
  - agents/change-reviewer.md
  - skills/orc-review/references/ledger.mjs
  - skills/orc/references/branches.md
  - skills/orc/references/sessions.md
- Removed, a pack-marked file the kit no longer ships (0):
  - none
- Preserved local edits: none.
- Review ledger (template item 9.1): `skills/deep-review/scripts/ledger.mjs` is a byte-for-byte copy of `skills/orc-review/references/ledger.mjs`. `tmp/` was already gitignored, so no ignore line was added.
- Models (template item 9.2): the repo's four review lanes move to `claude-sonnet-5-6`, and `agents/review-advisor.md` to `claude-opus-5-6`.
- Formatter: `.prettierignore` already lists `.claude/`, which covers the new files, so no ignore was added.
- Fallow: not re-vetted or updated in this run.
- Verification: `check-install.mjs <kit v2.12.0> .claude` printed `55 match, 0 missing, 0 different, 0 repo-owned at a pack name, 0 stale, 0 preserved, 0 declined, 12 project's own` and `RESULT: PASS`.

## 2026-12-21 update (v2.7.1 -> v2.10.0)

Applied by `/orc-review update`, which refreshed the pack before the profile. The update spans 2.8.0, 2.9.0, and 2.10.0. Before copying, every installed pack file was compared with the v2.7.1 kit (`check-install.mjs` against the v2.7.1 tag): none differed, so there were no local edits to keep. Then every file under the v2.10.0 kit's `skills/` and `agents/` (tag v2.10.0, commit 11bda2b) was copied over the install. The review template moves from 6 to 7 (change 7.1, a `Never run` line in the brief of each repo lane that has `Bash`), applied to the review profile and its four repo lanes in the same run.

- Content changed (35):
  - agents/architecture-reviewer.md
  - agents/comment-reviewer.md
  - agents/dependency-vetter.md
  - agents/issue-auditor.md
  - agents/orc-updater.md
  - agents/quality-reviewer.md
  - agents/security-reviewer.md
  - agents/skill-vetter.md
  - agents/test-coverage-reviewer.md
  - agents/ui-reviewer.md
  - agents/usages.md
  - agents/verifier.md
  - skills/do/SKILL.md
  - skills/fix/SKILL.md
  - skills/issues/SKILL.md
  - skills/orc-review/SKILL.md
  - skills/orc-review/references/lane-template.md
  - skills/orc-review/references/template-changes.md
  - skills/orc/SKILL.md
  - skills/orc/references/frameworks/astro.md
  - skills/orc/references/frameworks/next.md
  - skills/orc/references/frameworks/sveltekit.md
  - skills/orc/references/platforms/cloudflare.md
  - skills/orc/references/platforms/vercel.md
  - skills/orc/references/standards/data.md
  - skills/orc/references/update-check.md
  - skills/retro/references/usage.mjs
  - skills/shipcheck/SKILL.md
  - skills/shipcheck/references/smoke-runner.mjs
  - skills/tiedown/SKILL.md
  - skills/triage/SKILL.md
  - skills/triage/references/investigate.md
  - skills/triage/references/snapshot.mjs
  - skills/update-orc/SKILL.md
  - skills/update-orc/references/check-install.mjs
- Marker only, `pack: orc-pack@2.7.1` -> `pack: orc-pack@2.10.0` (6):
  - agents/fallow.md
  - agents/lint.md
  - agents/setup-auditor.md
  - agents/test.md
  - agents/typecheck.md
  - skills/retro/SKILL.md
- Added (2):
  - skills/orc-review/references/setup.md (holds `/orc-review init`, `update`, and `dismiss`)
  - skills/orc/references/progress-bar.md (holds `/orc`'s progress bar rules)
- Removed, a pack-marked file the kit no longer ships (0):
  - none
- Unchanged: 8 reference files already matched the kit.
- Preserved local edits: none.
- Files under names the pack doesn't use were left as they are.
- Formatter: `.prettierignore` already lists `.claude/`, which covers the two new files, so no ignore was added.
- Fallow: not re-vetted. The installed 3.59.1 is already the latest version, and no update step in range calls for a vet.
- Verification: `check-install.mjs <kit v2.10.0> .claude` printed `51 match, 0 missing, 0 different, 0 repo-owned at a pack name, 0 stale, 0 preserved, 0 declined` and `RESULT: PASS`.

## 2026-12-07 update (v2.7.0 -> v2.7.1)

Applied by `/update-orc`. Before copying, every installed pack file was compared with the v2.7.0 kit (`check-install.mjs` against the v2.7.0 tag): none differed, so there were no local edits to keep. Then every file under the v2.7.1 kit's `skills/` and `agents/` (tag v2.7.1, commit c88a72a) was copied over the install. The review template stays at 6, so the review profile needs no change.

- Content changed (6):
  - skills/orc-review/SKILL.md
  - skills/orc-review/references/profile-template.md
  - skills/orc/SKILL.md
  - skills/retro/references/usage.mjs
  - skills/shipcheck/references/smoke-runner.mjs
  - skills/triage/references/snapshot.mjs
- Marker only, `pack: orc-pack@2.7.0` -> `pack: orc-pack@2.7.1` (25): every other marked skill and agent file.
- Added (0):
  - none
- Removed, a pack-marked file the kit no longer ships (0):
  - none
- Unchanged: 18 reference files already matched the kit.
- Files under names the pack doesn't use were left as they are.
- Verification: `check-install.mjs <kit v2.7.1> .claude` printed `RESULT: PASS`.

## 2026-12-07 update (v2.5.1 -> v2.7.0)

Applied by `/orc-review update`, which refreshed the pack before the profile. Before copying, every installed pack file was compared with the v2.5.1 kit (`check-install.mjs` against `git archive v2.5.1`): none differed, so there were no local edits to keep. Then every file under the v2.7.0 kit's `skills/` and `agents/` (tag v2.7.0, commit 066edb6) was copied over the install.

- Content changed (14):
  - agents/architecture-reviewer.md
  - agents/comment-reviewer.md
  - agents/quality-reviewer.md
  - agents/security-reviewer.md
  - agents/setup-auditor.md
  - agents/verifier.md
  - skills/issues/SKILL.md
  - skills/orc-review/SKILL.md
  - skills/orc-review/references/profile-template.md
  - skills/orc-review/references/template-changes.md
  - skills/orc/SKILL.md
  - skills/orc/references/standards/code.md
  - skills/orc/references/update-check.md
  - skills/triage/SKILL.md
- Marker only, `pack: orc-pack@2.5.1` -> `pack: orc-pack@2.7.0` (17): every other marked skill and agent file.
- Added (0):
  - none
- Removed, a pack-marked file the kit no longer ships (0):
  - none
- Unchanged: 18 reference files already matched the kit.
- Files under names the pack doesn't use were left as they are.
- Verification: `check-install.mjs <kit v2.7.0> .claude` printed `RESULT: PASS`.

## 2026-12-01 install (v2.5.1)
- Copied all 49 kit files under `skills/` and `agents/` (10 skills with their references, 17 agents). `check-install.mjs`: RESULT: PASS.
- Replaced the repo's own `skills/orc/SKILL.md` (no `pack:` marker, last changed 2026-07-20, recoverable from git history) with the pack's. Its project facts (the "engineer" title rule, quality bars, Astro 7 and Svelte 5 stack rules, design rules, the support recipient address rule, `dev` to `main` PR format, model and task conventions) were already in `CLAUDE.md`, so nothing was moved. Two items live only in the old file: pass copy-heavy units to `/copywriting`, and give the `api/` functions the deepest verification.
- Kept the repo's own `agents/review-*.md`, `skills/deep-review/`, `skills/auditfix/`, `skills/copywriting/`, `skills/writing-benchmark-notes/`: none shares a pack name.
- Formatter: `.prettierignore` already lists `.claude/`, so no ignore was added.
- Retired the repo's own `skills/next/` (2026-12-01): the pack's `/orc` and `/do` cover picking and building the next issues. `/orc` ranks by the priority labels but does not set `status: in-progress`, so that label is now applied by hand; `commands/issue.md` says so.
