# The canonical install block (this fork)

One install story, one wording. Change it here first, then run `node scripts/apply-fork-overlay.mjs` so `.agents/install-block.md` and the README install section stay in sync.

This repo is a tracked fork of [mattpocock/skills](https://github.com/mattpocock/skills). It is **not** on Claude Code's official marketplace. The primary Claude route is this repo's own marketplace. **[skills.sh](https://skills.sh/johnspence0212/skills)** copies editable skill files into a project from this GitHub repo.

Installing the plugin, or adding this marketplace, only affects the person who installs it. It does not install the skills for anyone else, and it does not write them into a consumer repo. Other people add `johnspence0212/skills` and install it themselves.

The skills live in the agent install. Each consumer repo only keeps the setup files from `/setup-john-skills`.

## Claude Code: the plugin

<canonical-block name="claude-code">

```bash
claude plugin marketplace add johnspence0212/skills
claude plugin install johnspence-skills@johnspence
```

Or, from inside a session:

```
/plugin marketplace add johnspence0212/skills
/plugin install johnspence-skills@johnspence
```

This fork is its own marketplace, not Anthropic's official listing. Add the marketplace once, then install. Turn on auto-update for it under `/plugin` → Marketplaces if you want installs to follow this repo.

If you still have the upstream plugin installed, uninstall it first so you do not end up with every skill twice:

```bash
claude plugin uninstall mattpocock-skills@claude-plugins-official
```

After a skill change lands on `johnspence0212/skills`, update the plugin:

```bash
claude plugin update johnspence-skills
```

Claude treats a new plugin `version` as the update signal, so a skill change needs a version bump before plugin installs pick it up.

</canonical-block>

## Codex, Cursor, Grok, and other agents: skills.sh

The plugin is Claude Code only. Everywhere else, skills.sh copies editable skill files into the project. Use the whole-set form on `README.md`:

<canonical-block name="skills-sh-whole-set">

```bash
npx skills@latest add johnspence0212/skills
```

Pick the skills you want, and which coding agents to install them on. **The installer lets you choose which skills to take: make sure `setup-john-skills` is one of them.** If the installer lists skills individually, also take `setup-matt-pocock-skills`: that folder is the procedure `/setup-john-skills` follows, not the command you type.

After a skill change lands on `johnspence0212/skills`, refresh the copied files:

```bash
npx skills@latest update
```

</canonical-block>

…and the single-skill form wherever one skill is named on its own.

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add johnspence0212/skills --skill=<name>
```

```bash
npx skills@latest update <name>
```

</canonical-block>

`skills@latest` is the pinned spelling in all three.

## Per consumer repo

In the project you are building, not this catalog, run `/setup-john-skills` once. Do not copy the skill files into every repo. Setup writes `docs/agents/` and an `## Agent skills` block. Re-run it only when the tracker, labels, or docs layout should change.

## Maintainer symlinks

From this repo, `scripts/link-skills.sh` links the skills into `~/.claude/skills` and `~/.agents/skills`. A `git pull` here then updates every consumer repo on that machine. Re-run the script after adding, removing, or renaming a skill.

## The two routes are exclusive

The plugin is a managed, read-only bundle you subscribe to. skills.sh writes files you own and edit. Installing both leaves the user with every skill twice: always say "pick one".

## Not the install story

Upstream's official Anthropic marketplace listing still points at `mattpocock/skills`. Users of **this** fork should not install that listing if they want the personal skills and the fork overlay. `.claude-plugin/marketplace.json` is the primary Claude route here, not a fallback.
