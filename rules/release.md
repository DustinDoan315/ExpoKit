# Release rule

## Production readiness mindset
- Treat release quality as part of implementation, not a final-day checklist.
- Validate failure states, offline behavior, and auth/session edge cases before shipping.

## Permissions review
- Audit requested permissions for necessity and clarity.
- Ensure user-facing permission rationale aligns with feature behavior.

## Environment configuration
- Separate dev/staging/prod environment values.
- Do not hardcode secrets or environment-specific endpoints.
- Verify runtime config paths used by Expo updates/builds.

## App metadata
- Verify app name, slug, bundle identifiers, versioning, icon, splash, and platform settings.
- Ensure store-facing metadata aligns with current feature set.

## EAS release basics
- Validate `eas.json` profiles and build types.
- Confirm update channels/runtime versions if using EAS Update.
- Test local/dev build behavior before production build submission.

## Platform testing expectations
- Run smoke tests on both iOS and Android for core flows.
- Validate navigation, auth, notifications, deep links (if used), and crash-free startup.
