# Software Supply Chain Spec

This spec defines how the RHADS software-supply-chain pillars — signing (RHTAS/Tekton Chains), SBOM + provenance attestation, a Conforma Policy Gate, and an RHACS Vulnerability Gate — plug into this repo's existing golden-path pipeline (`template.yaml`, `.tekton/push.yaml`, `skeleton/manifests`, `catalog-info.yaml`). See `GLOSSARY.md` for terminology (Pillar, Signature, Attestation, Provenance, SBOM, Gate, fail-closed/fail-open, BYO prerequisite) and `docs/adr/` for the standing decisions behind it.

Sections are added here as each planning ticket on [the map](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/1) resolves; this doc is not yet complete.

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

### Policy Gate stays in the same PipelineRun, with a bounded retry

Because Chains' signing is async relative to the next task starting, the Policy Gate's `ec validate image --image <ref> --policy <policy-source>` invocation (a custom local taskSpec, not the packaged `verify-enterprise-contract` task — see [Conforma research](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/blob/research/conforma-wiring/docs/research/conforma-wiring.md)) retries with backoff for up to ~60s rather than requiring a second PipelineRun/Pipelines-as-Code trigger to sequence after Chains. See [ADR-0004](./adr/0004-policy-gate-same-pipelinerun-with-retry.md).

### Still to be decided (tracked in other tickets)

- Conforma policy bundle content & hosting — [#7](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/7)
- RHACS task selection & thresholds — [#8](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/8)
- SBOM generation mechanism & format — [#9](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/9)
- `catalog-info.yaml` supply-chain visibility — [#10](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/10)
- `template.yaml` per-pillar toggles & Secret-name parameters — [#11](https://github.com/rishabhsvats/devspaces-pipeline-examples-rhdh/issues/11)
