# HTML Report Format

The code review is rendered as a single self-contained HTML file in the OS temp directory. Tailwind comes from the CDN. Mermaid comes from the CDN only when a finding is about flow or coupling; most findings are a quoted hunk, a citation, and a severity badge.

Write this file only when at least one axis has findings. Omit every clean axis. Do not add a top recommendation across axes, and do not start a grilling loop.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Code review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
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
  </body>
</html>
```

Drop the Mermaid import when no card uses a diagram. Drop `#evidence` when the diff is not user-visible. Drop any axis section that is clean.

## Header

Repo name, fixed point, date, and a compact legend: Blocker, Should fix, Nit. No introduction paragraph. Straight into merge danger, then the axes that have findings.

## Merge danger

One card. **Door** is one-way or two-way. **Blast radius** is one short phrase, plus a sentence on who or what breaks if this merges.

## Evidence

Only when the diff is user-visible. One card: what evidence is present (screenshot, test run, before/after output), or that none was found.

## Finding card

Each finding is one `<article>`:

- **Title**: short, names the problem.
- **Badge row**: severity (`Blocker` = red, `Should fix` = amber, `Nit` = slate) and the axis name.
- **Files**: monospaced list, `font-mono text-sm`.
- **Citation**: the standards rule, spec line, smell, pattern, or test anti-pattern.
- **Hunk**: the quoted diff or code, in a `<pre>` block.
- **Fix**: one sentence.

No paragraphs of explanation. If a diagram helps (a race, a leak across a seam, a call that now takes two hops), add a small Mermaid block under the hunk. Otherwise skip diagrams.

## Style guidance

- Lean editorial, not corporate-dashboard. Generous whitespace. Serif optional for headings (`font-serif` works well with stone/slate).
- Colour sparingly: red for Blocker, amber for Should fix, slate for Nit.
- The only scripts are the Tailwind CDN and, when needed, the Mermaid ESM import. The report is otherwise static.

## Tone

Plain English, concise. No hedging, no throat-clearing. If a sentence could be a bullet, make it a bullet. If a bullet could be cut, cut it.
