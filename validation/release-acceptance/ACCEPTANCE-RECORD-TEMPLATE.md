<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (c) 2026 Localis, LLC -->

# Acceptance Record: [Resource name]

Copy this template for each evaluation run. One record covers one resource version tested against one test method version. A new resource version or a changed method needs a new record; earlier records stay as history.

## Resource identity

| Field | Value |
| --- | --- |
| Resource | Name and repository path |
| Resource version | Commit hash, release tag or file date |
| Test method | Path and method version |
| Evaluation date | YYYY-MM-DD |
| Evaluated by | Name or role |
| Environment | Lab, household or client site (no client-identifying detail) |

## Intended functionality

Copy the statement from the test method so the record stands alone.

## Preconditions confirmed

| Item | Value observed |
| --- | --- |
| Home Assistant version | |
| Integration versions | |
| Device models and firmware | |
| Safety preconditions | Confirmed / Not applicable |

## Results

| ID | Criterion | Result | Evidence |
| --- | --- | --- | --- |
| AC-1 | Criterion text | Pass / Fail / Not tested | New test reference, or existing evidence reference with date |
| AC-2 | | | |

Results marked "Existing evidence" cite the earlier record or observation and its date. A criterion is satisfied by existing evidence only when that evidence covers the same resource version and conditions, or the difference is stated and judged not to matter.

## Deviations and observations

Record anything that differed from the procedure, unexpected behavior, and measured values such as delays or timings.

## Known limitations

List what remains untested or unsupported after this evaluation. Carry these into the resource's Level 3 README Limitations section.

## Resulting validation status

| Field | Value |
| --- | --- |
| Status before evaluation | Planned / Experimental / Lab-Validated / Release-Ready |
| Status after evaluation | Planned / Experimental / Lab-Validated / Release-Ready |
| Release scope, if Release-Ready | Devices, versions and conditions the status applies to |
| Conditions or follow-up | Actions required before the next status change |

Status rules:

- **Lab-Validated** requires every applicable criterion to pass, by new test or existing evidence.
- **Release-Ready** also requires the installation guidance, support procedure and Limitations entry to be complete for the stated release scope.
- Resources that actuate locks, garage doors or other security-related devices require the safety criteria in [Physical Safety Principles](../../architecture/security/SAFETY-PRINCIPLES.md) before either status.
- A failed criterion prevents advancement in validation status. A failure affecting an existing Lab-Validated or Release-Ready resource requires reassessment of its status and release scope. Material safety or security failures suspend the affected release approval until resolved.

## Review and approval

| Role | Name | Date | Decision |
| --- | --- | --- | --- |
| Evaluator | | | |
| Reviewer | | | Accept / Return |
| Approval (Localis, LLC) | | | Status change approved / Not approved |

AI collaborators may prepare and review records; status changes require approval by the designated Localis repository owner, per the [Publication Policy](../../PUBLICATION-POLICY.md).
