# Performance rule

## Optimization philosophy
- Optimize where user-visible impact exists.
- Avoid cargo-cult memoization.
- Measure bottlenecks before introducing complex optimizations.

## FlatList basics
- Use `FlatList` for medium/large datasets; avoid mapping large arrays in `ScrollView`.
- Provide stable `keyExtractor` values.
- Tune `initialNumToRender`, `windowSize`, and pagination strategy for expected dataset size.
- Use `getItemLayout` only when item heights are predictable.

## Rerender awareness
- Keep screen state minimal to reduce parent rerenders.
- Memoize item components only when props are stable and rerenders are proven costly.
- Avoid inline objects/functions passed deeply when they trigger unnecessary updates.

## Images
- Use appropriately sized assets and remote image variants.
- Avoid rendering oversized images in list items.
- Prefer caching-friendly libraries compatible with Expo when image-heavy screens are critical.

## Derived state
- Avoid storing values that can be derived from existing state/props on each render.
- Use memoized selectors for expensive derivations only when profiling justifies it.

## Keep render paths light
- Minimize expensive computations in render.
- Pre-format data outside JSX where possible.
