# Example: build a dashboard screen from API

## User task
"Create an account dashboard screen from this endpoint response, including retries and empty state."

## Use
- Skill: `build-screen-from-api`
- Rules: `expo`, `react-native`, `api-state`, `ui-ux`
- Agent: `expo-builder`

## Expected output shape
- File plan (screen, hook, service, components, types).
- State transition plan for initial load and retry.
- Mapped contracts with null-safe rendering.
- Concise implementation notes with Expo-safe dependencies.

## Why better than generic prompt
It drives an implementation plan first, reducing fragile one-file output and forcing complete async state handling.
