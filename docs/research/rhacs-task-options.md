# RHACS (StackRox) Tekton Task Options for a Build-Time Vulnerability Gate

Research for: planning a build-time Vulnerability Gate using RHACS/StackRox in this
Tekton + ArgoCD golden-path pipeline, where RHACS Central is a bring-your-own-instance
prerequisite (never provisioned by this pipeline). Scope excludes RHACS's own
runtime/admission-time enforcement — this is about gating a build-time pipeline step
(e.g. failing before `update-deployment` runs).

## Summary / Recommendation

- **Use `rhacs-image-check`** (current name of the task formerly published as
  `acs-image-check`) as the primary **Vulnerability Gate** task. It runs
  `roxctl image check` against the image, which evaluates the image against RHACS
  **build-time policies** (which include CVE/severity-based policies as well as
  Dockerfile/config policies) and **returns a non-zero exit code / task failure when
  an enforced policy is violated**. That failure is exactly the mechanism needed to
  gate a pipeline step such as `update-deployment`.
- **`rhacs-image-scan`** (formerly `acs-image-scan`) is complementary, not a gate by
  itself: it runs `roxctl image scan` and returns the **full vulnerability report**
  (CVE list, CVSS, fix availability) in JSON/CSV/table format, but it does not fail
  the build based on policy/severity thresholds on its own. It is useful for
  **evidence/reporting** (e.g. to surface a CVE summary in `catalog-info.yaml` or an
  artifact link) alongside the gate, or for a human-readable report step that runs in
  parallel with the gate.
- **`rhacs-deployment-check`** (formerly `acs-deploy-check`) checks a **Kubernetes
  deployment manifest** (YAML) against RHACS policies (`roxctl deployment check`) —
  it is a manifest/config-check, not an image vulnerability check. It is the right
  tool for a *pre-deploy manifest lint* gate (e.g. checking the rendered
  Deployment/Pod spec this pipeline would hand to ArgoCD for things like privileged
  containers, missing resource limits, etc.) but it does **not** scan image content
  for CVEs. It could be a secondary gate immediately before/alongside
  `update-deployment`, but it is not a substitute for `rhacs-image-check`.
- **`stackrox-image-scan`** (Tekton Hub, v0.1) is the **older/legacy name** for the
  same scan functionality now shipped as `rhacs-image-scan` v4.0 — not a different
  task, just an earlier, no-longer-updated release line with a different
  parameter/workspace design (secret-only auth, `roxctl` downloaded from Central at
  runtime via `curl`, rather than a vendored `roxctl` CLI image). There is a
  corresponding legacy `stackrox-image-check`, which is the predecessor of
  `rhacs-image-check`. There is no separate "stackrox-image-scan" task distinct from
  the acs/rhacs family — it is the same lineage under an older name.
- All of `rhacs-image-scan` / `rhacs-image-check` / `rhacs-deployment-check` are
  **generic, portable, standalone Tekton tasks** published in the community
  `tektoncd/catalog` repo and on Tekton Hub / ArtifactHub. They are installable via
  `kubectl apply -f https://api.hub.tekton.dev/v1/resource/tekton/task/<name>/<version>/raw`
  or `tkn hub install <name>`, and they only require network access to a
  bring-your-own RHACS Central (`rox_central_endpoint`) plus an API token Secret —
  there is **no Konflux/RHTAP-specific runtime dependency**. This makes them the
  correct choice for this template, as opposed to Konflux's internal
  **`roxctl-scan`** task (see "Konflux-specific vs portable" below), which is wired
  into Konflux/RHTAP build-definitions conventions (Enterprise Contract/Conforma
  trusted-task allowlists, `image-digest`/`image-url` params tied to Konflux's own
  `build-image-index` task, bundle refs under
  `quay.io/konflux-ci/tekton-catalog/task-roxctl-scan`) and is not meant to be
  consumed standalone outside Konflux pipelines.
- **Registry caveat (important for this ticket):** regardless of which task is used,
  RHACS Central must have a **registry integration configured** for whichever
  registry hosts the image (Docker Hub, Quay, GHCR, or a generic registry) before it
  can pull image layers/metadata to scan or check. Since this template's
  `template.yaml` lets the user pick `docker.io`, `quay.io`, or `ghcr.io` as the
  image registry, the ticket should flag that **RHACS Central registry integration
  setup is an additional bring-your-own-instance prerequisite**, parallel to (but
  separate from) the CI API token integration used by the Tekton task itself. See
  the dedicated section below.

---

## Task-by-task detail

### `rhacs-image-scan` (current) / `acs-image-scan` / legacy `stackrox-image-scan`

**Purpose:** Full vulnerability **scan** of a container image. Runs
`roxctl image scan`, which "allows you to return full vulnerability scan results for
an image" in JSON, CSV, or table format. It does not itself apply policy
pass/fail semantics — it is reporting, not gating.
Source: tektoncd/catalog task YAML, `task/rhacs-image-scan/4.0/rhacs-image-scan.yaml`
(fetched via raw.githubusercontent.com); Tekton Hub listing
<https://hub.tekton.dev/tekton/task/rhacs-image-scan>.

**Required params (v4.0, from the task YAML):**
- `rox_central_endpoint` — "The address:port tuple for RHACS Stackrox Central."
  Default `central.stackrox.svc:443` (must be overridden to the BYO Central host).
- `rox_image` — image providing the `roxctl` CLI, default
  `quay.io/stackrox-io/roxctl:4.4.2`.
- `image` — full image name/digest to scan (default `$(params.IMAGE)`).
- `output_format` — `json | csv | table`, default `json`.
- `insecure-skip-tls-verify` — default `"false"`.
- `rox_config_dir` / `rox_token_file` — mutually exclusive auth paths: either a
  machine-to-machine short-lived token (populated into the `roxctl-config`
  workspace by a companion `rhacs-m2m-authenticate` TaskRun) or a path to an API
  token file inside the `rox-api-token-auth` workspace (recommended to back this
  workspace with a Kubernetes Secret containing the RHACS API token).
- `output_file` / `error_file` — optional redirection of stdout/stderr to files.

**Workspaces:** `roxctl-config` (optional, read-only) and `rox-api-token-auth`
(optional, read-only) — exactly one of the two auth mechanisms is used.

**Results:** The v4.0 YAML has **no declared `results` entries** — output goes to
the step's stdout (or `output_file` if set) in the chosen `output_format`. This
means a consumer wanting structured output (e.g. CVE counts for `catalog-info.yaml`)
must parse the JSON/CSV output stream itself; it is not exposed as a Tekton
`results` field by default.

**Legacy `stackrox-image-scan` (v0.1):** same purpose/behavior, but simpler/older
design — it `curl`s `roxctl` down from Central itself at runtime
(`https://$ROX_CENTRAL_ENDPOINT/api/cli/download/roxctl-linux`) using a
`ROX_API_TOKEN`/`ROX_CENTRAL_ENDPOINT` pulled from `secretKeyRef`s named by the
`rox_api_token` / `rox_central_endpoint` params (i.e. those params are themselves
*secret names*, not literal values, in the legacy version). No `results` declared
either. Source: `task/stackrox-image-scan/0.1/stackrox-image-scan.yaml` in
tektoncd/catalog.

**Portability:** Standalone, generic Tekton Task; installable via
`kubectl apply -f https://api.hub.tekton.dev/v1/resource/tekton/task/rhacs-image-scan/4.0/raw`
or `tkn hub install rhacs-image-scan`. No Konflux dependency.

---

### `rhacs-image-check` (current) / `acs-image-check` / legacy `stackrox-image-check`

**Purpose:** **Policy check** of a built image against RHACS **build-time
policies**, with enforcement. Description (quoted from the task YAML): "Policy
check an image with Red Hat Advanced Cluster Security. This tasks allows you to
check an image against build-time policies and apply enforcement to fail builds.
It's a companion to the rhacs-image-scan task, which returns full vulnerability
scan results for an image." This is the task that actually implements a
pass/fail **gate** — `roxctl image check` exits non-zero (failing the TaskRun/
PipelineRun) when the image violates an RHACS policy configured with build-time
enforcement (which can include CVSS/severity-based CVE policies, not just
config/Dockerfile policies). This is the task that should gate `update-deployment`.
Source: tektoncd/catalog `task/rhacs-image-check/4.0/rhacs-image-check.yaml`;
Tekton Hub <https://hub.tekton.dev/tekton/task/rhacs-image-check>.

**Required params (v4.0):** Same shape as `rhacs-image-scan` — `rox_central_endpoint`
(default `central.stackrox.svc:443`), `rox_image` (default
`quay.io/stackrox-io/roxctl:4.4.2`), `image` (default `$(params.IMAGE)`),
`output_format` (`csv | json | junit | table`, default `table`),
`insecure-skip-tls-verify` (default `"false"`), `rox_config_dir` / `rox_token_file`
(mutually exclusive auth), `output_file`, `error_file`.

**Workspaces:** `roxctl-config` (optional, read-only, machine-to-machine auth,
populated by a `rhacs-m2m-authenticate` TaskRun) and `rox-api-token-auth` (optional,
read-only, "strongly recommended" to be backed by a Kubernetes Secret containing
the RHACS API token).

**Results:** Declares one Tekton result — **`check_output`**: "Output of `roxctl
image check`." This is the structured place a future ticket could pull from to
surface violation details in `catalog-info.yaml`, though its content is just the
raw `roxctl` output text in whatever `output_format` was selected (not a typed
JSON schema specific to Tekton — see "Output format" section below).

**Severity thresholds:** Not expressed as a task param. `roxctl image check`
enforces whatever **build-time policies** (including CVSS/severity-based CVE
policies) are configured and enabled-for-enforcement in RHACS Central itself — the
thresholds live in Central's policy configuration, not in the Tekton task's
parameters. The task is a thin `roxctl` wrapper; all judgment logic is
server-side.

**Portability:** Standalone, generic Tekton Task, same installation path as
`rhacs-image-scan`. No Konflux dependency.

**Legacy `stackrox-image-check` / `acs-image-check`:** Same relationship to
`stackrox-image-scan` as above — an older, simpler release using `ROX_API_TOKEN`/
`ROX_CENTRAL_ENDPOINT` secretKeyRef params and a `curl`-downloaded `roxctl`.
Confirmed via Tekton Hub listing "Policy check an image with StackRox/RHACS"
(<https://hub.tekton.dev/tekton/task/stackrox-image-check>) and community
references (e.g. blog.stderr.at "Secure Supply Chain" series, Step 6).

---

### `rhacs-deployment-check` (current) / `acs-deploy-check`

**Purpose:** Checks a **Kubernetes deployment manifest** (a YAML file, e.g. a
rendered Deployment resource) against RHACS policies via `roxctl deployment check`,
and fails the pipeline on enforced violations. Description (quoted): "Policy check
a deployment with Red Hat Advanced Cluster Security. This tasks allows you to check
a Kubernetes deployment manifest against policies and apply enforcement to fail
pipelines." This is a **manifest/config check**, not an image-content vulnerability
scan — it evaluates things like privileged mode, missing resource limits, risky
capabilities, image-tag policies, etc. on the workload spec itself, based on
whatever image/metadata RHACS already knows about from prior scans.
Source: tektoncd/catalog `task/rhacs-deployment-check/4.0/rhacs-deployment-check.yaml`;
Tekton Hub <https://hub.tekton.dev/tekton/task/rhacs-deployment-check>.

**Required params (v4.0):** `rox_central_endpoint` (default
`central.stackrox.svc:443`), `rox_image` (default
`quay.io/stackrox-io/roxctl:4.4.2`), `deployment` (path/filename of the manifest to
check, within the `source` workspace), `output_format` (`csv | json | junit |
table`, default `table`), `insecure-skip-tls-verify` (default `"false"`),
`rox_config_dir` / `rox_token_file` (mutually exclusive auth), `output_file`,
`error_file`.

**Workspaces:** `source` (required — holds the deployment manifest file),
`roxctl-config` (optional, read-only) and `rox-api-token-auth` (optional,
read-only) for auth.

**Results:** Declares **`check_output`**: "Output of `roxctl deployment check`."

**Relevance to this ticket:** Because it checks the deployment manifest rather than
image content, `rhacs-deployment-check` is best understood as a **secondary,
config-hardening gate** that could sit immediately before/alongside
`update-deployment` (checking the manifest this pipeline is about to hand to
ArgoCD), but it does **not** replace `rhacs-image-check`/`rhacs-image-scan` for the
purpose of gating on image CVEs. For a pure "build-time Vulnerability Gate," the
image-level tasks are the right fit; `rhacs-deployment-check` is optional, additive
policy coverage.

**Portability:** Standalone, generic Tekton Task, same installation path as the
other two.

---

## Konflux-specific alternative: `roxctl-scan` (not applicable to this template)

Separate from the portable `tektoncd/catalog` tasks above, Konflux (Red Hat's
internal build system, also branded Red Hat Trusted Application Pipeline / RHTAP)
has its own **`roxctl-scan`** Tekton task, published as an OCI bundle at
`quay.io/konflux-ci/tekton-catalog/task-roxctl-scan`, which replaced an earlier
`clair-scan` task in Konflux pipelines
(konflux-ci/build-definitions PR #3801, "feat(STONEINTG-1718): replace clair scan
with roxctl," <https://github.com/konflux-ci/build-definitions/pull/3801>). Its
params (`image-digest`, `image-url`, `insecure-skip-tls-verify`, `output_format`,
`rox_central_endpoint`, `rox_config_dir`, `rox_image`, `rox_token_file`,
`skip-upload`) are tied to **Konflux's own pipeline conventions** — `image-digest`/
`image-url` are wired from Konflux's `build-image-index` task results, and its
`SCAN_OUTPUT` result is consumed by Konflux's **Enterprise Contract / Conforma**
policy engine (trusted-task allowlists, `required_task_results` entries — see
konflux-ci/build-definitions PR #3930,
<https://github.com/konflux-ci/build-definitions/pull/3930>). Red Hat's RHTAP
"Getting Started" documentation likewise describes three ACS pipeline tasks (image
scan, image check, deployment check) that are automatically wired in and that
**succeed or are silently skipped depending on whether ACS was configured during
RHTAP/Konflux platform installation** — i.e. they assume the Konflux installer's
conventions, not a standalone pipeline.

**Conclusion:** `roxctl-scan` is **Konflux/RHTAP-specific** and not a good fit for
this golden-path template, which is a plain Tekton + ArgoCD pipeline outside
Konflux. The portable `tektoncd/catalog` `rhacs-image-scan`/`rhacs-image-check`/
`rhacs-deployment-check` tasks are the correct, standalone building blocks.

---

## Output format: what each task gives you

| Task | Mechanism | Gate signal | Structured output |
|---|---|---|---|
| `rhacs-image-scan` | `roxctl image scan` | None (always "succeeds" unless a transport/auth error) | stdout (or `output_file`) in JSON/CSV/table — full CVE list with severities, CVSS, fixability; no Tekton `results` field declared |
| `rhacs-image-check` | `roxctl image check` | **TaskRun fails (non-zero exit) if an enforced build-time policy is violated** | `check_output` Tekton result (raw text/JSON/CSV/junit per `output_format`) containing the list of violated policies/CVEs |
| `rhacs-deployment-check` | `roxctl deployment check` | **TaskRun fails if the manifest violates an enforced policy** | `check_output` Tekton result, same format options |

None of these tasks expose a dedicated machine-readable "pass/fail boolean + CVE
count" result type distinct from the raw `roxctl` CLI output — a future ticket
deciding what to surface in `catalog-info.yaml` would need to either (a) select
`output_format: json` and parse the `check_output`/stdout payload, or (b) rely on
the binary pipeline-success/failure signal alone and link to full scan output as an
artifact/log. Sources: task YAMLs cited per-task above.

---

## Registry compatibility (docker.io / quay.io / ghcr.io)

This template's `template.yaml` offers `docker.io`, `quay.io`, and `ghcr.io` as
image registry choices. All three are compatible with RHACS **in principle**, but
each requires an explicit **registry integration configured in RHACS Central**
before Central (and therefore `roxctl image scan`/`check`) can pull image layers
and metadata to scan:

- **Docker Hub (`docker.io`):** RHACS ships default/built-in integration support
  for "standard registries such as Docker Hub." Source: RHACS "Integrating with
  image registries" docs
  (<https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.7/html/integrating/integrate-with-image-registries>,
  summarized via search of multiple RHACS doc versions 4.0–4.9).
- **Quay (`quay.io` or self-hosted Quay):** RHACS has a dedicated Quay integration
  type with three methods: public repository (no auth), private registry via robot
  account (recommended), or the Quay scanner via API/OAuth token; 4.8/4.9 add a
  fourth keyless/OIDC + External Secrets Operator method. Same source as above.
- **GHCR (`ghcr.io`):** RHACS has a dedicated GitHub Container Registry
  integration requiring a GitHub personal access token with at least
  `packages:read` scope (username/token can be left blank only for strictly
  anonymous/public packages). Same source as above.
- **Any other / self-hosted registry (incl. OpenShift's internal registry):**
  Falls back to the **"Generic Docker Registry"** integration type (endpoint,
  username, password, optional TLS-verification toggle). Confirmed in practice for
  the OpenShift internal registry case in a Red Hat blog post, which walks through
  exposing the registry route and adding a "Generic Docker Registry" integration
  with "username and token" before `roxctl image check` can succeed:
  <https://www.redhat.com/en/blog/using-red-hat-advanced-cluster-security-with-the-openshift-registry>.

**Key planning implication:** The Tekton task's own `rox_central_endpoint` +
API-token-Secret parameters only authenticate the **CI pipeline to RHACS Central**
— they say nothing about whether **Central can reach and pull from the image
registry**. That is a separate, per-registry configuration step done once in RHACS
Central (by whoever administers the BYO Central instance), independent of which of
the three registries this template's user selects. A reference architecture
article on RHACS scanning likewise states registry integrations "must be configured
... independently" and are needed "for Central to pull image metadata and layers
for vulnerability scanning," instructing operators to "configure the registries
your CI pipelines pull images from"
(<https://developers.redhat.com/articles/2026/09/07/reference-architecture-for-ha-scanning-with-red-hat-advanced-cluster-security-for-kubernetes>).
No source found states that `roxctl image check`/`scan` will silently fall back to
anonymous pulls if no integration exists for a given registry — for public
images this may work for registries that allow anonymous pulls (as the Quay
"public repository" and GHCR "leave blank for anonymous access" options suggest),
but this is registry- and image-visibility-dependent, not guaranteed, and was not
explicitly confirmed by any fetched primary source for the failure-mode case.
**Recommendation for the ticket:** document the registry-integration-in-Central
prerequisite explicitly alongside the "RHACS Central is bring-your-own" assumption,
regardless of which of docker.io/quay.io/ghcr.io the user picks in `template.yaml`.

---

## Sources

- Tekton Hub: `rhacs-image-scan` — <https://hub.tekton.dev/tekton/task/rhacs-image-scan>
- Tekton Hub: `rhacs-image-check` — <https://hub.tekton.dev/tekton/task/rhacs-image-check>
- Tekton Hub: `rhacs-deployment-check` — <https://hub.tekton.dev/tekton/task/rhacs-deployment-check>
- Tekton Hub (legacy): `stackrox-image-scan` — <https://hub.tekton.dev/tekton/task/stackrox-image-scan>
- Tekton Hub (legacy): `stackrox-image-check` — <https://hub.tekton.dev/tekton/task/stackrox-image-check>
- tektoncd/catalog source YAML: `task/rhacs-image-scan/4.0/rhacs-image-scan.yaml` — <https://github.com/tektoncd/catalog/blob/main/task/rhacs-image-scan/4.0/rhacs-image-scan.yaml>
- tektoncd/catalog source YAML: `task/rhacs-image-check/4.0/rhacs-image-check.yaml` — <https://raw.githubusercontent.com/tektoncd/catalog/main/task/rhacs-image-check/4.0/rhacs-image-check.yaml>
- tektoncd/catalog source YAML: `task/rhacs-deployment-check/4.0/rhacs-deployment-check.yaml` — <https://raw.githubusercontent.com/tektoncd/catalog/main/task/rhacs-deployment-check/4.0/rhacs-deployment-check.yaml>
- tektoncd/catalog source YAML (legacy): `task/stackrox-image-scan/0.1/stackrox-image-scan.yaml` — <https://github.com/tektoncd/catalog/blob/main/task/stackrox-image-scan/0.1/stackrox-image-scan.yaml>
- ArtifactHub listings (version history / deprecation notices): `rhacs-image-scan`, `rhacs-image-check`, `rhacs-deployment-check` — <https://artifacthub.io/packages/tekton-task/tekton-catalog-tasks/rhacs-image-scan>, <https://artifacthub.io/packages/tekton-task/tekton-catalog-tasks/rhacs-image-check>, <https://artifacthub.io/packages/tekton-task/tekton-catalog-tasks/rhacs-deployment-check>
- Konflux build-definitions PR (roxctl-scan replacing clair-scan): <https://github.com/konflux-ci/build-definitions/pull/3801>
- Konflux build-definitions PR (fixed-rhsa-check / EC result wiring for roxctl-scan): <https://github.com/konflux-ci/build-definitions/pull/3930>
- Red Hat Trusted Application Pipeline docs, "Updating code and viewing security insights" (describes the three ACS pipeline tasks and install-time skip behavior) — <https://docs.redhat.com/en/documentation/red_hat_trusted_application_pipeline/1.4/html/getting_started_with_red_hat_trusted_application_pipeline/update-code-and-view-security-insights_default> (page returned HTTP 403 to automated fetch; content summarized from search-indexed excerpts)
- RHACS "Integrating with image registries" documentation (multiple versions 4.0–4.9), e.g. <https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.7/html/integrating/integrate-with-image-registries> (page returned HTTP 403 to automated fetch; content summarized from search-indexed excerpts covering Docker Hub, Quay, GHCR, Generic Docker Registry, ECR, IBM Cloud Container Registry)
- Red Hat blog, "Using Red Hat Advanced Cluster Security with the OpenShift Registry" — <https://www.redhat.com/en/blog/using-red-hat-advanced-cluster-security-with-the-openshift-registry>
- Red Hat Developer article, "Reference architecture for HA scanning with Red Hat Advanced Cluster Security for Kubernetes" (Sept 2026) — <https://developers.redhat.com/articles/2026/09/07/reference-architecture-for-ha-scanning-with-red-hat-advanced-cluster-security-for-kubernetes>
- Community reference implementation (acs-image-scan/acs-image-check naming, consistent with the rhacs-/stackrox- catalog tasks): blog.stderr.at "Secure Supply Chain" series, Step 6 — <https://blog.stderr.at/securesupplychain/2023-06-21-securesupplychain-step6/>
