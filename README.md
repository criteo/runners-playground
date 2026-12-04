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
subdirectories). One file per upstream workflow, named after **its origin**:

```
<origin-repo>_<origin-workflow>.yaml
```

So `netprobify/tox.yml` becomes `netprobify_tox.yaml`, and a repo with two
workflows keeps both (`ocserv-exporter_ci.yaml`, ...). The file name says what it
mirrors, with no ordering or batching in it.

Each file starts with an `# origin:` header giving the source repo, the source
workflow and the **pinned commit**, then `# Changes vs origin:` listing every
deviation. Porting rules: read-only only (`permissions: contents: read`, no
`secrets`, nothing that pushes or publishes), checkout the source repo at the
pinned commit with `persist-credentials: false`, `workflow_dispatch` plus a path
filtered `push` so runs stay independent.

### Choosing a pool

Pick the smallest pool that can run the job. The base `actions-runner` image is
minimal — no `make`, no `java`, no `node` — so anything calling `make` or a
build tool from `PATH` needs `criteo-k8s-full` (the Criteo image). Things that
provision their own toolchain (setup-node, setup-go, setup-python, setup-uv) and
only run pip/npm-installed tools are fine on `criteo-k8s`.

## Linting

`.github/actionlint.yaml` declares the three custom labels so `actionlint` does
not flag them. "Action is too old" diagnostics are expected: the POC keeps the
upstream action versions on purpose, to test what teams actually run.

```bash
actionlint -ignore 'action is too old' .github/workflows/*.yaml
```

Low-risk repo: feel free to experiment.
