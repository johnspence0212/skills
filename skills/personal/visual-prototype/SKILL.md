---
name: visual-prototype
description: Show look-and-feel variants of the current page. Use when the user wants to try palette, type, spacing, density, or component-styling options on a running page, asks for visual variants, or when design-review hands off alternative directions.
---

# Visual Prototype

A visual prototype is **throwaway UI that answers a look-and-feel question**. Keep the page's structure and behaviour. Vary palette, type, spacing, density, and component styling.

If the question is layout, information hierarchy, or interaction, call the Skill tool with "prototype". That skill owns structure. This one owns the look.

## Process

### 1. Pin the page and the directions

The subject is the page the user is looking at, or the page named in a design-review handoff. If neither is clear, ask.

Take the directions from the user, or from the labelled alternatives a design review just produced. Default to **3 variants**. Cap at 5. One of the variants may be the current look, labelled as the baseline.

Write the plan in one line at the top of the prototype:

> "Three visual variants of the settings page, switchable via `?variant=`, on the existing `/settings` route."

Done when the page, the look-and-feel question, and the variant list are named.

### 2. See the running UI

Open the running app and look at the pinned page. If the app is not running, start it with the project's usual command. If it cannot be started, stop and say so.

Done when the current page is visible in the running app.

### 3. Build variants that disagree about look

Render the variants on the existing route, gated by a `?variant=` search param. Keep the existing data fetching, params, and auth. Only the visual treatment changes.

Hold each variant to:

- The page's current structure and behaviour, unless a chosen direction explicitly changes them.
- A distinct look: palette, type, spacing, density, or component styling. Three near-identical colour tweaks are wallpaper.
- The project's styling system (Tailwind, CSS variables, a component library, whatever the app already uses).
- A clear exported name, e.g. `VariantA`, `VariantB`, `VariantC`.

Throwaway from day one. Name the files so a casual reader can see they are a prototype. Skip tests, extra abstractions, and production hardening. Finish the visual treatment: that look is the work.

Done when each variant is a different look of the same page, running on the real route.

### 4. Wire the switcher

Create a single switcher on the route:

```tsx
// pseudo-code, adapt to the project's framework
const variant = searchParams.get('variant') ?? 'A';
return (
  <>
    {variant === 'A' && <VariantA {...data} />}
    {variant === 'B' && <VariantB {...data} />}
    {variant === 'C' && <VariantC {...data} />}
    <VisualPrototypeSwitcher variants={['A','B','C']} current={variant} />
  </>
);
```

The switcher is a small fixed-position bar at the bottom-centre of the screen:

- Left and right arrows cycle variants and wrap around.
- The label shows the current key and name, e.g. `B (Warmer palette)`.
- Arrow keys also cycle, unless an `<input>`, `<textarea>`, or `[contenteditable]` is focused.
- The bar is visually distinct from the page, so it is obviously not part of the design being judged.
- Hide it in production builds.

Clicking an arrow updates `?variant=` through the project's router so the variant is shareable and reload-stable.

Done when flipping variants in the running app changes the look and leaves structure and behaviour in place.

### 5. Hand it over

Surface the URL and the `?variant=` keys. Look at each variant in the running UI. The useful feedback is usually "the palette from B with the density from C".

Done when the user can open the running page and switch variants.

### 6. Capture the answer and clean up

Once a look has won, capture the answer (which variant and why). Fold the winner into the real UI later as production code. Commit the full set of variants to a throwaway branch, out of main, and leave a pointer to that branch on the implementation issue. Main keeps the decision, not the switcher.

Done when the winning look is recorded and the prototype is off main.
