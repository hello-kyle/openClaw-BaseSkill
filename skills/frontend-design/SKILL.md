---
name: frontend-design
description: Translate design principles into front-end implementation — token-based styling, component variants, responsive breakpoints, motion, and accessibility — for production-grade UI. Use when implementing a design into code, when an existing UI needs to be brought up to design-system standards, or when bridging from a Figma file to React/HTML.
---

# frontend-design

`web-design-guidelines` covers the principles; `frontend-design` covers how those principles land in production code. Tokens → primitives → composed components → screens.

## When to use

- Implementing a Figma or sketch into a real UI.
- Refactoring a UI with ad-hoc styling into a token-based system.
- Reviewing whether a built UI matches a design intent.

## The implementation stack

1. **Tokens.** Color, spacing, radius, type, motion — all named, all referenced by name.
2. **Primitives.** `Button`, `Input`, `Card`, `Stack`, `Inline`, `Grid`. Built from tokens, no inline styles.
3. **Composed components.** `Form`, `NavBar`, `Hero`. Built from primitives.
4. **Screens.** Composed components arranged for a page. No styling here that isn't a token.

If you find yourself writing a hex code or a magic pixel number in a screen, the system is leaking — push it down a layer.

## Token shape

```ts
export const tokens = {
  color: {
    bg: { default: '#ffffff', subtle: '#f5f5f7', inverted: '#0a0a0a' },
    fg: { default: '#0a0a0a', muted: '#5a5a64', inverted: '#ffffff' },
    accent: { default: '#0066ff', hover: '#0052cc' },
    success: '#0a8a3f', warn: '#a85b00', danger: '#c00018',
  },
  space: { 1: 4, 2: 8, 3: 12, 4: 16, 5: 24, 6: 32, 7: 48, 8: 64 },
  radius: { sm: 4, md: 8, lg: 12, full: 9999 },
  type: {
    size: { xs: 12, sm: 14, base: 16, lg: 20, xl: 24, '2xl': 32, '3xl': 48 },
    weight: { normal: 400, medium: 500, semibold: 600, bold: 700 },
    family: { sans: 'Inter, system-ui, sans-serif', mono: 'JetBrains Mono, monospace' },
  },
  motion: { fast: '120ms', base: '180ms', slow: '320ms', easing: 'cubic-bezier(.2,.8,.2,1)' },
}
```

## Component variants

Codify variants explicitly. A `Button` has variant ∈ {primary, secondary, ghost, destructive} and size ∈ {sm, md, lg}. Each variant maps to a token combination. No "intermediate" variants.

```ts
const buttonVariants = cva('inline-flex items-center justify-center rounded-md', {
  variants: {
    intent: {
      primary: 'bg-accent text-on-accent hover:bg-accent-hover',
      secondary: 'bg-subtle text-default hover:bg-muted',
      ghost: 'bg-transparent hover:bg-subtle',
      destructive: 'bg-danger text-white',
    },
    size: { sm: 'h-8 px-3 text-sm', md: 'h-10 px-4 text-base', lg: 'h-12 px-6 text-lg' },
  },
})
```

## Responsive

- **Mobile-first.** Default styles apply to mobile; breakpoints add up.
- Standard breakpoints: `sm 640 / md 768 / lg 1024 / xl 1280 / 2xl 1536`.
- Test the actual breakpoints at which content breaks, not just devices.
- Hide patterns that don't translate (e.g., hover-only affordances) on touch.

## Motion

- Default duration `180ms`; only go longer for entrances/exits that should be noticed.
- Easing: `cubic-bezier(.2,.8,.2,1)` is a good general-purpose curve.
- Honor `prefers-reduced-motion` — gate animations behind a check.

## Accessibility

- Every interactive element has a focus state. Visible. Always.
- Form fields have associated `<label>` (not placeholder-as-label).
- Color is never the only signal — pair with shape, icon, or text.
- Live regions for async UI updates.
- Skip-to-content link on every page.
- Keyboard testable: tab order, escape closes modals, arrow keys for menus.

## Dark mode

- Define tokens once with light/dark variants.
- Use CSS variables on a `[data-theme]` root, not class-toggling everywhere.
- Test contrast in both modes; what works in light often doesn't in dark.

## Workflow when implementing a design

1. **Extract tokens.** Read the design; list colors, spacings, type sizes used.
2. **Diff against existing tokens.** If close, snap to existing. If far, add a new token, don't inline.
3. **Build primitives that don't exist.** Don't reach for the screen yet.
4. **Compose the screen.** No magic values. If you reach for one, go back to step 1.
5. **Spot-check responsive.** Resize from 320px → 1440px and watch what breaks.
6. **A11y pass.** Keyboard nav, contrast, screen reader labels.

## Pitfalls

- **Inline styles everywhere.** Becomes unmaintainable. Use tokens.
- **One-off variant.** "Just this once" hex code → 18 of them by next quarter.
- **Animations on everything.** Motion should serve the user, not entertain the designer.
- **Skipping focus styles.** Removing `outline` without replacing it = keyboard-hostile UI.
