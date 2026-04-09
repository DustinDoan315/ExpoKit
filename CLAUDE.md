# CLAUDE.md

## Project definition
ExpoKit is an Expo-first optimization layer for AI coding assistants. It provides rules, skills, agents, and references that improve the quality of AI-generated React Native TypeScript code.

This repository is tool-agnostic. The patterns should work with Claude Code, Codex, Cursor, and similar assistants.

## What belongs in this repo
Add content that directly improves AI output for:
- Expo managed workflow decisions.
- React Native mobile implementation quality.
- TypeScript safety and navigation typing.
- Performance-aware UI and state patterns.
- Production readiness for EAS releases.

## What does NOT belong
- Generic backend architecture guides.
- Web-only React advice without mobile adaptation.
- Vendor-specific prompt hacks that fail outside one tool.
- Vague “best practices” with no operational guidance.
- Plugin marketplace scaffolding as a primary feature.

## Writing standards for rules and skills
- Be specific and executable.
- Include clear defaults and explicit exceptions.
- Prefer short checklists and decision criteria over long essays.
- Avoid generic filler (e.g., “write clean code”) unless made concrete.
- Keep examples realistic and Expo-safe.

## Naming conventions
- Rule files: lowercase kebab-case topics (e.g., `rules/api-state.md`).
- Skill folders: verb-led kebab-case tasks (e.g., `skills/build-screen-from-api/`).
- Agent files: role-driven kebab-case names (e.g., `agents/perf-reviewer.md`).
- Reference files: concise topic names, no marketing terms.

## File structure conventions
- `rules/`: hard constraints and defaults.
- `skills/`: task playbooks with required inputs + expected outputs.
- `skills/*/references/`: deep detail for that skill only.
- `agents/`: generation/review role definitions.
- `references/`: shared decision docs used across skills.
- `examples/`: concrete usage demonstrations.

## Keep skills focused
Each skill must define:
1. When to use it.
2. Required inputs.
3. Exact expected output shape.
4. Workflow steps.
5. Guardrails.
6. Expo-specific notes.

If a skill tries to solve multiple unrelated tasks, split it.

## How to use references
- Keep each skill file concise.
- Put deeper tradeoffs, checklists, and anti-patterns in `references/`.
- Link references from the skill instead of duplicating long sections.

## Keep files short and readable
- Use headings + bullets.
- Keep line length readable.
- Prefer practical checklists over prose.
- Remove duplication aggressively.

## Contribution standards
A contribution is acceptable only if it:
- Improves real Expo output quality.
- Is specific enough to change assistant behavior.
- Stays within Expo + RN + TypeScript scope.
- Avoids unnecessary abstraction.
- Includes examples or references where ambiguity exists.

## Quality bar for new additions
Before opening a PR, verify:
- Does this reduce common AI mistakes in Expo projects?
- Is the guidance operational, not motivational?
- Is managed workflow the default assumption?
- Are performance, UI states, and typing addressed where relevant?
- Is the addition small, focused, and maintainable?
