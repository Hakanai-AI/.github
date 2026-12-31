# Hakanai-AI/.github

Org-defaults repo: shared CI (reusable workflows + composite actions) and
org-level community-health files. Tracked in **ops#287** (consolidate the
duplicated per-plugin workflows that drift — the ops#286 root cause).

## Composite actions

### `dist-conformance` (`.github/actions/dist-conformance`)
Asserts a plugin's published dist is complete and its `plugin.json` metadata
matches source before the dist is committed. Guards the ops#286 drift class
(missing `launcher.mjs`, un-synced `displayName`/metadata).

Use as a step in the `sync-dist` job, **after** the copy and **before** the dist
commit, so a failure blocks a bad dist from shipping:

```yaml
- name: Conformance check (block incomplete/stale dist)
  uses: Hakanai-AI/.github/actions/dist-conformance@main
  with:
    dist_dir: dist
    source_plugin_json: .claude-plugin/plugin.json
    expected_version: ${{ steps.version.outputs.version }}
```

Reference `@main`. These have org-wide blast radius, so that is a deliberate
choice rather than an oversight: a change here is fixed **forward**, and a tag
nobody advances silently freezes the whole fleet on old CI. `v1` was left behind
exactly that way — 18 commits over roughly six months, and six of these workflows
and actions did not exist at it — so the earlier "pin to a tag" advice could not
be followed without breaking consumers. See ops#310 and ops#393.

A bad change here turns consumers' CI **red**, which blocks merges rather than
shipping anything: loud and recoverable. The exception worth knowing is
`auto-approve.yml`, whose failure mode is instead a Dependabot PR auto-merging
when it should not. Treat edits to that file with more care than the rest.

## Access

Public repo (org-defaults). Actions access is available to every repo in the
org, so both public and private plugin repos can consume these actions/workflows.
Made public (ops#287 follow-up) so Dependabot in consumer repos can resolve the
reusable workflow ref — a private target caused `git_dependencies_not_reachable`
across ~30 repos.

## Roadmap (ops#287)

Phase 1 (this): `dist-conformance` action + wire the 7 binary plugins.
Phase 2: consolidate `notify-webhook`, `test-go`, `release-goreleaser`,
`auto-approve`, `release-please`, `ci` into reusable workflows — one at a time,
parity-checked.
