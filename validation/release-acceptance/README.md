<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Release Acceptance

## Purpose

Records the outcome of each evaluation and the resulting validation status of a resource. An acceptance record is the evidence behind any move from Experimental to Lab-Validated or Release-Ready.

## Status

Experimental. Template established December 6, 2026. No acceptance records have been published yet.

## Contents

| Resource | Function | Status |
| --- | --- | --- |
| [Acceptance record template](ACCEPTANCE-RECORD-TEMPLATE.md) | Starting point for every acceptance record | Experimental |

Acceptance records are named `AR-<resource-name>-<YYYY-MM-DD>.md`, for example `AR-garage-door-open-alert-2026-12-08.md`. When more than one evaluation of the same resource occurs on the same date, the first record keeps the base name and each later record adds a two-digit sequence suffix starting at `-02`: `AR-garage-door-open-alert-2026-12-08.md`, then `AR-garage-door-open-alert-2026-12-08-02.md`. Approved records are never renamed. Records are not edited after approval; a later evaluation gets a new record.

## Dependencies

- A reviewed test method in [Test Methods](../test-methods/)
- [Documentation Standard](../../DOCUMENTATION.md) for status definitions
- [Physical Safety Principles](../../architecture/security/SAFETY-PRINCIPLES.md) for resources that actuate security-related devices
- [Publication Policy](../../PUBLICATION-POLICY.md) for approval authority and evidence sanitization

## Validation

A status change takes effect only when the record's Review and approval section is complete. The resource's Level 3 README Status and Validation sections are then updated to cite the record.

## Limitations

- Lab-Validated and Release-Ready apply only to the versions, devices and conditions stated in the record.
- Records do not constitute a warranty or a commercial service commitment; see the [Disclaimer](../../DISCLAIMER.md).
- Evidence containing personal or site-identifying information stays private; public records cite it by description and date.

## Related Resources

- [Test Methods](../test-methods/)
- [Household Automations](../../deployment/automations/)
- [Hardware Compatibility](../../hardware/compatibility/)
- [Validation](../README.md)
