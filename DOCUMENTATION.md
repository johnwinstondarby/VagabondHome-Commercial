# Documentation Standard

## Purpose

Repository documentation supports human navigation, AI-assisted discovery and automated indexing through a consistent three-level README hierarchy.

## Level 1: Repository root README

Defines project identity, purpose and guiding principles.

Required content:

- Project identity and publishing entity.
- Purpose and guiding principles.
- Commercial, community and public-benefit development categories.
- Development status.
- Links to primary directory README files.
- Links to repository governance documents.

## Level 2: Primary directory README

Defines workstream scope, organization and boundaries.

Required content:

- Workstream purpose and scope.
- Organizational responsibilities.
- Links to subordinate directories.
- Applicable development and publication boundaries.

## Level 3: Subordinate directory README

Documents specific technologies, services, procedures and findings.

Standard headings:

- Purpose
- Status
- Contents
- Dependencies
- Validation
- Limitations
- Related Resources

## Development status

| Status | Definition |
| --- | --- |
| Planned | Identified for evaluation or development. |
| Experimental | Under development, evaluation or operational laboratory use. |
| Lab-Validated | Defined acceptance criteria satisfied with documented evidence. |
| Release-Ready | Validated, documented and approved for the intended release scope. |

## Evidence conventions

Demonstrated capabilities remain distinguishable from vendor specifications, assumptions and planned functionality. Existing successful operational evidence remains valid within its documented scope and is not repeated solely for documentation compliance.

## Navigation and parsing

- README.md is the primary discovery point at each organizational level.
- Use consistent Markdown headings and relative links.
- Preserve heading names across equivalent documentation levels.
- Avoid unnecessary duplication between README levels.
- Record unknown or unverified conditions explicitly.
- Keep documentation proportionate to the resource and its intended use.

## Publication requirements

Documentation follows the repository licensing, security and publication policies. Private operational details and customer-identifying information are excluded.

## Related documents

- [Publication Policy](PUBLICATION-POLICY.md)
- [Licensing](LICENSING.md)
- [Disclaimer](DISCLAIMER.md)
- [Contributing](CONTRIBUTING.md)
