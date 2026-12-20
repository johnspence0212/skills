# This fork

[johnspence0212/skills](https://github.com/johnspence0212/skills) tracks [mattpocock/skills](https://github.com/mattpocock/skills). The point is to make the catalog yours **without** editing Matt's skill files, so `git merge upstream/main` stays a merge-plus-overlay, not a rewrite.

## The rule

Upstream-owned files stay stock. Fork identity and extras live in `fork/` and `skills/personal/`. A script paints the identity onto the few files an installer has to read (`package.json`, the Claude plugin manifests, the README install story). After every upstream merge, take their version of those files if they conflict, then re-run the overlay.

Do not:

- Rename upstream skills (`ask-matt`, `setup-matt-pocock-skills`, and the rest)
- Patch `ask-matt` so it knows about personal skills (update `/ask-me` instead)
- Put personal behaviour into `engineering/` or `productivity/` (those buckets are the merge surface), except the overlay copies and text replacements listed in `fork/config.json`
- Rewrite README philosophy text in place (the banner and install section are overlaid; the rest is upstream's)

## Pulling updates

```bash
scripts/sync-upstream.sh
```

That script:

1. Adds or updates the `upstream` remote to `https://github.com/mattpocock/skills.git`
2. Fetches and merges `upstream/main`
3. On conflict, takes **upstream** for overlay-managed files listed in `fork/config.json`
4. Runs `node scripts/apply-fork-overlay.mjs`
5. Commits the overlay if it changed anything, including rewritten `.changeset/*.md` package names

If something **outside** that list conflicts, the script stops and leaves those files for you. That is the signal you edited an upstream file you should not have, or upstream and this fork both added the same new path.

```bash
node scripts/apply-fork-overlay.mjs --check
```

Exits 1 when a managed file does not match what the overlay would write. CI runs this on every push.

## Making it more yours

| Want | Do this |
|---|---|
| A new skill you actually run | Add it under `skills/personal/<name>/` (`SKILL.md` plus `agents/openai.yaml`). Update [`skills/personal/ask-me/SKILL.md`](./skills/personal/ask-me/SKILL.md) and [`skills/personal/README.md`](./skills/personal/README.md). Run the overlay so the plugin list picks it up. |
| Change the consumer setup command | Edit `skills/personal/setup-john-skills/` and `setupSkill` in `fork/config.json`, then run the overlay. |
| Stop defaulting setup to Nonlinear | In `skills/personal/setup-john-skills/`, delete `issue-tracker-nonlinear.md`, `triage-labels-nonlinear.md`, `domain-nonlinear.md`, and the Section A / Section C overrides in `SKILL.md`. Upstream Section A and C take over. Overlay copies of `research` (and the tracker-aware replacements on wayfinder / domain-modeling / triage, plus the architecture overlay copy) stay, but they only change behaviour when the consumer tracker doc has an **Artifacts** section. |
| Different plugin name, author, or GitHub repo | Edit `fork/config.json` only, then run the overlay. |
| Different install wording | Edit `fork/install-block.md` and `fork/readme-install.md`, then run the overlay. |
| Change how grilling asks questions | Edit [`fork/skills/grilling.md`](./fork/skills/grilling.md), then run the overlay. Do not edit `skills/productivity/grilling/SKILL.md` by hand. |
| Change where research findings go | Edit [`fork/skills/research.md`](./fork/skills/research.md) and the Nonlinear **Artifacts** section in `skills/personal/setup-john-skills/issue-tracker-nonlinear.md`, then run the overlay. Do not edit `skills/engineering/research/SKILL.md` by hand. |
| Change how code review runs | Edit [`fork/skills/code-review.md`](./fork/skills/code-review.md) and [`fork/skills/code-review-html-report.md`](./fork/skills/code-review-html-report.md), then run the overlay. Do not edit `skills/engineering/code-review/` by hand. |
| Change how architecture review reports | Edit [`fork/skills/improve-codebase-architecture.md`](./fork/skills/improve-codebase-architecture.md) and [`fork/skills/architecture-html-report.md`](./fork/skills/architecture-html-report.md), then run the overlay. Do not edit `skills/engineering/improve-codebase-architecture/` by hand. |
| Drop or change an upstream skill | Do not delete it. Leave it stock so the next merge does not resurrect a fight. If you really do not want it in the plugin, that is a future overlay feature; today the plugin still ships the full upstream promoted set plus personal. |

Consumer setup is **`/setup-john-skills`**. That personal skill follows the upstream `setup-matt-pocock-skills` procedure (and needs that folder installed for its templates). Do not rename the upstream folder. The overlay rewrites `/setup-matt-pocock-skills` pointers in a listed set of engineering SKILL.md files so `/to-spec`, `/to-tickets`, and friends tell the user to run `/setup-john-skills`.

Section A **recommends Nonlinear** (MCP server `nonlinear`, not Linear.app). The seed lives in the personal setup folder so a consumer install copies it. To remove that default, see the table above. GitHub remains available if they say no.

When Nonlinear is the tracker, **operational notes stay off git**. Research findings, investigation dumps, and similar planning artifacts are Nonlinear comments. Glossary and ADR files are not created unless the user asks. Product code still lands in the repo. The one-time `docs/agents/*` files setup writes are the other exception, so later skills can find the tracker. That policy lives in the Nonlinear `issue-tracker` and `domain` seeds. `research` is overlay-copied so it actually reads that Artifacts section (upstream research always writes a file). Small text replacements on `wayfinder`, `domain-modeling`, and `triage` stop those skills from creating `research/` branches or glossary files when the tracker/domain docs say not to. The architecture overlay copy carries the same glossary-write rule.

## Overlay-managed files

These are the only upstream paths the overlay rewrites. They **will** conflict on some merges. That is expected, and the sync script's job:

- `package.json`
- `package-lock.json` (package name only)
- `.changeset/config.json` (changelog repo only)
- `CHANGELOG.md` (package heading only)
- every `.changeset/*.md` except `README.md` (package name in the frontmatter, so `changeset version` matches `package.json`)
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `README.md`
- `AGENTS.md`
- `.agents/install-block.md`
- `skills/productivity/grilling/SKILL.md` (copied from `fork/skills/grilling.md`)
- `skills/engineering/research/SKILL.md` (copied from `fork/skills/research.md`)
- `skills/engineering/code-review/SKILL.md` (copied from `fork/skills/code-review.md`)
- `skills/engineering/code-review/HTML-REPORT.md` (copied from `fork/skills/code-review-html-report.md`)
- `skills/engineering/code-review/agents/openai.yaml` (copied from `fork/skills/code-review-openai.yaml`)
- `skills/engineering/improve-codebase-architecture/SKILL.md` (copied from `fork/skills/improve-codebase-architecture.md`)
- `skills/engineering/improve-codebase-architecture/HTML-REPORT.md` (copied from `fork/skills/architecture-html-report.md`)
- the engineering `SKILL.md` files listed in `fork/config.json` `managedFiles` that only get text replacements (`/setup-john-skills` pointers, wayfinder research-artifact destination, domain-modeling / triage glossary writes)

Everything else should merge as if this were not a fork.

`grilling` is overlay-copied because Cursor's `AskQuestion` picker is the daily-driver win and upstream will not ship a harness-specific question UI. After a sync, skim `git show upstream/main:skills/productivity/grilling/SKILL.md` and port any new interview rules (frontier, facts vs decisions, confirmation gate) into `fork/skills/grilling.md`. Then re-run the overlay. Do not port the ❓ / ➡️ markdown format back in.

`research` is overlay-copied because upstream always writes a Markdown file, and this fork's Nonlinear consumers put findings on the issue instead. After a sync, skim `git show upstream/main:skills/engineering/research/SKILL.md` and port any new research rules into `fork/skills/research.md`, keeping the "read the tracker Artifacts section" destination. The copy stays tracker-generic: GitHub / local-markdown consumers with no Artifacts section still get a file.

`code-review` is overlay-copied because this fork uses it as the PR-review gate. The copy keeps upstream's pin, spec hunt, standards hunt, parallel sub-agents, citations, and separate axes, then adds Simplicity, Security, Correctness, and Tests. Axes with findings also get an HTML report in the OS temp directory. A clean axis stays markdown only. `/implement` is unchanged: it still calls `code-review` and commits the fixes. After a sync, skim `git show upstream/main:skills/engineering/code-review/SKILL.md` and port any new process rules into `fork/skills/code-review.md`. Keep `/setup-john-skills` in the copy; this file is no longer on the text-replacement list.

`improve-codebase-architecture` is overlay-copied so its HTML report uses the same collapsible labelled layout as the other fork reports. Candidates are `ARC-1`, `ARC-2`, and so on. The copy keeps upstream's explore, deletion test, diagrams, top recommendation, and grilling loop, and keeps the Nonlinear glossary-write rule that used to be a text replacement. After a sync, skim `git show upstream/main:skills/engineering/improve-codebase-architecture/SKILL.md` and `HTML-REPORT.md`, then port any new process or diagram rules into the fork copies.

## Why not rewrite the skills in place

Every local edit to an upstream `SKILL.md` becomes a conflict the next time Matt changes that skill. The overlay exists so the files installers care about can wear your name, while the procedures you actually want updates for stay identical to upstream. The deliberate overlay copies are `grilling` (Cursor's question UI), `research` (tracker Artifacts destination), `code-review` (six-axis review with an HTML report for findings), and `improve-codebase-architecture` (collapsible labelled HTML report). All four are owned in `fork/` and re-copied on every sync.
