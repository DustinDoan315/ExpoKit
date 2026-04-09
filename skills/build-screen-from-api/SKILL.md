---
name: build-screen-from-api
description: Build a production-minded Expo React Native screen from an endpoint contract or API payload.
---

## When to use
Use when implementing a new data-driven screen (list, detail, dashboard, profile) from an API spec or sample response.

## Required inputs
- Feature goal and target screen behavior.
- Endpoint(s), method(s), and sample response shape.
- Navigation entry/exit points.
- UI constraints (loading skeleton vs spinner, empty copy, retry behavior).

## Expected output
1. File plan (screen, components, hooks/services, types).
2. State plan (loading/error/empty/success + refresh/pagination if needed).
3. Typed contracts for API and view model.
4. Component breakdown and responsibilities.
5. Implementation notes (Expo-safe packages and tradeoffs).
6. Final code shape summary.

## Workflow
1. Clarify data contract and edge cases (null/empty/partial fields).
2. Propose file plan before writing code.
3. Define API types and response-to-view-model mapping.
4. Define state transitions and retry behaviors.
5. Implement screen + extracted subcomponents.
6. Validate against rules: `expo`, `react-native`, `typescript`, `api-state`, `ui-ux`.

## Guardrails
- Do not place fetch logic directly in deeply nested presentational components.
- Do not skip empty/error states.
- Do not leak raw API payload directly to UI without mapping.

## Anti-patterns to reject
- Fetching in component body with no cancellation strategy.
- Rendering API fields directly without null guards.
- No distinction between network error and empty success.
- One giant screen file containing service, types, and JSX.

## Expo-specific notes
- Prefer Expo-compatible data and image libraries.
- If advanced caching is needed, keep choice managed-workflow compatible.

## References
- `skills/build-screen-from-api/references/examples.md`
- `examples/build-screen-from-api-dashboard-example.md`
- `examples/build-screen-from-api-list-detail-example.md`
- `references/mobile-quality-checklist.md`
