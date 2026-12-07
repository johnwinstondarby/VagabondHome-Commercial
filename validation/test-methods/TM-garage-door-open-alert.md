<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Test Method: Garage Door Left Open Alert

## Resource identity

| Field | Value |
| --- | --- |
| Resource | Garage door left open alert, `deployment/automations/garage_door_open_alert.yaml` |
| Resource version | Commit `6fcb63d` (initial publication, 6 December 2026) |
| Resource type | Home Assistant automation blueprint |
| Method version | 1 |
| Method author | Daisy, for Localis, LLC |
| Date prepared | 2026-12-06 |

## Intended functionality

Sends a phone notification through the Home Assistant mobile application when a selected garage door stays open longer than a chosen number of minutes. The blueprint never actuates the garage door.

## Preconditions and dependencies

| Item | Required value or state |
| --- | --- |
| Home Assistant version | Version running on GREEN at test time; record it in the acceptance record |
| Integrations | ESPHome (Konnected GDO blaQ); Home Assistant mobile application |
| Devices | Konnected GDO blaQ on a LiftMaster Security+ 2.0 opener; one phone with the mobile application signed in to GREEN |
| Entities | One `cover` entity with `device_class: garage` |
| Environment | Phone notifications allowed for the Home Assistant application |
| Safety preconditions | Door opened and closed by the normal wall button or remote, with the door path clear. The blueprint itself does not actuate. |

## Existing evidence

This evidence concerns the devices and integration the blueprint depends on. It does not cover the blueprint, and no blueprint criterion below is satisfied by it.

| Supporting fact | Existing evidence | Date observed | Scope it covers |
| --- | --- | --- | --- |
| The garage door reports open and closed states in Home Assistant | Household daily operation, recorded in `hardware/compatibility/README.md` | Before 2026-12-06 | Cover entity state reporting for the lab opener |
| Home Assistant reaches the phone remotely | Nabu Casa remote browser and mobile application access, recorded in `hardware/compatibility/README.md` | Before 2026-12-06 | Mobile application connectivity; not notification delivery by this blueprint |

## Acceptance criteria

| ID | Criterion | Type |
| --- | --- | --- |
| AC-1 | The blueprint imports into Home Assistant without errors, and an automation can be created from it with the garage door and phone selected | Function |
| AC-2 | With the alert set to 1 minute, a notification titled "Garage door open" naming the door arrives on the selected phone after the door has stayed open for more than 1 minute | Function |
| AC-3 | When the door is opened and closed again in under 1 minute, no notification arrives | Function |
| AC-4 | The automation trace shows no service call other than the mobile application notification | Safety (non-actuation) |

## Procedure

| Step | Action | Expected observation | Criterion |
| --- | --- | --- | --- |
| 1 | Import the blueprint into GREEN from the repository file | Blueprint appears under Settings, Automations and scenes, Blueprints with no error | AC-1 |
| 2 | Create an automation from it: select the garage door, set Minutes open before alert to 1, select the test phone; save | Automation saves and shows as enabled | AC-1 |
| 3 | With the door closed, open it and leave it open; note the time | Door state shows open in Home Assistant | AC-2 |
| 4 | Wait about 90 seconds | One notification arrives on the phone naming the door and stating 1 minute | AC-2 |
| 5 | Close the door | Door state shows closed | — |
| 6 | Open the door, then close it within 30 seconds; wait 2 minutes | No notification arrives | AC-3 |
| 7 | Open the automation's traces for the run in step 4 | Trace shows the state trigger and one mobile application notify action, nothing else | AC-4 |
| 8 | After the test, set Minutes open before alert to the household's chosen value, or delete the test automation | Automation left in its intended state | — |

## Evidence to retain

- Screenshot of the notification from step 4, with the phone name and any personal details cropped out
- Note confirming no notification arrived in step 6
- Screenshot of the automation trace from step 7
- Home Assistant version, ESPHome and Konnected firmware versions

## Known limitations of this method

- Does not test behavior when Home Assistant restarts or the automation reloads while the door is open; the blueprint README records that the timer is not preserved in that case.
- Does not test delivery when the phone is off the home network; existing remote-access evidence suggests it works, but this method does not confirm it.
- Tests one opener model and one phone; other covers and notification targets are not covered.
- Does not test repeat notifications; the blueprint sends one notification per open period by design.

## Method review

| Role | Name | Date | Decision |
| --- | --- | --- | --- |
| Prepared by | Daisy | 2026-12-06 | |
| Reviewed by | | | Approved / Revise |

Record results in an acceptance record named `AR-garage-door-open-alert-<YYYY-MM-DD>.md` in [Release Acceptance](../release-acceptance/).
