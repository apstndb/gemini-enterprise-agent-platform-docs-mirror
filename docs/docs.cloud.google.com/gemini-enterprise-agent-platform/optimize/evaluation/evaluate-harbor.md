---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor
title: Evaluate agents in Harbor sandboxes
description: Evaluate agents on multi-step tasks in isolated Harbor sandboxes on Gemini platform using deterministic verifiers and trajectory autoraters.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

You can use environment-based evaluation in the [Gen AI evaluation service](https://docs.cloud.google.com/gemini/platform/models/evaluation) on Gemini platform to evaluate agents on multi-step tasks inside isolated containers powered by [Harbor](https://harborframework.com/) `0.23.0` , an open-source sandbox framework. Gemini platform runs your tasks on ephemeral Batch Compute Engine VMs in your own Google Cloud project, writes raw trajectories and logs to Cloud Storage, and grades both the final environment state (with deterministic verifier scripts) and the agent's execution trajectory (with built-in or custom trajectory autoraters). Preview includes the `antigravity-cli` harness (a command-line program that runs the model) for shell, file, skill, and coding tasks.

Use Harbor evaluation for the following workloads:

- **Stateful multi-step tasks** : Test agents that run shell commands, manipulate files, install dependencies, edit repositories, and invoke skills across turns.
- **Deterministic plus rubric scoring** : Combine task-level verifier scripts ( `tests/test.sh` ) with built-in or custom trajectory autoraters (LLM-based judge metrics), including the optional `coding_quality_v1` metric for coding tasks.
- **Reproducible comparisons** : Pin immutable dataset revisions to compare models, thinking levels, or instruction changes (such as `SKILL.md` ablations) side by side.

For an overview of all agent evaluation methods, see [Evaluate your agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-agents) . This document covers ephemeral Harbor sandboxes for offline agent evaluation; for runtime sandboxes attached to deployed agents, see [Sandboxes overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sandbox) .

## Supported interfaces

Harbor evaluation is available in the `v1beta1` REST API (not in `v1` ) and in the Google Cloud console. If the **Datasets** tab doesn't appear on the **Evaluation** page, use the REST API. The Python SDK ( `agentplatform` module in `google-cloud-aiplatform` version `2.11.0` or later, not `vertexai` ) supports dataset import only. Google Cloud CLI (gcloud CLI) and Terraform aren't supported.

The following table lists the Harbor evaluation operations that each interface supports:

| Operation                                            | Google Cloud console                    | REST ( `v1beta1` )    | Python SDK ( `agentplatform` )        |
|------------------------------------------------------|-----------------------------------------|-----------------------|---------------------------------------|
| Import or overwrite dataset                          | Supported                               | Supported             | Supported (version `2.11.0` or later) |
| Version dataset (revisions)                          | Supported (automatic on create or edit) | Supported             | Not supported in version `2.11.0`     |
| Create and run evaluation                            | Supported (12 models)                   | Supported (12 models) | Not supported in version `2.11.0`     |
| Custom Virtual Private Cloud (VPC) ( `networkSpec` ) | Not supported                           | Supported             | Not supported in version `2.11.0`     |
| Run `coding_quality_v1` autorater                    | Supported ( **Coding Quality** )        | Supported             | Not supported in version `2.11.0`     |
| View rewards and task errors                         | Supported                               | Supported             | Not supported in version `2.11.0`     |
| Cancel an active run                                 | Not supported (use REST)                | Supported             | Not supported                         |

## Before you begin

Enable the required APIs, create a dedicated run-as service account, create a Cloud Storage bucket for dataset inputs and outputs, and verify organization policy and Identity and Access Management (IAM) settings before importing a dataset.

Complete the following additional setup items for your project:

- **Cloud Storage bucket** : [Create a bucket](https://docs.cloud.google.com/storage/docs/creating-buckets) to hold your Harbor dataset folder and evaluation run outputs.
- **Optional APIs** : Enable the Artifact Registry API ( `artifactregistry.googleapis.com` ) if your tasks pull private container images. Enable the Cloud Key Management Service (Cloud KMS) API ( `cloudkms.googleapis.com` ) only if you use customer-managed encryption keys (CMEK) with `encryptionSpec` on evaluation metadata.
- **Dedicated run-as service account** : [Create a dedicated service account](https://docs.cloud.google.com/iam/docs/service-accounts-create) (referenced as `HARBOR_RUNNER_SA` in this document) with least-privilege roles to run the Batch evaluation VM. Don't pass a Vertex AI service agent as `serviceAccount` .
- **Organization policy** : If your organization enforces [trusted image policies](https://docs.cloud.google.com/compute/docs/images/restricting-image-access) ( `constraints/compute.trustedImageProjects` ), add `projects/batch-custom-image` so Batch can boot `batch-debian-12-official` .
- **Optional models** : If you evaluate `claude-opus-5-5` or `claude-sonnet-5-5` , enable those models in Gemini Enterprise Agent Platform Model Garden.

### Required roles

To import datasets and run evaluations, three identities need IAM roles: your user account, the Vertex AI service agent, and your dedicated run-as service account. If a role is missing, imports fail or evaluation runs stall without an error.

To get the permissions that you need to import Harbor datasets and run evaluations, ask your administrator to grant you the following IAM roles:

- [Agent Platform User](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.user) ( `roles/aiplatform.user` ) on your project
- [Service Account User](https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.serviceAccountUser) ( `roles/iam.serviceAccountUser` ) on the run-as service account
- Read pre-staged buckets using the REST API or Python SDK: [Storage Object Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.objectViewer) ( `roles/storage.objectViewer` ) on the dataset and output buckets
- Stage datasets or run evaluations using the Google Cloud console:
  - [Storage Object User](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.objectUser) ( `roles/storage.objectUser` ) on the dataset and output buckets
  - [Storage Bucket Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.bucketViewer) ( `roles/storage.bucketViewer` ) on the dataset and output buckets

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

In addition to your caller roles, grant the following roles to the two service identities:

| Identity                                                                                               | Scope                                              | Required roles                                                                                                                                                                        | Purpose                                                                                                                                                                                                                                                                                                                                                                   |
|--------------------------------------------------------------------------------------------------------|----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Vertex AI service agent ( `service- `` PROJECT_NUMBER `` @gcp-sa-aiplatform.iam.gserviceaccount.com` ) | Project                                            | Vertex AI Service Agent ( `roles/aiplatform.serviceAgent` , default), Batch Job Editor ( `roles/batch.jobsEditor` ), Compute Instance Admin (v1) ( `roles/compute.instanceAdmin.v1` ) | Creates and cancels Batch jobs ( `batch.jobs.delete` stops billing on cancel) and manages VM instance templates. Instead of `roles/compute.instanceAdmin.v1` , you can grant a custom role with `compute.instanceTemplates.create` , `compute.instanceTemplates.get` , `compute.instanceTemplates.list` , `compute.instanceTemplates.delete` , and `compute.images.get` . |
| Vertex AI service agent                                                                                | Run-as service account (conditional)               | Service Account Token Creator ( `roles/iam.serviceAccountTokenCreator` )                                                                                                              | Creates run-as tokens during evaluation run validation. Already included project-wide in default `roles/aiplatform.serviceAgent` ; grant explicitly if that role is narrowed or the run-as service account is in another project.                                                                                                                                         |
| Vertex AI service agent                                                                                | Dataset and output buckets; optional Cloud KMS key | Storage Object Viewer ( `roles/storage.objectViewer` ); Cloud KMS CryptoKey Encrypter/Decrypter ( `roles/cloudkms.cryptoKeyEncrypterDecrypter` )                                      | Reads staged dataset folders during async extraction and fetches finished trajectories and rewards. Add the Cloud KMS role only when setting `encryptionSpec` .                                                                                                                                                                                                           |
| Run-as service account ( `HARBOR_RUNNER_SA `` @ `` PROJECT_ID `` .iam.gserviceaccount.com` )           | Output bucket                                      | Storage Object User ( `roles/storage.objectUser` ) or Storage Object Admin ( `roles/storage.objectAdmin` ), **and** Storage Bucket Viewer ( `roles/storage.bucketViewer` )            | Writes raw Harbor outputs and logs. `roles/storage.bucketViewer` is required because object roles don't include `storage.buckets.get` .                                                                                                                                                                                                                                   |
| Run-as service account                                                                                 | Dataset bucket (if separate)                       | Storage Object Viewer ( `roles/storage.objectViewer` )                                                                                                                                | Downloads staged task files onto the evaluation VM.                                                                                                                                                                                                                                                                                                                       |
| Run-as service account                                                                                 | Project                                            | Batch Agent Reporter ( `roles/batch.agentReporter` ), Agent Platform User ( `roles/aiplatform.user` ), Logs Writer ( `roles/logging.logWriter` )                                      | Reports job state, calls models with Application Default Credentials (ADC), and writes Cloud Logging entries.                                                                                                                                                                                                                                                             |
| Run-as service account                                                                                 | Artifact Registry repository (optional)            | Artifact Registry Reader ( `roles/artifactregistry.reader` )                                                                                                                          | Pulls private container images referenced by tasks.                                                                                                                                                                                                                                                                                                                       |

## Prepare a Harbor dataset

Harbor evaluation requires a Harbor `0.23.0` folder uploaded to Cloud Storage containing a root `dataset.toml` manifest and one subdirectory per task.

To test the workflow without building a dataset first, you can use the 8-task Terminal-Bench 2.1 public starter dataset:

```
gs://cloud-samples-data/generative-ai/evaluation/harbor-datasets/v1/terminal-bench-2.1-small-sample/
```

Each custom dataset folder follows this layout:

```
harbor-dataset/
  dataset.toml              # Lists dataset name and [[tasks]] entries
  task-one/
    task.toml               # [task].name must match [[tasks]].name
    instruction.md          # Task prompt given to the agent
    environment/
      Dockerfile            # At least one file required in environment/
    tests/
      test.sh               # Writes reward.json or reward.txt
```

When structuring your dataset, follow these validation rules and limits:

| Constraint               | Rule or limit                                                                                                                                 |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Tasks per import         | 1 to 1,500 tasks (1 dataset per evaluation run).                                                                                              |
| Child folders            | Up to 1,500 child folders matching `^[A-Za-z0-9][A-Za-z0-9_.-]*$` . Unlisted subfolders are ignored.                                          |
| Name format              | `dataset.name` and each `tasks[].name` must match `^[a-zA-Z0-9][a-zA-Z0-9._-]*/[a-zA-Z0-9][a-zA-Z0-9._-]*$` ( `org/name` , unique, no `..` ). |
| File size limits         | `dataset.toml` up to 4 MiB (4,194,304 bytes). `task.toml` up to 256 KiB (larger files are silently skipped).                                  |
| `environment/` directory | Must contain at least one file even when `docker_image` is set, because Cloud Storage doesn't store empty folders.                            |
| Disallowed entries       | `metric.py` in `[[files]]` , registry-only tasks without local folders, and `github_repo_url` sources are rejected.                           |

If tasks reference private images in Artifact Registry, the evaluation VM dynamically runs `docker login` for `us-central1-docker.pkg.dev` , `LOCATION `` -docker.pkg.dev` , and every regional `*-docker.pkg.dev` host found in staged task files. Use full registry URIs pinned by `@sha256: `` DIGEST` for reproducibility, and don't set `pull_from_private_registry` .

Account for these container build caveats in Preview:

- **Private prebuilt images** : If a task uses a private `docker_image` in `task.toml` , keep a `Dockerfile` inside `environment/` so registry authentication runs. Omitting `Dockerfile` skips authentication.
- **BuildKit syntax** : Task images are built with the classic Docker builder. BuildKit-only syntax, such as `RUN --mount` , `COPY --chmod` , and heredocs, isn't supported.

## Import a Harbor dataset

The import reads `dataset.toml` and registers one `HARBOR_TASK` evaluation item per task as a managed `EvaluationSet` . Use a supported regional endpoint (such as `us-central1` ), never `global` .

### Console

1.  In the Google Cloud console, go to the **Agent Platform \> Agents \> Evaluation** page.
2.  If the **Datasets** tab appears, click **Datasets** , and then click **New dataset** (or **Create dataset** if your project has no datasets yet) to open the **Create dataset** page. If the **Datasets** tab doesn't appear, use the REST API or Python SDK.
3.  If the **Dataset source** selector appears, select **Sample dataset** or **Local folder** :
    - For **Sample dataset** , select a starter dataset from the sample table.
    - For **Local folder** (or if no source selector appears), select your prepared Harbor folder from your computer.
4.  Enter a **Dataset name** , select a supported **Region** , and enter the **Cloud Storage location** in your project where the dataset files are staged.
5.  Click **Stage and create** .

When the import finishes, the dataset appears under **Datasets** with its initial revision.

### REST

Before using any of the request data, make the following replacements:

- `LOCATION` : A supported region, such as `us-central1` . Don't use `global` ; Harbor evaluation runs require a regional endpoint.
- `PROJECT_ID` : Your Google Cloud [project ID](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects#identifiers) .
- `BUCKET_NAME` : The Cloud Storage bucket containing your Harbor dataset folder (with `dataset.toml` and task subdirectories).

Omit `gcsDestination` when importing a Harbor dataset; setting it returns `INVALID_ARGUMENT` . For `harborDataset.gcsUri` , provide one of the following URIs:

- Your own folder URI, such as `gs:// `` BUCKET_NAME `` /path/to/harbor-dataset` .
- The URI of the 8-task Terminal-Bench 2.1 public starter dataset: `gs://cloud-samples-data/generative-ai/evaluation/harbor-datasets/v1/terminal-bench-2.1-small-sample/` .

To overwrite an existing Harbor evaluation set, add both of the following fields:

- `evaluationSet.name` : The existing resource name, in the format `projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets/ `` EVALUATION_SET_ID` .
- `importMode` : Set to `"OVERWRITE"` at the top level of the request body.

HTTP method and URL:

```
POST https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationSets:import
```

Request JSON body:

```
{
  "evaluationSet": {
    "displayName": "my-harbor-dataset"
  },
  "harborDataset": {
    "gcsUri": "gs://BUCKET_NAME/path/to/harbor-dataset"
  }
}
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Save the request body in a file named `request.json` , and execute the following command:

```
curl -X POST \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     -H "Content-Type: application/json; charset=utf-8" \
     -d @request.json \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationSets:import"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Save the request body in a file named `request.json` , and execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method POST `
    -Headers $headers `
    -ContentType: "application/json; charset=utf-8" `
    -InFile request.json `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationSets:import" | Select-Object -Expand Content
```

A successful request returns a long-running operation ( `google.longrunning.Operation` ) similar to the following. Poll the operation until `done` is `true` to retrieve the `ImportEvaluationSetResponse` containing the `evaluationSet` resource name.

#### Response

```
{
  "name": "projects/PROJECT_ID/locations/LOCATION/operations/OPERATION_ID",
  "metadata": {
    "@type": "type.googleapis.com/google.cloud.aiplatform.v1beta1.ImportEvaluationSetOperationMetadata",
    "genericMetadata": {
      "createTime": "2026-12-06T12:00:00.000000Z",
      "updateTime": "2026-12-06T12:00:00.000000Z"
    }
  }
}
```

### Python

Install version `2.11.0` or later of the Python SDK and import the `agentplatform` module (not `vertexai` ):

```
pip install --upgrade "google-cloud-aiplatform>=2.11.0"
```

Start the import and poll the long-running operation until `done` is `True` . `import_evaluation_set` doesn't accept a `wait` parameter, and you must omit `gcs_destination` for Harbor datasets:

```
import time
import agentplatform
from agentplatform import types

client = agentplatform.Client(
    project="PROJECT_ID",
    location="LOCATION",
)

operation = client.evals.import_evaluation_set(
    evaluation_set=types.EvaluationSet(display_name="my-harbor-dataset"),
    harbor_dataset=types.HarborDataset(
        gcs_uri="gs://BUCKET_NAME/path/to/harbor-dataset"
    ),
)

while not operation.done:
    time.sleep(10)
    operation = client.evals.get_import_evaluation_set_operation(
        operation_name=operation.name
    )

print(operation.response)
```

Replace the following:

- `PROJECT_ID` : Your Google Cloud project ID.
- `LOCATION` : A supported region, such as `us-central1` .
- `BUCKET_NAME `` /path/to/harbor-dataset` : Your Harbor dataset folder path (or the public starter dataset URI).

### Optional: Overwrite or version a dataset

After editing tasks in Cloud Storage, you can replace the items in an existing Harbor dataset or create immutable revisions (up to 1,500 items and approximately 90 MiB per revision) for repeatable benchmarks.

### Console

If the **Datasets** tab appears on the **Evaluation** page, open your dataset, click **Edit** , select your updated **Local folder** , and then click **Stage and save revision ` NUMBER `** , where ` NUMBER ` is the next revision number. Creating or editing a Harbor dataset automatically creates an immutable revision. If the **Datasets** tab doesn't appear, use the REST API or Python SDK.

### REST

- **Overwrite a dataset** : Send a `POST` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets:import` with `evaluationSet.name` set to the existing resource name and top-level `"importMode": "OVERWRITE"` .
- **Create a revision** : Send a `POST` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets/ `` EVALUATION_SET_ID `` /revisions` with an empty JSON body ( `{}` ).
- **List revisions** : Send a `GET` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets/ `` EVALUATION_SET_ID `` /revisions` .
- **Inspect or delete a revision** : Send a `GET` or `DELETE` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets/ `` EVALUATION_SET_ID `` /revisions/ `` REVISION_ID` .
- **Delete an evaluation set that has revisions** : Send a `DELETE` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationSets/ `` EVALUATION_SET_ID `` ?force=true` .

### Python

To overwrite an existing Harbor dataset, pass its resource name and `import_mode=types.ImportMode.OVERWRITE` :

```
operation = client.evals.import_evaluation_set(
    evaluation_set=types.EvaluationSet(
        name="projects/PROJECT_ID/locations/LOCATION/evaluationSets/EVALUATION_SET_ID"
    ),
    harbor_dataset=types.HarborDataset(
        gcs_uri="gs://BUCKET_NAME/path/to/updated-harbor-dataset"
    ),
    import_mode=types.ImportMode.OVERWRITE,
)
```

If the dataset uses `encryptionSpec` , the key must match the existing set. Other fields on `evaluation_set` are ignored during overwrite.

## Run a Harbor evaluation

An evaluation run launches one Batch `t2d-standard-16` VM for each candidate (an agent and model configuration that you list in `inferenceConfigs` ) in your project, runs up to 10 tasks concurrently under your run-as service account, runs each task's verifier script, and runs any configured trajectory metrics. Python SDK version `2.11.0` doesn't support creating evaluation runs; use the Google Cloud console or the `v1beta1` REST API. Before you run untrusted task code, review [Security and isolation boundaries](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#security-boundaries) .

Preview supports the `antigravity-cli` harness. To select the harness, use the `codingAgent` field in the REST API or the **Coding agent harness** agent type in the Google Cloud console. Pass each model inside `agentModel` using its `global` resource name:

```
projects/PROJECT_ID/locations/global/publishers/PUBLISHER/models/MODEL_ID
```

`agentModelConfig` is required on every evaluation run; pass `{}` for models without configurable thinking levels. The `MINIMAL` thinking level is rejected for all Harbor evaluation runs.

The following table lists the supported models for `antigravity-cli` , allowed thinking levels, and Google Cloud console defaults:

| Publisher   | Model ID                        | Allowed thinking levels             | Console default | Availability                                                               |
|-------------|---------------------------------|-------------------------------------|-----------------|----------------------------------------------------------------------------|
| `google`    | `gemini-4-carbon`               | `LOW` , `MEDIUM` , `HIGH`           | `MEDIUM`        | Console and REST                                                           |
| `google`    | `gemini-4-neon`                 | `LOW` , `MEDIUM` , `HIGH` , `XHIGH` | `MEDIUM`        | Console and REST                                                           |
| `google`    | `gemini-4-hydrogen`             | `LOW` , `MEDIUM` , `HIGH` , `XHIGH` | `MEDIUM`        | Console and REST                                                           |
| `google`    | `gemini-4-argon`                | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST                                                           |
| `google`    | `gemini-3.8-flash`              | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST                                                           |
| `google`    | `gemini-3.7-flash`              | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST                                                           |
| `google`    | `gemini-3.6-flash`              | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST                                                           |
| `google`    | `gemini-3.5-flash`              | `LOW` , `MEDIUM`                    | `MEDIUM`        | Console and REST                                                           |
| `google`    | `gemini-3-flash-preview`        | None (pass `{}` )                   | Not applicable  | Console and REST                                                           |
| `google`    | `gemini-3.1-flash-lite-preview` | None (pass `{}` )                   | Not applicable  | Console and REST                                                           |
| `anthropic` | `claude-opus-5-5`               | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST (enable in Gemini Enterprise Agent Platform Model Garden) |
| `anthropic` | `claude-sonnet-5-5`             | `LOW` , `MEDIUM` , `HIGH`           | `HIGH`          | Console and REST (enable in Gemini Enterprise Agent Platform Model Garden) |

### Console

1.  In the Google Cloud console, go to the **Agent Platform \> Agents \> Evaluation** page (or open an imported Harbor dataset), and click **New experiment** .
2.  If prompted to choose an agent type, select **Coding agent harness** .
3.  Select **Harness** ( `antigravity-cli` ) and **Model** . If **Thinking level** is enabled for the selected model, select a thinking level.
4.  If a result label preview appears, confirm how the evaluation run appears on the leaderboard.
5.  Select your Harbor dataset under **Datasets** , and enter your Cloud Storage output directory. The CMEK encryption option isn't shown for Harbor evaluation runs.
6.  Click **Continue** to open the experiment details page.
7.  In **Service account** , enter the email address of your dedicated run-as service account.
8.  Optional: Click **Add metric** and select **Coding Quality** ( `coding_quality_v1` ) to score trajectories for coding tasks. Omit extra metrics to score only with the dataset's deterministic verifier script.
9.  Click **Evaluate agent** to start the evaluation run.

While an evaluation run is active, **Add metric** and **Delete metric** are disabled.

### REST

Before using any of the request data, make the following replacements:

- `LOCATION` : A supported region, such as `us-central1` . Don't use `global` for the request endpoint or `dataSource` ; Batch runs Harbor tasks regionally. Keep `locations/global` inside `agentModel` .
- `PROJECT_ID` : Your Google Cloud [project ID](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects#identifiers) .
- `EVALUATION_SET_ID` : The ID of the imported Harbor evaluation set. If you pass `dataSource.evaluationSetRevision` instead of `dataSource.evaluationSet` , omit `evaluationConfig.outputConfig` .
- `HARBOR_RUNNER_SA` : The name of the dedicated, least-privilege run-as service account that runs the Batch VM.
- `BUCKET_NAME` : The Cloud Storage bucket where evaluation metrics and Harbor run artifacts are written.

Both `evaluationConfig.outputConfig` and `harborOutputConfig` support only `gcsDestination` .

`agentModelConfig` is required; pass `{}` for models without thinking levels. For the Batch job ID, the service lowercases each candidate map key ( `coding-agent` in this sample), replaces each sequence of characters other than ASCII letters and digits with a single hyphen, trims leading and trailing hyphens, and truncates the result to 26 characters. Any trailing hyphen after truncation is also removed. Include ASCII letters or digits in each key and keep keys distinct after this conversion (for example, `coding_agent` , `coding.agent` , and `Coding-Agent` all convert to `coding-agent` and fail on the second submit).

HTTP method and URL:

```
POST https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationRuns
```

Request JSON body:

```
{
  "displayName": "harbor-coding-eval-run",
  "dataSource": {
    "evaluationSet": "projects/PROJECT_ID/locations/LOCATION/evaluationSets/EVALUATION_SET_ID"
  },
  "serviceAccount": "HARBOR_RUNNER_SA@PROJECT_ID.iam.gserviceaccount.com",
  "evaluationConfig": {
    "outputConfig": {
      "gcsDestination": {
        "outputUriPrefix": "gs://BUCKET_NAME/eval-outputs/run-1"
      }
    },
    "metrics": [
      {
        "metric": "coding_quality_v1",
        "metricConfig": {
          "predefinedMetricSpec": {
            "metricSpecName": "coding_quality_v1"
          }
        }
      }
    ]
  },
  "inferenceConfigs": {
    "coding-agent": {
      "harborRunConfig": {
        "codingAgent": {
          "agent": "antigravity-cli",
          "agentModel": "projects/PROJECT_ID/locations/global/publishers/google/models/gemini-4-carbon",
          "agentModelConfig": {
            "thinkingConfig": {
              "thinkingLevel": "MEDIUM"
            }
          }
        },
        "harborOutputConfig": {
          "gcsDestination": {
            "outputUriPrefix": "gs://BUCKET_NAME/harbor-outputs/run-1"
          }
        }
      }
    }
  }
}
```

To send your request, choose one of these options:

#### curl

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) , or by using [Cloud Shell](https://docs.cloud.google.com/shell/docs) , which automatically logs you into the `gcloud` CLI . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Save the request body in a file named `request.json` , and execute the following command:

```
curl -X POST \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     -H "Content-Type: application/json; charset=utf-8" \
     -d @request.json \
     "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationRuns"
```

#### PowerShell

> **Note:** The following command assumes that you have logged in to the `gcloud` CLI with your user account by running [`gcloud init`](https://docs.cloud.google.com/sdk/gcloud/reference/init) or [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) . You can check the currently active account by running [`gcloud auth list`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/list) .

Save the request body in a file named `request.json` , and execute the following command:

```
$cred = gcloud auth print-access-token
$headers = @{ "Authorization" = "Bearer $cred" }

Invoke-WebRequest `
    -Method POST `
    -Headers $headers `
    -ContentType: "application/json; charset=utf-8" `
    -InFile request.json `
    -Uri "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationRuns" | Select-Object -Expand Content
```

A successful request returns an `EvaluationRun` resource similar to the following:

#### Response

```
{
  "name": "projects/PROJECT_ID/locations/LOCATION/evaluationRuns/EVALUATION_RUN_ID",
  "displayName": "harbor-coding-eval-run",
  "state": "PENDING",
  "createTime": "2026-12-06T12:05:00.000000Z"
}
```

Follow these metric and configuration rules:

- **`coding_quality_v1`** : Scores each delivered Agent Trajectory Interchange Format (ATIF) trajectory across 18 static rubrics in 6 dimensions using one `gemini-3.1-pro-preview` call routed to `global` . Raw ratings of `WEAK_FAIL` , `STRONG_FAIL` , and `N/A` normalize to `FAIL` ( `verdict=false` ); only omitted rubrics ( `additionalResults.missing_rubrics` ) are excluded from the denominator. For more information, see [Coding quality](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#coding-quality) .
- **Other predefined metrics** : You can omit `evaluationConfig.metrics` to run only the Harbor verifier, or include `multi_turn_task_success_v1` , `multi_turn_trajectory_quality_v1` , or `multi_turn_tool_use_quality_v1` . Harbor `agentData` doesn't include tool declarations, so these metrics can fail rubrics that check declared tools and report low scores.
- **Reserved metric names** : Don't name custom metrics `harbor` , `harbor_failed_items` , or anything starting with `harbor/` or `harbor_failed_items/` .
- **Custom metrics** : In a Harbor evaluation run, the prompt and text response are empty, so use the `{agent_eval_data}` template variable in the metric prompt template to pass the trajectory to the judge model. Harbor evaluation runs reject `evaluationConfig.rubricConfigs` and `rubricBasedMetricSpec` . They also reject `llmBasedMetricSpec` when it's configured with a rubrics source. For general metric details, see [Manage evaluation metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/manage-metrics) .
- **Cross-region models** : Neither a `global` `agentModel` nor `coding_quality_v1` requires `evaluationConfig.allowCrossRegionModel` . Set `evaluationConfig.allowCrossRegionModel` to `true` when a judge model must be called outside the evaluation run's region or data residency jurisdiction, such as a Gemini 4 judge model pinned to a location outside the jurisdiction or a partner judge model (such as Claude) that isn't available in the evaluation run's region.

### Optional: Run without external internet access

If your tasks run untrusted code or must not reach the internet, run the evaluation VM without an external IP address. By default, Batch attaches an external IP address with outbound internet access, and per-task Harbor `network_mode` settings aren't enforced in Preview. Configure `batchJobConfig.networkSpec` in the `v1beta1` REST API to disable external IP access. Custom VPC selection isn't available in the Google Cloud console.

Both `network` and `subnetwork` are required when `enableInternetAccess` is `false` , and the subnet must have [Private Google Access](https://docs.cloud.google.com/vpc/docs/configure-private-google-access) enabled. If the subnet has no Cloud NAT gateway, mirror all required container images and packages in Artifact Registry or Cloud Storage. Add the following block inside `harborRunConfig` :

```
"batchJobConfig": {
  "networkSpec": {
    "enableInternetAccess": false,
    "network": "projects/PROJECT_ID/global/networks/VPC_NETWORK",
    "subnetwork": "projects/PROJECT_ID/regions/LOCATION/subnetworks/SUBNET_NAME"
  }
}
```

### Optional: Cancel a running evaluation

Cancel an active Harbor evaluation run if you find a dataset issue or want to stop consuming VM and model token quota. Send a `POST` request to the `v1beta1` cancel endpoint:

```
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{}' \
  "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationRuns/EVALUATION_RUN_ID:cancel"
```

Gemini platform retries Batch job cancellation up to 3 times. If the Vertex AI service agent lacks `batch.jobs.delete` (included in `roles/batch.jobsEditor` ), the evaluation VM keeps running and accruing charges until you cancel the job directly in Batch.

## View evaluation results

Harbor evaluation produces results only after the evaluation run finishes; mid-run partial results aren't available. Raw task artifacts and trajectories are written only to Cloud Storage (BigQuery export isn't supported).

> **Note:** An evaluation run can end in the `SUCCEEDED` state even when every task failed, so always check `CANDIDATE_KEY `` /harbor_failed_items` and per-task errors. A common cause is a run-as service account without `roles/storage.objectViewer` on a separate dataset bucket: create-time validation checks only the output bucket, so dataset-bucket read errors appear only in per-task results.

### Console

1.  If the **Datasets** tab appears on the **Evaluation** page, open your Harbor experiment details page in the Google Cloud console. If the **Datasets** tab doesn't appear, use the REST API.
2.  If an evaluation run exists, check the run status chip (such as **Complete with failures** when some tasks fail).
3.  Review aggregate reward scores and per-task metric verdicts (including **Coding Quality** if enabled).
4.  If the evaluation run has a populated output directory, click **Open output folder** to browse raw trajectories, `result.json` , and verifier logs in Cloud Storage.

### REST

Retrieve run-level status and aggregate metrics, and then fetch per-task results. Python SDK version `2.11.0` can't parse Harbor item results, so use REST.

- **Run summary** : Send a `GET` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationRuns/ `` EVALUATION_RUN_ID` .
- **Per-task results** : Read `evaluationResults.evaluationSet` from the evaluation run, retrieve that evaluation set to list its `evaluationItems` , and send a `GET` request to `https:// `` LOCATION `` -aiplatform.googleapis.com/v1beta1/projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /evaluationItems/ `` EVALUATION_ITEM_ID` for each item. Result items have `evaluationItemType` set to `RESULT` (distinct from imported `HARBOR_TASK` input items). The `evaluationResponse` and `gcsUri` payload fields are mutually exclusive ( `oneof payload` ): when `evaluationConfig.outputConfig` is configured (including in the preceding REST sample), each `RESULT` item returns only `gcsUri` pointing to a `result_ `` EVALUATION_ITEM_ID `` .json` file in Cloud Storage whose JSON contains `candidateResults[]` and `harborTask` (with no inline `evaluationResponse` ). When `evaluationConfig.outputConfig` is omitted (such as for revision-based runs), the item returns `evaluationResponse.candidateResults[]` and `evaluationResponse.harborTask` inline.

The evaluation run response and `harborOutputConfig` bucket contain the following outputs:

- **`evaluationResults.summaryMetrics.metrics[" `` CANDIDATE_KEY `` /harbor"]`** : Map of reward keys to mean float scores copied from Harbor's first dataset metric in `result.json` . Single-reward datasets return `{"mean": 0.5}` ; multi-reward datasets return one key per reward name (for example, `{"reward": 1, "used_skill_tool": 1}` ).
- **`evaluationResults.summaryMetrics.metrics[" `` CANDIDATE_KEY `` /harbor_failed_items"]`** : Integer count of tasks that produced no reward or raised an exception.
- **Per-task `evaluationResponse.candidateResults[]` entries** (inline, or top-level `candidateResults[]` inside the `result_ `` EVALUATION_ITEM_ID `` .json` file at `gcsUri` ): Per-task score records with `metric: "harbor/ `` REWARD_KEY `` "` ( `reward.txt` maps to `harbor/reward` ). Tasks without a reward report `metric: "harbor"` with an `error` status of `DEADLINE_EXCEEDED` (timeouts), `ABORTED` (cancellations), `RESOURCE_EXHAUSTED` (container out-of-memory failures in the agent run or verifier step), `NOT_FOUND` (when Harbor returns no result for a task), or `INTERNAL` . Exception messages truncate the detail portion after `TYPE `` :` to 1,024 bytes (UTF-8).
- **Trajectory metric scores** : Each `RESULT` item includes a per-candidate score under the metric name in `candidateResults[]` (inline, or inside `result_ `` EVALUATION_ITEM_ID `` .json` when `evaluationConfig.outputConfig` is set). Run-level aggregate metrics appear in `evaluationResults.summaryMetrics.metrics` under keys such as `CANDIDATE_KEY `` / `` METRIC `` /AVERAGE` .
- **Cloud Storage artifacts** : Saved ATIF trajectories ( `ATIF-v1.0` through `ATIF-v1.7` ), `result.json` , per-task rewards, `status.json` , `config.json` , and verifier logs.

For full rubric definitions, see [Coding quality](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#coding-quality) . For failure clustering workflows, see [Analyze evaluation results and failure clusters](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/view-results) .

## Walkthrough: Create a benchmark to evaluate a skill

This walkthrough shows you how to build a single-task Harbor benchmark that tests whether the `antigravity-cli` agent does the following:

- Finds and uses an agent skill without being explicitly told to use it.
- Completes the task correctly by using the skill.

### Example skill

Suppose you have an `acme-config` skill that teaches an agent how to edit `.acme` service configuration files and regenerate a mandatory salted checksum:

```
acme-config/
├── SKILL.md
└── scripts/
    └── acme_sum.py
```

The `SKILL.md` file defines the file format and checksum rule:

```
---
name: acme-config
description: Use when reading or editing `*.acme` service config files
  (for example, /app/services.acme). Explains the file format and how to
  regenerate the mandatory checksum header after any edit.
---
# acme service config files
`*.acme` files list services, one per line, after a checksum header:
    # acme-checksum: 0123456789ab
    service api-gateway { port = 8080; owner = "team-edge"; tier = gold; }
    service search { port = 9200; owner = "team-find"; tier = silver; }
Rules:
1. Each service is exactly one line:
   `service <name> { port = <int>; owner = "<team>"; tier = <gold|silver|bronze>; }`
   with single spaces as shown. `<name>` is kebab-case.
2. Service lines are sorted by name (ascending, byte order). No blank lines.
3. The first line is `# acme-checksum: <12 hex chars>`. Any edit invalidates it.
   **Always** regenerate it after editing, by running:
       python3 /skills/acme-config/scripts/acme_sum.py &>lt;file
   The checksum is salted, so don't try to compute it by hand; use the script.
```

Because an agent can't compute the salted checksum without the skill, a task that requires editing a `.acme` file measures whether the agent used the skill.

### Create the dataset and verifier

To build the `skill-eval` dataset and upload it to Cloud Storage, complete the following steps:

1.  Create the following local folder structure:

    ```
    skill-eval/
    ├── dataset.toml
    └── acme-add-service/
        ├── task.toml
        ├── instruction.md
        ├── environment/
        │   ├── Dockerfile
        │   ├── services.acme          # File the agent edits
        │   └── skills/
        │       └── acme-config/       # Skill under test
        │           ├── SKILL.md
        │           └── scripts/acme_sum.py
        ├── tests/
        │   ├── test.sh
        │   └── check.py
        └── solution/
            └── solve.sh
    ```

    This walkthrough shows only the Harbor-specific files. Supply your own `services.acme` (matching the format shown in the example `SKILL.md` ), `scripts/acme_sum.py` (which must write a marker to `/var/tmp/acme-skill-usage.log` ), `grade()` function in `tests/check.py` , and `solution/solve.sh` .

2.  Create `dataset.toml` :

    ```
    [dataset]
    name = "my-org/skill-eval"
    [[tasks]]
    name = "my-org/acme-add-service"
    ```

3.  Create `instruction.md` . Don't mention the skill by name so the task tests whether the agent discovers it automatically:

    ```
    Add a new service to `/app/services.acme`:
    - name: `billing-api`
    - port: `8443`
    - owner: `team-pay`
    - tier: `gold`
    Keep the file valid according to the project's acme config conventions.
    Don't change the other services.
    ```

4.  Create `environment/Dockerfile` to copy the skill into the container image:

    ```
    FROM python:3.12-slim-bookworm
    WORKDIR /app
    COPY services.acme /app/services.acme
    COPY skills/ /skills/
    RUN chmod -R a+rX /skills
    ```

5.  Create `task.toml` and set `skills_dir` to the absolute path inside the container (not the path in the dataset folder):

    ```
    schema_version = "1.0"
    [task]
    name = "my-org/acme-add-service"
    version = "1.0.0"
    [agent]
    timeout_sec = 600.0
    [verifier]
    timeout_sec = 120.0
    [environment]
    skills_dir = "/skills"
    cpus = 1
    memory_mb = 2048
    ```

6.  Create `tests/test.sh` to run the verifier script:

    ```
    #!/bin/bash
    mkdir -p /logs/verifier
    python3 /tests/check.py
    ```

7.  In `tests/check.py` , after your `grade()` function, which returns `(reward, reason)` , add the following code. It prints the grading reason to the task logs and writes `/logs/verifier/reward.json` . The verifier can output multiple numeric keys, and each one is reported as a separate score. In this example, `reward` ( `1` or `0` ) checks the final file and checksum, and `used_skill_tool` checks whether `acme_sum.py` wrote a marker to `/var/tmp/acme-skill-usage.log` :

    ```
    import json
    import os

    reward, reason = grade()  # 1 or 0, and the reason for the result
    used = int(os.path.exists("/var/tmp/acme-skill-usage.log"))
    print(f"reward={reward} used_skill_tool={used}: {reason}")
    with open("/logs/verifier/reward.json", "w") as f:
      json.dump({"reward": reward, "used_skill_tool": used}, f)
    ```

8.  Optional: Before you upload the dataset, [test the verifier locally](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#test-verifier-locally) .

9.  Upload the dataset folder to Cloud Storage:

    ```
    gcloud storage cp -r skill-eval gs://BUCKET_NAME/datasets/
    ```

    This example builds the image from `environment/Dockerfile` on each run, so updates to files in your bucket take effect on the next run. To use a prebuilt image instead, push the image to Artifact Registry and set `docker_image` in `task.toml` . For more information, see [Prepare a Harbor dataset](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#prepare-dataset) .

10. Import `gs:// `` BUCKET_NAME `` /datasets/skill-eval` into an evaluation set as described in [Import a Harbor dataset](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#import-dataset) .

### Optional: Test the verifier locally

Add a reference solution in `solution/solve.sh` and test your verifier locally with Docker before uploading. Confirm that the verifier awards `1` for valid changes and `0` for plausible incorrect edits (such as adding a service without updating the checksum). Checks 2 and 3 assume that `environment/services.acme` contains a `service search` line as shown in the example `SKILL.md` ; if your file differs, change the `sed` address to a service name that sorts after `billing-api` :

```
cd skill-eval/acme-add-service
docker build -t acme-add-service environment/

# Check 1: Reference solution without running the skill script.
# Expect reward 1 and used_skill_tool 0.
docker run --rm -v "$PWD/solution:/solution" -v "$PWD/tests:/tests" \
    acme-add-service \
    bash -c 'bash /solution/solve.sh && bash /tests/test.sh'

# Check 2: Edit without updating the checksum. Expect reward 0.
docker run --rm -v "$PWD/tests:/tests" acme-add-service bash -c '
  sed -i "/^service search/i service billing-api { port = 8443; owner = \"team-pay\"; tier = gold; }" /app/services.acme
  bash /tests/test.sh'

# Check 3: Edit followed by the skill script.
# Expect reward 1 and used_skill_tool 1.
docker run --rm -v "$PWD/tests:/tests" acme-add-service bash -c '
  sed -i "/^service search/i service billing-api { port = 8443; owner = \"team-pay\"; tier = gold; }" /app/services.acme
  python3 /skills/acme-config/scripts/acme_sum.py /app/services.acme
  bash /tests/test.sh'
```

The output looks similar to the following:

```
reward=1 used_skill_tool=0: ok
reward=0 used_skill_tool=0: bad checksum '624cbb2eaa7e', want '4984502fc3f3'
reward=1 used_skill_tool=1: ok
```

### Iterate on the dataset and skill

To run the dataset, inspect the trajectory, and refine the skill, complete the following steps:

1.  Create an evaluation run with one candidate as shown in [Run a Harbor evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#run-evaluation) , using the following `inferenceConfigs` block:

    ```
    "inferenceConfigs": {
      "agy-flash": {
        "harborRunConfig": {
          "codingAgent": {
            "agent": "antigravity-cli",
            "agentModel": "projects/PROJECT_ID/locations/global/publishers/google/models/gemini-3.8-flash",
            "agentModelConfig": {
              "thinkingConfig": {
                "thinkingLevel": "LOW"
              }
            }
          },
          "harborOutputConfig": {
            "gcsDestination": {
              "outputUriPrefix": "gs://BUCKET_NAME/runs/skill-eval/"
            }
          }
        }
      }
    }
    ```

2.  Inspect `evaluationResults.summaryMetrics.metrics` and `candidateResults` . For a passing run, the summary and item scores look similar to the following:

    ```
    "agy-flash/harbor": { "reward": 1, "used_skill_tool": 1 },
    "agy-flash/harbor_failed_items": 0
    ```

    ```
    "candidateResults": [
      {
        "candidate": "agy-flash",
        "metric": "harbor/reward",
        "score": 1
      },
      {
        "candidate": "agy-flash",
        "metric": "harbor/used_skill_tool",
        "score": 1
      }
    ]
    ```

    Verify that `agy-flash/harbor_failed_items` is `0` .

3.  Open the task trajectory in one of the following locations:

    - `evaluationResponse.request.candidateResponses[].agentData` on the result item when `evaluationConfig.outputConfig` is omitted, or top-level `request.candidateResponses[].agentData` inside `result_ `` EVALUATION_ITEM_ID `` .json` at `gcsUri` when `evaluationConfig.outputConfig` is set.
    - `gs:// `` BUCKET_NAME `` /runs/skill-eval/ `` RUN_ID `` /trajectories/ `` TASK `` _trajectory.json` , where `RUN_ID` has the format `evaluation-run- `` EVALUATION_RUN_ID `` - `` CANDIDATE_KEY `` - `` TRIAL_NUMBER` .

    Look for a tool call that reads `~/.gemini/antigravity-cli/skills/acme-config/SKILL.md` , followed by a call that runs `acme_sum.py` .

4.  If a task fails, inspect the verifier logs inside `gs:// `` BUCKET_NAME `` /runs/skill-eval/ `` RUN_ID `` /raw_logs/ `` TASK `` __ `` TRIAL_ID `` .zip` under the `verifier/` folder. For example:

    ```
    reward=0 used_skill_tool=0: bad checksum '624cbb2eaa7e', want '4984502fc3f3'
    ```

    Resolve infrastructure or task issues (such as timeouts or container build errors) before drawing conclusions about the skill.

5.  Refine the skill or task based on the outcome, upload the updated files to a different Cloud Storage folder, and re-import using `"importMode": "OVERWRITE"` . If you use a prebuilt image, rebuild it and update `docker_image` first.

The following table summarizes how to interpret the two scores during iteration:

| Outcome                                                                           | Recommended action                                                                                                  |
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `reward` is `0` , `used_skill_tool` is `0` , and the agent didn't read `SKILL.md` | Improve the `description` in the `SKILL.md` front matter, which the agent uses to decide whether to load the skill. |
| `reward` is `0` and the agent read `SKILL.md`                                     | Improve the instructions or scripts inside the skill.                                                               |
| `reward` is `1` and the agent didn't read `SKILL.md`                              | Update the task so it depends on behavior taught by the skill.                                                      |

After one task behaves as expected, expand the dataset with more tasks and run multiple trials to measure reliability.

### Freeze the dataset as a benchmark

When your results stabilize, freeze the dataset so runs across different dates, models, or skill versions remain comparable:

1.  Build the task's `environment/` folder into an image in Artifact Registry and pin `docker_image` in `task.toml` to the immutable image digest:

    ```
    [environment]
    docker_image = "LOCATION-docker.pkg.dev/PROJECT_ID/REPOSITORY/acme-add-service@sha256:DIGEST"
    skills_dir = "/skills"
    ```

2.  Create an immutable revision of the evaluation set and reference `dataSource.evaluationSetRevision` in future runs. When you use `dataSource.evaluationSetRevision` , remove `evaluationConfig.outputConfig` from the request. For more information, see [Optional: Overwrite or version a dataset](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#overwrite-or-version) .

## Security, limits, and costs

Before evaluating untrusted code or large task suites, review the sandbox isolation boundaries, regional behavior, VM sizing formula, and direct billing charges applied to your project.

### Security and isolation boundaries

Harbor tasks run inside gVisor ( `runsc` ) containers on ephemeral Compute Engine VMs with SSH keys blocked ( `block-project-ssh-keys: TRUE` ), OS Login disabled ( `enable-oslogin: FALSE` ), and automatic VM deletion enabled. A container authorization plugin is designed to block non- `runsc` containers (except Harbor's egress-control sidecar), privileged mode, host namespaces, added capabilities, host devices, outside bind-mounts, and BuildKit builds. Preview has the following limitations:

- **Unenforced per-task network modes** : Harbor `network_mode` values ( `no-network` and `allowlist` ) don't restrict outbound task egress in Preview. Use [`networkSpec`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#custom-vpc) with `enableInternetAccess: false` to remove external IP access.
- **Metadata server token access** : Task containers can reach the Compute Engine metadata server ( `169.254.169.254` ) to create OAuth tokens for your run-as service account. No Google-managed credentials or API keys are placed on the VM. Always bind least-privilege roles to a dedicated run-as service account.
- **No automatic content scanning** : Inputs and agent responses aren't automatically scanned by Model Armor or prompt-injection filters.
- **Unsupported security and compliance controls** : End-to-end customer-managed encryption keys (CMEK), VPC Service Controls (VPC-SC), and [HIPAA compliance](https://docs.cloud.google.com/docs/security/compliance/hipaa) aren't supported for Harbor evaluation runs in Preview. The Batch VM boot disk isn't encrypted with customer-managed keys (your Cloud Storage buckets can independently use bucket-level CMEK).
- **Data residency** : Harbor evaluation isn't fully regional because `agentModel` and `coding_quality_v1` route model calls to `global` , and evaluation runs in `us-east1` and `europe-north1` route orchestration through `us-west1` .
- **Multi-container tasks** : Multi-container Docker Compose tasks are supported in Preview, but the main container might not be able to reach other services by name because DNS resolution can fail under gVisor.

### Regions, VM sizing, and quotas

Use a regional endpoint that supports both the evaluation service and Batch `t2d-standard-16` VMs. The `global` location isn't supported because Batch VMs are regional. The API accepts 14 regional endpoints:

- **United States** : `us-central1` , `us-east1` , `us-east4` , `us-east5` , `us-south1` , `us-west1` , `us-west4`
- **Europe** : `europe-central2` , `europe-north1` , `europe-southwest1` , `europe-west1` , `europe-west4` , `europe-west8` , `europe-west9`

For the general region list, see [Supported regions](https://docs.cloud.google.com/gemini/platform/models/evaluation#supported-regions) .

The following table lists the VM sizing, limits, and quotas for Harbor evaluation runs:

| Resource or quota                                       | Value or formula                                                                                                                                                                                   |
|---------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VM and concurrency per candidate                        | 1 `t2d-standard-16` VM (16 T2D vCPUs) running 10 concurrent tasks by default.                                                                                                                      |
| Boot disk ( `pd-balanced` )                             | `min(int(800 + 1.5 * tasks + 0.5), 8000)` GB (800 GB base plus 1.5 GB per task, capped at 8,000 GB; for example, 3,050 GB for 1,500 tasks).                                                        |
| Batch job retries                                       | Up to 3 retries (4 total Batch jobs per candidate).                                                                                                                                                |
| External Docker Hub limit                               | 100 anonymous pulls per 6 hours per IP address (shared behind Cloud NAT).                                                                                                                          |
| Concurrent evaluation runs quota (adjustable)           | 20 concurrent runs per project per region ( `STANDARD` tier; 10 for `LOW` , 1 for `VERY_LOW` ).                                                                                                    |
| Evaluation management write requests quota (adjustable) | 300 write requests per minute.                                                                                                                                                                     |
| Evaluation management read requests quota (adjustable)  | 600 read requests per minute.                                                                                                                                                                      |
| Evaluation requests quota (adjustable)                  | 10,000 evaluation requests per minute. Consumed only if you add trajectory metrics ( `evaluationConfig.metrics` ) to the evaluation run or if a task verifier calls the Gen AI evaluation service. |

Each candidate VM uses 16 T2D vCPUs from your project's regional Compute Engine [`T2D_CPUS` quota](https://docs.cloud.google.com/compute/resource-usage#cpu_quota) , and its `pd-balanced` boot disk (800 GB or larger) counts against the regional [`SSD_TOTAL_GB` quota](https://docs.cloud.google.com/compute/resource-usage#disk_quota) . The default values of both quotas depend on your project and region. In most supported regions, the default `T2D_CPUS` quota can be 24 vCPUs or lower, and the default `SSD_TOTAL_GB` quota can be 500 GB or lower. A `T2D_CPUS` quota lower than 32 vCPUs allows at most one `t2d-standard-16` VM at a time. If a quota is insufficient, Batch keeps the job queued with a status event that contains `inadequate quotas` followed by the quota name, such as `[Quota: T2D_CPUS` or `[Quota: SSD_TOTAL_GB` , until quota becomes available. For more information, see [Insufficient quota](https://docs.cloud.google.com/batch/docs/troubleshooting#insufficient-quota) . Before you start evaluation runs, [check your regional `T2D_CPUS` and `SSD_TOTAL_GB` quotas](https://docs.cloud.google.com/docs/quotas/view-manage#view_project_quotas) and [request a quota adjustment](https://docs.cloud.google.com/docs/quotas/view-manage#requesting_higher_quota) if needed.

### Costs and billing

Your Google Cloud project is billed directly for the underlying infrastructure and model tokens consumed by each Harbor evaluation run:

- **Compute Engine resources (launched by Batch)** : One `t2d-standard-16` VM per candidate, `pd-balanced` boot disk storage, and an external IP address when outbound internet access is enabled (default).
- **Agent model tokens** : Token usage for calls that the agent makes as your run-as service account is billed to your project, including completed calls on timed-out, failed, or canceled tasks.
- **Judge model tokens** : When `coding_quality_v1` is enabled, one `gemini-3.1-pro-preview` call ( `global` , `HIGH` thinking) per task that delivers a trajectory (skipped if a task fails without a trajectory).
- **Supporting services** : Cloud Storage, Cloud Logging, and optional Artifact Registry or Cloud NAT usage.

Failed runs, retried runs (up to 4 Batch jobs), and runs that you don't cancel still incur charges. For pricing, see the following pages:

- [Gemini platform pricing](https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing)
- [Model Garden pricing](https://cloud.google.com/model-garden/pricing)
- [Batch pricing](https://cloud.google.com/batch/pricing)
- [Compute Engine pricing](https://cloud.google.com/compute/all-pricing)
- [Cloud Storage pricing](https://cloud.google.com/storage/pricing)
- [Cloud Logging pricing](https://cloud.google.com/logging/pricing)

## Troubleshoot

Use the following error codes and messages to resolve common dataset import, IAM, and execution failures.

| Status code                            | Message excerpt                                                                                                                                                                                                                                                                    | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `UNIMPLEMENTED`                        | `Importing a Harbor dataset is not supported.`                                                                                                                                                                                                                                     | Harbor dataset import isn't available in the region that you specified. Use a supported region, such as `us-central1` .                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `INVALID_ARGUMENT`                     | `gcs_destination must not be set for harbor_dataset.`                                                                                                                                                                                                                              | Omit `gcsDestination` (or `gcs_destination` in Python) when importing a Harbor dataset.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `NOT_FOUND`                            | `dataset.toml not found or not readable at <gcs_uri>.`                                                                                                                                                                                                                             | Confirm `<gcs_uri>/dataset.toml` exists and grant both your caller and the Vertex AI service agent `roles/storage.objectViewer` .                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `NOT_FOUND`                            | `The Vertex AI service agent couldn't list or read the task folders at <gcs_uri>.`                                                                                                                                                                                                 | Grant the Vertex AI service agent `roles/storage.objectViewer` on the dataset bucket.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `INVALID_ARGUMENT`                     | `dataset.toml at <uri> lists metric.py in [[files]].`                                                                                                                                                                                                                              | Remove `metric.py` from `[[files]]` ; custom dataset reward scripts aren't supported.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `INVALID_ARGUMENT`                     | `Task '<name>' is listed in dataset.toml, but no folder's task.toml has [task].name '<name>'.`                                                                                                                                                                                     | Include the task folder with a `task.toml` of 256 KiB or less; registry-only tasks aren't supported.                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `FAILED_PRECONDITION`                  | `Unsupported region for Vertex Evaluation Service: <location>.`                                                                                                                                                                                                                    | Use one of the 14 supported regional endpoints (never `global` ).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `PERMISSION_DENIED`                    | `The Vertex AI Service Agent ... cannot act as the service account ...`                                                                                                                                                                                                            | Confirm the run-as service account exists and grant the Vertex AI service agent `roles/iam.serviceAccountTokenCreator` on it.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `PERMISSION_DENIED`                    | `Harbor <op> was denied for the Vertex AI service agent`                                                                                                                                                                                                                           | Grant `roles/batch.jobsEditor` and `roles/compute.instanceAdmin.v1` to the Vertex AI service agent on your project. If the message cites `roles/iam.serviceAccountUser` , apply the same fix.                                                                                                                                                                                                                                                                                                                                                             |
| `PERMISSION_DENIED`                    | `The Cloud Batch job <job> could not be cancelled because the Vertex AI service agent lacks the batch.jobs.delete permission`                                                                                                                                                      | Grant `roles/batch.jobsEditor` to the Vertex AI service agent and cancel the running job manually in Batch to stop billing.                                                                                                                                                                                                                                                                                                                                                                                                                               |
| None (stalled run)                     | The evaluation run stays in `INFERENCE` with no error: the Batch job stays in `SCHEDULED` , waits with `ZONE_RESOURCE_POOL_EXHAUSTED` in its status events because the zone has no `t2d-standard-16` capacity, or stays in `QUEUED` with `inadequate quotas` in its status events. | Grant `roles/batch.agentReporter` to the run-as service account on your project. If the Batch status events show `ZONE_RESOURCE_POOL_EXHAUSTED` , wait for capacity, or cancel the run and run it again later or in another region. If the status events show `inadequate quotas` , wait for running jobs to finish or request more regional `T2D_CPUS` or `SSD_TOTAL_GB` quota as described in [Regions, VM sizing, and quotas](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-harbor#regions-and-quotas) . |
| `INTERNAL`                             | `the service agent could not create the instance template of the Harbor VM (HTTP 403).`                                                                                                                                                                                            | Grant the Vertex AI service agent `roles/compute.instanceAdmin.v1` (or a custom role with `compute.instanceTemplates.create` , `compute.instanceTemplates.get` , `compute.instanceTemplates.list` , `compute.instanceTemplates.delete` , and `compute.images.get` ).                                                                                                                                                                                                                                                                                      |
| `FAILED` (Batch)                       | `constraints/compute.trustedImageProjects blocks images from project <project>.`                                                                                                                                                                                                   | Ask your organization policy administrator to allow `projects/batch-custom-image` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `INVALID_ARGUMENT` or `ALREADY_EXISTS` | `Harbor submit_job rejected the request: job_id '<job_id>' already names a run.` (most cases) or `Harbor <op> failed because <resource> already exists.` (when Compute Engine or Batch reports that the instance template or job already exists)                                   | Include ASCII letters or digits in each `inferenceConfigs` candidate map key and keep multi-candidate keys distinct after conversion. For the Batch job ID, the service lowercases each key, replaces each sequence of characters other than ASCII letters and digits with a single hyphen, trims leading and trailing hyphens, and truncates the result to 26 characters. Any trailing hyphen after truncation is also removed. For example, `coding_agent` , `coding.agent` , and `Coding-Agent` all convert to `coding-agent` .                        |
| `NOT_FOUND` (task)                     | `Harbor returned no result for task <task> of dataset <dataset>.`                                                                                                                                                                                                                  | Confirm the task folder contains `instruction.md` , `tests/test.sh` , and at least one file inside `environment/` .                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `DEADLINE_EXCEEDED`                    | `AgentTimeoutError` / `VerifierTimeoutError` / `EnvironmentStartTimeoutError` / `AgentSetupTimeoutError`                                                                                                                                                                           | Increase the corresponding timeout in `task.toml` and inspect `exception.txt` in your raw Cloud Storage output directory.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `INVALID_ARGUMENT`                     | `AgentData with at least one turn is required for CodingQualityAutorater evaluation.`                                                                                                                                                                                              | Confirm the ATIF trajectory contains at least one turn with user text and observable events.                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

## Clean up

To avoid ongoing storage charges after you finish evaluating a dataset, delete the resources that you created:

1.  Delete the Harbor evaluation set. Include `force=true` if the set has revisions (otherwise deletion fails with `FAILED_PRECONDITION` ):

    ```
    curl -X DELETE \
      -H "Authorization: Bearer $(gcloud auth print-access-token)" \
      "https://LOCATION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/LOCATION/evaluationSets/EVALUATION_SET_ID?force=true"
    ```

2.  Optional: If you no longer need the dataset and output objects, delete them from Cloud Storage.

3.  Optional: If you no longer need the prebuilt task images, delete them from Artifact Registry.

4.  Optional: Delete the dedicated run-as service account ( `HARBOR_RUNNER_SA `` @ `` PROJECT_ID `` .iam.gserviceaccount.com` ) if you created it solely for this evaluation.

## What's next

- [Coding quality managed rubric details](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#coding-quality)
- [Manage evaluation metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/manage-metrics)
- [Analyze evaluation results and failure clusters](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/view-results)
- [Evaluate your agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-agents)
- [Sandboxes overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sandbox)
