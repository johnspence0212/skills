# HTML Report Format

The code review is rendered as a single self-contained HTML file in the OS temp directory. Tailwind comes from the CDN. Mermaid comes from the CDN only when a finding is about flow or coupling; most findings are a quoted hunk, a citation, and a severity badge.

Write this file only when at least one axis has findings. Omit every clean axis. Keep the axes separate: no top recommendation across axes, and no grilling loop.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Code review for {{repo name}}</title>
    <script>
      tailwind.config = { darkMode: "class" };
      (function () {
        var stored = null;
        try { stored = localStorage.getItem("code-review-theme"); } catch (e) {}
        var dark = stored ? stored === "dark" : window.matchMedia("(prefers-color-scheme: dark)").matches;
        document.documentElement.classList.toggle("dark", dark);
      })();
    </script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans dark:bg-slate-950 dark:text-slate-100">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="merge-danger">...</section>
      <section id="evidence">...</section>
      <section id="standards" class="space-y-6">...</section>
      <section id="spec" class="space-y-6">...</section>
      <section id="simplicity" class="space-y-6">...</section>
      <section id="security" class="space-y-6">...</section>
      <section id="correctness" class="space-y-6">...</section>
      <section id="tests" class="space-y-6">...</section>
    </main>
    <script>
      document.getElementById("theme-toggle").addEventListener("click", function () {
        var dark = document.documentElement.classList.toggle("dark");
        try { localStorage.setItem("code-review-theme", dark ? "dark" : "light"); } catch (e) {}
      });
    </script>
  </body>
</html>
```

Drop the Mermaid import when no card uses a diagram. Drop `#evidence` when the diff is not user-visible. Drop any axis section that is clean. Keep the theme boot script in `<head>` so the first paint matches the saved or system theme.

## Header

Repo name, fixed point, date, a compact legend (Blocker, Should fix, Nit), and a theme toggle button (`id="theme-toggle"`) that switches light and dark. No introduction paragraph. Straight into merge danger, then the axes that have findings.

## Merge danger

One card. **Door** is one-way or two-way. **Blast radius** is one short phrase, plus a sentence on who or what breaks if this merges.

## Evidence

Only when the diff is user-visible. One card: what evidence is present (screenshot, test run, before/after output), or that none was found.

## Labels

Give every finding a stable id, numbered within its axis:

- Standards: `STD-1`, `STD-2`, ...
- Spec: `SPEC-1`, `SPEC-2`, ...
- Simplicity: `SIM-1`, `SIM-2`, ...
- Security: `SEC-1`, `SEC-2`, ...
- Correctness: `COR-1`, `COR-2`, ...
- Tests: `TST-1`, `TST-2`, ...

Use the same ids in the chat markdown report. Put the id on the finding's collapsed header, and set the `<details>` `id` to that label so `#SEC-1` jumps to it.

## Collapsible headers

Each axis with findings is a `<details>` whose summary is the axis name and finding count. Each finding is a nested `<details>` whose summary is the label, severity, and title, for example `SEC-1 · Blocker · Token written to the log`.

Findings start collapsed so the labels can be scanned. Give every finding `<details>` the same `name="finding"` so opening one closes the others. Axis sections may stay open together.

```html
<details open class="space-y-4">
  <summary class="cursor-pointer text-lg font-serif">Security (2)</summary>
  <details name="finding" id="SEC-1" class="rounded-lg border border-slate-200 bg-white p-4 dark:border-slate-700 dark:bg-slate-900">
    <summary class="cursor-pointer font-medium">SEC-1 · Blocker · Token written to the log</summary>
    ...
  </details>
</details>
```

## Finding card

Each finding is one nested `<details>`:

- **Summary**: label, severity, and short title.
- **Badge row**: severity (`Blocker` = red, `Should fix` = amber, `Nit` = slate) and the axis name.
- **Files**: monospaced list, `font-mono text-sm`.
- **Citation**: the standards rule, spec line, smell, pattern, or test anti-pattern.
- **Hunk**: the quoted diff or code, in a `<pre>` block.
- **Fix**: one sentence.

Keep the body to those fields. If a diagram helps (a race, a leak across a seam, a call that now takes two hops), add a small Mermaid block under the hunk. Otherwise skip diagrams.

## Style guidance

- Lean editorial, not corporate-dashboard. Generous whitespace. Serif optional for headings (`font-serif` works well with stone/slate).
- Light: `bg-stone-50 text-slate-900`, cards `bg-white border-slate-200`. Dark: `dark:bg-slate-950 dark:text-slate-100`, cards `dark:bg-slate-900 dark:border-slate-700`.
- Colour sparingly: red for Blocker, amber for Should fix, slate for Nit. In dark mode, keep those badges readable (`dark:bg-red-950`, `dark:bg-amber-950`, `dark:bg-slate-800`).
- Hunks: `bg-slate-100 dark:bg-slate-950`.
- Scripts: Tailwind CDN, the theme boot and toggle, and the Mermaid ESM import when a card uses a diagram. Collapse uses native `<details>`.

## Tone

Plain English, concise. No hedging, no throat-clearing. If a sentence could be a bullet, make it a bullet. If a bullet could be cut, cut it.
