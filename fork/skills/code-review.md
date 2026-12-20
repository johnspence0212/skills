---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along six axes: Standards, Spec, Simplicity, Security, Correctness, and Tests. Runs the axes in parallel sub-agents. Axes with findings also get a visual HTML report; a clean axis is markdown only. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Six-axis review of the changes since a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards and the patterns already established in the surrounding code?
- **Spec**: does the code faithfully implement the originating issue / spec?
- **Simplicity**: is the change as small as the spec allows, free of slop, and free of overengineering?
- **Security**: does the diff introduce a vulnerability? Diff-scoped, not a pentest of the rest of the app.
- **Correctness**: does the new behaviour actually work, including null paths, races, off-by-one, swallowed errors, and broken contracts?
- **Tests**: does the change have tests that would fail if the behaviour were deleted, at the right seams, without tautology or mock drift?

Each axis runs as a **parallel sub-agent** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-john-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside the parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

Also name the neighbouring files in each touched module. The Standards sub-agent reads those for **established patterns**: how this repo already handles the same job (error handling, naming, module shape, test layout). A documented repo standard wins over a surrounding pattern.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn the sub-agents in parallel

Issue the sub-agent calls together, in the foreground, and aggregate the reports they return. Skip the Spec sub-agent when there is no spec.

Every sub-agent brief ends with: "Assign each finding a severity: Blocker, Should fix, or Nit. Cite the file and hunk. Perform this review directly. Do not invoke `/code-review` or spawn additional agents."

**Standards sub-agent prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3, the neighbouring files for established patterns, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); (b) every place the diff breaks an established pattern in the surrounding code: name the pattern and quote both the surrounding example and the new hunk; and (c) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, surrounding-pattern breaks and baseline smells are judgement calls, and a documented repo standard overrides both. Skip anything tooling enforces."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

**Simplicity sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec, or "no spec available".
- The brief: "Report slop and overengineering in the diff. Slop: leftover debug, commented-out code, unused imports or params, comments that restate the code, narration the reader does not need. Overengineering: abstractions, hooks, config, generics, or layers the spec does not need, and any change larger than the smallest one that meets the spec. Quote the hunk. Skip a smell the Standards baseline already names only when you have nothing further to say; otherwise report the extra cost."

**Security sub-agent prompt** should include:

- Both diff commands and the commit list.
- The brief: "Review only the diff. Report vulnerabilities the change introduces or newly exposes: secrets in the tree, injection (SQL, command, XSS, path), authn or authz bypass, unsafe deserialization, SSRF, open redirects, sensitive data in logs. This is not a pentest of unchanged code. Quote the hunk and name the class of bug."

**Correctness sub-agent prompt** should include:

- Both diff commands and the commit list.
- The brief: "Report defects in the new behaviour: null or undefined paths, off-by-one, races, swallowed errors, broken contracts with callers, and logic that does not do what the code claims. Quote the hunk and say what goes wrong at runtime."

**Tests sub-agent prompt** should include:

- Both diff commands and the commit list.
- The **test baseline** below, pasted in full.
- The brief: "Report gaps in the tests for this change. A finding needs a citation: the missing behaviour, or the test file and the anti-pattern. Skip production-code style; that belongs to other axes."

Test baseline:

- **Missing coverage**: the change has no test that would fail if the new behaviour were deleted.
- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel. The tell: the test breaks when you refactor but behaviour hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does, so it passes by construction.
- **Mock drift**: a boundary mock returns, raises, or writes something the real dependency never would.
- **Wrong seam**: tests internals instead of the public interface the change actually exposes.

### 5. Aggregate

Present the reports under `## Standards`, `## Spec`, `## Simplicity`, `## Security`, `## Correctness`, and `## Tests`, verbatim or lightly cleaned. Label each finding as [HTML-REPORT.md](HTML-REPORT.md) describes, and use those ids in this chat report. Do **not** merge or rerank findings, because the axes are deliberately separate (see _Why six axes_).

A **clean axis** is one with no findings. Write `No findings.` under that heading. A clean axis stays in this markdown report only.

When any axis has findings, write a visual HTML report for those axes. Follow [HTML-REPORT.md](HTML-REPORT.md). Resolve the temp dir from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and write to `<tmpdir>/code-review-<timestamp>.html`. Open it for the user (`xdg-open <path>` on Linux, `open <path>` on macOS, `start <path>` on Windows) and tell them the absolute path. When every axis is clean, skip the HTML report.

Always close the chat report with:

- Total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes.
- **Merge danger**: whether the change is a one-way or two-way door, and the blast radius (who or what breaks if this merges).
- **Evidence**: only when the diff changes UI or other user-visible behaviour. Say whether a screenshot, test run, or before/after output is present. When the diff is not user-visible, omit this line.

The markdown report in chat is the review. `implement` and `implement-spec` consume that report. The HTML file is the visual companion for axes that have findings.

## Why six axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Code that meets the spec with a pile of unused abstraction → **Spec pass, Simplicity fail.**
- Code that works on the happy path and leaks a secret or an injection → **Correctness pass, Security fail.**
- Code that looks right and has no test that can fail → **Correctness pass, Tests fail.**

Reporting them separately stops one axis from masking the other.
