# FileBridge — Azure Data Factory CI/CD

[![ADF CI](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-ci.yml/badge.svg?branch=develop)](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-ci.yml)
[![QA CD](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-qa.yml/badge.svg)](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-qa.yml)
[![PROD CD](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-prod.yml/badge.svg)](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-prod.yml)

**A release-controlled Azure Data Factory deployment project using GitHub Actions, ARM templates, GitHub Environments, and Azure OpenID Connect (OIDC).**

FileBridge demonstrates how to validate Azure Data Factory (ADF) JSON resources, export a commit-addressed ARM deployment artifact, promote that exact artifact through QA and Production, and verify the deployed ADF resources without rebuilding the deployment package for each environment.

> **Implementation scope:** The current repository contains one CI workflow and two CD workflows. The DEV lane validates and exports ADF resources; QA and PROD are deployment targets. There is currently no separate `adf-cd-dev.yml` workflow.

---

## Contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [ADF data flow](#adf-data-flow)
- [Repository structure](#repository-structure)
- [Technology stack](#technology-stack)
- [Environment and release model](#environment-and-release-model)
- [CI/CD workflow details](#cicd-workflow-details)
- [GitHub environment configuration](#github-environment-configuration)
- [Azure and GitHub prerequisites](#azure-and-github-prerequisites)
- [Deployment runbook](#deployment-runbook)
- [Validation and evidence](#validation-and-evidence)
- [Security design](#security-design)
- [Troubleshooting](#troubleshooting)
- [Operational notes and current limitations](#operational-notes-and-current-limitations)

---

## Project overview

FileBridge is a small but end-to-end ADF release engineering project. It uses a sample orders CSV file to demonstrate deployment of ADF pipeline resources to separate QA and PROD environments.

| Area | Implementation |
|---|---|
| Source control | GitHub (`develop` and `main` branches) |
| Data integration | Azure Data Factory |
| Source | Public CSV hosted in this repository and read over HTTP |
| Processing | ADF Copy activity |
| Destination | Azure Data Lake Storage Gen2 (ADLS Gen2) |
| Deployment package | ADF-generated ARM template and parameter file |
| CI | GitHub Actions + Microsoft ADF Utilities |
| CD | GitHub Actions + Azure CLI ARM deployments |
| Authentication | Azure service principal using GitHub OIDC federation |
| Environment isolation | GitHub Environments: `dev`, `qa`, and `prod` |
| Release evidence | QA evidence JSON artifact linked to the source CI run |

### ADF resources

The current ADF implementation includes:

| Resource | Name | Purpose |
|---|---|---|
| Pipeline | `pl_copy_orders_to_adls` | Orchestrates the orders file copy |
| Copy activity | `copy_orders_http_to_adls` | Reads delimited text over HTTP and writes to ADLS Gen2 |
| Source linked service | `ls_http_orders_source` | Connects to `raw.githubusercontent.com` using anonymous HTTP access |
| Destination linked service | `ls_adls_gen2_landing` | Connects to the environment-specific ADLS Gen2 endpoint |
| Source dataset | `ds_orders_http_csv` | Parameterized HTTP delimited-text dataset |
| Destination dataset | `ds_orders_adls_csv` | Parameterized ADLS Gen2 delimited-text dataset |

The sample fixture is [`sample-data/orders.csv`](sample-data/orders.csv). It currently contains **10 order records** plus a header row. The completed PROD smoke test was manually triggered in ADF Studio and the destination storage was checked for the 10 records.

---

## Architecture

### Release architecture

```mermaid
flowchart TD
    A[ADF JSON changes] --> B[Push to develop]
    B --> C[GitHub Actions: ADF CI]
    C --> D[ADF Utilities validation]
    D --> E[Export ARM template and parameters]
    E --> F[Upload artifact keyed by source commit SHA]
    F --> G[Merge source commit into main]
    G --> H[Manual QA CD with ci_run_id]
    H --> I[Validate CI run, commit ancestry, and artifact]
    I --> J[Download exact CI artifact]
    J --> K[Azure OIDC login to QA]
    K --> L[ARM validate and incremental deployment]
    L --> M[Verify QA deployment and ADF resources]
    M --> N[Create and upload QA release evidence]
    N --> O[Manual PROD CD with ci_run_id and qa_run_id]
    O --> P[Verify QA evidence and original CI artifact]
    P --> Q[Azure OIDC login to PROD]
    Q --> R[ARM validate and incremental deployment]
    R --> S[Verify PROD deployment and ADF resources]
    S --> T[Manual runtime test in ADF Studio]
    T --> U[Verify records in PROD ADLS Gen2]
```

### Data flow

```mermaid
flowchart LR
    A[orders.csv<br/>Public raw GitHub URL] --> B[ls_http_orders_source]
    B --> C[ds_orders_http_csv]
    C --> D[pl_copy_orders_to_adls]
    D --> E[copy_orders_http_to_adls]
    E --> F[ds_orders_adls_csv]
    F --> G[ls_adls_gen2_landing]
    G --> H[ADLS Gen2<br/>landing / orders]
```

### Environment responsibilities

| Environment lane | Branch / trigger | Responsibility |
|---|---|---|
| DEV / CI | Push to `develop`, or manual CI dispatch | Validate ADF JSON and export the release artifact using the DEV factory configuration |
| QA | Manual dispatch from `main` | Download the selected CI artifact, deploy it to QA, verify deployment resources, and publish QA evidence |
| PROD | Manual dispatch from `main` | Verify the selected CI and QA runs, validate QA evidence, download the same CI artifact, and deploy it to PROD |

The CI workflow uses the `dev` GitHub Environment for its factory configuration. It does not perform an automated DEV ARM deployment in the current implementation.

---

## ADF data flow

The pipeline copies a delimited-text orders file from the repository's raw GitHub endpoint to an ADLS Gen2 landing location.

**Source configuration**

- Linked service: `ls_http_orders_source`
- Base URL: `https://raw.githubusercontent.com/`
- Authentication: Anonymous
- Dataset: `ds_orders_http_csv`
- Source file parameter: `orders.csv`
- Relative URL is assembled from the repository path and dataset file-name parameter.

**Pipeline configuration**

- Pipeline: `pl_copy_orders_to_adls`
- Activity: `copy_orders_http_to_adls`
- Activity type: Copy
- Source format: Delimited text
- Pipeline parameters:
  - `p_sourceFileName` — defaults to `orders.csv`
  - `p_targetContainer` — defaults to `landing`
  - `p_targetDirectory` — defaults to `orders`
  - `p_targetFileName` — defaults to `orders.csv`

**Destination configuration**

- Linked service: `ls_adls_gen2_landing`
- Dataset: `ds_orders_adls_csv`
- Storage protocol: Azure Blob File System (ADLS Gen2)
- Default logical destination: container `landing`, directory `orders`
- The linked-service URL is overridden during QA and PROD ARM deployment using each environment's `ADLS_ACCOUNT_NAME` value.

The source file is a demonstration fixture, not a production business system. It is publicly readable and should not contain confidential or personal data.

---

## Repository structure

```text
filebridge-adf-cicd/
├── .github/
│   └── workflows/
│       ├── adf-ci.yml
│       ├── adf-cd-qa.yml
│       └── adf-cd-prod.yml
├── adf/
│   ├── factory/
│   │   └── adf-filebridge-dev.json
│   ├── linkedService/
│   │   ├── ls_http_orders_source.json
│   │   └── ls_adls_gen2_landing.json
│   ├── dataset/
│   │   ├── ds_orders_http_csv.json
│   │   └── ds_orders_adls_csv.json
│   └── pipeline/
│       └── pl_copy_orders_to_adls.json
├── build/
│   ├── package.json
│   └── package-lock.json
├── sample-data/
│   └── orders.csv
├── .gitignore
└── README.md
```

Generated ARM deployment output is stored in the GitHub Actions artifact. The `artifacts/` directory is ignored by Git and is not committed as generated build output.

---

## Technology stack

| Technology | Usage |
|---|---|
| Azure Data Factory | Pipeline, linked services, datasets, and ARM export |
| Azure Data Lake Storage Gen2 | Landing destination for copied orders data |
| Azure Resource Manager | Parameterized, incremental resource deployment |
| Azure CLI | Deployment validation, deployment execution, and resource verification |
| Azure Login GitHub Action | OIDC-based authentication to Azure |
| GitHub Actions | CI, controlled promotion, and deployment orchestration |
| GitHub Environments | Environment-scoped configuration and deployment controls |
| GitHub Actions artifacts | Transfer of ARM templates and QA release evidence between workflow runs |
| Node.js 20 | CI runtime for ADF Utilities |
| `@microsoft/azure-data-factory-utilities` 1.0.3 | ADF validation and ARM template export |
| Bash and `jq` | Workflow validation, GitHub API checks, and JSON evidence verification |

---

## Environment and release model

### Branch model

- `develop` is the CI validation and ARM export branch.
- `main` is the controlled release branch used to start QA and PROD deployment workflows.
- QA and PROD workflows are manual and require `github.ref == refs/heads/main`.
- Before QA promotion, the selected CI source commit must be included in `main`.

### Artifact promotion

The CI workflow publishes an artifact named:

```text
filebridge-adf-arm-<source-commit-sha>
```

QA downloads this exact artifact from the selected CI workflow run. QA does not rebuild the ADF package.

After deployment and resource verification, QA publishes:

```text
filebridge-qa-evidence-<qa-workflow-run-id>
```

PROD checks the selected QA run and its evidence, then downloads the original ARM artifact from the original CI run. This ties the QA verification to the exact CI artifact selected for PROD.

**Artifact retention:** Both CI ARM artifacts and QA evidence artifacts are configured for 14 days. Complete promotion while both artifacts remain available and unexpired.

---

## CI/CD workflow details

### 1. ADF CI — `adf-ci.yml`

**Triggers**

- Push to `develop` when files under `adf/**`, `build/**`, or `.github/workflows/adf-ci.yml` change.
- Manual `workflow_dispatch`.

**Main steps**

1. Check out the source repository.
2. Set up Node.js 20.
3. Validate required DEV environment variables and ADF build paths.
4. Install the locked npm dependencies using `npm ci`.
5. Run ADF Utilities validation.
6. Export the ARM template and parameter file.
7. Verify the generated files exist.
8. Upload the ARM output as a commit-addressed artifact.

**Output artifact**

```text
filebridge-adf-arm-${GITHUB_SHA}
```

### 2. QA CD — `adf-cd-qa.yml`

**Trigger:** Manual `workflow_dispatch` from `main`.

**Required input**

| Input | Description |
|---|---|
| `ci_run_id` | Successful DEV CI workflow run that produced the ARM artifact to promote |

**Main steps**

1. Validate that the selected CI run completed successfully, came from `develop`, and used `.github/workflows/adf-ci.yml`.
2. Confirm the CI source commit is included in `main`.
3. Download the ARM artifact named from the CI run's source commit SHA.
4. Verify the ARM template and parameter file.
5. Authenticate to Azure QA using OIDC.
6. Verify the Azure service principal, tenant, and subscription.
7. Validate and deploy the ARM template in Incremental mode to the QA resource group.
8. Verify the ARM deployment state, expected ADF pipeline, and QA ADLS linked-service URL.
9. Generate `qa-release-evidence.json` and upload it as a workflow artifact.

**Output evidence artifact**

```text
filebridge-qa-evidence-${GITHUB_RUN_ID}
```

The QA evidence JSON records the source CI run ID and SHA, source artifact name, QA run ID and commit SHA, QA target identifiers, deployment status, and the workflow's ADF resource-verification result.

The current PROD evidence validator is configured to expect the QA target resource group `rg-filebridge-qa`, Data Factory `adf-filebridge-qa`, and storage account `stfilebridgeqa` (URL: `https://stfilebridgeqa.dfs.core.windows.net/`). Keep these expected values aligned if the QA environment is renamed.

### 3. PROD CD — `adf-cd-prod.yml`

**Trigger:** Manual `workflow_dispatch` from `main`.

**Required inputs**

| Input | Description |
|---|---|
| `ci_run_id` | Original successful DEV CI run that produced the ARM artifact |
| `qa_run_id` | Successful QA CD run that uploaded the QA release evidence artifact |

**Main steps**

1. Validate both run IDs and required PROD configuration.
2. Verify the selected DEV CI run's workflow path, branch, completion status, and conclusion.
3. Verify the selected QA run's workflow path, branch, completion status, and conclusion.
4. Confirm the source and QA commits are included in the current `main` history.
5. Confirm the QA deployment job succeeded.
6. Check that the QA evidence artifact and original CI ARM artifact exist and are not expired.
7. Download and validate the QA evidence JSON against the selected CI and QA runs.
8. Download the original ARM artifact from the CI run and verify the template and parameter file.
9. Authenticate to Azure PROD using OIDC and verify the authenticated service principal, tenant, and subscription.
10. Validate and deploy the same ARM artifact to PROD in Incremental mode.
11. Verify the deployment status, expected ADF pipeline, and PROD ADLS linked-service URL.
12. Write a production release summary to the GitHub Actions run summary.

---

## GitHub environment configuration

Create these GitHub Environments in the repository settings:

- `dev`
- `qa`
- `prod`

The workflows read the following values from **Environment variables** (`vars.*`). Use values for the matching Azure environment.

### DEV environment variables

| Variable | Purpose |
|---|---|
| `AZURE_SUBSCRIPTION_ID` | Subscription containing the DEV ADF resource |
| `AZURE_RESOURCE_GROUP` | DEV resource group |
| `ADF_NAME` | DEV Data Factory name; the current source factory definition is `adf-filebridge-dev` |

### QA environment variables

| Variable | Purpose |
|---|---|
| `AZURE_CLIENT_ID` | QA deployment service principal application/client ID |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | QA Azure subscription ID |
| `AZURE_RESOURCE_GROUP` | QA resource group |
| `ADF_NAME` | QA Data Factory name |
| `ADLS_ACCOUNT_NAME` | QA ADLS Gen2 storage account name, without the DNS suffix |

### PROD environment variables

| Variable | Purpose |
|---|---|
| `AZURE_CLIENT_ID` | PROD deployment service principal application/client ID |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | PROD Azure subscription ID |
| `AZURE_RESOURCE_GROUP` | PROD resource group |
| `ADF_NAME` | PROD Data Factory name |
| `ADLS_ACCOUNT_NAME` | PROD ADLS Gen2 storage account name, without the DNS suffix |

Do not put actual secrets, credentials, subscription identifiers, or other environment-specific values in this README. The workflow configuration expects the names above; populate the values in the corresponding GitHub Environment.

---

## Azure and GitHub prerequisites

Before running the release workflows, configure the following:

1. An Azure subscription with the target resource groups, Data Factory instances, and ADLS Gen2 storage accounts available for the environments.
2. A GitHub repository with `develop` and `main` branches and the ADF definitions in the expected folder structure.
3. GitHub Environments named `dev`, `qa`, and `prod`, with the variables listed above.
4. QA and PROD Microsoft Entra service principals configured for GitHub OIDC federation. The corresponding GitHub Actions deployment jobs require `id-token: write`.
5. Appropriate Azure RBAC permissions for each deployment identity to validate and deploy ARM resources to its target resource group.
6. Appropriate data-plane permissions for the ADF managed identity to write to the target ADLS Gen2 location when the pipeline executes.
7. GitHub Actions enabled for the repository and permission to read workflow artifacts across runs.

The workflows use `azure/login@v3` with OIDC. They do not require a long-lived Azure client secret in GitHub Actions. Configure each federated credential to trust only the intended repository and GitHub Environment subject, and keep deployment permissions scoped to the corresponding environment.

---

## Deployment runbook

### Step 1 — Build and validate the release artifact

1. Commit ADF definition changes to `develop`.
2. Push to GitHub and open **Actions → FileBridge - ADF CI**.
3. Wait for the CI run to complete successfully.
4. Open the run's **Artifacts** section and confirm an artifact named `filebridge-adf-arm-<source-commit-sha>` exists.
5. Copy the numeric workflow run ID from the run URL. This is the `ci_run_id` used by the QA workflow.

### Step 2 — Promote the artifact to QA

1. Ensure the CI source commit has been merged into `main`.
2. Open **Actions → FileBridge - ADF CD QA**.
3. Select **Run workflow** and choose `main` as the branch.
4. Enter the successful CI workflow run ID in `ci_run_id`.
5. Start the workflow and wait for it to complete successfully.
6. Confirm the QA run contains `filebridge-qa-evidence-<qa-run-id>`.
7. Copy the numeric QA workflow run ID. This is the `qa_run_id` used by PROD.

### Step 3 — Promote the QA-verified artifact to PROD

1. Open **Actions → FileBridge - ADF CD PROD**.
2. Select **Run workflow** and choose `main` as the branch.
3. Enter the original DEV CI run ID in `ci_run_id`.
4. Enter the successful QA deployment run ID in `qa_run_id`.
5. Start the workflow.
6. Review the run summary and confirm all verification steps and the ARM deployment completed successfully.

### Step 4 — Run the production data smoke test

1. Open the PROD Data Factory in Azure Portal and launch ADF Studio.
2. Open `pl_copy_orders_to_adls` and select **Trigger now**.
3. Check **Monitor → Pipeline runs** and confirm the run succeeded.
4. Inspect the PROD ADLS Gen2 landing location and verify the expected order records are present.

For the completed project run, the pipeline was manually triggered in PROD and the destination storage was checked; 10 records were present.

> **Run ID clarification:** `ci_run_id` and `qa_run_id` are numeric GitHub Actions workflow run IDs. They are not commit SHAs, pull request numbers, or artifact IDs.

---

## Validation and evidence

The release process applies checks at several points:

| Stage | Validation |
|---|---|
| CI | ADF Utilities validation succeeds; ARM template and parameter file are generated and non-empty |
| CI artifact | Artifact name is tied to the source commit SHA |
| QA eligibility | CI run is successful, completed, from `develop`, and its source commit is included in `main` |
| QA deployment | Exact CI artifact is downloaded; ARM deployment reaches `Succeeded` |
| QA resources | Expected pipeline exists and QA linked service points to the configured QA storage account |
| QA evidence | Evidence is uploaded and records the selected CI release and QA deployment metadata |
| PROD eligibility | CI and QA workflow runs, commit ancestry, QA deployment job, and both artifacts are checked |
| PROD evidence | QA evidence must match the selected CI run, CI source SHA, QA run, and expected QA target metadata |
| PROD deployment | Original CI ARM artifact is validated and deployed; deployment reaches `Succeeded` |
| PROD resources | Expected pipeline exists and linked service points to the configured PROD storage account |
| Runtime smoke test | A manual ADF pipeline run succeeds and the expected records are visible in PROD storage |

The automated QA workflow verifies the ARM deployment and ADF resource configuration. The separate pipeline execution and storage-record check described above are manual post-deployment runtime validation steps in the current implementation.

---

## Security design

- **OIDC federation:** QA and PROD authenticate to Azure using GitHub-issued OIDC tokens rather than stored client secrets.
- **Environment separation:** Azure identifiers and deployment configuration are read from GitHub Environment variables.
- **Scoped workflow permissions:** deployment jobs request `id-token: write`; workflow artifact and repository access are restricted to the permissions needed by the jobs.
- **Release verification:** deployment workflows validate run identity, branch, workflow path, conclusion, commit ancestry, and artifact availability before Azure deployment.
- **Artifact traceability:** PROD verifies QA evidence and retrieves the original CI artifact instead of rebuilding a new package.
- **Deployment serialization:** QA and PROD workflows use concurrency groups to prevent overlapping deployments to the same target environment.
- **Sample-data handling:** the repository contains demonstration order data only. Do not place production or confidential data in `sample-data/`.

Apply least-privilege Azure RBAC and review GitHub Environment protection rules before using this pattern in a business-critical production subscription.

---

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| CI ARM artifact not found | Wrong CI run ID, artifact expired, or selected run did not publish the expected artifact | Open the CI run, confirm its conclusion and artifact name, then use a valid run ID. Re-run CI if the artifact expired. |
| QA evidence artifact not found | The selected QA run predates the evidence-upload step, or its artifact expired | Run the current QA workflow successfully and use the new QA run ID. Confirm the evidence artifact appears on that run. |
| Commit is not included in `main` | The selected CI source commit or QA workflow commit has not been merged into the current release branch | Merge the required commit into `main`, then start a new QA deployment from `main`. |
| OIDC or Azure login fails | Environment variables or federated credential configuration do not match the GitHub repository/environment | Check the relevant GitHub Environment values, the service principal federated credential, and the deployment job's `id-token: write` permission. |
| QA evidence does not match | The `ci_run_id` and `qa_run_id` do not represent the same promotion, or QA target metadata differs from the PROD validator's expected values | Use the CI run ID entered during that QA run and its matching successful QA run ID. Check the QA evidence JSON and target configuration. |
| ARM validation fails | Incorrect target resource configuration or an incompatible ARM template/parameter combination | Review the Azure deployment validation output, environment variables, and parameter overrides for factory name and ADLS URL. |
| ADF pipeline fails at runtime | Source URL, source file, linked service, dataset parameters, or destination permissions are incorrect | Review the ADF activity run details, linked-service connection, pipeline parameters, and ADLS Gen2 authorization. |

---

## Operational notes and current limitations

- **No separate DEV CD workflow:** `adf-ci.yml` validates and exports the ADF package using DEV factory configuration. QA and PROD are the automated ARM deployment stages in this repository.
- **Manual QA/PROD promotion:** both deployment workflows use `workflow_dispatch`; they do not automatically deploy after a merge.
- **QA runtime testing:** the QA workflow verifies the ARM deployment and expected ADF resources. It generates a QA evidence record from those checks; it does not itself start an ADF pipeline run and inspect copied data.
- **PROD runtime test:** the successful ADF pipeline execution and 10-record storage check were completed manually after deployment.
- **Public sample source:** the source linked service uses anonymous HTTP access to a raw GitHub file. This is suitable for a demonstration, not for sensitive production workloads.
- **Source branch reference:** the source dataset currently reads the `develop` branch fixture. For a production ingestion design, pin or version the source data rather than relying on a mutable branch path.
- **Artifact lifecycle:** CI and QA evidence artifacts are retained for 14 days. A promotion cannot succeed after a required artifact expires or is deleted.
- **Incremental deployment:** ARM deployment uses Incremental mode. Review resource-removal and rollback requirements separately; this workflow does not implement an automatic rollback procedure.
- **Infrastructure scope:** this repository focuses on ADF resource validation, packaging, and deployment. It is not a complete landing-zone, network, or subscription provisioning solution.

---

## Repository

- **GitHub:** [hridoy1335/filebridge-adf-cicd](https://github.com/hridoy1335/filebridge-adf-cicd)
- **CI workflow:** [ADF CI](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-ci.yml)
- **QA deployment workflow:** [QA CD](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-qa.yml)
- **PROD deployment workflow:** [PROD CD](https://github.com/hridoy1335/filebridge-adf-cicd/actions/workflows/adf-cd-prod.yml)

