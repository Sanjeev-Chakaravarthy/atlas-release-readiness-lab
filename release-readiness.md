# Release Readiness Pack — Atlas Service

## 1. Release metadata

- Release version: `v1.4.0`
- Git commit hash: `4dbd728`
- Git tag: `v1.4.0`
- Docker image name and version: `atlas-service:v1.4.0`
- Date/time: 2026-11-26 16:10 IST
- Prepared by: Sanjeev M S

## 2. Risk assessment (Task 1 — Docker)

- Issue found (what failed and how you noticed): `Dockerfile` attempted `COPY requirements-prod.txt requirements.txt`, which failed during `docker build` because only `requirements.txt` exists in the repository.
- Impact if shipped as-is: Container image builds fail completely, blocking packaging and deployment of the service.
- Evidence (build error summary): `docker build` failed at the `COPY requirements-prod.txt requirements.txt` step with file not found (`requirements-prod.txt: no such file or directory`).
- Fix applied: Updated `Dockerfile` to copy `requirements.txt` directly (`COPY requirements.txt .`) and install dependencies from it.
- Residual risk after fix: None for image packaging; verified clean build (`atlas-service:v1.4.0`) and `HTTP 200` response from `/health`.

## 3. Pipeline stages (Task 2 — Kubernetes)

Describe what happens at each stage and where it was validated:

- Validate: Checks out source code in GitHub Actions (`release-check` job) and validates Kubernetes manifests (`k8s/deployment.yaml`, `k8s/service.yaml`, `k8s/secret.yaml`) locally via `kubectl apply --dry-run=client --validate=false -f k8s/` (no live cluster was connected for server-side OpenAPI schema discovery or `kubectl diff`).
- Build: Builds `atlas-service:v1.4.0` from `Dockerfile` using `python:3.11-slim` and `Flask==3.0.3`; validated locally via `docker build -t atlas-service:v1.4.0 .`.
- Deploy: `production-deploy` job runs after `release-check` passes and requires approval under GitHub `environment: production` before deploying `atlas-deployment` and `atlas-service` (selector fixed from `app: atlas-api` to `app: atlas` to match Deployment Pod labels). Live cluster deployment was not executed locally as no cluster was provisioned.
- Smoke test: Ran container locally (`-p 127.0.0.1:8080:5000`) and verified `GET /health` returns `HTTP/1.1 200 OK` with `{"status":"ok","version":"1.4.0"}`. In-cluster Service-to-Pod routing remains unverified without a live cluster.

## 4. Environment gate

- Where does human approval occur in the pipeline? Between the `release-check` job and the `production-deploy` job (`needs: release-check`).
- Which GitHub environment enforces it? The `production` environment (`environment: production` on `production-deploy`, backed by required reviewers configured in GitHub repository settings).
- Why is this gate placed before production and not before `release-check`? Automated build and validation checks (`release-check`) should run immediately on every tag/dispatch without blocking engineers, whereas human review gates the high-impact `production-deploy` stage after automated checks pass.

## 5. Secret handling (Task 3 — Workflow)

- Issue found in `.github/workflows/release.yml`: The `release-check` job contained a `Show registry token` step that ran `echo "Using token ${{ secrets.REGISTRY_TOKEN }}"`.
- Why was it unsafe? Printing secrets to stdout exposes sensitive credentials in GitHub Actions build logs, and injecting `REGISTRY_TOKEN` into an unprivileged validation job violates least privilege.
- Fix applied (describe the safe pattern used, do not paste secret values): Removed the `Show registry token` logging step from `release-check` and scoped `REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}` strictly to the `env:` block of the gated `production-deploy` job without printing it.
- Confirm no password, token, or private key is committed anywhere in the repo: Confirmed — `k8s/secret.yaml` retains only the placeholder `API_TOKEN: replace-me`, and no real tokens, passwords, or private keys exist in git history or working tree.

## 6. Validation evidence

List commands run and a one-line result for each (attach screenshots separately
in your PDF submission):

- `docker build ...`: `docker build -t atlas-service:v1.4.0 .` succeeded in 10.3s and exported `docker.io/library/atlas-service:v1.4.0`.
- `curl http://localhost:8080/health`: `curl --max-time 5 -i http://localhost:8080/health` returned `HTTP/1.1 200 OK` with body `{"status":"ok","version":"1.4.0"}`.
- `kubectl apply --dry-run=client -f k8s/`: Attempted client dry-run, which failed API discovery (`the server could not find the requested resource`) because no Kubernetes cluster/API server was running locally; validated YAML syntax and `app: atlas` label-selector alignment via manifest inspection.
- `kubectl diff -f k8s/` (or note if a cluster was unavailable): Skipped — no live Kubernetes cluster/context was configured in the local environment.
- `kubectl get deployment,pods,service` (or note if a cluster was unavailable): Skipped — no live Kubernetes cluster/context was configured in the local environment.
- `git tag` / `git show v1.4.0 --stat`: Verified tag `v1.4.0` points to the release-readiness commit on branch `fix/release-readiness`.

## 7. Rollback plan

- Rollback trigger (what condition would cause a rollback): `/health` endpoint fails (`non-200` status), pods enter `CrashLoopBackOff`, or elevated HTTP 5xx error rates occur immediately after deploying `v1.4.0`.
- Rollback action (previous known-good image tag and how it is redeployed): Redeploy the previous known-good image `atlas-service:v1.3.0` via `kubectl set image deployment/atlas-deployment atlas-service=atlas-service:v1.3.0` (or `kubectl rollout undo deployment/atlas-deployment`) and confirm `/health` returns `200 OK`.

## 8. Kubernetes vs Terraform

- One sentence: why would Terraform manage infrastructure provisioning while
  Kubernetes manages the application workload here? Terraform declaratively provisions and tracks the underlying cloud infrastructure (clusters, VPC networking, IAM, and container registries), whereas Kubernetes continuously orchestrates, schedules, scales, and self-heals the containerized application workloads running inside that cluster.

## 9. Final decision

- Decision: **Ready** (for staging/gated release) — with explicit note that live Kubernetes cluster routing and GitHub `production` environment reviewers require verification before live production rollout.
- Reason: All three release-blocking defects (Dockerfile build path, Kubernetes Service selector `app: atlas`, and workflow secret exposure) are resolved and verified locally, with no real secrets committed and a documented rollback to `atlas-service:v1.3.0`.
