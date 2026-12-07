<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Test Method: Exterior Lighting Schedule

## Resource identity

| Field | Value |
| --- | --- |
| Resource | Exterior lighting schedule, `deployment/automations/exterior_lighting_schedule.yaml` |
| Resource version | Commit `6fcb63d` (initial publication, 6 December 2026) |
| Resource type | Home Assistant automation blueprint |
| Method version | 1 |
| Method author | Daisy, for Localis, LLC |
| Date prepared | 2026-12-06 |

## Intended functionality

Turns selected exterior light or switch entities on at sunset, with an optional offset, and off at a fixed time each night.

## Preconditions and dependencies

| Item | Required value or state |
| --- | --- |
| Home Assistant version | Version running on GREEN at test time; record it in the acceptance record |
| Integrations | Integration for the exterior lighting controller (model pending identification) |
| Devices | Exterior lighting controller in the lab household; model and firmware to be recorded in the acceptance record |
| Entities | One or more `light` or `switch` entities controlling the exterior lights |
| Environment | Home Assistant location and time zone set correctly, so the sun trigger fires at local sunset |
| Safety preconditions | None: switching exterior lighting carries no physical safety risk beyond normal use |

## Existing evidence

This evidence concerns the lighting hardware the blueprint depends on. It does not cover the blueprint, and no blueprint criterion below is satisfied by it.

| Supporting fact | Existing evidence | Date observed | Scope it covers |
| --- | --- | --- | --- |
| The exterior lights respond to on and off commands from Home Assistant | Household operation of exterior lighting controls, reported in the 6 December 2026 coordination brief | Before 2026-12-06 | Manual on/off control of the lab household exterior lights; controller model not yet recorded |

## Acceptance criteria

| ID | Criterion | Type |
| --- | --- | --- |
| AC-1 | The blueprint imports into Home Assistant without errors, and an automation can be created from it with the exterior light entities selected | Function |
| AC-2 | At the configured off time, all selected entities turn off | Function |
| AC-3 | At sunset plus the configured offset, all selected entities turn on | Function |
| AC-4 | The automation trace for each run shows the matching trigger (lights_on or lights_off) and only the corresponding turn-on or turn-off action | Function |

## Procedure

| Step | Action | Expected observation | Criterion |
| --- | --- | --- | --- |
| 1 | Import the blueprint into GREEN from the repository file | Blueprint appears under Settings, Automations and scenes, Blueprints with no error | AC-1 |
| 2 | Create an automation from it: select the exterior light entities, offset 0, off time set to 2 minutes ahead of the current time; save | Automation saves and shows as enabled | AC-1 |
| 3 | Turn the exterior lights on manually | Lights on | — |
| 4 | Wait for the off time | All selected entities turn off within one minute of the off time | AC-2 |
| 5 | Set the off time to the household's chosen evening value, later than tonight's sunset; save | Automation saves | — |
| 6 | Leave the automation running through that evening's sunset | All selected entities turn on within one minute of sunset | AC-3 |
| 7 | Open the automation's traces for the runs in steps 4 and 6 | Each trace shows the expected trigger ID and only the matching action | AC-4 |

Steps 1 to 4 and steps 6 to 7 can run on the same day. Run step 2 at least 15 minutes before sunset, so the off test finishes before the on test begins.

## Evidence to retain

- Screenshots of both automation traces from step 7
- Times observed for the off and on events, with that day's sunset time for the household location
- Home Assistant version, and the lighting controller model and firmware

## Known limitations of this method

- Does not test a non-zero sunset offset; the offset is passed directly to the sun trigger and is expected to behave the same way.
- Does not test events missed while Home Assistant is unavailable; the blueprint README records that missed events are not replayed.
- Does not test seasonal cases where sunset falls after the off time; the blueprint README records that this must be checked during configuration.
- Tests one lighting controller; other light and switch integrations are not covered.

## Method review

| Role | Name | Date | Decision |
| --- | --- | --- | --- |
| Prepared by | Daisy | 2026-12-06 | |
| Reviewed by | | | Approved / Revise |

Record results in an acceptance record named `AR-exterior-lighting-schedule-<YYYY-MM-DD>.md` in [Release Acceptance](../release-acceptance/).
