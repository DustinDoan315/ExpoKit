# Example: auth flow implementation

## User task
"Implement email/password auth with session restore and protected tabs in an Expo app."

## Use
- Skill: `implement-auth-flow`
- Rules: `expo`, `typescript`, `react-native`, `release`
- Agent: `expo-builder` then `rn-reviewer`

## Expected output shape
- Auth state machine (`unknown`, `signed-out`, `signed-in`, `refreshing`).
- Secure token storage + hydration plan.
- Route protection and logout reset behavior.
- Error handling for invalid credentials and expired sessions.

## Why better than generic prompt
It enforces secure session handling, typed routes, and explicit auth edge cases instead of generating a brittle login screen only.
