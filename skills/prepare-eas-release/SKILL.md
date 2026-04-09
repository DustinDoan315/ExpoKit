---
name: prepare-eas-release
description: Run a production-readiness pass before shipping Expo apps with EAS builds and updates.
---

## When to use
Use before internal testing, release candidate, and production submissions.

## Required inputs
- `app.json`/`app.config.*`
- `eas.json`
- Environment variable strategy.
- Release target (internal, TestFlight/Play Internal, production).

## Expected output
1. Build config validation summary.
2. Environment and secret handling checks.
3. Metadata/icon/splash readiness notes.
4. Permissions sanity review.
5. QA smoke checklist.
6. Go/no-go recommendation.

## Workflow
1. Validate build profiles and runtime/update settings.
2. Verify app identifiers, versions, and visual metadata.
3. Check permissions and rationale.
4. Confirm environment selection and secret injection strategy.
5. Produce pre-release QA checklist.
6. Validate against `release`, `expo`, and `ui-ux` rules.

## Guardrails
- Do not ship without iOS and Android smoke coverage.
- Do not ignore permission overreach.
- Do not mix staging and production environment values.

## Release checklist
- Confirm profile-specific build succeeds.
- Verify app icon/splash on device.
- Validate login, onboarding, key API flows, and logout.
- Validate offline/network-loss behavior for critical screens.
- Confirm crash reporting and basic telemetry are active.

## Expo-specific notes
- Ensure EAS profile names and channels match deployment strategy.
- Align OTA update settings with runtime version policy.

## References
- `references/mobile-quality-checklist.md`
