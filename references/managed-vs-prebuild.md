# Managed vs prebuild

## Managed workflow is default
Use managed unless a concrete blocker exists.

## Stay managed when
- Feature requirements are covered by Expo modules.
- Existing config plugins support needed native setup.
- Team needs low-overhead upgrades and faster onboarding.

## Consider prebuild when
- Critical feature requires native SDK integration unavailable in managed mode.
- Platform-specific native customization is required and stable.

## Cost of prebuild
- More native surface area to maintain.
- Higher upgrade complexity.
- More CI/build matrix overhead.

Always document why managed is insufficient before switching.
