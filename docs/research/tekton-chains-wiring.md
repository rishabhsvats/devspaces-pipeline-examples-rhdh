# Tekton Chains Wiring for Keyless RHTAS Signing

## Summary

This note researches what's needed to wire up Tekton Chains for keyless
(Fulcio/Rekor) image signing on top of the `build-image` task in
`skeleton/.tekton/push.yaml`, which currently runs the cluster-resolved
`buildah` ClusterTask with only an `IMAGE` param and surfaces no `results`
downstream. Three things fall out of the research: (1) the stock `buildah`
ClusterTask only emits an `IMAGE_DIGEST` result today — there is **no**
`IMAGE_URL` result, so Chains' type-hinting cannot resolve the full image
reference without a small addition; (2) enabling keyless signing is a
one-line flip (`signers.x509.fulcio.enabled: true`) in either the
`chains-config` ConfigMap or the declarative `TektonConfig.spec.chain` block,
and is orthogonal to (and should not be combined with) the legacy
`generateSigningSecret: true` static-keypair flow; (3) by default Chains
stores `TaskRun` signatures/attestations as **annotations on the TaskRun
object itself** (the `tekton` storage backend) and does **not** push
anything to the OCI registry or Rekor unless explicitly configured to do so
via `artifacts.taskrun.storage`, `artifacts.oci.storage`, and
`transparency.enabled`/`transparency.url`.

---

## Q1. Does the `buildah` ClusterTask already declare `IMAGE_URL`/`IMAGE_DIGEST` results?

**Short answer: No `IMAGE_URL`. Only `IMAGE_DIGEST` is declared, and it is
populated from a `--digestfile` written by the `push` step.**

The upstream OpenShift Pipelines `buildah` ClusterTask definition (the same
one resolved via the cluster resolver from the `openshift-pipelines`
namespace, as `skeleton/.tekton/push.yaml`'s `build-image` task does)
declares exactly one `results` entry:

```yaml
results:
  - name: IMAGE_DIGEST
    description: Digest of the image just built.
```

It is populated by a dedicated step that tees the digest file into the
Tekton results directory:

```yaml
- name: digest-to-results
  image: $(params.BUILDER_IMAGE)
  script: cat $(workspaces.source.path)/image-digest | tee /tekton/results/IMAGE_DIGEST
```

There is **no `IMAGE_URL` (or `IMAGE` / `image-url`) result** in the base
task — the image reference is only ever available as the input `IMAGE`
*parameter*, not as an output result.
([buildah-task.yaml, openshift/tektoncd-pipeline-operator](https://raw.githubusercontent.com/openshift/tektoncd-pipeline-operator/master/deploy/resources/addons/02-clustertasks/buildah/buildah-task.yaml))

Tekton Chains' image type-hinting convention requires **both** an
`*IMAGE_URL` and an `*IMAGE_DIGEST` result (case-insensitive, hyphen/underscore
interchangeable: `IMAGE_URL`/`image-url`, `IMAGE_DIGEST`/`image-digest`) to
construct the OCI artifact subject for provenance/attestation. If a Task
only emits one of the two, or uses non-standard names, "Chains cannot find
the expected values and generates an attestation with empty or partial
provenance." ([Tekton Chains SLSA Provenance docs](https://tekton.dev/docs/chains/slsa-provenance/); historical context in [tektoncd/chains#276](https://github.com/tektoncd/chains/issues/276))

The reference Tekton Catalog `kaniko` Task (a close analog to `buildah` for
Chains purposes) is the documented pattern for doing this correctly: it
declares **both** `IMAGE_DIGEST` and `IMAGE_URL` results and has steps that
populate each. ([tektoncd/catalog kaniko 0.6 task](https://github.com/tektoncd/catalog/tree/main/task/kaniko/0.6))

> **Version note:** ClusterTasks (including `buildah`) are deprecated as of
> OpenShift Pipelines 1.10 and were removed from the product entirely in
> 1.17+, where only the cluster-resolver pattern against Tasks in the
> `openshift-pipelines` namespace remains (exactly what `push.yaml` already
> does). Newer OpenShift Pipelines versions also ship a namespace-scoped
> `buildah-ns` Task as the maintained successor; its result surface should
> be re-checked against the specific installed Operator version before
> relying on it, since result names/semantics can evolve between the
> deprecated `buildah` ClusterTask and `buildah-ns`.
> ([Red Hat docs: resolver cluster tasks reference, 1.15/1.19](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.19/html/creating_cicd_pipelines/remote-pipelines-tasks-resolvers); [Securing OpenShift Pipelines 1.21, Ch. 12 "Using buildah-ns Tekton task"](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.21/html/securing_openshift_pipelines/using-buildah-ns-tekton-task))

**Implication:** `push.yaml`'s `build-image` task needs an explicit
`results` (and matching steps or inline task wrapper) to surface `IMAGE_URL`
alongside the already-present `IMAGE_DIGEST`, or Chains will only ever see a
digest with no URL and will be unable to build a complete subject for the
image. See "Implications for this repo" below for a concrete sketch.

---

## Q2. Enabling keyless (Fulcio/Rekor) signing

Tekton Chains on Red Hat OpenShift Pipelines is configured through the
`TektonConfig` custom resource (`operator.tekton.dev/v1alpha1`,
`spec.chain` block), which is a thin declarative wrapper the Operator
reconciles down into the underlying `chains-config` ConfigMap in the
`tekton-chains` namespace. Either surface can be edited; the Operator keeps
them in sync. ([Securing OpenShift Pipelines, "Using Tekton Chains..." chapter — versions 1.11 through 1.22](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.21/html/securing_openshift_pipelines/using-tekton-chains-for-openshift-pipelines-supply-chain-security); [Tekton `TektonConfig` operator docs, "Chain" section](https://tekton.dev/docs/operator/tektonconfig/))

### `generateSigningSecret` — NOT what you want for keyless signing

- `spec.chain.generateSigningSecret` (default `false`): when set to `true`,
  the Operator generates a **static ECDSA cosign key pair** (`cosign.key`,
  `cosign.pub`, `cosign.password`) and stores it in the `signing-secrets`
  Secret in the `tekton-pipelines` (or `openshift-pipelines`) namespace.
  This is the classic keyed-signing flow — a single long-lived key pair
  signs everything. ([Tekton `TektonConfig` docs — Chain section](https://tekton.dev/docs/operator/tektonconfig/); [search summary of Tekton operator/chains docs re: generateSigningSecret](https://github.com/tektoncd/operator/blob/main/docs/TektonChain.md))
- On OpenShift specifically, flipping `generateSigningSecret` from `true`
  back to `false` causes the Operator to **empty the `signing-secrets`
  Secret**, so any externally-needed public key must be saved outside the
  secret before toggling it off.
- **For RHTAS keyless signing, leave `generateSigningSecret: false`** (or
  omit it) — keyless signing uses short-lived certificates from Fulcio
  instead of a persisted key pair, so there's nothing to "generate" ahead of
  time.

### Fulcio keyless-signing fields

Both as `chains-config` ConfigMap keys and as `spec.chain` fields in
`TektonConfig`:

| Field | Default | Purpose |
|---|---|---|
| `signers.x509.fulcio.enabled` | `false` | Turn on requesting short-lived certs from Fulcio instead of (or in addition to) a static key. |
| `signers.x509.fulcio.address` | `https://fulcio.sigstore.dev` | Fulcio endpoint to request the certificate from. Point this at the in-cluster RHTAS Fulcio route for RHTAS. |
| `signers.x509.fulcio.issuer` | `https://oauth2.sigstore.dev/auth` | Expected OIDC issuer for the identity token used to request the cert. |
| `signers.x509.fulcio.provider` | unset (all providers attempted) | Which OIDC identity-token provider to use: `google`, `spiffe`, `github`, `filesystem`. On OpenShift/Kubernetes this is typically satisfied via the cluster's own service-account OIDC token (k8s/`spiffe`-style), not `google`/`github`. |
| `signers.x509.identity.token.file` | unset | Alternative to the provider flow: a file path containing a pre-fetched identity token, surfaced as a `TektonConfig.spec.chain` field per the Operator docs. |

Minimal example from the Tekton docs to flip on keyless signing against
public Sigstore:

```
kubectl patch configmap chains-config -n tekton-chains \
  -p='{"data":{"signers.x509.fulcio.enabled": "true"}}'
```

Chains then requests an identity token from the cluster, uses it to obtain
a short-lived Fulcio certificate for the artifact (OCI image, TaskRun, or
PipelineRun), and stores the resulting cert as a base64 annotation alongside
the signature/payload. ([Tekton Chains Sigstore docs](https://tekton.dev/docs/chains/sigstore/))

### Rekor / transparency log fields

| Field | Default | Purpose |
|---|---|---|
| `transparency.enabled` | `false` (also accepts `"manual"`) | Whether to automatically upload signatures/attestations to a Rekor transparency log. `manual` restricts uploads to TaskRuns/PipelineRuns carrying a specific opt-in annotation. |
| `transparency.url` | `https://rekor.sigstore.dev` | Rekor instance to upload to — point this at the in-cluster RHTAS Rekor route. |

([Tekton Chains config reference](https://tekton.dev/docs/chains/config/))

### RHTAS-specific trust root (Fulcio/Rekor/TUF) for in-cluster use

RHTAS deploys its own Fulcio, Rekor, and TUF (The Update Framework) trust
root services via the `securesign`/RHTAS Operator (custom resources `Fulcio`,
`Rekor`, `Tuf`, etc.), rather than using the public Sigstore instances. To
point Chains at the in-cluster RHTAS trust root instead of
`fulcio.sigstore.dev` / `rekor.sigstore.dev` / the public TUF mirror, pull
the routes from the RHTAS CRs and set the corresponding Chains fields:

```
export FULCIO_URL=$(oc get fulcio -n trusted-artifact-signer -o jsonpath='{.items[0].status.url}')
export REKOR_URL=$(oc get rekor -n trusted-artifact-signer -o jsonpath='{.items[0].status.url}')
export TUF_URL=$(oc get tuf -n trusted-artifact-signer -o jsonpath='{.items[0].status.url}')
```

then map these into Chains:

- `signers.x509.fulcio.address` → `$FULCIO_URL`
- `transparency.url` → `$REKOR_URL`
- `signers.x509.tuf.mirror.url` → `$TUF_URL` (Chains fetches `$TUF_URL/root.json`
  as the trusted root; default public value is
  `https://sigstore-tuf-root.storage.googleapis.com`).

RHTAS's TUF server distributes a single root-of-trust bundle covering
Fulcio's CA cert, the CT log key, Rekor's key, and the TSA (timestamp
authority) key — this is the piece that replaces trusting the public
Sigstore TUF root. ([RHTAS Deployment Guide](https://docs.redhat.com/en/documentation/red_hat_trusted_artifact_signer/1.3/html-single/deployment_guide/index); [RHTAS Administration Guide (PDF)](https://docs.redhat.com/en-us/documentation/red_hat_trusted_artifact_signer/1/pdf/administration_guide/Red_Hat_Trusted_Artifact_Signer-1-Administration_Guide-en-US.pdf); [securesign/secure-sign-operator](https://github.com/securesign/secure-sign-operator))

> **Version note:** Newer Red Hat OpenShift Pipelines releases (1.21/1.22)
> added a dedicated "x509 keyless signing with Fulcio" parameter table in
> the Securing OpenShift Pipelines guide — the field *names* above are
> stable across the `chains-config`/`TektonConfig` eras, but whether a given
> field is settable purely declaratively via `TektonConfig.spec.chain` vs.
> requiring a direct ConfigMap patch has evolved release over release; the
> "Securing OpenShift Pipelines" PDF for the exact installed Operator
> version should be the final source of truth.
> ([1.21 PDF](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.21/pdf/securing_openshift_pipelines/Red_Hat_OpenShift_Pipelines-1.21-Securing_OpenShift_Pipelines-en-US.pdf), [1.22 PDF](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.22/pdf/securing_openshift_pipelines/Red_Hat_OpenShift_Pipelines-1.22-Securing_OpenShift_Pipelines-en-US.pdf))

---

## Q3. Where do signatures and attestations get stored by default?

Tekton Chains has independent, pluggable storage backends per artifact
type, configured as comma-separated backend lists:

| Config key | Default | Meaning |
|---|---|---|
| `artifacts.taskrun.storage` | `tekton` | Where TaskRun signatures/attestations go. Default `tekton` means **stored as annotations directly on the TaskRun object in the cluster** (base64-encoded payload/signature/cert), not in a registry or Rekor. |
| `artifacts.pipelinerun.storage` | `tekton` | Same default behavior, but for PipelineRun-level signatures/attestations. |
| `artifacts.oci.storage` | `oci` | Where OCI image signatures go. Default `oci` means the cosign signature **is pushed to the same OCI registry as the image itself**, as a separate signature manifest/tag (the standard cosign `sha256-<digest>.sig` convention), discoverable without needing the TaskRun object. |
| `transparency.enabled` | `false` | Whether anything additionally gets uploaded to a Rekor transparency log. Off by default — Rekor is not populated unless this is turned on. |
| `transparency.url` | `https://rekor.sigstore.dev` | Which Rekor instance to upload to, if `transparency.enabled` is set. |

An empty string for any of the `storage` keys disables that backend
entirely (e.g. `artifacts.oci.storage: ""` turns off OCI-registry signature
storage). Multiple comma-separated values push to more than one backend at
once, e.g. `"oci,tekton"`. ([Tekton Chains configuration reference](https://tekton.dev/docs/chains/config/); [tektoncd/chains docs/config.md](https://github.com/tektoncd/chains/blob/main/docs/config.md))

So, concretely, **out of the box** (no config changes):

- **Cosign signature** of the built *image*: stored in the **OCI registry**
  next to the image (default `artifacts.oci.storage: oci`).
- **SBOM/provenance attestation** for the *TaskRun/PipelineRun*: stored only
  as an **annotation on the TaskRun/PipelineRun object in Kubernetes**
  (default `artifacts.taskrun.storage`/`artifacts.pipelinerun.storage:
  tekton`) — it is **not** pushed to the registry or Rekor by default.
- **Rekor**: not written to at all unless `transparency.enabled` is set.

The widely-used "signed provenance" tutorial pattern explicitly re-points
`artifacts.taskrun.storage` and `artifacts.oci.storage` to `oci` and turns on
`transparency.enabled: true` so that the in-toto attestation ends up in the
OCI registry (discoverable via `cosign tree`/`cosign verify-attestation`)
*and* is logged to Rekor for transparency, rather than being trapped as a
TaskRun annotation that disappears once the TaskRun is pruned. ([Tekton Chains Signed Provenance Tutorial](https://tekton.dev/docs/chains/signed-provenance-tutorial/))

---

## Implications for this repo

### `build-image` task needs an added `results` block (Q1)

Today:

```yaml
- name: build-image
  runAfter: [build-go]
  taskRef:
    resolver: cluster
    params:
      - name: kind
        value: task
      - name: name
        value: buildah
      - name: namespace
        value: openshift-pipelines
  params:
    - name: IMAGE
      value: $(params.image-url):$(params.git-revision)
  workspaces:
    - name: source
      workspace: shared-workspace
```

The stock `buildah` ClusterTask only emits `IMAGE_DIGEST` — Chains cannot
build a complete image subject without an `IMAGE_URL` result too. Two ways
to close this gap without forking the resolved Task:

1. **Add a `results` passthrough at the Pipeline level** that references
   the Task's own result plus the known `IMAGE` param, e.g. add to the
   pipeline's `tasks[].build-image` (if the Task itself can be customized —
   not possible for an opaque cluster-resolved ClusterTask) — not viable
   here since we cannot edit the resolved `buildah` Task definition itself.
2. **Wrap/replace with a local `taskSpec`** (same pattern already used for
   `build-go`/`update-deployment` in this file) that calls buildah directly,
   or adds a trailing step that writes `IMAGE_URL`, e.g.:

```yaml
- name: build-image
  runAfter: [build-go]
  taskRef:
    resolver: cluster
    params:
      - name: kind
        value: task
      - name: name
        value: buildah
      - name: namespace
        value: openshift-pipelines
  params:
    - name: IMAGE
      value: $(params.image-url):$(params.git-revision)
  workspaces:
    - name: source
      workspace: shared-workspace

# additional task to surface IMAGE_URL for Chains' type-hinting, since
# the stock buildah ClusterTask only emits IMAGE_DIGEST
- name: expose-image-url
  runAfter: [build-image]
  taskSpec:
    params:
      - name: image-url
        type: string
    results:
      - name: IMAGE_URL
        description: Full URL of the image built by build-image
    steps:
      - name: write-image-url
        image: registry.access.redhat.com/ubi9/ubi-minimal
        script: |
          echo -n "$(params.image-url)" | tee /tekton/results/IMAGE_URL
  params:
    - name: image-url
      value: $(params.image-url):$(params.git-revision)
```

This should be refined when actually implementing (e.g. deciding whether
Chains needs `IMAGE_URL`/`IMAGE_DIGEST` on the *same* TaskRun — Chains'
type-hinting looks per-TaskRun, so a cleaner fix may be forking `build-image`
into a local `taskSpec` that both builds the image and emits both results
from one TaskRun, mirroring the catalog `kaniko` Task pattern cited above).
That design decision is out of scope for this research note.

### TektonConfig / chains-config sketch for keyless RHTAS signing (Q2/Q3)

Sketch only — not to be applied as-is without confirming exact RHTAS routes
and the installed OpenShift Pipelines Operator version's declarative
`TektonConfig.spec.chain` surface:

```yaml
apiVersion: operator.tekton.dev/v1alpha1
kind: TektonConfig
metadata:
  name: config
spec:
  chain:
    disabled: false
    generateSigningSecret: false        # keyless: no static cosign keypair
    signers.x509.fulcio.enabled: true
    signers.x509.fulcio.address: https://<rhtas-fulcio-route>
    signers.x509.fulcio.issuer: https://<rhtas-oidc-issuer>
    signers.x509.tuf.mirror.url: https://<rhtas-tuf-route>
    transparency.enabled: true
    transparency.url: https://<rhtas-rekor-route>
    artifacts.oci.storage: oci          # cosign sig next to image in registry
    artifacts.taskrun.storage: oci,tekton  # also push attestation to OCI, not just TaskRun annotation
    artifacts.pipelinerun.storage: oci,tekton
```

Equivalent legacy `chains-config` ConfigMap patch (`tekton-chains`
namespace), for Operator versions where these aren't yet exposed
declaratively in `TektonConfig.spec.chain`:

```
kubectl patch configmap chains-config -n tekton-chains --type merge -p='
data:
  signers.x509.fulcio.enabled: "true"
  signers.x509.fulcio.address: "https://<rhtas-fulcio-route>"
  signers.x509.tuf.mirror.url: "https://<rhtas-tuf-route>"
  transparency.enabled: "true"
  transparency.url: "https://<rhtas-rekor-route>"
  artifacts.oci.storage: "oci"
  artifacts.taskrun.storage: "oci,tekton"
'
```

This is infrastructure/cluster-level config (Operator-managed), not
something that belongs in `skeleton/.tekton/push.yaml` itself — the
template's only required change for this ticket's scope is the `build-image`
`results` surfacing described above; Chains then signs/attests automatically
once it observes a TaskRun with recognized `IMAGE_URL`/`IMAGE_DIGEST`
results, with no further changes needed in the PipelineRun definition.

---

## References

- [buildah ClusterTask definition (openshift/tektoncd-pipeline-operator)](https://raw.githubusercontent.com/openshift/tektoncd-pipeline-operator/master/deploy/resources/addons/02-clustertasks/buildah/buildah-task.yaml)
- [Red Hat docs: Specifying remote pipelines/tasks using resolvers (1.15/1.19)](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.19/html/creating_cicd_pipelines/remote-pipelines-tasks-resolvers)
- [Securing OpenShift Pipelines 1.21 — Ch. 12, Using buildah-ns Tekton task](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.21/html/securing_openshift_pipelines/using-buildah-ns-tekton-task)
- [Securing OpenShift Pipelines — Using Tekton Chains for OpenShift Pipelines supply chain security (1.21 PDF)](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.21/pdf/securing_openshift_pipelines/Red_Hat_OpenShift_Pipelines-1.21-Securing_OpenShift_Pipelines-en-US.pdf)
- [Securing OpenShift Pipelines (1.22 PDF)](https://docs.redhat.com/en/documentation/red_hat_openshift_pipelines/1.22/pdf/securing_openshift_pipelines/Red_Hat_OpenShift_Pipelines-1.22-Securing_OpenShift_Pipelines-en-US.pdf)
- [Tekton Chains Configuration reference](https://tekton.dev/docs/chains/config/)
- [Tekton Chains Sigstore docs (keyless Fulcio signing)](https://tekton.dev/docs/chains/sigstore/)
- [Tekton Chains Signed Provenance Tutorial](https://tekton.dev/docs/chains/signed-provenance-tutorial/)
- [Tekton Chains SLSA Provenance docs (type-hinting)](https://tekton.dev/docs/chains/slsa-provenance/)
- [tektoncd/chains#276 — type-hint naming discussion](https://github.com/tektoncd/chains/issues/276)
- [tektoncd/catalog kaniko 0.6 Task (IMAGE_URL/IMAGE_DIGEST pattern)](https://github.com/tektoncd/catalog/tree/main/task/kaniko/0.6)
- [Tekton Operator — TektonConfig docs, Chain section](https://tekton.dev/docs/operator/tektonconfig/)
- [tektoncd/operator TektonChain.md](https://github.com/tektoncd/operator/blob/main/docs/TektonChain.md)
- [tektoncd/chains docs/config.md](https://github.com/tektoncd/chains/blob/main/docs/config.md)
- [Red Hat Trusted Artifact Signer 1.3 Deployment Guide](https://docs.redhat.com/en/documentation/red_hat_trusted_artifact_signer/1.3/html-single/deployment_guide/index)
- [Red Hat Trusted Artifact Signer 1 Administration Guide (PDF)](https://docs.redhat.com/en-us/documentation/red_hat_trusted_artifact_signer/1/pdf/administration_guide/Red_Hat_Trusted_Artifact_Signer-1-Administration_Guide-en-US.pdf)
- [securesign/secure-sign-operator (Fulcio/Rekor/TSA/TUF Kubernetes Operator)](https://github.com/securesign/secure-sign-operator)
