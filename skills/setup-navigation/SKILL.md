---
name: setup-navigation
description: Define and implement a typed, maintainable navigation structure for Expo apps.
---

## When to use
Use for new app setup, major route refactors, or when route typing is inconsistent.

## Required inputs
- Core product flows and screen inventory.
- Preferred navigation approach (Expo Router or React Navigation).
- Auth gating requirements.
- Deep-linking expectations.

## Expected output
1. Navigation architecture recommendation.
2. Typed route/param contract plan.
3. Folder/route organization.
4. Nesting strategy with cautions.
5. Auth and tab/stack flow mapping.
6. Implementation notes and file plan.

## Workflow
1. Classify screens by flow (auth, primary tabs, modal, settings, etc.).
2. Pick routing strategy with rationale.
3. Define typed params for dynamic routes.
4. Keep nesting shallow unless complexity demands deeper grouping.
5. Add auth boundary handling and fallback routes.
6. Validate with `expo`, `typescript`, and `react-native` rules.

## Guardrails
- Do not create deep nested navigators without clear product need.
- Do not leave route params untyped.
- Do not mix unrelated flows in a single navigator group.

## Router choice
### Prefer Expo Router when
- You want file-based route conventions.
- Team benefits from route co-location and lower boilerplate.

### Prefer React Navigation when
- You need highly customized navigator composition.
- Existing app architecture is already React Navigation-centric.

Both approaches require typed params and clear auth boundaries.

## Expo-specific notes
- Use Expo Router when file-based conventions improve team velocity.
- Use React Navigation directly when imperative/custom navigator behavior is central.

## References
- `references/managed-vs-prebuild.md`
