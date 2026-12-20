---
name: ask-me
description: Ask which personal (this-fork) skill fits. For Matt's catalog, type /ask-matt.
disable-model-invocation: true
---

# Ask Me

Router for **this fork's** skills in `skills/personal/`. It does not replace `/ask-matt`. That skill still maps the upstream catalog. Do not call `ask-matt` through the Skill tool: it is user-invoked, so only the human can fire it. Tell them to type `/ask-matt`.

## Personal skills

- **`/ask-me`**: this router.
- **`/setup-john-skills`**: run once per consumer repo. Defaults the issue tracker to Nonlinear (Cursor MCP `nonlinear`). If another skill says to run `/setup-matt-pocock-skills`, that means this. When Nonlinear is the tracker, research findings and similar notes are comments on the Nonlinear issue, not files or `research/` branches in git. Glossary and ADR files are not created unless you ask.
- **`/design-review`**: critique the look of the page in view. Surveys the app's visual system, judges palette, stylization, patterns, and alternatives, writes an HTML report, then always runs `/visual-prototype` on those alternative looks. Must see the running UI.
- **`/visual-prototype`**: throwaway look-and-feel variants of the current page (palette, type, spacing, density, component styling). Keeps structure and behaviour. `/design-review` calls this after the report. You can also type it on its own. For layout or interaction questions, type `/prototype`.

## Overlay copies

These keep the upstream names. `/ask-matt` still describes the upstream versions.

- **`/code-review`**: six-axis review of the diff since a fixed point: Standards, Spec, Simplicity, Security, Correctness, Tests. Axes with findings also get a visual HTML report with collapsible labelled findings. A clean axis is markdown only. `/implement` still calls this skill and commits the fixes.
- **`/improve-codebase-architecture`**: scan a codebase for deepening opportunities, present them as a visual HTML report with collapsible labelled candidates (`ARC-1`, `ARC-2`, ...), then grill through whichever one you pick.

When there is no personal skill for the job, say so. If the work is an upstream flow (grill, spec, tickets, implement, triage, and the rest), tell the user to type `/ask-matt`. For `/code-review` and `/improve-codebase-architecture`, use the overlay descriptions above.

## Adding a personal skill

New daily-driver skills this fork owns go in `skills/personal/<name>/`, not in `engineering/` or `productivity/`. Update this list, update `skills/personal/README.md`, then run `node scripts/apply-fork-overlay.mjs` so the plugin ships the new path. The longer version is [FORK.md](../../../FORK.md).
