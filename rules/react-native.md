# React Native rule

## Component design
- Keep components focused: one screen component coordinates, child components render isolated UI sections.
- Split files when a component exceeds clear responsibility boundaries.
- Prefer composition over deeply nested conditional JSX.

## Typing and contracts
- Require typed props for every reusable component.
- Use domain-specific type names (`UserCardProps`, `OrderSummary`) rather than broad `any`-style structures.

## UI vs business logic
- Keep data fetching, transformation, and side effects outside pure presentational components.
- Extract hooks/services for business logic when state transitions are non-trivial.

## State placement
- Place state at the lowest level that needs to read/write it.
- Lift state only when multiple siblings require synchronized behavior.
- Avoid global state for screen-local concerns.

## Required UI states
Every async screen should explicitly cover:
- loading
- error
- empty
- success

Do not merge empty and error behavior.

## Size and maintainability
- Avoid giant screen files with rendering, fetching, and mutation logic all mixed together.
- Extract repeated sections into typed subcomponents.

## Cross-platform awareness
- Avoid assumptions that only work on one platform.
- Validate touch behavior, safe area spacing, keyboard handling, and typography on iOS and Android.
