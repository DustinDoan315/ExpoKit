# API and state rule

## Separation of concerns
- Keep API calls in a dedicated client/service layer.
- Do not scatter fetch logic directly across multiple UI components.

## Query/mutation patterns
- Prefer a consistent query/mutation library or clearly structured custom hooks.
- Co-locate query keys and fetch functions with feature modules.
- Keep mutation side effects explicit (cache invalidation, optimistic updates, rollback behavior).

## Error handling
- Normalize server/network errors into app-level error types.
- Ensure UI receives user-friendly error messaging plus retry affordances.
- Avoid silent catch blocks.

## Duplication control
- Centralize repeated endpoint logic.
- Reuse typed fetch helpers for auth headers, parsing, and error mapping.

## Response mapping
- Map raw API responses to view models before rendering.
- Normalize IDs and nested entities where reuse is needed across screens.

## Loading/retry behavior
- Define loading strategy per screen (initial load, pull-to-refresh, pagination loading).
- Provide retry paths for recoverable failures.
- Handle empty success responses explicitly.
