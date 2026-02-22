# Implementation Plan: CI/CD Pipeline — Monorepo on AWS EKS with ArgoCD + Kargo

## Overview

This plan describes a phased approach to building a production-grade CI/CD pipeline for a
monorepo deployed to AWS EKS. ArgoCD manages GitOps-based deployments, Kargo orchestrates
environment promotion (dev → staging → prod), and git tags are the sole deployment trigger.
The pipeline includes a feedback loop for deployment status notifications.

## Pipeline Flow

```mermaid
graph TD
    subgraph Developer
        A[Developer pushes code] --> B[Developer creates git tag\ne.g. svc-foo/v1.2.3]
    end

    subgraph "CI — GitHub Actions"
        B --> C{Tag matches\npattern?}
        C -->|No| Z[No-op: skip]
        C -->|Yes| D[Detect affected service\nfrom tag prefix]
        D --> E[Run lint + unit tests]
        E --> F[Build container image]
        F --> G[Sign image with Cosign]
        G --> H[Push image to ECR\ntag = git tag]
        H --> I[Update Helm values\nimage.tag in git]
        I --> J[Post GitHub commit status]
    end

    subgraph "GitOps — ArgoCD"
        I --> K[ArgoCD detects\nvalues change]
        K --> L[ArgoCD syncs dev\nApplication]
    end

    subgraph "Promotion — Kargo"
        L --> M[Kargo Warehouse\nwatches ECR + git]
        M --> N[Kargo promotes\ndev freight to staging]
        N --> O{Staging verification\npasses?}
        O -->|Yes| P[Kargo promotes\nstaging freight to prod]
        O -->|No| Q[Promotion blocked\nnotification sent]
        P --> R[Prod deployment\ncomplete]
    end

    subgraph "Feedback Loop"
        L --> S[ArgoCD Notification\ncontroller]
        N --> S
        P --> S
        Q --> S
        S --> T[Slack channel]
        S --> U[GitHub commit status]
        S --> V[Webhook endpoint]
    end
```

## Requirements

- R1: Monorepo with multiple services, each independently deployable
- R2: AWS EKS as the target Kubernetes platform (multi-environment: dev, staging, prod)
- R3: Helm charts for Kubernetes manifests, one chart per service
- R4: ArgoCD for GitOps-driven deployment reconciliation
- R5: Kargo for automated environment promotion (dev → staging → prod)
- R6: Git tags as the sole deployment trigger (pattern: `<service>/<semver>`)
- R7: Feedback loop with Slack notifications, GitHub commit status, and optional webhooks
- R8: Security: RBAC, secrets via External Secrets Operator, image signing with Cosign
- R9: Minimum 80% test coverage enforced in CI

## Assumptions and Constraints

- AWS account with permissions to create EKS clusters, ECR repositories, IAM roles
- GitHub as the source code and GitOps repository host
- Slack workspace available for notifications
- Kubernetes 1.28+ on EKS
- Terraform used for AWS infrastructure provisioning
- All secrets stored in AWS Secrets Manager, never in git

---

## Repository Structure

```
CICD-demo/
├── plan.md                          # This file
├── README.md
│
├── infrastructure/                  # Terraform for AWS resources
│   ├── modules/
│   │   ├── eks/                     # EKS cluster module
│   │   ├── ecr/                     # ECR repositories module
│   │   ├── iam/                     # IAM roles (IRSA) module
│   │   ├── vpc/                     # VPC + subnets module
│   │   └── secrets-manager/         # AWS Secrets Manager module
│   ├── environments/
│   │   ├── dev/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   └── terraform.tfvars
│   │   ├── staging/
│   │   │   └── ...
│   │   └── prod/
│   │       └── ...
│   └── backend.tf                   # S3 remote state config
│
├── services/                        # Application source code
│   ├── api-gateway/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   ├── user-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   └── order-service/
│       ├── src/
│       ├── tests/
│       ├── Dockerfile
│       └── README.md
│
├── helm/                            # Helm charts
│   ├── charts/
│   │   ├── api-gateway/
│   │   │   ├── Chart.yaml
│   │   │   ├── values.yaml          # Defaults
│   │   │   ├── values-dev.yaml
│   │   │   ├── values-staging.yaml
│   │   │   ├── values-prod.yaml
│   │   │   └── templates/
│   │   │       ├── deployment.yaml
│   │   │       ├── service.yaml
│   │   │       ├── ingress.yaml
│   │   │       ├── hpa.yaml
│   │   │       ├── serviceaccount.yaml
│   │   │       ├── configmap.yaml
│   │   │       ├── external-secret.yaml
│   │   │       └── _helpers.tpl
│   │   ├── user-service/
│   │   │   └── ... (same structure)
│   │   └── order-service/
│   │       └── ... (same structure)
│   └── library/                     # Shared Helm library chart
│       ├── Chart.yaml
│       └── templates/
│           ├── _deployment.tpl
│           ├── _service.tpl
│           └── _ingress.tpl
│
├── gitops/                          # ArgoCD + Kargo manifests
│   ├── argocd/
│   │   ├── install/
│   │   │   ├── namespace.yaml
│   │   │   ├── argocd-values.yaml   # Helm values for ArgoCD install
│   │   │   └── notifications-cm.yaml
│   │   ├── projects/
│   │   │   ├── dev.yaml
│   │   │   ├── staging.yaml
│   │   │   └── prod.yaml
│   │   ├── applicationsets/
│   │   │   └── services.yaml        # Single ApplicationSet for all services
│   │   └── repositories/
│   │       └── repo-credentials.yaml
│   ├── kargo/
│   │   ├── install/
│   │   │   ├── namespace.yaml
│   │   │   └── kargo-values.yaml
│   │   ├── projects/
│   │   │   └── cicd-demo.yaml       # Kargo Project
│   │   ├── warehouses/
│   │   │   ├── api-gateway-warehouse.yaml
│   │   │   ├── user-service-warehouse.yaml
│   │   │   └── order-service-warehouse.yaml
│   │   ├── stages/
│   │   │   ├── dev.yaml
│   │   │   ├── staging.yaml
│   │   │   └── prod.yaml
│   │   └── promotion-policies/
│   │       ├── dev-policy.yaml
│   │       └── staging-policy.yaml
│   └── external-secrets/
│       ├── cluster-secret-store.yaml
│       └── service-secrets/
│           ├── api-gateway.yaml
│           ├── user-service.yaml
│           └── order-service.yaml
│
├── .github/
│   ├── workflows/
│   │   ├── ci-on-push.yaml          # Lint + test on every push (no deploy)
│   │   ├── deploy-on-tag.yaml       # Build + push + update values on tag
│   │   └── reusable/
│   │       ├── build-image.yaml
│   │       ├── run-tests.yaml
│   │       └── update-helm-values.yaml
│   └── CODEOWNERS
│
├── scripts/
│   ├── detect-affected-service.sh   # Parse tag to determine service
│   ├── bump-helm-values.sh          # Update image.tag in values file
│   └── verify-image-signature.sh    # Cosign verification helper
│
└── docs/
    ├── architecture.md
    ├── runbook.md
    └── onboarding.md
```

---

## Architecture Decision — Cluster Topology

- **Recommended**: Single EKS cluster with namespace isolation (`dev`, `staging`, `prod`
  namespaces) for cost efficiency. Use NetworkPolicies and RBAC to enforce boundaries.
- **Alternative**: Separate clusters per environment for stronger isolation. Higher cost
  but eliminates blast radius concerns. Choose this for regulated workloads.
- **This plan assumes**: Single cluster with namespace isolation.

---

## Implementation Phases

### Phase 1: Foundation — Infrastructure and Repository Scaffolding

**Goal**: Establish the AWS infrastructure and monorepo skeleton. This phase produces a
running EKS cluster and a well-organized repository. No applications are deployed yet.

**Estimated duration**: 1–2 weeks

#### Step 1.1: Repository Scaffolding

- **Action**: Create the full directory structure shown above. Initialize `README.md`,
  `.gitignore` (ignore `.terraform/`, `*.tfstate`, `.DS_Store`), and `CODEOWNERS`.
- **Dependencies**: None
- **Risk**: Low

#### Step 1.2: Terraform VPC Module

- **Action**: Create a VPC module with public/private subnets across 3 AZs, NAT gateways,
  and appropriate tagging for EKS auto-discovery (`kubernetes.io/cluster/<name>`).
- **File**: `infrastructure/modules/vpc/main.tf`
- **Dependencies**: None
- **Risk**: Medium — incorrect subnet tagging causes EKS networking failures.
  - Mitigation: Use the official `terraform-aws-modules/vpc/aws` module as a base.

#### Step 1.3: Terraform EKS Module

- **Action**: Create an EKS module using `terraform-aws-modules/eks/aws`. Configure:
  - Kubernetes 1.29+
  - Managed node groups
  - OIDC provider for IRSA (IAM Roles for Service Accounts)
  - EKS add-ons: CoreDNS, kube-proxy, vpc-cni, ebs-csi-driver
  - Cluster autoscaler IAM role
- **File**: `infrastructure/modules/eks/main.tf`
- **Dependencies**: Step 1.2 (VPC)
- **Risk**: High — misconfigured OIDC breaks all IRSA-based auth.
  - Mitigation: Validate OIDC thumbprint and issuer URL post-apply.

#### Step 1.4: Terraform ECR Module

- **Action**: Create ECR repositories for each service. Enable image scanning on push,
  lifecycle policies to retain last 30 tagged images.
- **File**: `infrastructure/modules/ecr/main.tf`
- **Dependencies**: None (can run in parallel with Steps 1.2–1.3)
- **Risk**: Low

#### Step 1.5: Terraform IAM Module

- **Action**: Create IRSA roles for ArgoCD, External Secrets Operator, Kargo, each
  service, and GitHub Actions OIDC provider (keyless CI authentication).
- **File**: `infrastructure/modules/iam/main.tf`
- **Dependencies**: Step 1.3 (EKS OIDC provider ARN)
- **Risk**: High — overly permissive IAM policies are a security risk.
  - Mitigation: Apply least-privilege. Use condition keys to scope trust policies.

#### Step 1.6: Terraform Secrets Manager Module

- **Action**: Create Secrets Manager secrets for each service and environment.
  Structure: `/cicd-demo/<env>/<service>/config`.
- **File**: `infrastructure/modules/secrets-manager/main.tf`
- **Dependencies**: None
- **Risk**: Low

#### Step 1.7: Apply Infrastructure

- **Action**: Create `terraform.tfvars` for each environment. Apply in order:
  VPC → EKS → ECR → IAM → Secrets Manager. Store state in S3 with DynamoDB locking.
- **Dependencies**: Steps 1.2–1.6
- **Risk**: Medium — Terraform state corruption.
  - Mitigation: Enable S3 versioning. Use DynamoDB for locking.

---

### Phase 2: Helm Charts and ArgoCD

**Goal**: Install ArgoCD, create Helm charts for services, and configure GitOps
applications. By the end, ArgoCD can deploy services to the `dev` namespace.

**Estimated duration**: 1 week

#### Step 2.1: Helm Library Chart

- **Action**: Create a shared library chart with reusable templates for Deployment,
  Service, Ingress, HPA, and ServiceAccount.
- **File**: `helm/library/Chart.yaml`
- **Dependencies**: None
- **Risk**: Low

#### Step 2.2: Service Helm Charts

- **Action**: Create a Helm chart for each service. Each chart includes:
  - `Chart.yaml` with library dependency
  - `values.yaml` with defaults (`replicas: 1`, `image.tag: "latest"`)
  - `values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml` with overrides
  - Templates: deployment, service, ingress, hpa, serviceaccount, external-secret
- **Key values structure**:
  ```yaml
  # values.yaml (defaults)
  replicaCount: 1
  image:
    repository: <account>.dkr.ecr.<region>.amazonaws.com/api-gateway
    tag: "latest"
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 8080
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi
  autoscaling:
    enabled: false
  ```
  ```yaml
  # values-prod.yaml (overrides)
  replicaCount: 3
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPUUtilization: 70
  ```
- **Dependencies**: Step 2.1 (library chart)
- **Risk**: Low

#### Step 2.3: Install ArgoCD on EKS

- **Action**: Install ArgoCD via Helm into the `argocd` namespace. Configure:
  - HA mode (3 replicas of argocd-server, argocd-repo-server)
  - Notifications controller and ApplicationSet controller enabled
  - IRSA service account annotation for ECR access
  - SSO via AWS SSO / Dex (keep break-glass admin as emergency account)
- **File**: `gitops/argocd/install/argocd-values.yaml`
- **Dependencies**: Step 1.7 (running EKS cluster)
- **Risk**: Medium — misconfigured SSO locks everyone out.
  - Mitigation: Keep admin account as emergency break-glass; disable after SSO is verified.

#### Step 2.4: ArgoCD Projects

- **Action**: Create ArgoCD Projects for each environment:
  - `dev` project: can deploy to `dev` namespace, all services allowed
  - `staging` project: sync restricted to Kargo SA
  - `prod` project: sync restricted to Kargo SA, manual approval required
- **File**: `gitops/argocd/projects/dev.yaml` (and staging, prod)
- **Key manifest**:
  ```yaml
  apiVersion: argoproj.io/v1alpha1
  kind: AppProject
  metadata:
    name: dev
    namespace: argocd
  spec:
    description: Development environment
    sourceRepos:
      - "https://github.com/<org>/CICD-demo.git"
    destinations:
      - namespace: dev
        server: https://kubernetes.default.svc
  ```
- **Dependencies**: Step 2.3
- **Risk**: Low

#### Step 2.5: ArgoCD ApplicationSet

- **Action**: Create a single ApplicationSet that generates Applications for every
  combination of service × environment using a matrix generator.
- **File**: `gitops/argocd/applicationsets/services.yaml`
- **Key manifest**:
  ```yaml
  apiVersion: argoproj.io/v1alpha1
  kind: ApplicationSet
  metadata:
    name: services
    namespace: argocd
  spec:
    goTemplate: true
    goTemplateOptions: ["missingkey=error"]
    generators:
      - matrix:
          generators:
            - git:
                repoURL: https://github.com/<org>/CICD-demo.git
                revision: HEAD
                directories:
                  - path: helm/charts/*
            - list:
                elements:
                  - env: dev
                    namespace: dev
                    project: dev
                  - env: staging
                    namespace: staging
                    project: staging
                  - env: prod
                    namespace: prod
                    project: prod
    template:
      metadata:
        name: "{{.path.basename}}-{{.env}}"
        annotations:
          notifications.argoproj.io/subscribe.on-sync-succeeded.slack: deployments
          notifications.argoproj.io/subscribe.on-sync-failed.slack: deployments-alerts
          notifications.argoproj.io/subscribe.on-health-degraded.slack: deployments-alerts
          notifications.argoproj.io/subscribe.on-sync-succeeded.github: ""
          notifications.argoproj.io/subscribe.on-sync-failed.github: ""
      spec:
        project: "{{.project}}"
        source:
          repoURL: https://github.com/<org>/CICD-demo.git
          targetRevision: HEAD
          path: "helm/charts/{{.path.basename}}"
          helm:
            valueFiles:
              - values.yaml
              - "values-{{.env}}.yaml"
        destination:
          server: https://kubernetes.default.svc
          namespace: "{{.namespace}}"
        syncPolicy:
          automated:
            prune: true
            selfHeal: true
          syncOptions:
            - CreateNamespace=true
  ```
- **Dependencies**: Steps 2.3, 2.4
- **Risk**: Medium — template errors can generate incorrect Applications.
  - Mitigation: Use `goTemplateOptions: ["missingkey=error"]`; preview with `argocd appset generate` before applying.

#### Step 2.6: ArgoCD Repository Credentials

- **Action**: Configure ArgoCD with a GitHub App (not a PAT) for repo access.
  Store private key in Kubernetes Secret, not in git.
- **File**: `gitops/argocd/repositories/repo-credentials.yaml`
- **Dependencies**: Step 2.3
- **Risk**: Medium — exposed credentials grant repo access.
  - Mitigation: Use a GitHub App with read-only contents permission.

---

### Phase 3: CI Pipeline — Tag-Triggered Build and Deploy

**Goal**: Implement GitHub Actions workflows that build, test, sign, and push container
images when a git tag is created, then update Helm values to trigger ArgoCD sync.

**Estimated duration**: 1 week

#### Step 3.1: Service Detection Script

- **Action**: Create a script that parses the git tag to determine which service to
  build. Tag format: `<service-name>/v<major>.<minor>.<patch>`.
- **File**: `scripts/detect-affected-service.sh`
- **Logic**:
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail

  TAG="${1:?Tag required}"
  SERVICE_NAME="${TAG%%/*}"
  VERSION="${TAG##*/}"

  if [[ ! -d "services/${SERVICE_NAME}" ]]; then
    echo "ERROR: No service directory found for '${SERVICE_NAME}'" >&2
    exit 1
  fi

  echo "service=${SERVICE_NAME}"
  echo "version=${VERSION}"
  ```
- **Dependencies**: None
- **Risk**: Low — tags without `/` or referencing nonexistent services must fail with clear error.

#### Step 3.2: Reusable Test Workflow

- **Action**: Create a reusable workflow that runs linting and unit tests for a given
  service. Enforce 80% coverage threshold.
- **File**: `.github/workflows/reusable/run-tests.yaml`
- **Dependencies**: None
- **Risk**: Low

#### Step 3.3: Reusable Build Workflow

- **Action**: Create a reusable workflow that:
  1. Authenticates to ECR using GitHub OIDC (no static keys)
  2. Builds image with BuildKit and layer cache in ECR
  3. Tags image with the semver from the git tag
  4. Signs image with Cosign (keyless mode via Sigstore/Fulcio)
  5. Pushes image and signature to ECR
- **File**: `.github/workflows/reusable/build-image.yaml`
- **Key steps**:
  ```yaml
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::<account>:role/github-actions-cicd
      aws-region: us-east-1

  - name: Build and push
    uses: docker/build-push-action@v5
    with:
      context: services/${{ inputs.service-name }}
      push: true
      tags: ${{ env.ECR_REGISTRY }}/${{ inputs.service-name }}:${{ inputs.version }}
      cache-from: type=registry,ref=${{ env.ECR_REGISTRY }}/${{ inputs.service-name }}:cache
      cache-to: type=registry,ref=${{ env.ECR_REGISTRY }}/${{ inputs.service-name }}:cache,mode=max

  - name: Sign image with Cosign
    run: cosign sign --yes ${{ env.ECR_REGISTRY }}/${{ inputs.service-name }}:${{ inputs.version }}
  ```
- **Dependencies**: Step 1.4 (ECR), Step 1.5 (IAM OIDC role)
- **Risk**: High — broken signing blocks deployments.
  - Mitigation: Start as non-blocking warning; promote to blocking after validation in dev.

#### Step 3.4: Helm Values Update Workflow

- **Action**: Create a reusable workflow that updates `image.tag` in
  `helm/charts/<service>/values-dev.yaml` and commits back to main. This is the GitOps trigger.
- **File**: `.github/workflows/reusable/update-helm-values.yaml`
- **Logic**:
  ```yaml
  - run: |
      yq eval ".image.tag = \"${{ inputs.version }}\"" -i \
        helm/charts/${{ inputs.service-name }}/values-dev.yaml
      git config user.name "github-actions[bot]"
      git config user.email "github-actions[bot]@users.noreply.github.com"
      git add helm/charts/${{ inputs.service-name }}/values-dev.yaml
      git commit -m "ci: update ${{ inputs.service-name }} image to ${{ inputs.version }}"
      git push
  ```
- **Note**: Only `values-dev.yaml` is updated here. Kargo handles staging and prod promotion.
- **Dependencies**: None
- **Risk**: Medium — concurrent tag pushes can cause git conflicts.
  - Mitigation: `git pull --rebase` before push with 3-attempt retry logic.

#### Step 3.5: Main Deploy Workflow (Tag-Triggered)

- **Action**: Orchestrating workflow triggered only by tags matching `*/v*`:
  1. Detect service from tag
  2. Run tests
  3. Build and push image
  4. Update Helm values
  5. Post GitHub commit status (pending → success/failure)
- **File**: `.github/workflows/deploy-on-tag.yaml`
- **Trigger**:
  ```yaml
  on:
    push:
      tags:
        - "*/v[0-9]+.[0-9]+.[0-9]+*"
  ```
- **Dependencies**: Steps 3.1–3.4
- **Risk**: Low

#### Step 3.6: CI-on-Push Workflow (Non-Deploy)

- **Action**: Workflow triggered on push to any branch (not tags) that runs linting and
  tests for affected services. No deployment occurs.
- **File**: `.github/workflows/ci-on-push.yaml`
- **Dependencies**: Step 3.2
- **Risk**: Low

---

### Phase 4: Kargo — Environment Promotion

**Goal**: Install Kargo and configure automated promotion pipelines.
- Dev: deploys automatically on new images
- Staging: promotes automatically after dev health checks pass
- Prod: requires manual approval

**Estimated duration**: 1 week

#### Step 4.1: Install Kargo

- **Action**: Install Kargo via Helm into the `kargo` namespace. Configure:
  - IRSA service account for ECR read access
  - ArgoCD integration (Kargo triggers ArgoCD syncs)
  - Admin credentials stored in Secrets Manager
- **File**: `gitops/kargo/install/kargo-values.yaml`
- **Dependencies**: Phase 2 (ArgoCD running)
- **Risk**: Medium — Kargo is newer software; fewer community examples.
  - Mitigation: Pin to a stable release. Test promotion in dev before configuring prod.

#### Step 4.2: Kargo Project

- **Action**: Create a Kargo Project to scope all resources.
- **File**: `gitops/kargo/projects/cicd-demo.yaml`
- **Dependencies**: Step 4.1
- **Risk**: Low

#### Step 4.3: Kargo Warehouses

- **Action**: Create one Warehouse per service watching:
  - The ECR repository for new semver image tags
  - The git repository for changes to the service's Helm chart
- **File**: `gitops/kargo/warehouses/api-gateway-warehouse.yaml` (and others)
- **Manifest**:
  ```yaml
  apiVersion: kargo.akuity.io/v1alpha1
  kind: Warehouse
  metadata:
    name: api-gateway
    namespace: cicd-demo
  spec:
    subscriptions:
      - image:
          repoURL: <account>.dkr.ecr.<region>.amazonaws.com/api-gateway
          semverConstraint: ">=1.0.0"
          discoveryLimit: 5
      - git:
          repoURL: https://github.com/<org>/CICD-demo.git
          includePaths:
            - helm/charts/api-gateway/**
  ```
- **Dependencies**: Step 4.2
- **Risk**: Low

#### Step 4.4: Kargo Stages

- **Action**: Create three Stages: `dev`, `staging`, `prod`.
- **File**: `gitops/kargo/stages/dev.yaml` (and staging, prod)
- **Dev Stage** (subscribes to Warehouse, auto-promotes):
  ```yaml
  apiVersion: kargo.akuity.io/v1alpha1
  kind: Stage
  metadata:
    name: dev
    namespace: cicd-demo
    annotations:
      kargo.akuity.io/auto-promote: "true"
  spec:
    subscriptions:
      warehouse: api-gateway
    promotionMechanisms:
      gitRepoUpdates:
        - repoURL: https://github.com/<org>/CICD-demo.git
          writeBranch: main
          helm:
            images:
              - image: <account>.dkr.ecr.<region>.amazonaws.com/api-gateway
                key: image.tag
                value: Tag
            valuesFiles:
              - helm/charts/api-gateway/values-dev.yaml
      argoCDAppUpdates:
        - appName: api-gateway-dev
          appNamespace: argocd
    verification:
      analysisTemplates:
        - name: health-check
  ```
- **Staging Stage** (subscribes to dev, auto-promotes after verification):
  ```yaml
  spec:
    subscriptions:
      upstreamStages:
        - name: dev
    # same promotionMechanisms with values-staging.yaml
    verification:
      analysisTemplates:
        - name: integration-test
  ```
- **Prod Stage** (subscribes to staging, manual approval — no auto-promote annotation):
  ```yaml
  spec:
    subscriptions:
      upstreamStages:
        - name: staging
    # same promotionMechanisms with values-prod.yaml
  ```
- **Dependencies**: Steps 4.2, 4.3, 2.5 (ArgoCD Applications must exist)
- **Risk**: High — incorrect stage wiring can promote untested code to prod.
  - Mitigation: Start with manual approval on all stages. Automate dev first, then staging.

#### Step 4.5: Kargo Verification Templates

- **Action**: Create AnalysisTemplate resources:
  - `health-check`: Verify pods are Running, endpoints respond 200
  - `integration-test`: Run integration test suite against staging
  - `smoke-test`: Basic post-promotion smoke test for prod
- **Dependencies**: Step 4.4
- **Risk**: Medium — flaky tests cause false promotion blocks.
  - Mitigation: Use retry logic in analysis. Set failure threshold to 2/3 attempts.

---

### Phase 5: Feedback Loop and Notifications

**Goal**: Implement comprehensive deployment status notifications via Slack, GitHub
commit status, and optional webhooks.

**Estimated duration**: 3–5 days

#### Step 5.1: ArgoCD Notifications Controller Configuration

- **Action**: Configure the ArgoCD Notifications controller with Slack, GitHub, and
  webhook integrations. Secrets stored in Kubernetes Secrets via External Secrets.
- **File**: `gitops/argocd/install/notifications-cm.yaml`
- **Key configuration**:
  ```yaml
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: argocd-notifications-cm
    namespace: argocd
  data:
    service.slack: |
      token: $slack-token

    service.github: |
      appID: <github-app-id>
      installationID: <installation-id>
      privateKey: $github-app-private-key

    service.webhook.deployment-tracker: |
      url: https://internal-api.example.com/deployments
      headers:
        - name: Authorization
          value: Bearer $webhook-token

    trigger.on-sync-succeeded: |
      - when: app.status.operationState.phase in ['Succeeded']
        send: [slack-success, github-commit-status-success]

    trigger.on-sync-failed: |
      - when: app.status.operationState.phase in ['Error', 'Failed']
        send: [slack-failure, github-commit-status-failure]

    trigger.on-health-degraded: |
      - when: app.status.health.status == 'Degraded'
        send: [slack-degraded]

    template.slack-success: |
      message: |
        :white_check_mark: *{{.app.metadata.name}}* deployed successfully
        Environment: {{.app.spec.destination.namespace}}
      slack:
        attachments: |
          [{"color": "#18be52", "fields": [
            {"title": "App", "value": "{{.app.metadata.name}}", "short": true},
            {"title": "Env", "value": "{{.app.spec.destination.namespace}}", "short": true}
          ]}]

    template.slack-failure: |
      message: |
        :x: *{{.app.metadata.name}}* deployment FAILED
        Error: {{.app.status.operationState.message}}
      slack:
        attachments: |
          [{"color": "#E96D76", "fields": [
            {"title": "App", "value": "{{.app.metadata.name}}", "short": true},
            {"title": "Error", "value": "{{.app.status.operationState.message}}", "short": false}
          ]}]

    template.github-commit-status-success: |
      github:
        status:
          state: success
          label: "argocd/{{.app.metadata.name}}"
          targetURL: "https://argocd.example.com/applications/{{.app.metadata.name}}"

    template.github-commit-status-failure: |
      github:
        status:
          state: failure
          label: "argocd/{{.app.metadata.name}}"
          targetURL: "https://argocd.example.com/applications/{{.app.metadata.name}}"
  ```
- **Dependencies**: Step 2.3 (ArgoCD with Notifications controller)
- **Risk**: Medium — misconfigured templates cause notification spam or silence.
  - Mitigation: Test with a single app first. Add rate limiting annotations.

#### Step 5.2: GitHub Actions Deployment Status

- **Action**: Add GitHub commit status updates in the CI workflow for build phases
  (two-phase: CI reports immediately, ArgoCD reports async).
- **File**: `.github/workflows/deploy-on-tag.yaml` (update)
- **Dependencies**: Step 3.5
- **Risk**: Low

#### Step 5.3: Kargo Promotion Notifications

- **Action**: Configure event forwarding for Kargo promotions to Slack. If native Kargo
  notification support is limited, use `kubewatch` or a custom controller to bridge
  Kargo Kubernetes events to Slack.
- **File**: `gitops/kargo/install/kargo-values.yaml` (update)
- **Dependencies**: Step 4.1
- **Risk**: Medium — Kargo notification support varies by version.

---

### Phase 6: Security Hardening

**Goal**: Apply defense-in-depth security measures across the pipeline.

**Estimated duration**: 3–5 days

#### Step 6.1: External Secrets Operator

- **Action**: Install ESO via Helm. Configure a ClusterSecretStore pointing to AWS
  Secrets Manager via IRSA.
- **File**: `gitops/external-secrets/cluster-secret-store.yaml`
- **Manifest**:
  ```yaml
  apiVersion: external-secrets.io/v1beta1
  kind: ClusterSecretStore
  metadata:
    name: aws-secrets-manager
  spec:
    provider:
      aws:
        service: SecretsManager
        region: us-east-1
        auth:
          jwt:
            serviceAccountRef:
              name: external-secrets-sa
              namespace: external-secrets
  ```
- **Dependencies**: Step 1.5 (IAM), Step 1.6 (Secrets Manager)
- **Risk**: High — ESO misconfiguration exposes secrets or causes pod failures.
  - Mitigation: Test with a non-sensitive dummy secret first. Set `refreshInterval: 1h`.

#### Step 6.2: Kubernetes RBAC

- **Action**: Create namespace-scoped roles; each ServiceAccount can only access
  its own namespace resources. Developers get read-only access to staging/prod,
  read-write to dev.
- **Dependencies**: Step 1.3
- **Risk**: Medium — overly restrictive RBAC breaks deployments.
  - Mitigation: Start permissive in dev, tighten progressively. Audit with `kubectl auth can-i --list`.

#### Step 6.3: Network Policies

- **Action**: Create NetworkPolicies with default-deny ingress per namespace, allowing
  only necessary traffic. Embed in the Helm library chart.
- **File**: `helm/library/templates/_networkpolicy.tpl`
- **Dependencies**: Step 1.3 (CNI that supports NetworkPolicy, e.g., Calico)
- **Risk**: High — incorrect policies break inter-service communication.
  - Mitigation: Deploy in audit/log mode first. Switch to `deny` after validation.

#### Step 6.4: Image Verification Policy (Kyverno)

- **Action**: Install Kyverno and create a ClusterPolicy that verifies Cosign image
  signatures before allowing pod creation in `dev`, `staging`, and `prod` namespaces.
- **File**: `gitops/kyverno/verify-image-policy.yaml`
- **Manifest**:
  ```yaml
  apiVersion: kyverno.io/v1
  kind: ClusterPolicy
  metadata:
    name: verify-image-signatures
  spec:
    validationFailureAction: Audit   # → change to Enforce after validation
    background: false
    rules:
      - name: verify-cosign-signature
        match:
          any:
            - resources:
                kinds: [Pod]
                namespaces: [dev, staging, prod]
        verifyImages:
          - imageReferences:
              - "<account>.dkr.ecr.<region>.amazonaws.com/*"
            attestors:
              - entries:
                  - keyless:
                      issuer: "https://token.actions.githubusercontent.com"
                      subject: "https://github.com/<org>/CICD-demo/*"
  ```
- **Dependencies**: Step 3.3 (Cosign signing)
- **Risk**: High — enforcement blocks all deployments if misconfigured.
  - Mitigation: Start with `Audit`. Promote to `Enforce` after confirming all images pass.

#### Step 6.5: CI Pipeline Security Hardening

- **Action**:
  - Pin all GitHub Action versions to SHA (not tags)
  - Add `permissions` block with minimal scopes on every job
  - Enable branch protection: require PR reviews, status checks, no force push
  - Scan Dockerfiles with Hadolint
  - Scan images with Trivy before push (critical CVEs block; high CVEs warn)
  - Run `terraform plan` with OPA policy checks
- **File**: All workflow files in `.github/workflows/`
- **Dependencies**: Phase 3
- **Risk**: Medium

---

### Phase 7: Testing Strategy and Validation

**Goal**: Ensure the entire pipeline works end-to-end with automated tests.

**Estimated duration**: 1 week

#### Step 7.1: Unit Tests for Scripts

- **Action**: Write BATS tests for `detect-affected-service.sh` and
  `bump-helm-values.sh` (valid tags, invalid tags, missing services, idempotency).
- **File**: `scripts/tests/`
- **Dependencies**: Steps 3.1, 3.4
- **Risk**: Low

#### Step 7.2: Helm Chart Tests

- **Action**: Add `helm lint`, `helm template` golden-file tests, and `helm test`
  in-cluster connection tests. Use `chart-testing` (ct) for automated PR validation.
- **File**: `helm/charts/*/templates/tests/`
- **Dependencies**: Step 2.2
- **Risk**: Low

#### Step 7.3: Integration Tests for CI Pipeline

- **Action**: Create a test workflow that:
  1. Creates a test tag on a feature branch
  2. Validates the workflow triggers correctly
  3. Builds and pushes to a test ECR repository
  4. Verifies image signature
  5. Verifies Helm values were updated
- **File**: `.github/workflows/test-pipeline.yaml`
- **Dependencies**: Phase 3
- **Risk**: Medium — test workflows consume CI minutes and ECR storage.

#### Step 7.4: E2E Promotion Test (Manual Runbook)

- **Action**: Document and execute the full promotion flow:
  1. Push a tag → CI builds and pushes image
  2. ArgoCD syncs dev
  3. Kargo promotes to staging after dev health check
  4. Manual approval triggers prod promotion
  5. Verify Slack notifications at each stage
  6. Verify GitHub commit statuses
- **File**: `docs/e2e-test-runbook.md`
- **Dependencies**: Phases 1–6
- **Risk**: Medium — E2E tests are slow and flaky.
  - Mitigation: Run full E2E weekly; use shorter smoke tests for daily validation.

#### Step 7.5: Failure Scenario Testing

- **Action**: Test failure scenarios:
  - Tag a nonexistent service → CI fails with clear error
  - Push a broken image → ArgoCD shows Degraded, Kargo does NOT promote
  - Revoke ECR permissions → ArgoCD alerts, does not crash
  - Delete a pod in prod → HPA recreates, notification fires
- **File**: `docs/chaos-test-runbook.md`
- **Dependencies**: Phases 1–6
- **Risk**: Low (testing only)

---

## Dependency Graph

```mermaid
graph LR
    P1[Phase 1: Infrastructure] --> P2[Phase 2: Helm + ArgoCD]
    P2 --> P3[Phase 3: CI Pipeline]
    P2 --> P4[Phase 4: Kargo Promotion]
    P3 --> P5[Phase 5: Feedback Loop]
    P4 --> P5
    P1 --> P6[Phase 6: Security]
    P2 --> P6
    P3 --> P6
    P5 --> P7[Phase 7: Testing]
    P6 --> P7
```

Note: Phases 3 and 4 can run **in parallel** after Phase 2, shortening the critical path.
Phase 6 security tasks can be **interleaved** with other phases incrementally.

---

## Risks and Mitigations Summary

| # | Risk | Severity | Phase | Mitigation |
|---|------|----------|-------|------------|
| 1 | EKS OIDC misconfiguration breaks IRSA | High | 1 | Validate OIDC after apply; test with a sample pod |
| 2 | IAM over-permission | High | 1 | Least privilege; use IAM Access Analyzer |
| 3 | ArgoCD SSO lockout | Medium | 2 | Keep break-glass admin account |
| 4 | ApplicationSet template errors | Medium | 2 | Use `appset generate` to preview before applying |
| 5 | Cosign signing breaks deploy | High | 3 | Start as non-blocking; promote to blocking after validation |
| 6 | Git conflicts on values update | Medium | 3 | Rebase + retry logic (3 attempts) |
| 7 | Kargo promotes broken code | High | 4 | Comprehensive verification templates; manual approval for prod |
| 8 | Kargo version instability | Medium | 4 | Pin version; test in dev before upgrading |
| 9 | Notification spam | Medium | 5 | Rate limiting; separate Slack channels for info vs alerts |
| 10 | ESO secrets misconfiguration | High | 6 | Test with dummy secret; set refresh interval |
| 11 | NetworkPolicy breaks services | High | 6 | Audit mode first; validate with traffic analysis |
| 12 | Image policy blocks all pods | High | 6 | Audit mode first; exclude kube-system namespace |

---

## Success Criteria

- [ ] Git tag `<service>/v<semver>` triggers CI build for exactly that service
- [ ] No deployment occurs without a git tag
- [ ] Container images are signed and verified before admission to the cluster
- [ ] ArgoCD deploys to dev within 5 minutes of Helm values update
- [ ] Kargo automatically promotes from dev to staging after health check passes
- [ ] Kargo requires manual approval for prod promotion
- [ ] Slack notifications fire for: sync success, sync failure, health degraded, promotion events
- [ ] GitHub commit status reflects both CI build and deployment status
- [ ] No secrets stored in git (all via External Secrets Operator)
- [ ] RBAC enforces namespace isolation between environments
- [ ] All Helm charts pass `helm lint` and `helm template` validation
- [ ] CI scripts have 80%+ test coverage
- [ ] Full promotion flow (dev → staging → prod) completes successfully in E2E test

---

## Timeline Summary

| Phase | Duration | Can Start After |
|-------|----------|-----------------|
| Phase 1: Infrastructure | 1–2 weeks | Immediately |
| Phase 2: Helm + ArgoCD | 1 week | Phase 1 |
| Phase 3: CI Pipeline | 1 week | Phase 2 (ECR from Phase 1 is sufficient) |
| Phase 4: Kargo | 1 week | Phase 2 (parallel with Phase 3) |
| Phase 5: Feedback Loop | 3–5 days | Phases 3 + 4 |
| Phase 6: Security | 3–5 days | Incremental alongside Phases 1–5 |
| Phase 7: Testing | 1 week | Phases 1–6 |
| **Total (critical path)** | **~5–6 weeks** | |
