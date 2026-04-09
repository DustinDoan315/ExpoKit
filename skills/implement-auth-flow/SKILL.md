---
name: implement-auth-flow
description: Build an Expo-friendly authentication flow with session handling, protected routes, and reliable logout behavior.
---

## When to use
Use when adding sign-in/sign-up/session restore flows or refactoring existing auth architecture.

## Required inputs
- Auth API contract (login, refresh, logout, profile/session endpoint).
- Token/session strategy requirements.
- Navigation model (Expo Router or React Navigation).
- Security constraints (biometric gate, inactivity timeout, etc.).

## Expected output
1. Auth flow diagram (unauthenticated -> authenticated -> logout).
2. Session/token storage plan.
3. Route protection strategy.
4. Error-state handling for auth failures.
5. File/module plan.
6. Implementation code shape summary.

## Workflow
1. Define auth states (unknown, signed-out, signed-in, refreshing).
2. Design secure token persistence and hydration sequence.
3. Implement guarded navigation boundaries.
4. Add logout + token invalidation handling.
5. Add UX for auth errors and loading transitions.
6. Validate with `expo`, `typescript`, `react-native`, `release` rules.

## Guardrails
- Do not store sensitive tokens in plain async storage without justification.
- Do not couple auth API code directly to UI components.
- Do not skip session restoration edge cases.

## Navigation boundaries
- Keep auth stack separate from app stack/tabs.
- Avoid mixing protected and public screens in the same route group without guards.
- After logout, clear sensitive in-memory caches and reset to unauthenticated entry.

## Token handling
- Store access/refresh tokens in secure storage when tokens are long-lived.
- Keep in-memory session state as source of truth for rendered auth state.
- Handle token refresh failure by forcing clean logout and route reset.

## Expo-specific notes
- Prefer Expo-compatible secure storage options.
- Keep deep link and app resume behavior consistent with navigation stack.

## References
- `examples/implement-auth-flow-example.md`
- `references/common-ai-mistakes.md`
