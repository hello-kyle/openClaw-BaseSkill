---
name: remotion-best-practices
description: Build programmatic videos with Remotion — React-defined motion graphics, data-driven explainers, marketing cuts, and product demos. Use when the user wants to generate video from code, parameterize a video with data, produce many variations of the same clip, or set up a programmatic-video pipeline.
---

# remotion-best-practices

Remotion turns React into a video renderer. Each frame is a React render; you describe motion with `useCurrentFrame` and interpolation; you render to MP4 with the CLI or programmatically.

## When to use

- Marketing videos with structured data (charts, leaderboards, before/after).
- Per-user / per-event personalized video.
- Hundreds of variants of the same clip (one per product, per region, per language).
- Replacing After Effects in a CI pipeline.

## When NOT to use

- One-off cinematic shots where a human editor is faster.
- Long-form video (30+ min) — render times balloon.
- Pure live-action editing.

## Core mental model

A video is a `<Composition>` with:

- `id` — unique identifier.
- `component` — a React component that takes props.
- `durationInFrames`, `fps`, `width`, `height`.
- `defaultProps` — passed when previewing.

Inside the component, `useCurrentFrame()` gives the integer frame. Animate by interpolating from `frame` to a value:

```tsx
const opacity = interpolate(frame, [0, 30], [0, 1], { extrapolateRight: 'clamp' })
```

## Practices

### Compose by sequence

Use `<Sequence from={0} durationInFrames={60}>` and `<Series>` to lay out scenes in time. Sequences make it trivial to reorder.

### Animation primitives

- `interpolate(frame, [in], [out], { easing: Easing.bezier(...) })` for tweens.
- `spring({ frame, fps, config })` for physical motion.
- Compose multiple interpolations; do not branch on `frame` with if/else for motion — interpolate everything.

### Audio sync

- `<Audio src={...} />` inside a sequence to drop a track at a specific frame range.
- Use the FPS to compute frame ranges from seconds: `30 * 2.5` for 2.5 seconds at 30fps.
- For voiceover-driven cuts, pre-process the audio to get word timings, then drive sequences from that JSON.

### Data-driven videos

Pass `inputProps` via CLI or the render API. Validate at the top of the composition; render an error overlay if data is malformed, so a broken row in a batch render is debuggable.

### Performance

- Avoid re-rendering large trees per frame — memoize anything not animated.
- Pre-process images and videos (resize ahead of time) — Remotion renders the whole tree each frame.
- For batch renders, use `@remotion/lambda` to parallelize per-scene.

### Variations

Wrap the composition in a parameterized React component. Generate hundreds of videos by mapping over a dataset and rendering each with different `inputProps`.

## File layout

```
remotion/
  Root.tsx              // registers all compositions
  compositions/
    Intro.tsx
    Chart.tsx
  shared/
    Title.tsx
    palette.ts
  assets/
    fonts/
    images/
```

## Workflow

1. **Storyboard first.** List scenes, durations, transitions. Total length = sum of durations.
2. **Build scenes as separate components.** Each takes props it needs.
3. **Assemble in a `<Series>` with `<Series.Sequence>` per scene.**
4. **Preview at the target FPS.** 30fps is the default; bump to 60 only if you need it.
5. **Render.** `remotion render Composition out.mp4 --props=props.json`.

## Pitfalls

- **Forgetting `extrapolateRight: 'clamp'`.** Without it, motion overshoots past the keyframe.
- **Frame-based off-by-one.** A 30fps video for 2 seconds is 60 frames, not 61.
- **Heavy DOM trees in animated leaves.** Lift static stuff outside the animated component.
- **Unicode fonts.** Bundle the font; don't rely on system fonts in the render container.
