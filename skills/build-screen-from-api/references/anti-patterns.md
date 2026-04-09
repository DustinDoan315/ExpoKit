# build-screen-from-api anti-patterns

- Fetching in component body with no cancellation strategy.
- Rendering API fields directly without null guards.
- No distinction between network error and empty success.
- One giant screen file containing service, types, and JSX.
