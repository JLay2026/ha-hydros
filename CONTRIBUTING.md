# Contributing to this mirror

This repository mirrors `Bitf1ip/ha-hydros` behind a review gate (see
`MIRROR.md`). Changes to the integration itself belong upstream.

## Taking an upstream update

1. The **Upstream sync** workflow runs every Monday (or on demand from the
   Actions tab). If upstream has moved, it opens a `sync: upstream <sha>` PR
   and runs the mirror gate on it.
2. Review the PR diff in full. The gate (bandit, pip-audit, sensitive-change
   report) backs the review up; it does not replace it. Give extra attention
   to anything the gate flags: workflows, `manifest.json` requirements,
   `hacs.json`, and new URLs in `custom_components/`.
3. If a requirement changed, review the new library version's source, and
   check that what PyPI serves matches its repository tag.
4. Merge with a **merge commit**. Never squash or rebase a sync PR: upstream
   must stay an ancestor of `main`, or the next sync conflicts.
5. If upstream bumped its version, tag the merge commit with that exact
   version and publish a GitHub release, so HACS offers the update.
6. Update the Home Assistant install from HACS only after the release exists.

## Fork-only changes

Edit only fork-only files (listed in `MIRROR.md`), through a branch and PR
with `JLay2026` as reviewer. Never edit upstream files here: every such edit
becomes a conflict on each later sync. A fix for upstream code goes upstream
as a PR first, and is carried here only until upstream releases it.
