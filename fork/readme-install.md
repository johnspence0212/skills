## Installation

Two ways in, two philosophies. **The [Claude Code plugin](https://code.claude.com/docs/en/plugins)** from this fork is a marketplace you add yourself (this repo is not on Anthropic's official listing). **skills.sh** copies editable skill files into your project from [{{githubRepo}}](https://github.com/{{githubRepo}}). Pick one: installing both leaves you with every skill twice.

Installing the plugin, or adding this marketplace, only affects **your** agent on **your** machine. It does not install the skills for anyone else, and it does not write them into a consumer repo. Other people get this set only if they add `{{githubRepo}}` and install it themselves. Claude Code's official catalog still points at `{{upstream.pluginName}}`.

The skills live in the agent install. Each project only keeps the setup files from `/setup-john-skills`.

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add {{githubRepo}}
claude plugin install {{pluginName}}@{{marketplaceName}}
```

Or, from inside a session:

```
/plugin marketplace add {{githubRepo}}
/plugin install {{pluginName}}@{{marketplaceName}}
```

This fork is its own marketplace, not Anthropic's official listing. Add the marketplace once, then install. Turn on auto-update for it under `/plugin` → Marketplaces if you want installs to follow this repo.

If you still have the upstream plugin installed, uninstall it first so you do not end up with every skill twice:

```bash
claude plugin uninstall {{upstream.pluginName}}@claude-plugins-official
```

</details>

<details>
<summary><strong>Codex, Cursor, Grok, and other agents</strong></summary>

```bash
npx skills@latest add {{githubRepo}}
```

Pick the skills you want, and which coding agents to install them on. **The installer lets you choose which skills to take, so make sure `setup-john-skills` is one of them.** If the installer lists skills individually, also take `setup-matt-pocock-skills`: that folder is the procedure `/setup-john-skills` follows, not the command you type.

A native Codex plugin is on the roadmap in upstream (see [`.agents/adr/0002-ship-as-a-claude-code-plugin.md`](./.agents/adr/0002-ship-as-a-claude-code-plugin.md)).

</details>

<details>
<summary><strong>For tinkerers</strong></summary>

Use the same installer, on any agent, including Claude Code:

```bash
npx skills@latest add {{githubRepo}}
```

It writes the skills into your repo as ordinary files you own and can edit. Pull this fork when you want its latest, and run `scripts/sync-upstream.sh` in **this** repo when you want Matt's latest folded in (see [FORK.md](./FORK.md)).

</details>

<details>
<summary><strong>Maintainer: symlink this catalog</strong></summary>

From this repo, on the machine that edits the skills:

```bash
scripts/link-skills.sh
```

That links every skill outside `deprecated/` and `misc/` into `~/.claude/skills` and `~/.agents/skills`. Each entry is a symlink into this repo, so a `git pull` here updates every consumer repo on that machine. Re-run the script after adding, removing, or renaming a skill. This is the catalog owner's shortcut, not the install path for other people.

</details>

### 2. Run `/setup-john-skills` in each consumer repo

Open the project you are building, not this catalog, and run it once. Do not copy the skill files into every repo. Setup will:

- Recommend **Nonlinear** as the issue tracker (say yes, or pick GitHub / GitLab / Linear / local / other)
- Ask you what labels you apply to tickets when you triage them (`/triage` uses labels)
- Write the tracker runbook under `docs/agents/` (the only files setup should add). On Nonlinear, later research and similar notes are issue comments, not repo files.

That is this fork's setup command. Do not type `/setup-matt-pocock-skills`.

After that, type `/ask-matt` for the upstream flows and `/ask-me` for this fork's extras.

### 3. After you change a skill

Land the change in this repo and push `{{githubRepo}}`. Overlay skills such as `code-review` are edited in `fork/skills/`, then `node scripts/apply-fork-overlay.mjs`. Consumer repos do not pull skill changes on their own. Refresh the install:

| How you installed | How a change reaches your other repos |
| --- | --- |
| `scripts/link-skills.sh` | `git pull` in this catalog. The skills are symlinks, so every repo sees the new files immediately. |
| Claude Code plugin | Update the plugin. Turn on auto-update for the `{{marketplaceName}}` marketplace, or run `claude plugin update {{pluginName}}`. Claude treats a new plugin `version` as the update signal, so a skill change needs a version bump before plugin installs pick it up. |
| `npx skills@latest add {{githubRepo}}` | Run `npx skills@latest update` where those files were installed. Copied files do not follow this repo by themselves. |

You do not re-run `/setup-john-skills` for a skill edit. Re-run it only when the tracker, labels, or docs layout should change.

### 4. Bam - you're ready to go.
