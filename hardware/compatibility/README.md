# Hardware Compatibility

## Purpose

Records hardware evaluated or selected for evaluation with Home Assistant, including integration methods, operational evidence, dependencies and known limitations. Inclusion does not establish commercial readiness.

## Status

Experimental. Initial compatibility matrix dated December 6, 2026.

| Status | Definition |
| --- | --- |
| Planned | Identified for evaluation or development. |
| Experimental | Under development, evaluation or operational laboratory use. |
| Lab-Validated | Defined acceptance criteria satisfied with documented evidence. |
| Release-Ready | Validated, documented and approved for the intended release scope. |

## Contents

| Category | Device | Integration | Offline operation | Status |
| --- | --- | --- | --- | --- |
| Host | Home Assistant Green | Home Assistant OS | Expected locally; outage validation pending | Experimental |
| Radio | Home Assistant Connect ZWA-2 | Z-Wave JS | Expected locally; outage validation pending | Experimental |
| Entry | Schlage Z-Wave deadbolt | Z-Wave JS | Expected locally; outage validation pending | Experimental |
| Garage | Konnected GDO blaQ | ESPHome | Expected locally; outage validation pending | Experimental |
| Remote access | Nabu Casa | Home Assistant Cloud | Internet required for cloud remote access | Experimental |
| Ecosystem | Google Nest devices | Google Device Access | Cloud dependent for this integration | Experimental |
| Appliance | Bosch Home Connect | Home Connect | Cloud dependent for this integration | Experimental |
| Camera | Reolink TrackMix PoE | Reolink | Local operation expected; POC pending | Planned |

## Dependencies

- Compatible Home Assistant host and integration versions.
- Z-Wave radio for compatible Z-Wave devices.
- Vendor accounts and connectivity for cloud-dependent integrations.
- Appropriate network connectivity and power for each device.

## Validation

| Device | Demonstrated capability |
| --- | --- |
| Home Assistant Green | Daily household operation. |
| ZWA-2 | Operational Z-Wave network. |
| Schlage deadbolt | Physical installation and Home Assistant inclusion. |
| Konnected GDO blaQ | Garage door status and control, including remote operation over cellular internet. |
| Nabu Casa | Remote browser and mobile application access. |
| Google Nest | Home Assistant integration and camera viewing. |
| Bosch Home Connect | Appliance integration and sensor reporting. |
| Reolink TrackMix PoE | POC pending; no operational evidence yet. |

Existing operational evidence remains valid within its demonstrated scope. Additional testing addresses uncovered requirements rather than repeating successful observations.

## Limitations

- Current evidence originates from one laboratory household.
- Firmware and integration versions require documentation before release acceptance.
- Expected offline capabilities are not equivalent to verified outage operation.
- Konnected GDO blaQ has a reported compatibility restriction concerning Security+ 3.0 openers; confirm model compatibility during assessment.
- Exterior lighting hardware identification remains pending.
- Reolink TrackMix PoE remains a planned evaluation.

## Related Resources

- [Controllers](../controllers/)
- [Radios](../radios/)
- [Cameras](../cameras/)
- [Automations](../../deployment/automations/)
- [Device Evaluations](../../validation/device-evaluations/)
- [Test Methods](../../validation/test-methods/)
- [Release Acceptance](../../validation/release-acceptance/)
