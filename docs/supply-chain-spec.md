# Software Supply Chain Spec

This spec defines how the RHADS software-supply-chain pillars — signing (RHTAS/Tekton Chains), SBOM + provenance attestation, a Conforma Policy Gate, and an RHACS Vulnerability Gate — plug into this repo's existing golden-path pipeline (`template.yaml`, `.tekton/push.yaml`, `skeleton/manifests`, `catalog-info.yaml`). See `GLOSSARY.md` for terminology (Pillar, Signature, Attestation, Provenance, SBOM, Gate, fail-closed/fail-open, BYO prerequisite) and `docs/adr/` for the standing decisions behind it.

All planning tickets on [the map](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/1) are resolved; this doc reflects the complete design. See "Prerequisites and narrative structure" at the end for how the pieces fit together end to end.

## Pipeline architecture (task ordering & wiring)

Resolved by: [Decide: pipeline task ordering and wiring for the new supply-chain stages (#6)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/6)

### DAG shape

```
clone-repo
  -> build-go
    -> build-image (forked local taskSpec; see below)
      -> generate-sbom (Syft)            -+
        -> cosign-attest-sbom             |-- parallel branches
      -> vulnerability-gate (rhacs-image-check) -+
        -> policy-gate (ec validate, runAfter: [cosign-attest-sbom, vulnerability-gate])
          -> update-deployment
```

`update-deployment` only ever runs after the Policy Gate — the single final checkpoint before the GitOps deployment update (fail-closed, per [ADR-0002](./adr/0002-fail-closed-gates-by-default.md)).

### `build-image` is forked into a local taskSpec

The stock cluster-resolved `buildah` ClusterTask only emits an `IMAGE_DIGEST` result, not `IMAGE_URL`. Tekton Chains' image type-hinting needs both on the *same* TaskRun to build a complete provenance subject, so `build-image` is forked into a local `taskSpec` (same pattern this pipeline already uses for `build-go`/`update-deployment`) that runs buildah directly and emits both results from one TaskRun. See [ADR-0003](./adr/0003-fork-build-image-into-local-taskspec.md).

### Tekton Chains is cluster-level config, not a DAG node

Tekton Chains signs/attests asynchronously in reaction to TaskRun completion — it's a controller, not a pipeline task. Required cluster-level config (Operator-managed `TektonConfig.spec.chain` or `chains-config` ConfigMap in the `tekton-chains` namespace, applied once per cluster, not per generated pipeline):

- `generateSigningSecret: false` (keyless signing — see [ADR-0001](./adr/0001-keyless-signing-via-rhtas.md))
- `signers.x509.fulcio.enabled: true`, pointed at the in-cluster RHTAS Fulcio route (not public Sigstore)
- `signers.x509.tuf.mirror.url` pointed at the in-cluster RHTAS TUF route
- `transparency.enabled: true`, `transparency.url` pointed at the in-cluster RHTAS Rekor route
- `artifacts.oci.storage: oci` (cosign image signature next to the image in the registry — this is already the default)
- `artifacts.taskrun.storage: oci,tekton` (**not the default** — the provenance attestation must also reach the OCI registry, not stay trapped as a TaskRun annotation, so the Policy Gate can fetch it)

Full field reference and RHTAS route lookup: [Tekton Chains wiring research](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/blob/research/tekton-chains-wiring/docs/research/tekton-chains-wiring.md).

**Note on divergence from Red Hat's own TSSC sample pipelines:** `docker-build-tssc` and `gitops-pull-request-tssc` (the real reference pipelines this spec was compared against — see [#12](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/12)) both verify against a static cosign key pair rather than keyless RHTAS signing. This spec keeps keyless-only, unchanged: [ADR-0001](./adr/0001-keyless-signing-via-rhtas.md)'s reasoning (no key rotation/distribution burden, more RHADS-aligned) holds regardless of what Red Hat's own sample does — that sample is a less-strict reference, not evidence of a better pattern.

### Policy Gate stays in the same PipelineRun, with a bounded retry

Because Chains' signing is async relative to the next task starting, the Policy Gate's `ec validate image --image <ref> --policy <policy-source>` invocation (a custom local taskSpec, not the packaged `verify-enterprise-contract` task — see [Conforma research](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/blob/research/conforma-wiring/docs/research/conforma-wiring.md)) retries with backoff for up to ~60s rather than requiring a second PipelineRun/Pipelines-as-Code trigger to sequence after Chains. See [ADR-0004](./adr/0004-policy-gate-same-pipelinerun-with-retry.md).

### Still to be decided (tracked in other tickets)

- SBOM generation mechanism & format — [#9](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/9)
- `catalog-info.yaml` supply-chain visibility — [#10](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/10)
- `template.yaml` per-pillar toggles & Secret-name parameters — [#11](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/11)

### Considered and rejected: a second, GitOps-repo-side Policy Gate

Red Hat's own `gitops-pull-request-tssc` reference pipeline runs a *second* Conforma check (`verify-gitops-conforma`) as a gate on pull requests to the separate GitOps repo — i.e. a two-repo promotion-gate pattern, where the app-repo build pipeline's gate is backed up by an independent gate on the repo ArgoCD actually syncs from. This spec deliberately keeps the single in-pipeline Policy Gate above and does not add a GitOps-repo pipeline: this template scaffolds and owns the *app* repo only, and defining a pipeline (plus its Pipelines-as-Code wiring and branch protection) for a GitOps repo this template never creates is new scope no research ticket has investigated. See [#12](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/12) for the full comparison.

## Conforma policy bundle (content & hosting)

Resolved by: [Decide: Conforma policy bundle content and hosting (#7)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/7)

### Point at upstream Conforma policy, trimmed — don't vendor rego rules

The Policy Gate reads a thin, repo-local `EnterpriseContractPolicy`-shaped config (e.g. `policy/enterprise-contract-policy.yaml`) whose `sources[]` point at `conforma/policy`/`conforma/config` pinned to a specific commit, rather than a forked copy of the rego rules themselves. See [ADR-0005](./adr/0005-conforma-policy-points-upstream-trimmed.md). Illustrative shape:

```yaml
apiVersion: appstudio.redhat.com/v1alpha1
kind: EnterpriseContractPolicy
metadata:
  name: devspaces-golden-path-policy
spec:
  sources:
    - name: policies
      policy:
        - git::github.com/conforma/policy.git//policy/lib?ref=<pinned-commit>
        - git::github.com/conforma/policy.git//policy/release?ref=<pinned-commit>
      data:
        - git::github.com/conforma/policy.git//data?ref=<pinned-commit>
      config:
        exclude:
          - cve          # RHACS's rhacs-image-check is the Vulnerability Gate; EC's cve.* rules
                          # only read CVE results already embedded in a provenance attestation,
                          # which this pipeline never populates — including it is a guaranteed fail.
          - trusted_task  # validates against Konflux's Trusted Task registry; not applicable
                          # to a plain OpenShift Pipelines build.
```

Rule families kept: `attestation_type.*` (the actual point of this gate — signature + provenance presence) and `slsa_source_version_controlled.*` (git material provenance, satisfied automatically since `build-go`/`build-image` clone from git).

> **Addendum (from [#9](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/9)'s SBOM research, not known when this ticket closed)**: also keep the `sbom_spdx` rule family, with its `signing_identities.sbom` entry configured to the same RHTAS keyless identity used for the SPDX SBOM attestation (see "SBOM generation" below). This is the concrete mechanism for the "SBOM attestation present" check this ticket's original framing wanted but couldn't yet specify.

### Invocation uses keyless verification pointed at RHTAS

```
ec validate image \
  --image $(params.image-url):$(params.git-revision) \
  --policy policy/enterprise-contract-policy.yaml \
  --certificate-identity '<cluster-specific — pipeline's keyless signing identity>' \
  --certificate-oidc-issuer '<cluster-specific — cluster OIDC issuer>' \
  --rekor-url '<in-cluster RHTAS Rekor route>' \
  --tuf-mirror '<in-cluster RHTAS TUF route>' \
  --strict=true \
  --output text
```

`--public-key` is not used — keyless verification (`--certificate-identity`/`--certificate-oidc-issuer`) matches RHTAS keyless signing ([ADR-0001](./adr/0001-keyless-signing-via-rhtas.md)), avoiding a second, key-based trust story just for policy verification. All four of `--certificate-identity`, `--certificate-oidc-issuer`, `--rekor-url`, and `--tuf-mirror` are cluster-specific values the reader supplies (same BYO-prerequisite model as RHTAS/RHACS elsewhere in this spec) — how they're threaded into the generated pipeline is decided by the `template.yaml` toggle/Secret-reference ticket (#11).

### Output surfacing deferred to the visibility ticket

The only structured Tekton result available is a short pass/fail `TEST_OUTPUT`-equivalent; the full violations/successes report exists only in step logs, with no separate structured result. This ticket leaves "is that enough, or do we also write `--output json` to a workspace file for `catalog-info.yaml` to link" to [#10](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/10), once that ticket knows what's worth surfacing.

## RHACS Vulnerability Gate (task selection & thresholds)

Resolved by: [Decide: RHACS task selection and enforcement thresholds (#8)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/8)

### Two RHACS tasks, two different jobs

The Vulnerability Gate branch runs **`rhacs-image-scan`** first (full CVE/CVSS report, no pass/fail signal — captured as a logged evidence artifact, and a candidate input for `catalog-info.yaml` visibility later), then **`rhacs-image-check`** as the actual gate (runs `roxctl image check`; fails the TaskRun — and therefore, via the DAG from the task-ordering ticket, blocks `update-deployment` — on an enforced build-time policy violation).

`rhacs-deployment-check` is **not used**: it checks a Kubernetes deployment manifest rather than image content, and running it against `manifests/deployment.yaml` at build time wouldn't reflect the actual post-GitOps-sync deployed state anyway — it isn't a meaningful build-time gate for this pipeline. (A manifest/config-hardening check could be a legitimate *post-deploy* concern someday, but that's a different effort, not this spec's.)

### Severity thresholds and registry integration are reader-side prerequisites, not pipeline config

`rhacs-image-check` has no severity-threshold parameter — enforcement policy lives in RHACS Central's own build-time policy configuration. Likewise, RHACS Central needs a registry integration configured per registry (docker.io/quay.io/ghcr.io are all existing `template.yaml` options) before it can scan an image at all, independent of which the reader picks. Both are documented BYO-prerequisite checklist items (alongside RHTAS/RHACS installation itself), not `template.yaml` parameters — see [ADR-0006](./adr/0006-rhacs-thresholds-are-central-prerequisite-not-param.md).

### Fail-open mechanics deferred

How the Vulnerability Gate's fail-open mode (the documented onboarding exception from [ADR-0002](./adr/0002-fail-closed-gates-by-default.md)) is actually implemented — e.g. a `template.yaml` parameter that conditionally swallows `rhacs-image-check`'s non-zero exit — is left to the `template.yaml` toggle ticket ([#11](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/11)).

## SBOM generation (mechanism & format)

Resolved by: [Decide: SBOM generation mechanism and format (#9)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/9)

### Standalone `generate-sbom` taskSpec, not a vendored catalog Task

`generate-sbom` runs `runAfter: [build-image]` as a small inline `taskSpec` invoking the official `anchore/syft` image directly against the image built by the forked `build-image` task (by `IMAGE_URL`/`IMAGE_DIGEST` results, per [#6](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/6)) — not a vendored `tektoncd/catalog` Task resource (the Tekton Hub version is deprecated) and not forked further into `build-image` itself. This matches the inline-`taskSpec` house style this pipeline already uses for `build-go`/`update-deployment`/`build-image`.

```
syft $(params.image-url)@$(tasks.build-image.results.IMAGE_DIGEST) \
  -o spdx-json=sbom.spdx.json \
  -o cyclonedx-json=sbom.cdx.json
```

Both formats are generated in one invocation (near-zero extra cost, no reason to foreclose either), persisted to the shared workspace.

### Only the SPDX SBOM is attested

A `cosign-attest-sbom` step (same task or a follow-on, `runAfter: [generate-sbom]`) runs:

```
cosign attest --predicate sbom.spdx.json --type spdxjson $(params.image-url)@$(tasks.build-image.results.IMAGE_DIGEST)
```

using the pipeline's keyless RHTAS identity — the same Fulcio/Rekor/TUF config Tekton Chains uses (per [docs/supply-chain-spec.md#tekton-chains-is-cluster-level-config-not-a-dag-node](#tekton-chains-is-cluster-level-config-not-a-dag-node)), not `cosign attach sbom` (deprecated by Sigstore). This is the attestation the Policy Gate's `sbom_spdx` rule family checks for (see the Conforma addendum above). The CycloneDX file remains a workspace/log artifact, generated but not independently attested — see [ADR-0007](./adr/0007-attest-only-spdx-sbom.md).

## `catalog-info.yaml` supply-chain visibility

Resolved by: [Decide: catalog-info.yaml supply-chain visibility annotations/links (#10)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/10)

### Coarse launch-point links, not live per-run status

`catalog-info.yaml`/`template.yaml` are static, scaffold-time artifacts — none of them can deep-link into a specific build's signature, SBOM, or gate result, since the image digest doesn't exist until the pipeline runs, and live per-run status would require a new Backstage plugin (out of scope for this effort). See [ADR-0008](./adr/0008-catalog-visibility-is-launch-points-not-live-status.md).

No new `catalog-info.yaml` annotations are added — the per-pillar `template.yaml` toggles (see "`template.yaml` toggles" below) are already the single source of truth for what's enabled, and an annotation nothing reads would be inert clutter.

### Two new gated output links, plus one documentation link

Added to `template.yaml`'s `output.links`, alongside the existing `Repository`/`Open in catalog`/`ArgoCD Application`/`Tekton Pipelines`/`OpenShift Dev Spaces` links:

- **`RHACS Central`** — links to the reader-supplied `rox_central_endpoint` (a landing page the reader can search by image name/digest themselves), shown only when the Vulnerability Gate's toggle is enabled.
- **`RHTAS Transparency Log`** — links to the reader-supplied `rhtas_rekor_url` (see "`template.yaml` toggles & parameters" below — there is no standalone signing toggle, so this link is shown whenever `enable_policy_gate` is true, since that's the pillar that actually consumes the Rekor route). Same "go look here, scoped to your instance" pattern as the existing `ArgoCD Application`/`Tekton Pipelines` links — not a promise of a deep link to one specific run.
- **`Software Supply Chain`** — a static link to this repo's `docs/supply-chain-spec.md`, mirroring the existing `Documentation` link's pattern (which points at the developers.redhat.com articles, not this spec).

### Gate pass/fail relies on the existing Tekton Pipelines link

`policy-gate`, `vulnerability-gate`, `generate-sbom`, and `cosign-attest-sbom` TaskRun status/logs are all visible via the already-existing `Tekton Pipelines` output link — no new link is added just to expose pass/fail, since it's already one click from where a reader already lands.

### Signature/SBOM verification stays a CLI operation, documented not linked

There is no feasible static link to a specific build's signature or SBOM attestation (both are digest-scoped, and the digest doesn't exist at scaffold time). Verifying either stays a `cosign verify`/`cosign verify-attestation` invocation, to be documented in the repo's README/prerequisites rather than surfaced as a catalog link.

## `template.yaml` toggles & parameters

Resolved by: [Decide: template.yaml per-pillar toggle and Secret-name parameter design (#11)](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/11)

### No toggle for signing

Signing/provenance stays unconditional: the forked `build-image` taskSpec's `IMAGE_URL`/`IMAGE_DIGEST` results are always present. Whether Tekton Chains actually signs/attests is entirely a cluster-level decision this pipeline can't control, so a toggle over it would be misleading — see [ADR-0009](./adr/0009-pillar-toggles-are-scaffold-time-with-separate-enforcement.md).

### Presence toggles are scaffold-time, not runtime

`enable_sbom`, `enable_policy_gate`, and `enable_vuln_scan` (all boolean, default `true`) control whether `template.yaml`'s `fetch:template` step includes the corresponding task blocks in the generated `.tekton/push.yaml` **at scaffold time** — a disabled pillar produces a pipeline that doesn't mention the gate at all, not one that runs and no-ops.

### Enforcement is a separate enum per gate

`policy_gate_enforcement` and `vuln_scan_enforcement` (each `fail-closed` (default, per [ADR-0002](./adr/0002-fail-closed-gates-by-default.md)) or `fail-open`) are independent of the presence toggles above. SBOM generation has no enforcement knob of its own — an SBOM-presence failure is caught by the Policy Gate's `sbom_spdx` rule, already covered by `policy_gate_enforcement`.

### New parameter section: "Configure Software Supply Chain Security"

Mirrors the existing "Configure ArgoCD" section's pattern of booleans living beside the config they govern:

```yaml
- title: Configure Software Supply Chain Security
  properties:
    enable_sbom:
      title: Generate and Attest SBOM
      type: boolean
      default: true
    enable_policy_gate:
      title: Enable Conforma Policy Gate
      type: boolean
      default: true
    policy_gate_enforcement:
      title: Policy Gate Enforcement
      type: string
      enum: [fail-closed, fail-open]
      default: fail-closed
    rhtas_rekor_url:
      title: RHTAS Rekor URL
      type: string
      description: In-cluster RHTAS Rekor route (BYO prerequisite)
    rhtas_tuf_mirror_url:
      title: RHTAS TUF Mirror URL
      type: string
      description: In-cluster RHTAS TUF route (BYO prerequisite)
    cosign_certificate_oidc_issuer:
      title: Cosign Certificate OIDC Issuer
      type: string
      description: Cluster OIDC issuer used for keyless signing identity
    cosign_certificate_identity:
      title: Cosign Certificate Identity
      type: string
      description: Expected keyless signing identity pattern
    enable_vuln_scan:
      title: Enable RHACS Vulnerability Gate
      type: boolean
      default: true
    vuln_scan_enforcement:
      title: Vulnerability Gate Enforcement
      type: string
      enum: [fail-closed, fail-open]
      default: fail-closed
    rox_central_endpoint:
      title: RHACS Central Endpoint
      type: string
      description: Reader's existing RHACS Central instance (BYO prerequisite)
    rox_api_token_secret_name:
      title: RHACS API Token Secret Name
      type: string
      default: rox-api-token
      description: Name of a pre-existing Secret in the target namespace (never collected as raw input)
```

`rox_central_endpoint`/`rox_api_token_secret_name` are only meaningful when `enable_vuln_scan` is true; `rhtas_rekor_url`/`rhtas_tuf_mirror_url`/`cosign_certificate_oidc_issuer`/`cosign_certificate_identity` only when `enable_policy_gate` is true. None of the Policy Gate's four values are Secret references — they're routes/identity strings, not credentials, same treatment as existing params like `cluster_id`/`argocd_namespace`.

## Prerequisites and narrative structure

With every pillar decided, the dependency order is:

1. **Baseline (today, zero new infra)**: the existing golden-path pipeline, unchanged — a reader can disable `enable_policy_gate` and `enable_vuln_scan` entirely and get exactly what the two prior articles already built.
2. **RHTAS + Tekton Chains (foundational BYO prerequisite, cluster-level, no toggle)**: install the RHTAS operator, configure Tekton Chains for keyless signing pointed at RHTAS's Fulcio/Rekor/TUF routes, with `artifacts.taskrun.storage: oci,tekton` so attestations reach the registry (ADR-0001, ADR-0003, ADR-0004). Nothing in the generated pipeline needs to change for this — it's a one-time, per-cluster setup a reader does before scaffolding.
3. **SBOM (`enable_sbom`, needs nothing beyond step 2)**: once Chains is configured, `generate-sbom` + `cosign-attest-sbom` need no additional BYO instance — just the pipeline's own keyless identity, already established in step 2.
4. **Policy Gate (`enable_policy_gate`, needs step 2 + its own params)**: validates what Chains (provenance) and SBOM generation (step 3, if also enabled) produced, against a policy pinned to upstream `conforma/policy`/`conforma/config` (ADR-0005). Requires the reader to supply the four Policy Gate parameters above.
5. **RHACS Vulnerability Gate (`enable_vuln_scan`, fully independent BYO instance)**: the only pillar that doesn't depend on RHTAS/Chains at all — it's an independent re-scan of the built image via a reader-supplied RHACS Central instance with its own registry integration and build-time severity policy configured (ADR-0006).

This ordering — foundational signing infra first, then increasingly optional/independent additions — is the natural shape for a follow-up article: readers without any of this infra still get the existing golden path (step 1); each subsequent step is an incremental, separately-toggleable addition with its own BYO-prerequisite checklist, rather than an all-or-nothing adoption.
