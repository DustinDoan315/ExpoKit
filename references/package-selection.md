# Package selection (Expo-first)

## Decision order
1. Expo SDK module (preferred).
2. Widely used JS-only package compatible with Expo managed workflow.
3. Package requiring config plugin/prebuild only when justified.

## Selection criteria
- Managed workflow compatibility.
- Maintenance activity and docs quality.
- Bundle/runtime cost on mobile.
- TypeScript support quality.
- Migration risk across Expo SDK upgrades.

## Red flags
- Requires manual native edits for baseline functionality.
- Sparse maintenance or broken RN compatibility.
- Duplicate capability already covered by Expo module.
