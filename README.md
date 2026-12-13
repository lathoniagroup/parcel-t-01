# parcel-t-01

Parcel T-01: its rules, digital twin and proposals (one pull request per proposal).

| | |
|---|---|
| Sector | Infrastructure |
| Kind | parcel |
| Default project type | `parcel-proposal` |
| Risk tier | high |
| Physical impact | yes |

## Systems in this repository

- `infrastructure.parcels`: Parcels

## What every pull request here must pass

- Proposal package is complete and valid (parcel-proposal)
- Within the parcel's height (parcel-proposal)
- 40 % gross margin rule (parcel-proposal)
- Shareholder vote (parcel-proposal)
- CAD models open and match the drawing register (hardware)
- Fits the Digital Twin (dimensions (hardware)
- Bill of materials and cost estimate (hardware)
- Test results attached (hardware)
- Return-to-safe-state plan (hardware)
- Independent safety review (hardware)
- Management approval to merge into the official line (hardware)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/parcel-t-01/security/advisories/new), never to an issue.
