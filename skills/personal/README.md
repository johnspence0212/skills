# Personal

Fork-only skills. Upstream does not have this bucket, and never will, which is why new work you actually own goes here instead of into `engineering/` or `productivity/`.

They ship in **this fork's** Claude plugin (the overlay appends them). They get no aihero.dev docs page. Keep [`ask-me`](./ask-me/SKILL.md) accurate when you add, rename, or remove one. Then run `node scripts/apply-fork-overlay.mjs`.

See [FORK.md](../../FORK.md).

- **[ask-me](./ask-me/SKILL.md)**: Ask which personal skill fits. For the upstream catalog, type `/ask-matt`.
- **[design-review](./design-review/SKILL.md)**: Critique the look of the page in view against the app's visual system. HTML report with collapsible labelled findings. Always prototypes the alternative looks. Must see the running UI.
- **[setup-john-skills](./setup-john-skills/SKILL.md)**: Run once per consumer repo. Defaults to Nonlinear. Research and similar notes go on Nonlinear comments, not into git. The command you type instead of `/setup-matt-pocock-skills`.
- **[visual-prototype](./visual-prototype/SKILL.md)**: Show look-and-feel variants of the current page. Called by `design-review`, and reachable on its own. Structure and interaction stay with `/prototype`.
