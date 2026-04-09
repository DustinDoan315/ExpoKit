# Example: build-screen-from-api list + detail

## User task
"Build a products list screen with pagination and a product detail screen from my REST API."

## Use
- Skill: `build-screen-from-api`
- Rules: `api-state`, `performance`, `ui-ux`, `typescript`
- Agent: `mobile-architect` for structure, `perf-reviewer` for list pass

## Expected output shape
- Feature folder/file plan.
- Typed DTO -> view model mapping.
- Explicit loading/error/empty/success states.
- FlatList configuration + pagination strategy.
- Typed route params for detail navigation.

## Why better than generic prompt
It prevents untyped payload rendering and missing list performance controls while giving a maintainable module split.
