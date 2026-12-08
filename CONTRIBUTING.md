# Contributing to Warble Cloud

Thanks for considering a contribution. This page covers how to land a PR, what we expect, and how to find a low-friction first task.

> **Code of Conduct** — All contributions are governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Be excellent to each other.

## Where do I contribute?

| What | Where |
|---|---|
| Code | Product repos under [github.com/warbletech](https://github.com/warbletech) — `warble-core`, `starling`, `reflexion`, etc. |
| Docs | [`warble-core/frontend/src/app/devcentral`](https://github.com/warbletech/warble-core/tree/main/frontend/src/app/devcentral) and the relevant product repo |
| RFCs | [`rfcs/`](rfcs/) in this repo |
| Showcase entries | [`showcase/`](showcase/) in this repo |
| Working group artifacts | [`working-groups/<wg>`](working-groups/) in this repo |

## Good first issues

Issues labeled [`good first issue`](https://github.com/search?q=org%3Awarbletech+label%3A%22good+first+issue%22+state%3Aopen&type=issues) across `warbletech` are the best entry points.

## PR checklist

Before opening a PR:

- [ ] Tests pass locally (`npm test` for frontend, `pytest` for Python services)
- [ ] Type-check is clean (`tsc --noEmit`)
- [ ] No new lint warnings introduced
- [ ] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) — e.g. `feat(starling): ...`
- [ ] PR description explains *why*, not just *what*
- [ ] Linked to an issue if one exists

## Review

- Most PRs get a first review within 48 hours.
- Maintainers may request changes; please don't take it personally — we review the same way for our own commits.
- We use **lazy consensus** — if no maintainer objects within the review window, your PR can be merged.

## Signing commits vs. DCO sign-off

- **Cryptographic commit signing (GPG / SSH / GitHub web):** Proves *who* authored a commit. Unsigned commits are blocked at merge time on protected branches.
- **Developer Certificate of Origin (DCO):** Proves you have the *right* to submit the code under the project's license. Every commit in a PR must include a `Signed-off-by:` trailer matching the commit author (`git commit -s`).

## Developer Certificate of Origin (DCO)

By adding a `Signed-off-by: Name <email>` line to your commit messages (`git commit -s`), you certify the [Developer Certificate of Origin (DCO v1.1)](https://developercertificate.org/): you wrote the code yourself, or otherwise have the right to submit it under the repository's open-source license.

## Apache-2.0 Contribution Grant

By contributing, you agree your contributions are licensed under the [Apache License 2.0](LICENSE).

## Getting help

- **Discord** — fastest. [https://discord.gg/kAfR57mVDX](https://discord.gg/kAfR57mVDX)
- **Office Hours** — Saturdays 7–8pm IST
- **Email** — [hello@warblecloud.com](mailto:hello@warblecloud.com) for anything that doesn't fit the above
