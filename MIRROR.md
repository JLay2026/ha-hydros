# About this fork

`JLay2026/ha-hydros` is a review-gated mirror of
[`Bitf1ip/ha-hydros`](https://github.com/Bitf1ip/ha-hydros), the community
Home Assistant integration for CoralVue HYDROS controllers built on the
official HYDROS Public API. Its code is upstream's code. The fork exists so
that every upstream change reaches this Home Assistant install only after a
human review.

All credit for the integration belongs to its upstream authors. Report bugs
and send features upstream; this fork carries no changes of its own except
the files listed below.

## What differs from upstream

Only fork-only files, none of which upstream has:

- `MIRROR.md` (this file) and `CONTRIBUTING.md`
- `.github/workflows/upstream-sync.yml`: weekly check that opens a PR when
  upstream moves; never pushes `main`
- `.github/workflows/mirror-gate.yml`: bandit, pip-audit and a
  sensitive-change report on everything headed for `main`

A fix that upstream hasn't merged yet may be carried here temporarily. Each
one is listed in this section until upstream releases it.

## History

| Ref | What it is |
|---|---|
| `legacy-final` (tag), `archive/legacy-pyhydros` (branch) | The fork's last legacy build (pyhydros, Cognito/MQTT, unofficial access) |
| Upstream `53778dc` (0.4.1) | First mirrored upstream commit, security-reviewed 2026-11-14 |

## Releases

Mirror releases use upstream's version number exactly, tagged on the merge
commit that brought that version into `main`. Home Assistant installs them
through HACS from this repository.
