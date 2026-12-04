# runners-playground

Sandbox for Criteo's Kubernetes self-hosted GitHub runners
(actions-runner-controller on the preprod vcluster).

## Runner labels

Workflows here target one of the three ARC scale sets:

```yaml
runs-on: criteo-k8s        # ns github-runners, upstream actions-runner image, 1 CPU / 2Gi, max 4
runs-on: criteo-k8s-full   # Criteo runner image, runc, 2 CPU / 4Gi, max 3
runs-on: criteo-k8s-kata   # same image inside a kata micro-VM + privileged dind, max 1
```

`runs-on: [self-hosted, criteo-k8s]` does **not** match a scale set — use the
bare label.

## Workflow files

Workflows must live directly in `.github/workflows/` (GitHub does not discover
subdirectories), so the rounds are separated by filename prefix.

| Prefix | Round | What |
| --- | --- | --- |
| `<repo>_<workflow>.yaml` | 1–4 (2026-12-01 → 12-03) | First POC batch: 12 workflows from 9 repos, incl. the Docker-in-kata probes |
| `r5-<repo>_<workflow>.yaml` | 5 (2026-12-03) | Second batch: 12 workflows, file names distinct from rounds 1–4 |

Each file starts with an `# origin:` header giving the source repo, the source
workflow and the **pinned commit**, then `# Changes vs origin:` listing every
deviation. Porting rules: read-only only (`permissions: contents: read`, no
`secrets`, nothing that pushes or publishes), checkout the source repo at the
pinned commit with `persist-credentials: false`, `workflow_dispatch` plus a path
filtered `push` so runs stay independent.

Round 5 sources and rationale live in the workspace repo:
`docs/poc-workflows-round5-candidates.md`.

## Linting

`.github/actionlint.yaml` declares the three custom labels so `actionlint` does
not flag them. "Action is too old" diagnostics are expected: the POC keeps the
upstream action versions on purpose, to test what teams actually run.

```bash
actionlint -ignore 'action is too old' .github/workflows/*.yaml
```

Low-risk repo: feel free to experiment.
