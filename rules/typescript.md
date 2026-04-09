# TypeScript rule

## Safety defaults
- Do not use `any` unless absolutely unavoidable; if used, isolate and document why.
- Prefer `unknown` + narrowing over `any` for untrusted inputs.

## API typing
- Define request/response contracts in a shared type module.
- Type API client return values explicitly.
- Map server responses to UI-safe view models instead of leaking raw payloads across the app.

## Props and navigation
- Type all component props.
- Type navigation params and route names explicitly (Expo Router params or React Navigation param lists).
- Avoid untyped `route.params` usage.

## Shared contracts
- Use explicit interfaces/types for entities used across screens.
- Keep contract names stable and descriptive.

## Null/undefined handling
- Model optional fields intentionally.
- Handle nullable API fields before rendering.
- Prefer defensive narrowing over non-null assertions (`!`) in UI paths.
