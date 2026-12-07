# Physical Safety and System Independence

## Purpose

These principles govern the design, evaluation and release of VagabondHome Commercial automation and AI resources.

## System independence

- Manufacturer-provided physical safety mechanisms remain functional independently of AI, automation controllers, network connectivity and cloud services.
- Independent life-safety systems retain their operational independence.
- Manual operation and recovery mechanisms remain available where supported by the equipment.

## Authority and authorization

- Observation and notification are distinct from physical device control.
- Security-related physical actions require explicitly defined authorization boundaries.
- AI-generated instructions and recommendations do not constitute authorization.
- Customers retain authority over their systems and remote support access.

## Failure behavior

- Loss of connectivity or controller availability must not defeat independent safety mechanisms.
- Unknown or stale device states must not authorize security-related physical actions.
- Automated recovery must respect established authorization boundaries.

## Release acceptance

Automations controlling garage doors, locks and other security-related physical devices require documented acceptance evidence covering:

- Authorized operation.
- Manufacturer-provided safety mechanisms.
- Manual operation and recovery.
- Connectivity and controller failure behavior.
- Unauthorized action prevention.

Acceptance testing remains proportionate to the intended functionality and associated risk. Existing documented evidence may satisfy applicable acceptance requirements.

## Scope exclusions

VagabondHome Commercial does not provide professional alarm monitoring or replace independent life-safety systems.

## Related Resources

- [Disclaimer](../../DISCLAIMER.md)
- [Security](../../SECURITY.md)
- [Release Acceptance](../../validation/release-acceptance/)
- [Remote Access](../remote-access/)
