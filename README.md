# ExpoKit

A practical AI workflow system for building production-grade Expo React Native apps.

## Why this repo exists
AI coding assistants are useful, but generic prompts often produce Expo-hostile decisions: incompatible packages, weak navigation typing, poor state handling, and performance regressions. ExpoKit adds constraints and task-based workflows so AI output is safer, more maintainable, and closer to production quality.

## Principles
- Practical over theoretical.
- Strong defaults with explicit exceptions.
- Small, task-specific skills over broad frameworks.
- Production quality as baseline (typing, UX states, performance, release readiness).

## Problems it solves
- Recommending non-Expo-safe packages by default.
- Suggesting native modules or prebuild too early.
- Generating weak folder boundaries and oversized screens.
- Missing loading/error/empty states.
- Weak typed navigation patterns.
- Performance blind spots on lists and rerenders.
- Inconsistent API/state management patterns.
- Missing release-readiness checks before EAS builds.

## Who it is for
- Expo + React Native teams using TypeScript.
- Developers using Claude Code, Codex, Cursor, and similar tools.
- Teams that want predictable AI output without vendor lock-in.

## What is inside this repo
- **Rules (`rules/`)**: [expo](rules/expo.md), [react-native](rules/react-native.md), [typescript](rules/typescript.md), [api-state](rules/api-state.md), [performance](rules/performance.md), [ui-ux](rules/ui-ux.md), [release](rules/release.md)
- **Skills (`skills/`)**: [build-screen-from-api](skills/build-screen-from-api/SKILL.md), [implement-auth-flow](skills/implement-auth-flow/SKILL.md), [optimize-flatlist-screen](skills/optimize-flatlist-screen/SKILL.md), [prepare-eas-release](skills/prepare-eas-release/SKILL.md), [setup-navigation](skills/setup-navigation/SKILL.md)
- **Agents (`agents/`)**: [expo-builder](agents/expo-builder.md), [mobile-architect](agents/mobile-architect.md), [perf-reviewer](agents/perf-reviewer.md), [rn-reviewer](agents/rn-reviewer.md)
- **References (`references/`)**: [package-selection](references/package-selection.md), [managed-vs-prebuild](references/managed-vs-prebuild.md), [mobile-quality-checklist](references/mobile-quality-checklist.md), [common-ai-mistakes](references/common-ai-mistakes.md)
- **Examples (`examples/`)**: [implement-auth-flow-example](examples/implement-auth-flow-example.md), [build-screen-from-api-list-detail-example](examples/build-screen-from-api-list-detail-example.md), [build-screen-from-api-dashboard-example](examples/build-screen-from-api-dashboard-example.md)
- **Contributor docs (`docs/`)**: [contribution-guide](docs/contribution-guide.md), [roadmap](docs/roadmap.md), [CLAUDE.md](CLAUDE.md)

## How to use with AI tools
1. Start with a task and attach relevant files/context.
2. Tell your assistant which **skill** to run (for execution flow).
3. Apply relevant **rules** as constraints.
4. Optionally assign an **agent** for generation/review style.
5. Ask for output in the skill’s expected format.
6. Run local tests, then do human review.

This repo does not code your app for you. It improves AI output by enforcing constraints, practical workflows, and mobile-specific quality checks.

## Recommended workflow
1. **Pick the task skill** (example: `build-screen-from-api`).
2. **Apply global rules** (`expo`, `react-native`, `typescript`, plus task-specific rules).
3. **Generate a file plan before code**.
4. **Implement with typed contracts and UI state coverage**.
5. **Run reviewer agent** (`rn-reviewer` and/or `perf-reviewer`).
6. **Finalize with release checks** (`prepare-eas-release` skill, `release` rule).

## Example use cases
- Build a list/detail flow backed by REST endpoints.
- Implement auth session handling with protected routes.
- Diagnose and improve FlatList performance issues.
- Set up navigation structure with typed params.
- Prepare an Expo app for EAS release.

## Contributing
Read [`CLAUDE.md`](CLAUDE.md) and [`docs/contribution-guide.md`](docs/contribution-guide.md) before opening a PR. Prioritize narrow, task-driven additions that materially improve Expo AI outputs. Planned expansion work lives in [`docs/roadmap.md`](docs/roadmap.md).
