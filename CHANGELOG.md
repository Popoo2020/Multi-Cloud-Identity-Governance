# Changelog

## Repository extraction — 2026-11-26

- Extracted the existing project from [`Popoo2020/Popoo2020`, commit `7e96d68292a965b63cb1a6fadb6a19af00048600`](https://github.com/Popoo2020/Popoo2020/commit/7e96d68292a965b63cb1a6fadb6a19af00048600), specifically [`projects/multi-cloud-identity-governance`](https://github.com/Popoo2020/Popoo2020/tree/7e96d68292a965b63cb1a6fadb6a19af00048600/projects/multi-cloud-identity-governance), into the dedicated [Multi-Cloud-Identity-Governance repository](https://github.com/Popoo2020/Multi-Cloud-Identity-Governance).
- Preserved the code, tests, example inputs and committed evidence bundles byte-for-byte. This is the same version 0.1.0 project in a separate repository, not a new feature release.
- Updated clone instructions, working-directory guidance, issue reporting, related-project links and CI navigation for the standalone layout. The existing `.github/workflows/ci.yml` now sits at the repository root without changes to its commands.

## 0.1.0 — 2026-11-26

- Added a deterministic workforce lifecycle planner and in-memory executor for joiner, mover, leaver, contractor-expiry and access-review cases.
- Added Azure, AWS and GCP export normalizers, catalogue coverage checks and source provenance.
- Added plan-bound synthetic approvals, expiry checks, separation-of-duties rules and grant freeze after a failed removal.
- Added before/after reports, control findings, an audit hash chain and local manifest verification.
- Added acceptance, provider, import, adversarial and evidence tests, with a repeatable demonstration.
- Documented the business scenario, cloud hosting design, control mapping, threat model, interview walkthrough and community benchmark.

This release has no live cloud collector, cloud executor or tenant validation.
