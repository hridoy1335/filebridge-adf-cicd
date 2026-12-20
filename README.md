# FileBridge — Azure Data Factory Multi-Environment CI/CD

**FileBridge** is a production-grade CI/CD reference implementation for **Azure Data Factory (ADF)** using **GitHub Actions**. It ships a complete multi-environment delivery pipeline — automated validation and deployment to **DEV**, gated promotion to **QA**, and evidence-based release to **PROD** — all secured with **passwordless Azure OIDC authentication** (no stored secrets).

The demo workload is a parameterized ADF pipeline, `pl_copy_orders_to_adls`, that ingests orders CSV data over HTTP and lands it in ADLS Gen2 (`landing/orders/`), making the repo a realistic, end-to-end template for any data-factory GitOps setup.

---

## Table of Contents

* [Key Highlights](#key-highlights)
* [Solution Architecture](#solution-architecture)
* [Repository Structure](#repository-structure)
* [CI/CD Workflow](#cicd-workflow)
  * [Stage 1 — CI: Validate & Export (develop)](#stage-1--ci--validate--export-develop)
  * [Stage 2 — CD DEV: Automated Deployment](#stage-2--cd-dev-automated-deployment)
  * [Stage 3 — CD QA: Gated Promotion (main)](#stage-3--cd-qa--gated-promotion-main)
  * [Stage 4 — CD PROD: Evidence-Based Release (main)](#stage-4--cd-prod--evidence-based-release-main)
* [Security Model](#security-model)
* [The Demo Pipeline](#the-demo-pipeline)
* [Prerequisites & Setup](#prerequisites)
* [Usage](#usage)
* [Release Evidence Chain](#release-evidence-chain)
* [License](#license)

---

## Key Highlights

* **Artifact immutability across environments** — the exact ARM template produced by a DEV CI run (pinned to its commit SHA) is promoted unchanged through QA and PROD. Nothing is rebuilt after validation.
* **Passwordless deployments** — Azure login via GitHub Actions **OIDC federation** (`id-token: write` + `azure/login`). No client secrets ever touch the repository.
* **Evidence-based PROD releases** — PROD refuses to run unless a signed-off QA run produced a matching `qa-release-evidence.json` artifact that ties the CI run, QA run, source SHA, deployment status, and verification results together.
* **Defense in depth** — every workflow validates its own configuration (`set -euo pipefail`, required-variable checks), pre-validates ARM deployments with `az deployment group validate` before creating them, and verifies the deployed resources (pipeline presence, storage URL) **after** deployment.
* **Least-privilege permissions** — workflows request only `contents: read` (+ `actions: read` / `id-token: write` where needed), use `persist-credentials: false` checkout, and are guarded by per-environment concurrency groups.
* **GitHub Environments** — `dev`, `qa`, and `prod` GitHub environments with environment-scoped variables and optional approval gates.

---

## Solution Architecture

**End-to-end delivery flow**

![FileBridge CI/CD architecture](docs/architecture-cicd.svg)

*The same SHA-pinned ARM artifact is validated once in CI, deployed automatically to DEV, promoted manually to QA, and released to PROD only after the QA evidence chain is verified.*

The pipeline that gets deployed in each environment copies orders CSV data from an HTTP source into the environment's ADLS Gen2 landing zone:

![FileBridge data pipeline flow](docs/data-flow.svg)

---

## Repository Structure

```
filebridge-adf-cicd/
├── .github/
│   └── workflows/
│       ├── adf-ci.yml             # Validate ADF & export ARM template (develop)
│       ├── adf-cd.yml             # Auto-deploy ARM to DEV (triggered by CI)
│       ├── adf-cd-qa.yml          # Promote DEV artifact to QA (manual, main)
│       ├── adf-cd-prod.yml        # Release QA-verified artifact to PROD (manual, main)
│       └── azure-oidc-test.yml    # Verify OIDC identity & ADF access per environment
├── adf/                           # ADF source-controlled resources
│   ├── dataset/                  #   ds_orders_adls_csv, ds_orders_http_csv
│   ├── factory/                  #   Factory definition (adf-filebridge-dev)
│   ├── linkedService/            #   ls_adls_gen2_landing, ls_http_orders_source
│   ├── pipeline/                 #   pl_copy_orders_to_adls
│   └── publish_config.json       #   Publish branch settings (adf_publish)
├── build/                        # npm wrapper around @microsoft/azure-data-factory-utilities
│   ├── package.json
│   └── package-lock.json
├── docs/                         # Diagrams used in this README
│   ├── architecture-cicd.svg     #   CI/CD multi-environment architecture
│   └── data-flow.svg             #   pl_copy_orders_to_adls data flow
└── sample-data/
    └── orders.csv                # Sample source data for the demo pipeline
```

---

## CI/CD Workflow

### Stage 1 — CI: Validate & Export (develop)

**Workflow:** `FileBridge - ADF CI` (`.github/workflows/adf-ci.yml`)
**Trigger:** push to `develop` touching `adf/**`, `build/**`, or the workflow itself (plus manual dispatch)

1. Verifies build configuration (subscription, resource group, factory name, ADF root folder)
2. Installs Node.js dependencies (`npm ci`)
3. **Validates all ADF resources** against the live DEV factory via `@microsoft/azure-data-factory-utilities`
4. **Exports the ARM template** (`ARMTemplateForFactory.json` + `ARMTemplateParametersForFactory.json`)
5. Verifies the generated templates are non-empty and uploads them as an artifact named
   `filebridge-adf-arm-<commit-sha>` (14-day retention)

### Stage 2 — CD DEV: Automated Deployment

**Workflow:** `FileBridge - ADF CD DEV` (`.github/workflows/adf-cd.yml`)
**Trigger:** successful completion of the CI workflow on `develop` (`workflow_run`)

1. Downloads the ARM artifact **from the exact CI run** (pinned to `head_sha`) — the deployed bits are guaranteed to match the validated bits
2. Logs in to Azure with OIDC and re-verifies the authenticated subscription
3. Runs `az deployment group validate` (what-if-style preflight) before deploying
4. Deploys with `az deployment group create` (Incremental mode)
5. Verifies the deployment reached `Succeeded` and that the pipeline and DEV storage URL actually exist in Azure

### Stage 3 — CD QA: Gated Promotion (main)

**Workflow:** `FileBridge - ADF CD QA` (`.github/workflows/adf-cd-qa.yml`)
**Trigger:** manual dispatch from `main`, taking the **DEV CI run ID** as input

1. Calls the GitHub API to prove the referenced CI run was **successful**, came from `develop`, and ran `adf-ci.yml`
2. Verifies the CI-tested commit **is an ancestor of `main`** (`git merge-base --is-ancestor`) — only merged work can be promoted
3. Downloads the **exact same ARM artifact** by source SHA — no rebuild, no drift
4. Validates and deploys it to the QA factory (separate OIDC identity, resource group, and storage account)
5. Verifies deployment state and deployed resources
6. Generates and uploads **`qa-release-evidence.json`** — a machine-readable record of the CI run, source SHA, QA deployment, and verification results

### Stage 4 — CD PROD: Evidence-Based Release (main)

**Workflow:** `FileBridge - ADF CD PROD` (`.github/workflows/adf-cd-prod.yml`)
**Trigger:** manual dispatch from `main`, taking the **CI run ID** and **QA run ID** as inputs

This is the most guarded workflow in the chain. Before touching Azure it verifies:

* The CI run is a **successful, completed DEV CI run** from `develop`
* The QA run is a **successful, completed QA deployment** from `main`
* The QA run contained exactly one successful `Promote DEV Artifact to QA` job
* The QA run uploaded an **unexpired** `filebridge-qa-evidence-<qa_run_id>` artifact
* The evidence file **matches** the selected CI run, QA run, source SHA, expected QA resource group / factory / storage account, deployment status `Succeeded`, and pipeline verification `passed`
* The CI ARM artifact exists, is unexpired, and contains a pipeline resource
* Both release commits are ancestors of the current `main`

Only then does it log in to PROD with the PROD OIDC identity, validate, deploy, and verify — using the **same ARM artifact that passed DEV validation and QA testing**.

---

## Security Model

| Control | Implementation |
| --- | --- |
| Azure authentication | GitHub Actions **OIDC federation** — no client secrets stored anywhere |
| Identity verification | Every deployment asserts the authenticated client ID, tenant, subscription, and `servicePrincipal` type before proceeding |
| Workflow permissions | Least-privilege (`contents: read`, `id-token: write` only where OIDC is used) |
| Checkout hardening | `persist-credentials: false` — no Git credentials leak into later steps |
| Environment isolation | Per-environment GitHub environments (`dev` / `qa` / `prod`) with scoped variables, resource groups, factories, storage accounts, and federated identities |
| Release integrity | SHA-pinned artifacts + QA evidence verification; PROD deploys only QA-verified bits |
| Shell hardening | `set -euo pipefail`, strict input validation (run IDs must be digits), required-variable checks with clear errors |
| Concurrency | Per-environment concurrency groups prevent overlapping deployments |
| Config injection | Environment-specific values (factory name, storage URL) are passed as ARM parameters at deploy time — the templates stay environment-neutral |

A standalone utility workflow, **`FileBridge - Azure OIDC Verification`** (`azure-oidc-test.yml`), lets you verify the OIDC identity, tenant, subscription, and Data Factory access for any environment on demand.

---

## The Demo Pipeline

`pl_copy_orders_to_adls` is a parameterized copy pipeline:

| Parameter | Default | Purpose |
| --- | --- | --- |
| `p_sourceFileName` | `orders.csv` | Source file in the HTTP dataset |
| `p_targetContainer` | `landing` | Destination ADLS Gen2 container |
| `p_targetDirectory` | `orders` | Destination directory |
| `p_targetFileName` | `orders.csv` | Destination file name |

It reads delimited text over HTTP (`ls_http_orders_source` → `ds_orders_http_csv`), applies a tabular translator with type conversion, and writes to ADLS Gen2 (`ls_adls_gen2_landing` → `ds_orders_adls_csv`) with quoted output. See `sample-data/orders.csv` for the source data shape.

---

## Prerequisites

* An Azure subscription with **three Data Factories** (DEV, QA, PROD) and **three ADLS Gen2 storage accounts** with a `landing` container
* A GitHub repository with **environments** named `dev`, `qa`, and `prod` (add approval reviewers to `qa`/`prod` as desired)
* For each environment, a **Microsoft Entra app registration** with a **federated credential** trusting `repo:<owner>/<repo>:ref:refs/heads/<branch>` (develop for DEV, main for QA/PROD)
* The app registrations need an Azure RBAC role (e.g. **Contributor**) scoped to their environment's resource group
* ADF configured for **Git integration** with this repository (the `adf/` folder holds the exported resources; `adf_publish` is the publish branch per `publish_config.json`)

### Required environment variables

Set these as **GitHub environment variables** (not secrets) for each of `dev`, `qa`, and `prod`:

| Variable | Example |
| --- | --- |
| `AZURE_CLIENT_ID` | OIDC app registration client ID for that environment |
| `AZURE_TENANT_ID` | Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `AZURE_RESOURCE_GROUP` | e.g. `rg-filebridge-qa` |
| `ADF_NAME` | e.g. `adf-filebridge-qa` |
| `ADLS_ACCOUNT_NAME` | e.g. `stfilebridgeqa` |

---

## Usage

1. **Develop:** create a feature branch, make ADF changes (via the ADF Studio Git integration), and open a PR into `develop`
2. **DEV:** merge into `develop` — CI validates and exports the ARM template, then CD DEV deploys it automatically
3. **QA:** merge `develop` into `main`, then run **FileBridge - ADF CD QA** from `main` and pass the successful DEV CI run ID (found in the Actions run URL)
4. **PROD:** once QA is verified, run **FileBridge - ADF CD PROD** from `main` with the same CI run ID **and** the successful QA run ID

> Tip: run **FileBridge - Azure OIDC Verification** first when setting up a new environment to confirm the federated identity works before attempting deployments.

---

## Release Evidence Chain

Every PROD release is backed by an auditable chain:

```
CI run (develop, SHA-pinned ARM artifact)
   └── DEV deployment (verified)
         └── QA deployment (exact same artifact, verified)
               └── qa-release-evidence.json (machine-verifiable record)
                     └── PROD deployment (evidence-verified, same artifact)
```

The PROD workflow independently re-validates every link in this chain against the GitHub API and the evidence artifact before deploying — if any link is broken, expired, or mismatched, the release stops.

---

## License

This project is provided as a reference implementation. Adapt it freely for your own ADF CI/CD setups.
