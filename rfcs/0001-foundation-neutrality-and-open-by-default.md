---
rfc: 0001
title: Open-by-default boundary and foundation-neutrality wording
author: "@warble-tech"
status: draft
created: 2026-12-08
---

# RFC 0001 — Open-by-default boundary and foundation-neutrality wording

## Summary

Establish a clear, public rule across all `warbletech` repositories separating Apache-2.0 open-source components from commercial/AGPL components, and standardizing foundation-neutrality wording (The Linux Foundation, AAIF, Appia, CNCF).

## Motivation

- Contributors and foundation reviewers need an unambiguous boundary between Apache-2.0 OSS repositories (`warble-army`, `warble-oss`, `fenward`, `thornward`, `warble-policy-engine`, `community`) and commercial/AGPL repositories (`warble-core`, `reflexion-ai`).
- WarbleCloud LLC is an active Silver member of The Linux Foundation and AAIF and a Contributor member of Appia, and has filed Sandbox proposals (`aaif/project-proposals#77`, `cncf/sandbox#563`, `cncf/sandbox#564`). Until a proposal is formally accepted, repositories must not claim hosted foundation project status or certification.

## Proposal

1. **License boundary:** Every public OSS repository under `warbletech` uses standard **Apache-2.0** `LICENSE` files and enforces DCO (`Signed-off-by:`) on pull requests.
2. **Neutrality rule:** READMEs, docs, and websites state *"planned for foundation donation"* or *"submitted for Sandbox review"* rather than *"CNCF/AAIF project"* until formal acceptance.
3. **Agent & OSPO hygiene:** Public OSS repos include `AGENTS.md`, `SECURITY.md` (`security@warblecloud.com`), `CODE_OF_CONDUCT.md`, and `MAINTAINERS.md`.

## Alternatives considered

- Keeping license and governance rules only in private `warble-docs` — rejected because external contributors and foundation reviewers cannot inspect private docs.

## Drawbacks

- Requires periodic sync across public repos when policies update (mitigated by org defaults in `warbletech/.github`).

## Migration plan

- Org defaults landed in `warbletech/.github#4`.
- Repo-level `LICENSE`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and `dco.yml` roll out via PRs across public flock repos.

## Open questions

- Final sanctioned umbrella project name (`warble-marketing#70`).

## Related

- https://github.com/warbletech/community/issues/8
- https://github.com/aaif/project-proposals/issues/77
- https://github.com/cncf/sandbox/issues/563
- https://github.com/cncf/sandbox/issues/564
