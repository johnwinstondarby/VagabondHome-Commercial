# Household Automations

## Purpose

Reusable Home Assistant automation blueprints supporting local-first household operation, convenience and situational awareness.

## Status

Experimental. Initial resources prepared December 6, 2026.

## Contents

| Resource | Function | Status |
| --- | --- | --- |
| [Garage Door Open Alert](garage_door_open_alert.yaml) | Notification when a garage door remains open | Experimental |
| [Exterior Lighting Schedule](exterior_lighting_schedule.yaml) | Sunset activation and scheduled deactivation | Experimental |

## Dependencies

- Home Assistant with compatible blueprint support.
- Appropriate garage cover, light or switch entities.
- Home Assistant mobile application for garage notifications.
- Configured household location and time zone for sunset scheduling.

## Validation

Initial YAML syntax validation reported. Runtime validation in VagabondLab remains pending. Existing household device operation provides supporting evidence but does not establish blueprint acceptance.

## Limitations

- The garage notification blueprint never actuates the garage door.
- Garage notification timing is not preserved across Home Assistant restarts or automation reloads.
- Lighting events may be missed while Home Assistant is unavailable.
- Lighting schedules require consideration of seasonal sunset times relative to the configured switch-off time.
- Lighting targets must be verified as appropriate light or switch entities before activation.
- Neither blueprint has reached Release-Ready status.

## Related Resources

- [Hardware Compatibility](../../hardware/compatibility/)
- [Physical Safety Principles](../../architecture/security/SAFETY-PRINCIPLES.md)
- [Release Acceptance](../../validation/release-acceptance/)
- [Licensing](../../LICENSING.md)
- [Disclaimer](../../DISCLAIMER.md)
