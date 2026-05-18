---
name: vercel-composition-patterns
description: Apply React composition patterns (slots, compound components, render props, hooks, providers, server/client split) when designing component APIs. Use when building reusable UI primitives, when a component is sprouting too many props, when the user asks "how should I structure this component?", or during component-library design.
---

# vercel-composition-patterns

When a component grows a prop for every variation, the API becomes brittle and the implementation becomes a maze of conditionals. Composition keeps APIs small and lets consumers compose what they need.

## When to use

- Designing a reusable component (Dialog, Menu, DataTable, Form).
- A component has more than ~8 props or branches on a "variant" prop in three places.
- The user asks how to structure a complex UI primitive.
- Refactoring a "kitchen-sink" component.

## The pattern set

### 1. Slots via children

The default. Accept children; consumers compose freely.

```tsx
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>...</Card.Body>
  <Card.Footer>...</Card.Footer>
</Card>
```

Good when: the layout is the contract.

### 2. Compound components

Parent owns state; children read it via context. Consumers get composition + shared state.

```tsx
<Disclosure>
  <Disclosure.Trigger>Show details</Disclosure.Trigger>
  <Disclosure.Panel>...</Disclosure.Panel>
</Disclosure>
```

Good when: children need coordinated state (open/closed, selected, focused).

### 3. Render props / function children

Parent owns logic; consumer owns rendering.

```tsx
<DataLoader url="/api/x">
  {({ data, loading, error }) => loading ? <Spinner /> : <Table rows={data} />}
</DataLoader>
```

Good when: the rendering varies wildly per use case.

### 4. Hooks instead of components

When the logic is shareable but the UI is not.

```tsx
const { open, toggle, close } = useDisclosure()
return <Button onClick={toggle}>...</Button>
```

Good when: consumers will build their own UI.

### 5. Provider + consumer

Long-lived state at the tree root; descendants subscribe.

```tsx
<ThemeProvider>
  <App />
</ThemeProvider>
```

Good when: state is global to a subtree (theme, auth, locale).

### 6. Server / client split

Put data fetching and rendering in a server component; wrap an interactive island in a client component.

```tsx
// page.tsx (server)
const data = await getData()
return <ProductList initialData={data}><ProductFilter /></ProductList>
```

Good when: most of the UI is read-only but a small part needs interaction.

## Decision rules

- **Two consumers, two needs?** Lift to composition. Don't add a prop.
- **State must be coordinated?** Compound components.
- **Logic shareable, UI not?** Hook.
- **UI shareable, data not?** Slots.
- **Data heavy, UI mostly static?** Server component + small client island.

## Workflow when designing a component

1. **Sketch the consumer API.** Write the JSX the consumer would type. Iterate on this before the implementation.
2. **List the variations.** Each variation is a candidate for a new slot, compound child, or prop.
3. **Cap props at ~6.** Anything more should be a slot, a hook, or a separate component.
4. **Decide server vs. client.** Default server. Add `"use client"` only at the smallest needed boundary.
5. **Write the contract.** Document which slots are required, which are optional, and what props each takes.

## Pitfalls

- **Prop explosion.** Six boolean props is 64 states — most untested.
- **Forced compound when slots suffice.** Don't add context just because.
- **Render-prop overuse.** It's ugly. Reach for hooks first.
- **Hidden implicit context.** Compound components should fail loudly when used outside their parent.
