---
name: optimize-flatlist-screen
description: Diagnose and improve FlatList screen performance with low-risk, high-impact changes first.
---

## When to use
Use when list screens feel slow, jittery, memory-heavy, or when interaction latency is reported.

## Required inputs
- Current screen code and item component code.
- Approximate dataset sizes and pagination behavior.
- Known user symptoms (slow scroll, delayed taps, blank cells).
- Existing profiling evidence (if available).

## Expected output
1. Bottleneck hypothesis list.
2. Rerender analysis.
3. FlatList configuration improvements.
4. Item component optimization plan.
5. Pagination/infinite-scroll recommendations.
6. Prioritized fix plan with risk level.

## Workflow
1. Identify expensive render paths and unstable props.
2. Validate key extraction and list virtualization settings.
3. Reduce parent state churn impacting list items.
4. Apply low-risk fixes first.
5. Propose deeper refactors only if needed.
6. Re-check against `performance` and `react-native` rules.

## Guardrails
- Do not blindly wrap everything in `memo`/`useCallback`.
- Do not optimize before identifying likely hot paths.
- Do not trade away UX clarity for micro-optimizations.

## Quick checklist
- Stable `keyExtractor` based on persistent IDs.
- `renderItem` passes minimal, stable props.
- `onEndReached` guarded against duplicate triggers.
- Avoid oversized images inside rows.
- Confirm loading/footer components do not thrash layout.

## Expo-specific notes
- Keep optimization stack Expo-compatible.
- Prefer manageable fixes that remain stable across SDK upgrades.

## References
- `references/mobile-quality-checklist.md`
