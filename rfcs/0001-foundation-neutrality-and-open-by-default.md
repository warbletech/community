---
rfc: 0001
title: Open-by-default boundary and foundation-neutrality wording
author: "@warble-tech"
status: draft
created: 2026-12-08
---

# RFC 0001 — Open-by-default boundary and foundation-neutrality wording

## Summary

Establish a clear, public rule for `warbletech` repositories: open-source components use Apache-2.0, and public docs do not claim CNCF, AAIF, or Linux Foundation endorsement or donation status.

## Motivation

- Contributors need a boundary they can check in public: Apache-2.0 repositories in the flock (`warble-army`, `fenward`, `thornward`, `thornward-demo`, `community`, and [warbleoss.org](https://github.com/warbletech/warbleoss.org)). Commercial product repositories are not linked from this repository.
- Public READMEs, docs, and websites must not claim that a project is endorsed, hosted, donated, or accepted by the CNCF, the AAIF, or the Linux Foundation.

## Proposal

1. **License boundary:** Every public OSS repository under `warbletech` uses standard **Apache-2.0** `LICENSE` files and enforces DCO (`Signed-off-by:`) on pull requests.
2. **Neutrality rule:** READMEs, docs, and websites stay on Apache-2.0 wording. They do not claim CNCF, AAIF, or Linux Foundation endorsement, project status, or donation status.
3. **Agent & OSPO hygiene:** Public OSS repos include `AGENTS.md`, `SECURITY.md` (`security@warblecloud.com`), `CODE_OF_CONDUCT.md`, and `MAINTAINERS.md`.

## Alternatives considered

- Keeping license and governance rules only in private documents — rejected because external contributors cannot inspect them.

## Drawbacks

- Requires periodic sync across public repos when policies update (mitigated by org defaults in `warbletech/.github`).

## Migration plan

- Org defaults landed in `warbletech/.github#4`.
- Repo-level `LICENSE`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and `dco.yml` roll out via PRs across public flock repos.

## Open questions

- None that block the Apache-2.0 wording rule above.

## Related

- https://github.com/warbletech/community/issues/8
