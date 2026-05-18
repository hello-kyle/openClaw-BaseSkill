---
name: tailwind-design-system
description: Build a token-driven, accessible Tailwind design system — theme config, primitives, variants via CVA, dark mode, and class hygiene. Use when starting a Tailwind project from scratch, when refactoring inline Tailwind soup into a system, or when introducing dark mode / brand theming to an existing Tailwind app.
---

# tailwind-design-system

Tailwind is a styling primitive, not a design system. Without discipline you get the same hex code repeated 47 times. This skill turns Tailwind into a system: theme tokens → primitives → variant-driven components → screens.

## When to use

- Greenfield Tailwind project.
- Refactoring "inline class soup" into a reusable system.
- Adding dark mode or multi-theme support.
- Standardizing variants across a growing component library.

## Token layer — `tailwind.config.ts`

Extend Tailwind's default theme. Use **semantic** names, not the literal color names.

```ts
import { type Config } from 'tailwindcss'

export default {
  darkMode: ['class', '[data-theme="dark"]'],
  theme: {
    extend: {
      colors: {
        bg: {
          DEFAULT: 'rgb(var(--bg) / <alpha-value>)',
          subtle: 'rgb(var(--bg-subtle) / <alpha-value>)',
        },
        fg: {
          DEFAULT: 'rgb(var(--fg) / <alpha-value>)',
          muted: 'rgb(var(--fg-muted) / <alpha-value>)',
        },
        accent: {
          DEFAULT: 'rgb(var(--accent) / <alpha-value>)',
          hover: 'rgb(var(--accent-hover) / <alpha-value>)',
        },
      },
      fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
      fontSize: { xs: '12px', sm: '14px', base: '16px', lg: '20px', xl: '24px' },
      borderRadius: { sm: '4px', md: '8px', lg: '12px' },
    },
  },
} satisfies Config
```

Define the CSS variables in `globals.css` with light and dark variants:

```css
:root {
  --bg: 255 255 255;
  --fg: 10 10 10;
  --accent: 0 102 255;
}
[data-theme='dark'] {
  --bg: 10 10 10;
  --fg: 245 245 247;
  --accent: 91 156 255;
}
```

Now `bg-bg`, `text-fg`, `bg-accent` work in both themes automatically.

## Primitive components

Build a small set of primitives that consume tokens. Other components only compose these.

- `<Button intent="primary | secondary | ghost | destructive" size="sm | md | lg">`
- `<Input>` `<Textarea>` `<Select>` — same intent / size pattern.
- `<Card>` with header / body / footer slots.
- `<Stack gap={2 | 4 | 6}>` for vertical rhythm.

Use `class-variance-authority` (CVA) for variants:

```ts
const button = cva('inline-flex items-center justify-center rounded-md font-medium transition', {
  variants: {
    intent: {
      primary: 'bg-accent text-white hover:bg-accent-hover',
      secondary: 'bg-bg-subtle text-fg hover:bg-bg-subtle/80',
      ghost: 'bg-transparent text-fg hover:bg-bg-subtle',
      destructive: 'bg-red-600 text-white hover:bg-red-700',
    },
    size: { sm: 'h-8 px-3 text-sm', md: 'h-10 px-4 text-base', lg: 'h-12 px-6 text-lg' },
  },
  defaultVariants: { intent: 'primary', size: 'md' },
})
```

## Class hygiene

- **Co-locate `cn()`** (tailwind-merge + clsx) so variants combine cleanly with consumer overrides.
- **No long inline soup in screens.** If a screen has > 5 classes that aren't layout, refactor into a component.
- **No magic numbers** (`mt-[37px]`). If it's not on the scale, change the scale or pick the nearest.
- **Run `prettier-plugin-tailwindcss`.** Auto-sorts classes so diffs stay readable.

## Dark mode

- `dark:` variants on tokens, not on raw colors. `bg-bg dark:bg-bg` works because the token already varies.
- Test contrast in both themes.
- Don't invert images; provide separate light/dark assets when needed (logos, illustrations).

## Responsive

- Mobile first. Stack vertical at base; switch to grid/horizontal at `md:`+.
- Standard breakpoints: `sm 640 / md 768 / lg 1024 / xl 1280 / 2xl 1536`.
- Test the breakpoint, not just the device.

## Common patterns

- **Container:** `mx-auto max-w-7xl px-4 sm:px-6 lg:px-8`.
- **Section:** `py-16 sm:py-24`.
- **Card:** `rounded-lg border border-fg/10 bg-bg p-6 shadow-sm`.
- **Truncate:** `truncate` (one line) or `line-clamp-2` (n lines).
- **Focus ring:** `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent focus-visible:ring-offset-2`.

## Workflow when adding a new component

1. Check if a primitive covers it. If yes, compose.
2. If new variants needed, add to the primitive's CVA — don't fork the primitive.
3. If the new variant uses a color or spacing not in the tokens, decide: add a token or pick a closer existing one.
4. Lint with the Tailwind class-order plugin.
5. Snapshot in light + dark.

## Pitfalls

- **Hex codes in components.** A leak. Push to tokens.
- **Variant explosion.** If you have 8 variants × 3 sizes × 2 themes, ask whether you really have 2 components.
- **Hidden `@apply` everywhere.** Tailwind's win is the class system; `@apply` undoes it. Reach for components first.
- **Forgetting `focus-visible`.** Removing the default outline without a replacement = keyboard-hostile.
