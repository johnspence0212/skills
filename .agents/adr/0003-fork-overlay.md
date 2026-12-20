# Fork overlay: identity and personal skills without rewriting upstream files

This repo is a tracked fork of `mattpocock/skills`. The goal is to wear a local identity (plugin name, author, install URLs, extra skills) while still merging `upstream/main` as a routine operation.

## Constraint

Almost every interesting improvement in this catalog is an edit to a `SKILL.md`, a docs page, `ask-matt`, or the README. A fork that rewrites those in place will fight every upstream pull. Renaming `setup-matt-pocock-skills` or `ask-matt` is the same class of mistake: the next upstream commit to that path is a rename-plus-edit conflict.

Installers nevertheless have to read a handful of identity files (`package.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, the README install story). Those cannot stay Matt's if this GitHub repo is the thing you install. The release workflow has the same constraint: `changeset version` looks up the package name in each changeset, so those files have to name this fork's package after the overlay renames `package.json`.

## Decision

Keep a **declarative overlay** in `fork/`:

- `fork/config.json` is the identity (names, URLs, extra npm scripts).
- Snippets next to it own the README banner, the install section, the AGENTS.md fork addendum, and the install-block copy.
- `skills/personal/` is the only bucket this fork adds. Upstream will never have it, so it never conflicts. `scripts/link-skills.sh` already picks it up (it skips only `deprecated/` and `misc/`).
- `scripts/apply-fork-overlay.mjs` paints identity onto the managed files, including changeset package names, the lockfile package name, the changelog heading, and the changeset changelog repo. It is idempotent. `--check` is what CI runs.
- `scripts/sync-upstream.sh` merges `upstream/main`, and on conflict **takes upstream** on managed files, then re-runs the overlay.

`ask-matt` is not patched. Personal routing lives in `/ask-me`. User-invoked skills cannot call each other; `/ask-me` tells the human to type `/ask-matt` for the upstream map.

The Claude plugin for this fork ships the full upstream promoted set **plus** every `skills/personal/*/SKILL.md`. Personal skills get no aihero.dev docs page.

## Exception: consumer setup

The command a consumer types is `/setup-john-skills` (`skills/personal/setup-john-skills`). It does not duplicate the setup procedure. It reads the sibling `setup-matt-pocock-skills` folder and follows it, because that folder is also where the tracker templates live. User-invoked skills cannot call each other, so the wrapper loads the procedure by reading `SKILL.md`, not via the Skill tool.

Section A recommends **Nonlinear** (Cursor MCP `nonlinear`, not Linear.app) instead of GitHub-because-remote. The seed files sit in the personal setup folder so skills.sh copies them into consumers, and so deleting the Section A / Section C overrides plus those three markdown files (`issue-tracker-nonlinear.md`, `triage-labels-nonlinear.md`, `domain-nonlinear.md`) removes the default without touching overlay-managed upstream files.

A listed set of engineering SKILL.md files still tell the user to run `/setup-matt-pocock-skills`. The overlay rewrites those slash-command pointers to `/setup-john-skills`. Those files are overlay-managed: take upstream on conflict, then re-replace. The upstream setup skill itself stays stock so its procedure and templates keep merging.

## Exception: grilling

Upstream grilling asks in plain chat with ❓ / ➡️ icons and refuses harness question UIs (see `.out-of-scope/native-question-tool.md`). This fork is Cursor-first. `fork/skills/grilling.md` is copied onto `skills/productivity/grilling/SKILL.md` so `/grill-me`, `/grill-with-docs`, `/triage`, `/wayfinder`, and `/improve-codebase-architecture` all pick up Cursor's `AskQuestion` tool without each wrapper being patched. The design tree, frontier, facts-vs-decisions split, and confirmation gate stay. After an upstream grilling change, port interview-rule diffs into `fork/skills/grilling.md`; do not port the icon format back.

This is a listed overlay, not an in-place edit of an unmanaged skill.

## Exception: code-review

Upstream `code-review` is a two-axis markdown review (Standards and Spec) and leaves bug hunting to the harness. This fork uses the skill as the PR-review gate. `fork/skills/code-review.md` is copied onto `skills/engineering/code-review/SKILL.md`, with `HTML-REPORT.md` and `agents/openai.yaml` copied beside it. The copy keeps the pin, spec hunt, standards hunt, parallel sub-agents, citations, and separate axes, then adds Simplicity, Security, Correctness, and Tests. Axes with findings get an HTML report; a clean axis stays markdown only. `/implement` stays stock and picks up the overlay because it calls `code-review` by name. After an upstream `code-review` change, port process-rule diffs into `fork/skills/code-review.md`. Do not patch `ask-matt`; `/ask-me` describes the overlay.

This is a listed overlay, not an in-place edit of an unmanaged skill.

## Exception: architecture review HTML

Upstream `improve-codebase-architecture` writes a visual HTML report with unlabelled candidate cards. This fork uses the same collapsible labelled layout as the other HTML reports. `fork/skills/improve-codebase-architecture.md` is copied onto `skills/engineering/improve-codebase-architecture/SKILL.md`, with `HTML-REPORT.md` copied beside it. The copy keeps the explore step, deletion test, diagrams, top recommendation, and grilling loop, labels each candidate `ARC-1`, `ARC-2`, and so on, and keeps the Nonlinear glossary-write rule. After an upstream architecture change, port process and diagram diffs into the fork copies. Do not patch `ask-matt`; `/ask-me` describes the overlay.

This is a listed overlay, not an in-place edit of an unmanaged skill.

## Exception: Nonlinear artifacts stay off git

Upstream `research` always writes a Markdown file. Upstream `wayfinder` captures research on a throwaway `research/<name>` branch. Upstream `domain-modeling` creates `GLOSSARY.md` and ADRs lazily. This fork's default consumer tracker is Nonlinear, and those artifacts belong on the issue as comments, not in git.

The policy itself lives in the personal setup seeds (`issue-tracker-nonlinear.md` **Artifacts**, `domain-nonlinear.md`), so deleting those seeds restores upstream file writes for new consumer setups. Skills that never read the tracker still have to be told: `fork/skills/research.md` is copied onto `skills/engineering/research/SKILL.md`, the architecture overlay copy carries the glossary-write rule, and small text replacements on `wayfinder`, `domain-modeling`, and `triage` consult that Artifacts / domain doc. Those replacements no-op when the consumer tracker has no Artifacts section.

Do not patch `ask-matt` for this. `/ask-me` states the Nonlinear default.

## Why not the alternatives

- **Rewrite README and skills in place.** Maximum "this is mine", maximum merge pain. Rejected.
- **Subtree or vendor copy under `vendor/`.** Makes the overlay unnecessary, but also makes the plugin paths and `npx skills add` layout a second tree to teach. Rejected while the fork is still "Matt's catalog plus extras".
- **git merge ours on identity files.** Drops upstream's new promoted skills and version bumps. The overlay's "take theirs, then patch" keeps those.
- **A `personal/` bucket inside `engineering/`.** Contaminates the promoted merge surface and forces `ask-matt` / docs / plugin edits for every new skill.

## Invariants

- Do not rename or edit upstream skills to add fork behaviour, except overlay copies and text replacements listed in `fork/config.json`. Overlay copies today: `grilling`, `research`, `code-review`, `improve-codebase-architecture`.
- New daily-driver skills this fork owns go in `skills/personal/`, and `/ask-me` must mention them.
- Overlay-managed files are listed once, in `fork/config.json`. Adding a new managed file is a deliberate expansion of the conflict surface.
- After every overlay change, `node scripts/apply-fork-overlay.mjs --check` is clean.
