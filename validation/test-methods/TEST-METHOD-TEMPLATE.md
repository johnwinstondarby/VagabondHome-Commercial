<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Test Method: [Resource name]

Copy this template for each resource under evaluation. Size the method to the resource: a notification blueprint needs a few steps; an automation that actuates a lock or garage door needs the failure and authorization cases in [Physical Safety Principles](../../architecture/security/SAFETY-PRINCIPLES.md). Delete any section that does not apply and state why in one line.

## Resource identity

| Field | Value |
| --- | --- |
| Resource | Name and repository path |
| Resource version | Commit hash, release tag or file date |
| Resource type | Blueprint, dashboard, configuration, script, device or integration |
| Method version | 1 |
| Method author | Name or role |
| Date prepared | YYYY-MM-DD |

## Intended functionality

State in one to three sentences what the resource does and what it never does. Example: "Sends a phone notification when a garage door stays open longer than a set time. Never actuates the door."

## Preconditions and dependencies

| Item | Required value or state |
| --- | --- |
| Home Assistant version | Version under test |
| Integrations | Name and version of each integration the resource depends on |
| Devices | Model and firmware of each device involved |
| Entities | Entity types required (for example, `cover` with `device_class: garage`) |
| Environment | Network, time zone, location or other settings the resource relies on |
| Safety preconditions | Manual override available, people and vehicles clear, or "None: resource does not actuate" |

## Existing evidence

List operational evidence that already satisfies a criterion below. Reference it instead of repeating the test.

| Criterion | Existing evidence | Date observed | Scope it covers |
| --- | --- | --- | --- |
| AC-n | Description and location of the record | YYYY-MM-DD | What the evidence does and does not show |

## Acceptance criteria

Each criterion must be observable: a person or log can confirm pass or fail without interpretation.

| ID | Criterion | Type |
| --- | --- | --- |
| AC-1 | Expected behavior occurs under the normal condition | Function |
| AC-2 | Behavior does not occur when the condition is not met | Function |
| AC-3 | Behavior after a Home Assistant restart or loss of connectivity, if relevant | Failure behavior |
| AC-4 | Authorization boundary holds, for resources that actuate security-related devices | Safety |

## Procedure

Number the steps. Keep each step to one action and one expected observation.

| Step | Action | Expected observation | Criterion |
| --- | --- | --- | --- |
| 1 | Action | What should be seen, heard or logged | AC-1 |
| 2 | Action | Expected observation | AC-2 |

## Evidence to retain

State what to keep as proof: screenshot, Home Assistant trace, logbook entry, notification capture or written observation. Remove personal names, addresses, coordinates and device identifiers before any evidence enters the public repository.

## Known limitations of this method

List what the method does not test. Example: "Does not test behavior across a Home Assistant restart during the open period."

## Method review

| Role | Name | Date | Decision |
| --- | --- | --- | --- |
| Prepared by | | | |
| Reviewed by | | | Approved / Revise |

Record results in an [acceptance record](../release-acceptance/ACCEPTANCE-RECORD-TEMPLATE.md), not in this method.
