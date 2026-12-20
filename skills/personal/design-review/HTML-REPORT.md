# HTML Report Format

The design review is rendered as a single self-contained HTML file in the OS temp directory. Tailwind comes from the CDN. Screenshots of the running UI sit beside the report and are embedded with relative paths.

Write this file on every run. Keep the four axes separate. The report records findings and leaves the page as it is.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Design review for {{page name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="survey">...</section>
      <section id="look-larger">...</section>
      <section id="palette" class="space-y-6">...</section>
      <section id="stylization" class="space-y-6">...</section>
      <section id="patterns" class="space-y-6">...</section>
      <section id="alternatives" class="space-y-6">...</section>
    </main>
  </body>
</html>
```

Drop `#look-larger` when the problems stay on this page. A clean axis still appears, with `No findings.`

## Header

App or repo name, page name, route, date, and a compact legend: Must fix, Should fix, Nit. No introduction paragraph. Straight into the survey, then the axes.

## Labels

Give every finding and every alternative direction a stable id, numbered within its axis:

- Palette: `PAL-1`, `PAL-2`, ...
- Stylization: `STY-1`, `STY-2`, ...
- Patterns: `PAT-1`, `PAT-2`, ...
- Alternatives: `ALT-1`, `ALT-2`, ...

Use the same ids in the chat markdown report. Put the id on the card title, and set the card `id` to that label so `#PAL-1` jumps to it.

## Collapsible headers

Survey, look larger, and each axis is a `<details>` whose summary is the section name. Axes include the finding count. Sections start open and may stay open together. Findings stay visible cards under the open axis.

```html
<details open class="space-y-4">
  <summary class="cursor-pointer text-lg font-serif">Palette (2)</summary>
  <article id="PAL-1" class="rounded-lg border border-slate-200 bg-white p-4">
    <h3 class="font-medium">PAL-1 · Must fix · Light message text fails 4.5:1</h3>
    ...
  </article>
</details>
```

A clean axis still uses the same `<details>`, with summary `Patterns (0)` and body `No findings.`

## Survey

One card inside the Survey `<details>`. The visual system this page is judged against: palette swatches, type, spacing, density, and the components neighbouring screens already use. Include a screenshot of the pinned page.

## Look larger

Only when the page's problems are system-level. One card inside the Look larger `<details>`: what is shared (tokens, a component, the shell) and why reviewing this page alone will miss it.

## Finding card

Each critique finding is one `<article>`:

- **Title**: label, severity, and short title.
- **Badge row**: severity (`Must fix` = red, `Should fix` = amber, `Nit` = slate) and the axis name.
- **Evidence**: screenshot crop or the running-page capture, plus the token, component, or neighbouring screen.
- **Fix**: one sentence. What would make this page match the survey, or why the survey itself should change.

No paragraphs of explanation.

## Alternative card

Each direction is one `<article>`:

- **Title**: label and short name for the look.
- **What changes**: palette, type, spacing, density, component styling.
- **Tradeoff**: one sentence.
- **Keeps**: structure and behaviour, unless this direction explicitly changes them.

## Style guidance

- Lean editorial, not corporate-dashboard. Generous whitespace. Serif optional for headings (`font-serif` works well with stone/slate).
- Colour sparingly: red for Must fix, amber for Should fix, slate for Nit. Palette findings may show the actual swatches.
- The only script is the Tailwind CDN. Collapse uses native `<details>`. The report is otherwise static.

## Tone

Plain English, concise. No hedging, no throat-clearing. If a sentence could be a bullet, make it a bullet. If a bullet could be cut, cut it.
