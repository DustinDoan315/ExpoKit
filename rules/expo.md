# Expo rule

## Default stance
- Assume **Expo managed workflow** unless the task explicitly requires otherwise.
- Prefer Expo SDK APIs and officially documented integrations first.

## Package selection
- Recommend libraries known to work in Expo managed apps.
- Validate whether a package requires custom native code before suggesting it.
- If a package needs native modules, provide an Expo-compatible alternative first.

## Native module guidance
- Do **not** suggest adding custom native modules early in feature development.
- Escalate to prebuild only when a required capability cannot be achieved with Expo modules or config plugins.

## When prebuild is justified
Use prebuild only if at least one is true:
1. Required SDK/library has no managed-compatible path.
2. Platform-specific native customization is product-critical.
3. Existing config plugin path is unavailable or unstable for needed behavior.

When prebuild is proposed, explain:
- Why managed workflow is insufficient.
- What native surface area is introduced.
- What maintenance cost is added.

## Router and platform APIs
- For navigation, consider Expo Router first when file-based routing fits project structure.
- Use React Navigation when explicit imperative composition is required.
- Prefer Expo modules (camera, notifications, location, etc.) over third-party native wrappers when feature parity exists.

## Avoid casual ejecting
- Never recommend ejecting as a convenience shortcut.
- Document tradeoffs before any move away from managed defaults.
