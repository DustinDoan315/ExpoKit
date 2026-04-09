# ExpoKit

A practical AI workflow system for building production-grade Expo React Native apps.

## Why this repo exists
AI coding assistants are useful, but generic prompts often produce Expo-hostile decisions: incompatible packages, weak navigation typing, poor state handling, and performance regressions. ExpoKit adds constraints and task-based workflows so AI output is safer, more maintainable, and closer to production quality.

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
- **Rules (`rules/`)**: non-negotiable guidance for Expo-safe implementation.
- **Skills (`skills/`)**: task-driven workflows with required inputs and expected outputs.
- **Agents (`agents/`)**: role-specific review/generation profiles.
- **References (`references/`)**: deeper decision docs used by rules and skills.
- **Examples (`examples/`)**: realistic usage patterns for common app tasks.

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

## MVP features
- 7 rule files for Expo, RN, TypeScript, performance, API/state, UI/UX, and release.
- 5 production-oriented skills.
- 4 focused agents.
- 4 shared references.
- 3 realistic examples.
- Contributor guide and roadmap.

## Roadmap
See [`docs/roadmap.md`](docs/roadmap.md) for planned skills and expansion areas.

## Contributing
Read [`CLAUDE.md`](CLAUDE.md) and [`docs/contribution-guide.md`](docs/contribution-guide.md) before opening a PR. Prioritize narrow, task-driven additions that materially improve Expo AI outputs.
