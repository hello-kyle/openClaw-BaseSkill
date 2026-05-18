---
name: ui-ux-pro-max
description: Apply cross-stack UX heuristics and accessibility principles when designing or reviewing user-facing flows — onboarding, forms, navigation, empty states, error recovery, microcopy. Use when evaluating a user flow, when something "works but feels wrong", or when accessibility is a hard requirement (regulated industries, public sector, large enterprise).
---

# ui-ux-pro-max

Pixels are downstream of decisions. `ui-ux-pro-max` focuses on the decisions: what the user sees first, what they have to do, what happens when they fail, and whether they can do any of it without a mouse.

## When to use

- Reviewing a flow that users complain about ("confusing", "I can't find…").
- Designing onboarding, forms, or any multi-step task.
- Accessibility audits.
- Microcopy passes — buttons, errors, empty states.

## When NOT to use

- Pure visual / brand work — use `web-design-guidelines`.
- Backend / API design — UX heuristics don't apply.

## The heuristics (adapted)

### 1. Match the user's mental model

The interface uses the user's language, not the team's internal vocabulary. "Send" not "Dispatch transaction". "Subscribe" not "Provision recurring contract".

### 2. Reduce decision count

Every screen has a primary action. Secondary actions are demoted (link, ghost button). Tertiary actions are hidden behind a menu.

### 3. Default to action

Empty states have a CTA. Error states have a next step. Don't end a flow in a wall.

### 4. Make state visible

Loading, processing, saved, syncing, offline — the user must know which one they're in. Otherwise they assume "broken".

### 5. Be forgiving

Mistakes are recoverable: undo, confirmation for destructive, ability to go back, drafts auto-saved.

### 6. Microcopy is UI

Button labels, errors, empty states, hints — these carry as much weight as layout. Generic labels ("Submit", "OK", "Error occurred") are bugs.

### 7. Onboard at the moment of need

Not a 5-step tour up front. Show the hint when the user is about to need it.

### 8. Forgive small mistakes silently

Trim whitespace. Accept multiple date formats. Don't reject a phone number for missing dashes.

## Form design

- One field per line on mobile. Inline only when fields are clearly paired (first/last name).
- Labels above the field, always. Placeholder is not a label.
- Required fields marked, optional fields marked — pick the rarer one and mark it.
- Errors next to the field, not at the top.
- Submit button is the primary action; it changes to "Submitting…" with a spinner; it disables to prevent double-submit.
- Format hints next to the field ("e.g. 2026-05-01"), not in placeholder.

## Empty states

Bad: an empty list with no text.
Better: "No projects yet" + an explanation of what a project is + a primary button to create one.
Best: also a path for the read-only case (e.g., "Browse public templates").

## Error states

- Say what went wrong, in the user's language.
- Say what they can do next.
- Preserve their input. Never wipe a long form on error.
- For server errors, include a request ID so support can find it.

## Accessibility

- Every interactive element reachable by keyboard.
- Focus order matches visual order.
- Color contrast ≥ 4.5:1 for text.
- Color is never the only signal — pair with icon, text, or shape.
- Forms have labels associated with `for` / `id`.
- Live regions announce dynamic updates.
- `prefers-reduced-motion` respected.

## Microcopy patterns

- **Buttons describe what happens.** "Save draft" beats "OK". "Cancel subscription" beats "Submit".
- **Confirmation modals state the consequence.** "Delete 3 invoices? This can't be undone." beats "Are you sure?".
- **Hints are encouraging, not preachy.** "Tell us about you" beats "Required: Bio".

## Workflow when reviewing a flow

1. **Run the flow as a new user.** Don't draw on prior context.
2. **Note every decision the user has to make.** Count them. Most flows have 2× too many.
3. **Note every dead end.** Empty states with no CTA, error states with no recovery.
4. **Check forms against the rules above.**
5. **Keyboard run.** Tab-through the flow. Can you complete it without a mouse?
6. **A11y spot-check.** Contrast, labels, focus visibility.

## Output template

```
Flow: <name>

Decision points: <n>  (target: <n - X>)
Dead ends: <list>
Form issues: <list>
A11y issues: <list>
Microcopy nits: <list>

Top 3 fixes:
  1. ...
  2. ...
  3. ...
```

## Pitfalls

- **Confusing aesthetics with usability.** Pretty + unusable is worse than plain + usable.
- **Adding tooltips to compensate.** If you need a tooltip to explain a button, rename the button.
- **One-size-fits-all error messages.** "Something went wrong" tells the user nothing.
