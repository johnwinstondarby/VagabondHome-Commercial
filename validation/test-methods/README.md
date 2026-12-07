<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Test Methods

## Purpose

Defines repeatable procedures for evaluating VagabondHome Commercial resources: blueprints, dashboards, configurations, scripts, devices and integrations. A test method states what to check and how; results are recorded separately in acceptance records.

## Status

Experimental. Template and first two resource-specific methods prepared December 6, 2026. Neither method has produced an acceptance record yet.

## Contents

| Resource | Function | Status |
| --- | --- | --- |
| [Test method template](TEST-METHOD-TEMPLATE.md) | Starting point for every resource-specific test method | Experimental |
| [Garage door left open alert](TM-garage-door-open-alert.md) | Minimal GREEN validation of the garage notification blueprint | Experimental, method review pending |
| [Exterior lighting schedule](TM-exterior-lighting-schedule.md) | Minimal GREEN validation of the exterior lighting blueprint | Experimental, method review pending |

Resource-specific methods are named `TM-<resource-name>.md`, for example `TM-garage-door-open-alert.md`.

## Dependencies

- The resource under test and its documented preconditions
- [Physical Safety Principles](../../architecture/security/SAFETY-PRINCIPLES.md) for resources that actuate security-related devices
- [Documentation Standard](../../DOCUMENTATION.md) for status definitions

## Validation

Methods are reviewed before first use. A method is considered proven once it has produced at least one complete acceptance record. Existing operational evidence may satisfy a criterion without repeating the test; each method lists that evidence in its Existing evidence section.

## Limitations

- Methods are sized to the resource and its risk; they do not aim for exhaustive coverage.
- Results apply to the stated versions, devices and environment only.
- Current methods are written for a single laboratory household; client-site variation is not yet covered.

## Related Resources

- [Release Acceptance](../release-acceptance/)
- [Device Evaluations](../device-evaluations/)
- [Integration Evaluations](../integration-evaluations/)
- [Validation](../README.md)
