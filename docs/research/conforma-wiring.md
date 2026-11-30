# Conforma (Enterprise Contract) Policy Gate — Wiring Research

Scope: how to add a fail-closed Conforma/Enterprise Contract (EC) policy gate to this
repo's plain Tekton pipeline (`skeleton/.tekton/push.yaml`), which currently builds a Go
binary with `go build`, builds an image with the cluster `buildah` task, and pushes a
deployment-manifest update — **with no cosign signing and no Tekton Chains step today**.

All claims below are sourced from primary docs/source: conforma.dev, the
`konflux-ci/build-definitions` repo, and `docs.redhat.com`. Each claim is cited inline.

---

## (a) Minimal invocation

There are two different answers depending on whether you use the **Tekton task** shipped
by Konflux/Conforma, or the **`ec` CLI** directly.

### Tekton task: `verify-enterprise-contract` (task version 0.1)

Per the task reference page (generated from the task YAML in
`konflux-ci/build-definitions/task/verify-enterprise-contract/`):
<https://conforma.dev/docs/cli/verify-enterprise-contract.html>

Key params (name — default — purpose):

| Param | Default | Purpose |
|---|---|---|
| `IMAGES` | *(required)* | "Spec section of an ApplicationSnapshot resource" — a JSON/YAML blob with a `components[]` list, each with a `containerImage` |
| `POLICY_CONFIGURATION` | `enterprise-contract-service/default` | Name of an `EnterpriseContractPolicy` CR (`namespace/name` or bare `name`), or a git URL to a policy config file |
| `PUBLIC_KEY` | — | cosign key reference (supports `k8s://ns/secret` syntax) for signature/attestation verification; ignored if certificate-identity (keyless) params are set |
| `SSL_CERT_DIR` | — | colon-separated paths to extra CA certs |
| `STRICT` | `true` | fail the TaskRun if policy evaluation fails |
| `IGNORE_REKOR` | `false` | skip Rekor transparency-log lookups |
| `REKOR_HOST`, `TUF_MIRROR`, `CERTIFICATE_IDENTITY[_REGEXP]`, `CERTIFICATE_OIDC_ISSUER[_REGEXP]` | — | keyless/Sigstore config |
| `EFFECTIVE_TIME` | `now` | policy evaluation time |
| `WORKERS` | `2` | parallelism |

Result: only **`TEST_OUTPUT`** is declared — "Short summary of the policy evaluation for
each image." (Same page.) The wrapping pipeline
`konflux-ci/build-definitions/pipelines/enterprise-contract.yaml` likewise surfaces only
`TEST_OUTPUT` at the pipeline level
(`$(tasks.verify.results.TEST_OUTPUT)`), confirmed by fetching
<https://raw.githubusercontent.com/konflux-ci/build-definitions/main/pipelines/enterprise-contract.yaml>.

**There is no bare `IMAGE` param on the Tekton task** — only `IMAGES`, and its
description explicitly expects an **ApplicationSnapshot spec** structure
(`{"components":[{"name": "...", "containerImage": "..."}]}`), i.e. Konflux's
Snapshot/ApplicationSnapshot convention. For a single image you still wrap it as a
one-component Snapshot JSON — there is no simpler "just give me a digest" param on the
Tekton task side. This matches the pipeline-level param name too: the pipeline's
`SNAPSHOT` param is piped straight into the task's `IMAGES` param
(`IMAGES value: $(params.SNAPSHOT)` — build-definitions `pipelines/enterprise-contract.yaml`).

### CLI: `ec validate image`

This is a materially simpler story. Per
<https://conforma.dev/docs/cli/ec_validate_image.html>:

- `-i, --image` — "OCI image reference" — a **single bare image ref flag exists** and
  works standalone:
  ```
  ec validate image --image registry/name:tag
  ```
- `--images` is the ApplicationSnapshot-shaped alternative (file path or inline JSON) for
  multiple images; `--snapshot` is a related flag for a literal Kubernetes
  Snapshot object. These are optional alternatives, not requirements — `--image` does not
  require Snapshot/ApplicationSnapshot JSON at all.
- Minimal "does this image even have a valid signature matching this key" invocation:
  ```
  ec validate image --image registry/name:tag --public-key cosign.pub
  ```
- Minimal invocation with a policy bundle and non-fatal behavior while testing:
  ```
  ec validate image --image registry/name:tag --policy my-policy.yaml --strict=false
  ```
- Keyless variant (no static public key, Sigstore Fulcio/Rekor-based):
  ```
  ec validate image --image registry/name:tag \
    --certificate-identity 'https://github.com/org/repo/.github/workflows/push.yaml@refs/heads/main' \
    --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
  ```

**Conclusion for (a):** Outside Konflux's own pipeline/Snapshot conventions, a bare
`--image`/single-image-ref invocation of the `ec` CLI is fully sufficient; no
SOURCE_ARTIFACT or ApplicationSnapshot JSON is required by the CLI. The packaged
**Tekton task**, however, is written against the Konflux Snapshot convention and only
exposes `IMAGES` (ApplicationSnapshot-shaped), so wiring the *task* (vs. calling `ec`
directly in a plain step) means synthesizing a one-component Snapshot JSON string as that
param's value.

Sources:
- <https://conforma.dev/docs/cli/verify-enterprise-contract.html>
- <https://raw.githubusercontent.com/konflux-ci/build-definitions/main/pipelines/enterprise-contract.yaml>
- <https://conforma.dev/docs/cli/ec_validate_image.html>

---

## (b) Policy hosting

`EnterpriseContractPolicy.spec.sources[]` fields, per the CRD reference
(<https://conforma.dev/docs/ecc/reference.html>):

| Field | Type | Meaning |
|---|---|---|
| `policy` | `[]string` | "List of go-getter style policy source urls" |
| `data` | `[]string` | "List of go-getter style policy data source urls" |
| `config` | object | include/exclude rule filtering |

"go-getter style" URLs is the key phrase — this is the `hashicorp/go-getter` URL syntax
used throughout the Conforma/Konflux tooling, and it supports both git and local/HTTP/OCI
style refs. The **actual working examples** (not generic reference docs) come from
Conforma's own blog post with a worked YAML config
(<https://conforma.dev/posts/introducing-the-enterprise-contract/>):

```yaml
policy:
  sources:
  - name: policies
    policy:
    - git::github.com/conforma/policy.git//policy/lib?ref=bca7d72
    - git::github.com/conforma/policy.git//policy/release?ref=bca7d72
    data:
    - git::github.com/conforma/policy.git//data?ref=bca7d72
```

So:

**(i) git:// / github.com source (plain repo + subdirectory of rego files).**
Confirmed real and the pattern Conforma uses for its own default/release policies —
`git::github.com/<org>/<repo>.git//<subdir>?ref=<tag-or-commit>`. The `ec validate image
--policy` flag also directly accepts this form per the CLI reference:
`github.com/user/repo//default?ref=main` (<https://conforma.dev/docs/cli/ec_validate_image.html>).
This is the lowest-friction option: no registry, no push step, no new secrets — fork
or subdirectory a git repo and point at it with a ref pin.

**(ii) OCI artifact in a registry (e.g. quay.io), pushed via `ec`/cosign/oras.**
Supported (the `POLICY_BUNDLE_DIGEST` Tekton task param exists specifically to "pin the
release policy bundle to a specific OCI digest," confirming OCI-hosted policy bundles are
a first-class concept — see the `verify-enterprise-contract` task reference page above).
This requires owning/maintaining a registry repo, a build step to package rego into an
OCI artifact, and a digest-pinning workflow. Heavier than (i) for a small reference repo.

**(iii) Conforma's own published default/example policies.**
The project rebranded from "Enterprise Contract" to "Conforma"; the policy rego source
moved from `enterprise-contract/ec-policies` to the **`conforma/policy`** GitHub org/repo:
<https://github.com/conforma/policy> ("OPA/Rego policies for use with Conforma"). A
companion repo, **`conforma/config`** (<https://github.com/conforma/config>), hosts
*preset policy configuration files* (i.e., ready-made `EnterpriseContractPolicy` specs
bundling rule collections), referenced with URLs like `github.com/conforma/config//default`
or `github.com/conforma/config//slsa3` per the Konflux docs
(<https://konflux-ci.dev/konflux-ci/docs/guides/conforma-policy-configuration/> — policy
field "accepts a bare policy name ... or a git URL pointing to a policy configuration
file, e.g. `github.com/conforma/config//slsa3`"). Some in-flight docs/configs still
reference the old `enterprise-contract/ec-policies` path during the migration, but
`conforma/policy` + `conforma/config` are the current canonical homes.

**Most reasonable for a small public reference repo:** **(i) git source**, specifically
pointing straight at `conforma/config` (or `conforma/policy`) for a known rule collection
(e.g. `minimal` or `redhat`), optionally forked/vendored into this repo's own `policy/`
directory if the project wants to hand-pick/trim rules without depending on an external
repo's availability. No registry account, no OCI push pipeline, and it's literally the
pattern Conforma's own docs and Konflux's default `POLICY_CONFIGURATION` use.

Sources:
- <https://conforma.dev/docs/ecc/reference.html>
- <https://conforma.dev/posts/introducing-the-enterprise-contract/>
- <https://conforma.dev/docs/cli/ec_validate_image.html>
- <https://conforma.dev/docs/cli/verify-enterprise-contract.html> (POLICY_BUNDLE_DIGEST)
- <https://github.com/conforma/policy>
- <https://github.com/conforma/config>
- <https://konflux-ci.dev/konflux-ci/docs/guides/conforma-policy-configuration/>

---

## (c) Output format

### Report structure

Confirmed from two real worked examples in Conforma's own blog
(<https://conforma.dev/posts/introducing-the-enterprise-contract/>), YAML output of
`ec validate image --output yaml`:

```yaml
components:
- containerImage: quay.io/example/demo@sha256:...
  name: Unnamed
  signatures: [...]
  success: true
  successes:
  - metadata:
      code: slsa_source_version_controlled.material_non_git_uri
      collections: [minimal, slsa2, slsa3]
      description: "..."
      title: Material from a git repository
    msg: Pass
  violations: []
  warnings: []
ec-version: v0.1.1294-84267e8
key: |
  -----BEGIN PUBLIC KEY-----...
policy:
  sources:
  - name: policies
    policy: [git::github.com/conforma/policy.git//policy/release?ref=...]
    data: [git::github.com/conforma/policy.git//data?ref=...]
success: true
```

- Top-level `success: bool` is the overall pass/fail across all components.
- `components[]` — one entry per validated image, each with its own `success`,
  `violations[]`, `warnings[]`, and (only when `--show-successes`/`--info` requested)
  `successes[]`.
- Each violation/success/warning entry has a `metadata` block (`code`, `title`,
  `description`, `collections[]`, and `solution` on violations) plus a `msg` string. The
  Hitchhiker's Guide shows the violation shape directly:
  (<https://conforma.dev/docs/user-guide/hitchhikers-guide.html>):
  ```yaml
  violations:
    - metadata:
        code: zero_to_hero.builder_id
        description: ...
        solution: ...
        title: Builder ID
      msg: The builder ID "..." is not expected, "..."
  ```
- **Rule code format**: `<package>.<rule_short_name>`, e.g.
  `attestation_type.known_attestation_type`, `cve.cve_blockers`,
  `slsa_source_version_controlled.material_non_git_uri`,
  `trusted_task.pinned`. This is derived from the Rego package name + the rule's
  `custom.short_name` metadata annotation, confirmed via the release-policy rule listing
  at <https://conforma.dev/docs/policy/release_policy.html> and the custom-data guide at
  <https://conforma.dev/docs/user-guide/custom-data.html>.

### Tekton result names

The packaged `verify-enterprise-contract` Tekton task declares exactly **one** result,
**`TEST_OUTPUT`** — "Short summary of the policy evaluation for each image"
(<https://conforma.dev/docs/cli/verify-enterprise-contract.html>), and the full raw
report is only available as **pod/step logs** (`step-report` container), not as a
separate Tekton result — confirmed by Conforma's own guide for pulling a report back out
of a completed Konflux TaskRun:
> `kubectl logs -c step-report $POD_NAME | tee ec-report.yaml`
(<https://conforma.dev/docs/user-guide/reproducing-a-konflux-conforma-report.html>).
There is **no `REPORT` or `REPORT-JSON` Tekton result** in the current task/pipeline
definitions searched — only `TEST_OUTPUT` (a Konflux-style short pass/fail summary
result, consumed by `IntegrationTestScenario`/`ReleasePlanAdmission` resources) is
declared.

### `--output` formats

Per <https://conforma.dev/docs/cli/ec_validate_image.html>:
`json`, `yaml`, `text`, `appstudio`, `summary`, `summary-markdown`, `junit`,
`attestation`, `policy-input` (dumps the raw rego `input` object — useful for local rule
development/debugging), and `vsa` (marked deprecated). Multiple `--output` flags may be
given at once, each optionally suffixed with query-string options, e.g.
`--output text=output.txt?show-successes=false`.

Sources:
- <https://conforma.dev/posts/introducing-the-enterprise-contract/>
- <https://conforma.dev/docs/user-guide/hitchhikers-guide.html>
- <https://conforma.dev/docs/policy/release_policy.html>
- <https://conforma.dev/docs/cli/ec_validate_image.html>
- <https://conforma.dev/docs/cli/verify-enterprise-contract.html>
- <https://conforma.dev/docs/user-guide/reproducing-a-konflux-conforma-report.html>

---

## (d) Tekton Chains dependency

**Yes — in the normal/intended usage, EC's meaningful checks depend on a pre-existing
signed attestation**, fetched via cosign/Rekor at validation time, not produced by EC
itself.

- EC's own "Hitchhiker's Guide" walks through the dependency explicitly: before
  `ec validate image` can do anything useful, the image must be (1) **signed**
  (`cosign sign --key cosign.key $REPOSITORY:latest`), and (2) **attested** with an
  SLSA Provenance predicate (`cosign attest --predicate predicate.json --type
  slsaprovenance --key cosign.key`), both of which push to a **Rekor** transparency log
  by default (<https://conforma.dev/docs/user-guide/hitchhikers-guide.html>). In Konflux
  pipelines this signing/attesting step is normally performed by **Tekton Chains**, not
  EC — confirmed by the `verify-enterprise-contract` pipeline wiring, which hardcodes
  `IGNORE_REKOR: true` specifically because "Chains doesn't create Rekor entries by
  default" in that deployment
  (<https://raw.githubusercontent.com/konflux-ci/build-definitions/main/pipelines/enterprise-contract.yaml>),
  and the `collect-keyless-params` task that feeds `CERTIFICATE_IDENTITY` /
  `CERTIFICATE_OIDC_ISSUER` params directly from **Tekton Chains'** own identity/issuer
  config (`tasks.collect-keyless-params.results.tektonChainsIdentity`, same file).
- The default example report shows the attestation metadata EC reads off the image:
  `predicateType: https://slsa.dev/provenance/v0.2`, `type:
  https://in-toto.io/Statement/v0.1`, plus `predicateBuildType` (e.g.
  `tekton.dev/v1beta1/PipelineRun`) — <https://conforma.dev/posts/introducing-the-enterprise-contract/>.
- The rule family that gates on this is `attestation_type.known_attestation_type` (and a
  stricter `known_attestation_types_provided_v2` successor rolling out per
  <https://github.com/conforma/policy/pull/1977>), which validates that the attestation's
  declared type/predicate matches an allow-listed set of known attestation types — this
  is the mechanism that fails closed if no attestation (or an attestation of an unknown
  type) is present.
- `builder.id` checking: Red Hat's docs show a concrete Rego rule comparing
  `attestation.statement.predicateType == "https://slsa.dev/provenance/v0.2"` and
  `attestation.statement.predicate.builder.id` against an expected/trusted builder
  identity (Red Hat Advanced Developer Suite 1.6 "Managing compliance with Enterprise
  Contract" docs, found via search — see
  <https://docs.redhat.com/en/documentation/red_hat_advanced_developer_suite_-_software_supply_chain/1.6/html-single/managing_compliance_with_enterprise_contract/index>).
  Other fields EC's default/release rule collections inspect inside the provenance
  predicate include `materials[]` (each needing a git `uri` + `digest.sha1` —
  `slsa_source_version_controlled.*` rules shown in the worked example above) and
  `invocation`/task-results data (used by `trusted_task.*` and `cve.*` rules).
- **CVE checks also require an attestation, not a live scan at validate-time.** The
  `cve` policy package reads CVE scan results (Clair/TPA/roxctl) that were embedded into
  the build's SLSA Provenance attestation by the pipeline; `ec validate` does not itself
  invoke a scanner — <https://conforma.dev/docs/policy/packages/release_cve.html>, and
  general release-policy docs <https://conforma.dev/docs/policy/release_policy.html>.
  So "run EC purely as a CVE/vuln check" still implicitly needs provenance to exist —
  it's not an exception to the attestation dependency.

**Can EC run purely as an image-level check with zero attestation, if the policy bundle
excludes attestation-based rules?**
Partially. `ec validate image --image ... --public-key cosign.pub --policy ''` runs with
an **empty policy** and performs only the baseline "does the image's cosign signature
match this public key" check (and, if an attestation happens to be present, that its
signature matches too) — no Rego rules are evaluated at all in that mode
(<https://conforma.dev/posts/introducing-the-enterprise-contract/>, "a basic validation
with `--policy ''` only performs the basic signature checks"). This still requires the
image to be **cosign-signed** (not necessarily attested) — the one prerequisite you
cannot avoid is a cosign signature on the image; attestations become mandatory the moment
you turn on essentially any of the default/release rule collections (`minimal`,
`redhat`, `slsa2`, `slsa3`), since those collections' rules (`attestation_type.*`,
`cve.*`, `slsa_source_version_controlled.*`, `trusted_task.*`) read fields out of
attestation predicates. Packages like `base_image_registries` or `labels` inspect the
OCI image config directly and in principle don't need a provenance predicate, but they
are still gated behind the same attestation-type check unless specifically carved out,
and the official rule collections bundle them alongside attestation-dependent rules
rather than offering a true "image-config-only, zero-attestation" preset out of the box.

Sources:
- <https://conforma.dev/docs/user-guide/hitchhikers-guide.html>
- <https://raw.githubusercontent.com/konflux-ci/build-definitions/main/pipelines/enterprise-contract.yaml>
- <https://conforma.dev/posts/introducing-the-enterprise-contract/>
- <https://github.com/conforma/policy/pull/1977>
- <https://docs.redhat.com/en/documentation/red_hat_advanced_developer_suite_-_software_supply_chain/1.6/html-single/managing_compliance_with_enterprise_contract/index>
- <https://conforma.dev/docs/policy/packages/release_cve.html>
- <https://conforma.dev/docs/policy/release_policy.html>

---

## Recommendation

This repo's current pipeline (`skeleton/.tekton/push.yaml`) has **no signing or
attestation step at all** — `buildah` builds and pushes the image, then a plain Tekton
task edits the deployment manifest. Given (d) above, a fail-closed EC gate that uses any
of Conforma's standard rule collections will always fail here until signing/attestation
exists. Two honest options, in order of fit for "small public reference repo":

1. **Minimal, realistic for this repo today:** add a `cosign sign` step (keyless via
   Sigstore Fulcio/Rekor, or with a key stored as a cluster secret) right after
   `build-image`, then gate with the **`ec` CLI directly** (not the Konflux Tekton task,
   to avoid the ApplicationSnapshot requirement) in a plain `taskSpec` step:
   ```
   ec validate image \
     --image $(params.image-url):$(params.git-revision) \
     --policy github.com/conforma/config//minimal \
     --public-key cosign.pub \
     --strict=true \
     --output text --output json=ec-report.json
   ```
   Use the `minimal` collection from `conforma/config`
   (<https://github.com/conforma/config>) pinned by git ref, scoped down via
   `policy.sources[].config.include`/`exclude` to just the rule families this pipeline
   can actually satisfy (e.g. drop `cve.*`/`slsa_source_version_controlled.*` until a
   real SLSA provenance attestation step is added; keep `attestation_type.*` and
   signature checks fail-closed).

2. **Full-fidelity, more work:** add a real SLSA Provenance attestation step (Tekton
   Chains if available on the cluster, or a manual `cosign attest --type slsaprovenance`
   step emitting at minimum `predicateType`, `builder.id`, and `materials[]` with git
   `uri`+`digest.sha1`), then wire the packaged `verify-enterprise-contract` Tekton task
   with `IMAGES` set to a single-component Snapshot JSON
   (`{"components":[{"name":"<component>","containerImage":"$(params.image-url):$(params.git-revision)"}]}`),
   `POLICY_CONFIGURATION: github.com/conforma/config//slsa3` (or a forked/trimmed
   subdirectory in this repo), `STRICT: "true"`, `PUBLIC_KEY` pointing at a
   `k8s://<ns>/<secret>` cosign key, and `IGNORE_REKOR` only if the cluster's signer
   doesn't log to Rekor.

Either way: **host the policy as a plain git source** (option (i) in section (b)) —
either pointed straight at `conforma/config`/`conforma/policy` pinned to a commit/tag, or
forked into this repo's own `policy/` directory — since that needs no registry account,
no OCI push pipeline, and is the pattern Conforma's own defaults and the Konflux task's
`POLICY_CONFIGURATION` default already use.
