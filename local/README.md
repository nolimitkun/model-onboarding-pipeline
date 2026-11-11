# Local run on minikube (`mini-platform` profile, 1× RTX 5090)

Everything needed to run the pipeline end to end on a single-node minikube,
kept out of the base so the base stays the "real" pipeline.

```
local/
├── infra/            stand-ins for internal services (namespace onboarding-infra)
├── images/           tool images, built in the minikube docker and pushed to registry.internal
├── gitops-promote/   local implementation of gitops-promote (kubectl instead of Git + ArgoCD)
├── data/             traffic profile + domain eval set generators
├── render.py         base kustomize output -> local/build/ with local patches
└── scripts/          setup.sh, submit.sh, approve.sh, teardown.sh
```

| Real environment | Local stand-in |
|---|---|
| `registry.internal` | `registry:2` with TLS (local CA), node `/etc/hosts` + `certs.d` |
| `minio.internal:9000` | the platform's MinIO (CoreDNS rewrite) |
| `model-registry.internal` (https) | Kubeflow Model Registry + nginx TLS proxy |
| `judge-model.internal` | judge stub (token overlap score, NOT a real judge) |
| notify webhook | echo server, logs are the notifications |
| docs repo | `git daemon` with a bare repo |
| GitOps + ArgoCD | `gitops-promote` applying an LLMInferenceService with kubectl |
| approval sensor | `scripts/approve.sh` |

Local deviations from the base (applied by `render.py`, listed in its header):
storage class, GPU semaphore key, PyPI mirror, CA-carrying skopeo/trivy images,
and smaller tuning / garak / GuideLLM budgets.

Setup records the pushed tool image digests in `local/build/tool-images.json`.
Rendering uses these digests, including the reference-evaluation image in the
cache identity. Script ConfigMaps use immutable content-hashed names; keep older
bundles while their workflows are still running.

The Gateway controller override is persisted by the installer. The default is
`registry.internal/tools/ai-gateway-controller:v1.1.0-pr2595`; build/push that
reviewed image beforehand, or set `ENVOY_AI_GATEWAY_IMAGE` to the platform's tested
replacement. Controller readiness will fail if the selected image is unavailable.

Deploy and rollback now require `--transaction <workflow-name>`. Retries retain
that transaction's first previous-release snapshot. A transaction with no previous
release removes the failed candidate on rollback; missing or mismatched snapshots
stop the operation. Deployment failures and failed smoke tests both invoke rollback.
