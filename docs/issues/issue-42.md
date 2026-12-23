---
type: issue
state: open
created: 2026-07-14T08:32:46Z
updated: 2026-12-22T21:05:05Z
author: renovate[bot]
author_url: https://github.com/renovate[bot]
url: https://github.com/vig-os/commit-action/issues/42
comments: 0
labels: none
assignees: none
milestone: none
projects: none
parent: none
children: none
synced: 2026-12-23T08:10:05.540Z
---

# [Issue 42]: [Dependency Dashboard](https://github.com/vig-os/commit-action/issues/42)

This issue lists Renovate updates and detected dependencies. Read the [Dependency Dashboard](https://docs.renovatebot.com/key-concepts/dashboard/) docs to learn more.<br>[View this repository on the Mend.io Web Portal](https://developer.mend.io/github/vig-os/commit-action).

## Open

The following updates have all been created. To force a retry/rebase of any, click on a checkbox below.

 - [ ] <!-- rebase-branch=renovate/actions-create-github-app-token-digest -->[chore(deps): update actions/create-github-app-token digest to acaece7](../pull/179)
 - [ ] <!-- rebase-branch=renovate/npm-dev-dependencies -->[build(npm): update npm dev dependencies](../pull/177) (`@types/node`, `@vercel/ncc`, `eslint`, `globals`, `prettier`, `ts-jest`, `tsx`, `typescript-eslint`)
 - [ ] <!-- rebase-branch=renovate/major-npm-dev-dependencies -->[build(npm): update dependency @types/node to v26](../pull/180)
 - [ ] <!-- rebase-branch=renovate/lock-file-maintenance -->[build(npm): lock file maintenance](../pull/178)
 - [ ] <!-- rebase-all-open-prs -->**Click on this checkbox to rebase all open PRs at once**

## Detected Dependencies

<details><summary>github-actions (8)</summary>
<blockquote>

<details><summary>.github/workflows/dist-check.yml (4)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/e2e-smoke.yml (2)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/js-quality.yml (4)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/prepare-hotfix.yml (13)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/create-github-app-token v3@bcd2ba49218906704ab6c1aa796996da409d3eb1` → [Updates: `v3`]
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `vig-os/commit-action v0.3.3@7ba7e1ae17547813e708d4cc6a771a09f978f724`
 - `actions/create-github-app-token v3@bcd2ba49218906704ab6c1aa796996da409d3eb1` → [Updates: `v3`]
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/create-github-app-token v3@bcd2ba49218906704ab6c1aa796996da409d3eb1` → [Updates: `v3`]
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/prepare-release-extension.yml (6)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/create-github-app-token v3@bcd2ba49218906704ab6c1aa796996da409d3eb1` → [Updates: `v3`]
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `vig-os/commit-action v0.3.3@7ba7e1ae17547813e708d4cc6a771a09f978f724`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/publish-release-extension.yml (2)</summary>

 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/published-tag-smoke.yml (3)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`

</details>

<details><summary>.github/workflows/release-extension.yml (4)</summary>

 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `actions/checkout v7.0.1@3d3c42e5aac5ba805825da76410c181273ba90b1`
 - `ubuntu 26.04`
 - `ubuntu 26.04`

</details>

</blockquote>
</details>

<details><summary>npm (1)</summary>
<blockquote>

<details><summary>package.json (14)</summary>

 - `@actions/core ^3.0.1`
 - `@actions/github ^9.1.1`
 - `@eslint/js ^10.0.1`
 - `@types/jest ^30.0.0`
 - `@types/node ^24.0.0` → [Updates: `lock file @ 24.19.5`, `^26.0.0`]
 - `@vercel/ncc ^0.45.0` → [Updates: `lock file @ 0.45.1`]
 - `eslint ^10.7.0` → [Updates: `lock file @ 10.17.0`]
 - `globals ^17.7.0` → [Updates: `lock file @ 17.15.1`]
 - `jest ^30.4.2`
 - `prettier ^3.1.0` → [Updates: `lock file @ 3.10.3`]
 - `ts-jest ^29.1.1` → [Updates: `lock file @ 29.4.15`]
 - `tsx ^4.7.0` → [Updates: `lock file @ 4.23.16`]
 - `typescript ^5.3.2` → [Updates: `^7.0.0`]
 - `typescript-eslint ^8.64.0` → [Updates: `lock file @ 8.77.0`]

</details>

</blockquote>
</details>

---

- [ ] <!-- manual job -->Check this box to trigger a request for Renovate to run again on this repository
> [!IMPORTANT]
Mend-hosted Renovate will be moving to a proxy for Maven Central in early 2027.
>
>Learn more [about why we're making the change, and the dates we're currently targeting in the announcement thread](https://redirect.github.com/renovatebot/renovate/discussions/48599).
<hr>

