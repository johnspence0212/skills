---
name: design-review
description: Critique the look of the page in view and write an HTML report.
disable-model-invocation: true
---

# Design Review

Critique the look of the **page in view**. Survey the app's current visual system first, then judge this page against that survey on four axes. Write an HTML report. This skill reports. It does not restyle the page. After the report, it always calls `visual-prototype` so the alternative looks run on the live page.

The four axes stay separate:

- **Palette**: colour roles, contrast, tokens versus one-off values, and colour used as the only signal.
- **Stylization**: spacing, type, radius, shadow, and density, judged against the rest of the product.
- **Patterns**: whether this page reuses the app's existing components and interaction patterns.
- **Alternatives**: heavier research into how this page could look and feel better.

## Process

### 1. Pin the page

The subject is the page the user is looking at. If they named a route, component, or screen, use that. If they did not, and the current page is unclear, ask which page.

Done when the page, its route, and how to open it are named.

### 2. See the running UI

Open the running app and look at the pinned page. A screenshot of the live UI is the evidence. Reading CSS or component files alone is not enough.

If the app is not running, start it with the project's usual command and wait until the page renders. If it cannot be started, stop and say so.

Capture a screenshot of the pinned page, plus the neighbouring screens the survey needs. Save them beside the report in the OS temp directory.

Done when screenshots of the running pinned page exist.

### 3. Survey the app's visual system

Read what the product already has, from the running UI and the repo:

- Colour tokens, type scale, spacing, radius, shadow, and density.
- The component library and the patterns neighbouring pages already use.
- Light and dark themes, if the app has both.

The survey is the baseline for axes 1 to 3. The pinned page is still the subject. If the page's problems are really system-level (tokens, shared components, the shell), the report says to **look larger**.

Done when the survey names the tokens, type, spacing, density, and the components this page uses.

### 4. Critique on four axes

Judge the pinned page against the survey. Keep the axes separate. A page can pass one and fail another.

**Palette.** Report weak contrast, colours with no clear role, one-off hex where a token exists, light/dark drift, and colour as the only signal.

**Stylization.** Report spacing, type, radius, shadow, or density that does not match the rhythm of neighbouring screens.

**Patterns.** Report one-off controls that look almost like a button, card, form, table, or empty state the app already has.

**Alternatives.** This is the heavier research step. Propose how the page could look and feel better, grounded in the survey, the job the page is doing, and comparable products where that helps. Each direction names what changes (palette, type, spacing, density, component styling) and the tradeoff. Keep the page's structure and behaviour unless a direction explicitly changes them.

Assign each critique finding a severity: **Must fix**, **Should fix**, or **Nit**. Cite the screenshot, the token or component, and the neighbouring screen when the finding is a mismatch.

Label every finding and every alternative direction as [HTML-REPORT.md](HTML-REPORT.md) describes.

Done when every axis has either labelled findings or `No findings.`, and Alternatives has at least one labelled direction or a reason none is warranted.

### 5. Write the HTML report

Follow [HTML-REPORT.md](HTML-REPORT.md). Resolve the temp dir from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and write to `<tmpdir>/design-review-<timestamp>.html`. Open it for the user (`xdg-open <path>` on Linux, `open <path>` on macOS, `start <path>` on Windows) and tell them the absolute path.

Also write a short markdown recap in chat: the page, whether to look larger, labelled findings per axis, and the labelled alternative directions.

Done when the HTML file is open and the chat recap is written.

### 6. Prototype the alternative looks

Call the Skill tool with "visual-prototype". Pass the pinned page, its route, and every labelled alternative direction from this review. Include the current look as the baseline variant.

If Alternatives recorded a reason none is warranted, skip the call and say so.

Structure and interaction questions belong to `/prototype`. Tell the user to type `/prototype` for those.

Done when `visual-prototype` has handed over the running variants, or the skip is stated.
