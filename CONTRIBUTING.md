# Contributing to Warble Cloud

Thanks for considering a contribution. This page covers how to land a PR, what we expect, and how to find a low-friction first task.

> **Code of Conduct** — All contributions are governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Be excellent to each other.

## Where do I contribute?

| What | Where |
|---|---|
| Code | Public product repos under [github.com/warbletech](https://github.com/warbletech): [thornward](https://github.com/warbletech/thornward) (formerly ShrikeOps), [fenward](https://github.com/warbletech/fenward) (formerly Heron Ops), [thornward-demo](https://github.com/warbletech/thornward-demo), [starling](https://github.com/warbletech/starling), [starling-community](https://github.com/warbletech/starling-community), and [warble-army](https://github.com/warbletech/warble-army) |
| Docs | This repository, [warbleoss.org](https://github.com/warbletech/warbleoss.org), and the docs in the relevant public product repo |
| RFCs | [`rfcs/`](rfcs/) in this repo |
| Showcase entries | [`showcase/`](showcase/) in this repo |
| Working group artifacts | [`working-groups/<wg>`](working-groups/) in this repo |

## Good first issues

Issues labeled `good first issue` are small, self-contained tasks written for first-time
contributors. Filter this repository's issues by that label to find them. Issues also labeled
`help wanted` are ones where maintainers especially welcome outside help.

**Picking one up**

1. Comment on the issue to claim it. A maintainer will assign it to you. If there is no update in
   two weeks, we may offer it to someone else.
2. Fork the repository and create a focused branch from the default branch.
3. Make the change, and run the checks in the issue's "How to verify locally" section.
4. Open a pull request that links the issue (`Fixes #<number>`). Use a
   [Conventional Commits](https://www.conventionalcommits.org/) title (`docs:`, `fix:`, `feat:`).
5. Sign off every commit (`git commit -s`, see the DCO section below).

Stuck? Ask in the issue thread. Questions are welcome, and nobody will mind.

**Writing one (maintainers)**

A good first issue:

- takes a newcomer a few hours at most, and is a single, focused pull request;
- names the files to open first and, where possible, a similar change to copy from;
- says what "done" looks like as a checklist;
- gives the exact commands to verify the change locally;
- needs no private infrastructure, credentials or unresolved design decisions.

Use the **Good first issue** form (`.github/ISSUE_TEMPLATE/good_first_issue.yml`) so every
issue has the same shape. Remove the label if a task turns out to need more context than a
newcomer should have to find.

## Proposing an enhancement

Have an idea for a new capability or an improvement to an existing one?

1. Search existing issues first.
2. Open an issue with the **Enhancement** form. Start with the problem or use case, then the
   behavior you propose and the alternatives you considered.
3. Keep each issue to one capability. Large ideas are easier to land as a tracking issue plus
   small follow-up issues.
4. Wait for maintainer feedback on the design before writing a large pull request. Small
   changes can go straight to a pull request.

Maintainers triage enhancements against this repository's README and ROADMAP.md (where one
exists), and decide whether and when to accept them. Opening an issue does not guarantee it will
be accepted. Once the design is agreed, we may label it `help wanted`, or `good first issue` if it
is newcomer-sized.

Security problems are never filed as issues. Follow SECURITY.md to report them privately.

All contributions are licensed under Apache-2.0 (see LICENSE).

## PR checklist

Before opening a PR:

- [ ] The change belongs in this community repository (process, docs, RFCs, or showcase)
- [ ] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) — e.g. `docs: ...`
- [ ] Every commit is signed off (`git commit -s`)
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
