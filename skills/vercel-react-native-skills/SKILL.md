---
name: vercel-react-native-skills
description: Apply React Native + Expo best practices for cross-platform mobile development — navigation, async storage, performance, native modules, builds, and OTA updates via EAS. Use when generating or reviewing React Native code, when the user is choosing between Expo and bare RN, or when shipping iOS/Android from a Next.js / web background.
---

# vercel-react-native-skills

React Native shares JSX with React but is a different runtime. Patterns that work on web (CSS, anchor tags, DOM events) don't carry over. This skill keeps the agent aligned with current Expo / React Native conventions.

## When to use

- Building iOS / Android apps with React Native.
- Reviewing RN code for performance or platform issues.
- The user is migrating from web React to mobile.
- Choosing between Expo and bare React Native.

## Choose Expo first

Unless you need a specific native module Expo doesn't ship or strict control over the native projects, use **Expo (managed workflow) + EAS Build**. You get: prebuilds, OTA updates, simulator / device builds without Xcode/Android Studio surgery, and a maintained set of native modules.

Drop to bare RN only when you must edit native code.

## Conventions

### Navigation

Use **Expo Router** (file-based, like Next.js App Router) for new projects. `app/` folder = routes.

```
app/
  _layout.tsx       // root layout, registers Stack / Tabs
  index.tsx         // home
  (tabs)/
    _layout.tsx
    feed.tsx
    profile.tsx
  modal.tsx         // presented modally
```

For deeper customization, drop to `@react-navigation/native` underneath.

### Styling

- No CSS. Use the `StyleSheet.create({ ... })` API or a library like NativeWind (Tailwind-for-RN).
- No `<div>`. Use `View`, `Text`, `ScrollView`, `Pressable`. Bare strings outside `<Text>` crash.
- Flexbox is the layout primitive; `flexDirection` defaults to `column`.

### Lists

- For >10 items, use `FlatList` or `FlashList` (Shopify) — never `ScrollView` + `map`.
- Provide `keyExtractor`; provide `getItemLayout` when sizes are known for big jumps in performance.

### Storage

- `AsyncStorage` (`@react-native-async-storage/async-storage`) for small key/value data.
- `expo-secure-store` for tokens, secrets — uses Keychain / Keystore.
- SQLite via `expo-sqlite` or MMKV for larger structured data.

### Network

- `fetch` works. Add a queryClient (TanStack Query) for caching, retry, background refresh.
- For real-time: prefer `expo-websocket` or a backend that supports SSE; long-polling drains battery.

### Images

- `expo-image` over the built-in `Image` — better caching, blurhash placeholders, native performance.
- Always provide `width` / `height` (or `aspectRatio`) to avoid layout thrash.

### Animations

- `react-native-reanimated` (worklets, runs on UI thread) for performant animation.
- `react-native-gesture-handler` for touch primitives.
- Don't animate with `useState` + setInterval — that goes through the JS bridge.

### Platform differences

- Use `Platform.select({ ios: ..., android: ... })` for divergence.
- iOS-specific: handle the notch (`SafeAreaView`), respect dynamic type.
- Android-specific: status bar, edge-to-edge, hardware back button (`BackHandler`).

### Builds and releases

- `eas build --platform all` — cloud build, produces .ipa / .aab.
- `eas update` — OTA push of JS-only changes (no app store review).
- `eas submit` — push to TestFlight / Play Console.

## Performance heuristics

- Memoize anything inside a `FlatList` row.
- Avoid inline arrow functions in render-heavy components.
- Heavy work → `runOnJS` carefully; offload to native or a worker.
- Image lists: `expo-image` + cache policy `memory-disk`.

## Pitfalls

- **Mixing Expo Go and incompatible native modules.** If a module needs native code Expo Go doesn't have, you need a dev client (`expo-dev-client`).
- **Web-style CSS.** No cascading. No selectors. Inline-only.
- **Console.log in release.** Strip with `babel-plugin-transform-remove-console`.
- **Forgetting `<Text>` wrapping strings.** Crashes on iOS, hides on Android.
- **Skipping safe-area handling.** UI under the notch is a bad first impression.
