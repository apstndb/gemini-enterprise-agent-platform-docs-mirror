---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/tutorials/deploy-low-latency-support-agent
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/tutorials/deploy-low-latency-support-agent
title: Deploy a low-latency enterprise support agent with ADK and pgvector
description: Deploy an event-driven enterprise support agent that uses ADK, Agent Runtime, and Cloud SQL for PostgreSQL with pgvector to serve knowledge base updates seconds after they're published.
data_source: docs.cloud.google.com
---

This tutorial shows you how to deploy an enterprise IT support agent that serves knowledge base articles seconds after a subject matter expert (SME) publishes them. The agent uses the Agent Development Kit (ADK), Agent Runtime on Gemini platform, and Cloud SQL for PostgreSQL with the `pgvector` extension.

Many retrieval-augmented generation (RAG) systems rely on scheduled batch jobs that scrape a wiki and rebuild a search index. With that approach, new or corrected runbooks can take hours to become searchable. This tutorial replaces the batch pipeline with five decoupled, event-driven subtasks. Each new article is validated, split into heading-aware chunks, and written to PostgreSQL, where Cloud SQL generates vector embeddings in-database and commits them to a transactional vector index as soon as the transaction completes.

This tutorial is intended for platform engineers and solution architects who build internal support agents on Google Cloud. It assumes that you're familiar with Python, PostgreSQL, Terraform, and the Google Cloud CLI.

> **Note:** The complete, working code for this tutorial is in the [`enterprise-support-adk-pgvector`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector) directory of the `devrel-demos` GitHub repository. This document explains the key parts of the code and walks you through deployment. To run the sample, clone the repository as described in [Get the sample code](https://docs.cloud.google.com/gemini-enterprise-agent-platform/tutorials/deploy-low-latency-support-agent#get-code) .

## Objectives

This tutorial shows you how to perform the following tasks:

- Provision a Cloud SQL for PostgreSQL instance with Gemini platform model integration ( `google_ml_integration` ), `pgvector` , and a Pub/Sub topic by using Terraform.
- Create a normalized knowledge base schema that uses `gemini-embedding-001` , a Hierarchical Navigable Small World (HNSW) vector index, and relational attribute-based access control (ABAC).
- Deploy an ingestion service on Cloud Run that validates Markdown frontmatter before content enters the pipeline.
- Deploy a heading-aware Markdown abstract syntax tree (AST) chunking service on Cloud Run.
- Deploy an ADK agent to Agent Runtime that uses deterministic ADK function tools and Model Armor prompt screening.
- Stream agent telemetry to BigQuery and use Gemini to draft runbooks for unanswered questions.

## Costs

In this document, you use the following billable components of Google Cloud:

- [Gemini platform](https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing) , including Agent Runtime
- [Gemini platform generative AI models](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing)
- [Cloud Run](https://docs.cloud.google.com/run/pricing)
- [Cloud SQL](https://docs.cloud.google.com/sql/pricing)
- [Model Armor](https://docs.cloud.google.com/security-command-center/pricing#model-armor)
- [Pub/Sub](https://docs.cloud.google.com/pubsub/pricing)
- [BigQuery](https://docs.cloud.google.com/bigquery/pricing)
- [Cloud Storage](https://docs.cloud.google.com/storage/pricing)
- [Virtual Private Cloud](https://cloud.google.com/vpc/pricing#psc-forwarding-rule-apis) (Private Service Connect)
- [Cloud DNS](https://cloud.google.com/dns/pricing)

To generate a cost estimate based on your projected usage, use the [pricing calculator](https://docs.cloud.google.com/products/calculator) .

New Google Cloud users might be eligible for a [free trial](https://docs.cloud.google.com/free) .

When you finish the tasks that are described in this document, you can avoid continued billing by deleting the resources that you created. For more information, see [Clean up](https://docs.cloud.google.com/gemini-enterprise-agent-platform/tutorials/deploy-low-latency-support-agent#clean-up) .

The largest cost in this tutorial is typically the Cloud SQL instance, which the sample provisions with the `db-custom-4-16384` machine type. To reduce costs while you experiment, you can change the `tier` value in `infra/main.tf` to a smaller machine type before you deploy.

## Before you begin

To get the permissions that you need to complete this tutorial, ask your administrator to grant you the following IAM roles on your project:

- [Agent Platform User](https://docs.cloud.google.com/iam/docs/roles-permissions/aiplatform#aiplatform.user) ( `roles/aiplatform.user` )
- [Cloud Run Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/run#run.admin) ( `roles/run.admin` )
- [Cloud Run Source Developer](https://docs.cloud.google.com/iam/docs/roles-permissions/run#run.sourceDeveloper) ( `roles/run.sourceDeveloper` )
- [Cloud SQL Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/cloudsql#cloudsql.admin) ( `roles/cloudsql.admin` )
- [Pub/Sub Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/pubsub#pubsub.admin) ( `roles/pubsub.admin` )
- [BigQuery Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.admin) ( `roles/bigquery.admin` )
- [Storage Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/storage#storage.admin) ( `roles/storage.admin` )
- [Secret Manager Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/secretmanager#secretmanager.admin) ( `roles/secretmanager.admin` )
- [Model Armor Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/modelarmor#modelarmor.admin) ( `roles/modelarmor.admin` )
- [Compute Network Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/compute#compute.networkAdmin) ( `roles/compute.networkAdmin` )
- [DNS Administrator](https://docs.cloud.google.com/iam/docs/roles-permissions/dns#dns.admin) ( `roles/dns.admin` )
- [Service Directory Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/servicedirectory#servicedirectory.editor) ( `roles/servicedirectory.editor` )
- [Service Usage Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/serviceusage#serviceusage.serviceUsageAdmin) ( `roles/serviceusage.serviceUsageAdmin` )
- [Project IAM Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/resourcemanager#resourcemanager.projectIamAdmin) ( `roles/resourcemanager.projectIamAdmin` )
- [Service Account Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.serviceAccountAdmin) ( `roles/iam.serviceAccountAdmin` )
- [Service Account User](https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.serviceAccountUser) ( `roles/iam.serviceAccountUser` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

This tutorial uses Cloud Shell, which includes the gcloud CLI, Terraform 1.5.0 or later, `git` , `jq` , and `psql` .

## Architecture

The following diagram shows the five subtasks and how content and telemetry flow between them:

![Architecture of the low-latency support agent showing two connected flows: a publish and indexing pipeline, where an SME publishes a Markdown runbook through ingestion, AST chunking on Cloud Run, and embedding generation and vector storage in Cloud SQL for PostgreSQL; and a serving and closed-loop improvement flow, where a user question goes to the ADK agent on Agent Runtime, which searches the vector store and sends turn outcomes to telemetry and gap detection to draft new runbooks for SME review.](https://docs.cloud.google.com/static/gemini-enterprise-agent-platform/images/low-latency-support-agent-architecture.svg)

The architecture contains the following components:

| Subtask                           | Services                                                                               | Responsibility                                                                                                                                                                                                                                                                                                   | Code in repository                                                                                                                                                                                                                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1\. Ingestion and validation      | Cloud Run                                                                              | Receives a published article and rejects it if its YAML frontmatter is missing, invalid, or stale, or if the body contains unsupported macros.                                                                                                                                                                   | [`subtask1_ingestion/`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/subtask1_ingestion)                                                                                                                                                    |
| 2\. AST chunking                  | Cloud Run                                                                              | Parses Markdown into an abstract syntax tree (AST), splits on heading boundaries, attaches ancestor heading breadcrumbs to each chunk, and forwards the chunks to the vector store client.                                                                                                                       | [`subtask2_chunking_embedding/`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/subtask2_chunking_embedding)                                                                                                                                  |
| 3\. Vector storage and embeddings | Cloud SQL for PostgreSQL with `pgvector` and `google_ml_integration` (Gemini platform) | Generates 3,072-dimension embeddings natively in SQL using Gemini platform ( `google_ml.embedding()` ), commits documents and normalized chunks in a single transaction to an HNSW-indexed table, and enforces attribute-based access control (ABAC) by using a normalized relational `JOIN` on `kb_documents` . | [`subtask3_vector_store/`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/subtask3_vector_store) , [`infra/schema.sql`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/infra/schema.sql) |
| 4\. Agent and tools               | Agent Runtime, Model Armor                                                             | Screens prompts, retrieves grounded answers on behalf of the user, and runs deterministic tools such as ticket creation.                                                                                                                                                                                         | [`subtask4_agent_runtime/`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/subtask4_agent_runtime)                                                                                                                                            |
| 5\. Telemetry and gap detection   | Pub/Sub, BigQuery, Gemini                                                              | Records the outcome of each turn, clusters unanswered questions, and drafts runbooks for the content owner to review.                                                                                                                                                                                            | [`subtask5_closed_loop_eval/`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector/subtask5_closed_loop_eval)                                                                                                                                      |

When the content owner approves a drafted runbook, they publish it to the ingestion service. This step closes the loop: questions that the agent couldn't answer become new, searchable articles.

### Design decisions

This architecture makes the following design choices:

- **In-database embeddings and transactional vector writes.** Because Cloud SQL integrates directly with Gemini platform through `google_ml_integration` ( `google_ml.embedding()` ), the database generates vector embeddings during SQL writes and queries without a separate Python embedding service. Articles and chunks become searchable as soon as the PostgreSQL transaction commits.
- **Heading-aware chunking instead of fixed token windows.** The chunker parses Markdown into an abstract syntax tree (AST) and splits only on `#` , `##` , and `###` headings. Each chunk keeps a breadcrumb such as `ZTNA client: Reset your password > Desktop` , so a single retrieved chunk retains its context.
- **Frontmatter governance and normalized ABAC.** Every article must declare `Target_Audience` , `Last_Verified_Date` , and `Content_Owner` . The normalized `kb_documents` table stores governance metadata once per article, and vector queries join `kb_chunks` with `kb_documents` so attribute-based access control (ABAC) enforces audience restrictions without duplicating metadata on every chunk row.
- **Deterministic tools for operations.** The model synthesizes answers, but actions such as creating a ticket run through typed ADK tool functions with validated inputs.
- **Session-scoped caller context.** Tools read the caller's user ID and `user_audience` from agent session state to enforce ABAC filtering and attribute tickets rather than trusting model-supplied parameters. For production deployments that require cryptographic user propagation, configure [Agent Identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity) or on-behalf-of (OBO) credentials.

For production deployments, design private networking and perimeter controls for these services:

- Use [Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc) for Cloud Run services rather than legacy Serverless VPC Access connectors, and front Cloud Run endpoints with an external or internal Application Load Balancer and [Google Cloud Armor](https://docs.cloud.google.com/armor/docs/security-policy-overview) web application firewall (WAF) policies with [ingress restricted to `--ingress=internal-and-cloud-load-balancing`](https://docs.cloud.google.com/run/docs/securing/ingress) to prevent direct access to default service URLs.
- Use Private Service Connect for Cloud SQL and Google APIs, and enforce VPC Service Controls perimeters with `--vpc-egress=all-traffic` and a `vpc-sc` [Private Service Connect endpoint for Google APIs](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis) .

The sample code marks these integration points with comments.

## Step-by-step deployment

The following sections walk you through deploying each subtask. Run all commands in Cloud Shell.

### Get the sample code

1.  Clone only the sample directory from the `devrel-demos` repository so that you don't download the entire repository in Cloud Shell, and go to that directory:

    ```
    git clone --depth 1 --filter=blob:none --sparse https://github.com/GoogleCloudPlatform/devrel-demos.git
    cd devrel-demos
    git sparse-checkout set ai-ml/enterprise-support-adk-pgvector
    cd ai-ml/enterprise-support-adk-pgvector
    ```

    The remaining commands in this tutorial run from this directory.

    > **Note:** The repository's `.gitignore` file excludes Terraform state and variable files, `tfplan` , and local `.env` files. Don't commit database passwords or other secrets to your copy of the repository.

2.  Set environment variables for your project and region:

    ```
    export PROJECT_ID=PROJECT_ID
    export REGION=REGION
    gcloud config set project ${PROJECT_ID}
    ```

    Replace the following:

    - `PROJECT_ID` : your Google Cloud project ID.
    - `REGION` : a region that supports both Agent Runtime and the `gemini-embedding-001` model, such as `us-central1` . Cloud SQL calls the embedding model in the same region as the instance. For a list of regions, see [Agent locations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-locations) and [Google model endpoint locations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations#google-models) .

### Provision the infrastructure

The Terraform configuration in the `infra/` directory creates the following resources:

- A Cloud SQL for PostgreSQL 18 instance named `kb-lowlatency-store` with [Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/configure-private-service-connect) enabled ( `psc_config` with `psc_enabled = true` , `allowed_consumer_projects` , and `ipv4_enabled = false` ) instead of a public IP address or private services access. So that the database can call Gemini platform models, the configuration turns on the three settings that the integration requires:

  - The `enable_google_ml_integration = true` instance setting, which is equivalent to the `--enable-google-ml-integration` parameter of the `gcloud sql instances` commands.
  - The `cloudsql.enable_google_ml_integration = "on"` database flag.
  - The `google_ml_integration.enable_model_support = "on"` database flag (explicitly configured here, though it is `on` by default).

  You install the `pgvector` and `google_ml_integration` extensions later, when you create the schema. Deletion protection is turned off so that you can remove the instance when you clean up. Turn it on for production instances.

- A regional internal IP address ( `google_compute_address` named `kb-sql-psc-ip` ) and a Private Service Connect forwarding rule ( `google_compute_forwarding_rule` named `kb-sql-psc-endpoint` ) in the `default` VPC network targeting the instance's service attachment ( `psc_service_attachment_link` ).

- A `google_project_iam_member` binding that grants `roles/aiplatform.user` to the Cloud SQL instance's service account, allowing the database to call Gemini platform embedding models directly.

- A Pub/Sub topic named `agent-session-telemetry` for telemetry from the agent.

To provision the infrastructure, do the following:

1.  Initialize Terraform and apply the configuration:

    ```
    cd infra
    terraform init
    terraform plan -out=tfplan \
        -var="project_id=${PROJECT_ID}" \
        -var="region=${REGION}"
    terraform apply tfplan
    cd ..
    ```

    Creating the Cloud SQL instance can take several minutes.

2.  Create the database. You create the least-privilege runtime database roles ( `kb_writer` for ingestion chunking and read-only `app_agent` for the agent runtime) later in PostgreSQL after importing the schema, so neither application account inherits `cloudsqlsuperuser` or table ownership:

    ```
    gcloud sql databases create knowledge_base \
        --instance=kb-lowlatency-store
    ```

3.  Prompt interactively without terminal echo to store strong database passwords in Secret Manager without exposing them in command arguments or shell history, and initialize the Gemini platform service agents. Later steps grant each runtime identity access only to the specific secret it needs:

    ```
    read -rsp "Enter password for kb_writer: " KB_WRITER_PASSWORD && echo
    printf '%s' "${KB_WRITER_PASSWORD}" | gcloud secrets create kb-writer-db-password \
        --data-file=-
    unset KB_WRITER_PASSWORD

    read -rsp "Enter password for app_agent: " DB_PASSWORD && echo
    printf '%s' "${DB_PASSWORD}" | gcloud secrets create kb-db-password \
        --data-file=-
    unset DB_PASSWORD

    export PROJECT_NUMBER=$(gcloud projects describe ${PROJECT_ID} \
        --format='value(projectNumber)')
    gcloud beta services identity create --service=aiplatform.googleapis.com \
        --project=${PROJECT_ID}
    ```

    The `gcloud beta services identity create` command creates the Gemini platform Service Agent and the Agent Runtime Service Agent if they don't exist yet. In a new project, these service agents might not exist until you first use Gemini platform, and you can't grant roles to them until they do.

    > **Note:** For production deployments, consider using [Cloud SQL IAM database authentication](https://docs.cloud.google.com/sql/docs/postgres/iam-authentication) (enabling `cloudsql.iam_authentication = "on"` and adding the agent's service account or agent identity as the database user) instead of password authentication.

4.  Save the Private Service Connect endpoint IP address for the Cloud SQL instance:

    ```
    export DB_HOST=$(gcloud compute addresses describe kb-sql-psc-ip \
        --region=${REGION} \
        --format='value(address)')
    ```

    You can also retrieve this IP address from the Terraform output ( `terraform -chdir=infra output -raw cloudsql_psc_ip` ).

### Create the knowledge base schema

The `infra/schema.sql` file installs the `vector` and `google_ml_integration` extensions and defines two normalized tables:

- `kb_documents` stores one row per article with its governance metadata, including `target_audience` , `content_owner` , and `last_verified_date` .
- `kb_chunks` stores each chunk, its `document_id` foreign key referencing `kb_documents` , its heading breadcrumb, and its `halfvec(3072)` embedding. The `kb_chunks` table has no `target_audience` column because searches enforce attribute-based access control (ABAC) by using a normalized `JOIN` on `kb_documents` .

The following excerpt shows the extensions, normalized chunk table, and HNSW vector index:

```
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS google_ml_integration CASCADE;

CREATE TABLE IF NOT EXISTS kb_chunks (
    chunk_id VARCHAR(64) PRIMARY KEY,
    document_id VARCHAR(64) REFERENCES kb_documents(document_id) ON DELETE CASCADE,
    heading_hierarchy TEXT NOT NULL,
    chunk_content TEXT NOT NULL,
    embedding halfvec(3072) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_kb_chunks_hnsw
ON kb_chunks
USING hnsw (embedding halfvec_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

The `embedding` column uses the `halfvec` type because `gemini-embedding-001` returns 3,072-dimension vectors. `pgvector` HNSW indexes support up to 2,000 dimensions for the `vector` type and up to 4,000 dimensions for the `halfvec` type. The `halfvec` type stores each dimension as a half-precision float, which also halves the storage size of each embedding.

Because `gemini-embedding-001` is supported out of the box in `google_ml_integration` with built-in default transform functions, `infra/schema.sql` doesn't need to call `google_ml.create_model` . You only need to call `google_ml.create_model` if you override model settings or register a custom model.

The HNSW parameters `m = 16` and `ef_construction = 64` favor high recall and low write overhead, which keeps per-article ingestion fast.

To apply the schema, import `infra/schema.sql` by using the Cloud SQL import feature. Cloud Shell can't reach the instance's private IP address, so the import runs on the server side, inside Cloud SQL:

1.  Create a Cloud Storage bucket and upload the schema file:

    ```
    gcloud storage buckets create gs://${PROJECT_ID}-kb-schema \
        --location=${REGION}
    gcloud storage cp infra/schema.sql gs://${PROJECT_ID}-kb-schema/
    ```

2.  Let the instance's service account read the bucket:

    ```
    SQL_SA=$(gcloud sql instances describe kb-lowlatency-store \
        --format='value(serviceAccountEmailAddress)')
    gcloud storage buckets add-iam-policy-binding gs://${PROJECT_ID}-kb-schema \
        --member="serviceAccount:${SQL_SA}" \
        --role="roles/storage.objectViewer"
    ```

3.  Import the schema as the built-in `postgres` administrative user so that extensions and schema objects are owned by `postgres` rather than the application runtime roles:

    ```
    gcloud sql import sql kb-lowlatency-store \
        gs://${PROJECT_ID}-kb-schema/schema.sql \
        --database=knowledge_base \
        --user=postgres
    ```

4.  Create dedicated, non-superuser PostgreSQL login roles for the chunking service ( `kb_writer` , with write access to knowledge base tables) and the deployed agent ( `app_agent` , restricted to `SELECT` queries and `google_ml` execution). Save the following SQL as `grants.sql` :

    ```
    CREATE ROLE kb_writer WITH LOGIN;
    CREATE ROLE app_agent WITH LOGIN;

    GRANT USAGE ON SCHEMA public TO kb_writer, app_agent;
    GRANT SELECT, INSERT, UPDATE ON TABLE kb_documents TO kb_writer;
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE kb_chunks TO kb_writer;
    GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO kb_writer;
    GRANT SELECT ON TABLE kb_documents, kb_chunks TO app_agent;
    GRANT USAGE ON SCHEMA google_ml TO kb_writer, app_agent;
    GRANT EXECUTE ON FUNCTION google_ml.embedding(varchar, text) TO kb_writer, app_agent;
    ```

    Upload and run `grants.sql` as `postgres` , remove the local file, and then interactively set the password for each user (entering the matching passwords that you stored in `kb-writer-db-password` and `kb-db-password` ):

    ```
    gcloud storage cp grants.sql gs://${PROJECT_ID}-kb-schema/grants.sql
    gcloud sql import sql kb-lowlatency-store \
        gs://${PROJECT_ID}-kb-schema/grants.sql \
        --database=knowledge_base \
        --user=postgres
    rm -f grants.sql
    gcloud sql users set-password kb_writer \
        --instance=kb-lowlatency-store \
        --prompt-for-password
    gcloud sql users set-password app_agent \
        --instance=kb-lowlatency-store \
        --prompt-for-password
    ```

If you work from a host that can reach the instance's private IP address, such as a VM in the `default` network, you can connect directly with `psql` using `${DB_HOST}` (or use the [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy) if you prefer) and run `infra/schema.sql` and `grants.sql` as `postgres` , then run the `gcloud sql users set-password` commands above:

```
psql "host=${DB_HOST} port=5432 dbname=knowledge_base user=postgres sslmode=require" \
    -f infra/schema.sql -f grants.sql
```

### Deploy the chunking service (subtask 2)

Deploy the chunking service before the ingestion service, because the ingestion service forwards each validated article to it.

The service exposes a `POST /api/v1/process` endpoint in `subtask2_chunking_embedding/main.py` . For each article, it does the following in order:

1.  The `HeadingAwareChunker` class in `ast_chunker.py` uses the `mistune` parser to walk Markdown tokens. When the chunker reaches a heading, it closes the current chunk and updates a stack of ancestor headings. Each chunk is returned with a `hierarchy` string, such as `ZTNA client: Reset your password > Desktop` .
2.  The service writes the article metadata and text chunks to the database by using the vector store client described in the next section, where Cloud SQL generates the 3,072-dimension embeddings using `google_ml.embedding()` inside the same transaction.

Because `main.py` imports code from `subtask3_vector_store` , you deploy this service from the sample directory ( `ai-ml/enterprise-support-adk-pgvector` ). The `requirements.txt` file in that directory installs the service's dependencies, and the `GOOGLE_ENTRYPOINT` build variable tells Cloud Run how to start it. The `--network` , `--subnet` , and `--vpc-egress` flags use Direct VPC egress so that the service can reach the database's private IP address. While `--vpc-egress=private-ranges-only` allows reaching internal VPC services and Cloud SQL private endpoints, strict zero-trust environments or VPC Service Controls perimeters require `--vpc-egress=all-traffic` so that all outbound traffic to Google APIs and external destinations routes through the VPC network.

To deploy the service, do the following:

1.  Grant the Cloud Run Builder role ( `roles/run.builder` ) to the build service account. By default, Cloud Run uses the Compute Engine default service account to build containers from source:

    ```
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
        --role="roles/run.builder"
    ```

    The role can take a couple of minutes to propagate.

2.  Create a dedicated service account for the chunking service, and let only that account read the database password. Because embeddings are generated inside Cloud SQL rather than in Python, this service account doesn't need `roles/aiplatform.user` ; instead, Terraform grants `roles/aiplatform.user` to the Cloud SQL instance's service account:

    ```
    gcloud iam service-accounts create kb-chunk-embed-sa \
        --display-name="KB chunking service"
    gcloud secrets add-iam-policy-binding kb-writer-db-password \
        --member="serviceAccount:kb-chunk-embed-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
        --role="roles/secretmanager.secretAccessor"
    ```

3.  From the sample directory, deploy the service:

    ```
    gcloud run deploy kb-chunk-embed-service \
        --source=. \
        --region=${REGION} \
        --no-allow-unauthenticated \
        --service-account=kb-chunk-embed-sa@${PROJECT_ID}.iam.gserviceaccount.com \
        --set-build-env-vars=GOOGLE_ENTRYPOINT="uvicorn subtask2_chunking_embedding.main:app --host 0.0.0.0 --port 8080" \
        --set-env-vars=DB_HOST=${DB_HOST},DB_NAME=knowledge_base,DB_USER=kb_writer \
        --set-secrets=DB_PASSWORD=kb-writer-db-password:latest \
        --network=default \
        --subnet=default \
        --vpc-egress=private-ranges-only
    ```

4.  Create a dedicated service account for the ingestion service, and let only that account invoke the chunking service. The ingestion service that you deploy next runs as this account and calls the chunking service with an ID token:

    ```
    gcloud iam service-accounts create kb-ingest-sa \
        --display-name="KB ingestion service"
    gcloud run services add-iam-policy-binding kb-chunk-embed-service \
        --region=${REGION} \
        --member="serviceAccount:kb-ingest-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
        --role="roles/run.invoker"
    ```

### Deploy the ingestion service (subtask 1)

The ingestion service is a FastAPI app that exposes a `POST /api/v1/ingest` endpoint. Before it passes an article to the chunking service, the `parse_and_validate_frontmatter` function in `subtask1_ingestion/main.py` checks the following:

- `Target_Audience` is one of `All-Employees` , `Engineering-Only` , `Contractors` , or `IT-Support` .
- `Last_Verified_Date` uses the `YYYY-MM-DD` format and is no older than 540 days.
- The body contains no unsupported wiki macros, such as `{expand}` or `<ac:structured-macro>` .

If any check fails, the service returns HTTP `422` with a description of the error, so the author can fix the article immediately. If all checks pass, the service forwards the article and its metadata to the chunking service at the URL in the `CHUNKER_URL` environment variable. It authenticates with an ID token for its service account.

To deploy the service with the chunking service's URL, run the following commands from the sample directory:

```
export CHUNKER_URL=$(gcloud run services describe kb-chunk-embed-service \
    --region=${REGION} --format='value(status.url)')
gcloud run deploy kb-ingest-service \
    --source=subtask1_ingestion \
    --region=${REGION} \
    --no-allow-unauthenticated \
    --service-account=kb-ingest-sa@${PROJECT_ID}.iam.gserviceaccount.com \
    --set-build-env-vars=GOOGLE_ENTRYPOINT="uvicorn main:app --host 0.0.0.0 --port 8080" \
    --set-env-vars=CHUNKER_URL=${CHUNKER_URL}
```

### Configure the vector store client (subtask 3)

The `VectorStoreRepository` class in `subtask3_vector_store/db.py` delegates embedding generation directly to PostgreSQL using `google_ml.embedding()` and provides two operations:

- `write_document_and_chunks` upserts the article metadata in `kb_documents` and writes each chunk to `kb_chunks` in one transaction, invoking `google_ml.embedding('gemini-embedding-001', ...)::halfvec` directly in the SQL `INSERT` statement. When the transaction commits, the new chunks and their vectors are immediately searchable.

- `search_similar_chunks` accepts the raw query string and caller audience, computes the query vector once with `google_ml.embedding()` in a common table expression (CTE), and enforces attribute-based access control (ABAC) with a relational `JOIN` on `kb_documents` :

  ```
  WITH q AS (
      SELECT google_ml.embedding('gemini-embedding-001', %s)::halfvec AS v
  )
  SELECT
      c.chunk_id,
      c.document_id,
      c.heading_hierarchy,
      c.chunk_content,
      1 - (c.embedding <=> (SELECT v FROM q)) AS cosine_similarity
  FROM kb_chunks c
  JOIN kb_documents d ON c.document_id = d.document_id
  WHERE d.target_audience IN (%s, 'All-Employees')
  ORDER BY c.embedding <=> (SELECT v FROM q)
  LIMIT %s;
  ```

The chunking service and the agent both use this class. To connect Cloud Run services to the Cloud SQL instance, see [Connect from Cloud Run](https://docs.cloud.google.com/sql/docs/postgres/connect-run) .

### Configure Model Armor

Before each model call, the agent screens the user's prompt with a Model Armor template. Create the template before you deploy the agent. The agent expects a template named `default-safety-template` in your region.

To create the template, point the gcloud CLI at the regional Model Armor endpoint, and then create the template:

```
gcloud config set api_endpoint_overrides/modelarmor \
    "https://modelarmor.${REGION}.rep.googleapis.com/"
gcloud model-armor templates create default-safety-template \
    --location=${REGION} \
    --pi-and-jailbreak-filter-settings-enforcement=enabled \
    --pi-and-jailbreak-filter-settings-confidence-level=medium-and-above \
    --malicious-uri-filter-settings-enforcement=enabled
```

The template blocks prompt injection, jailbreak attempts, and malicious URLs. For more filter options, see [Create and manage templates](https://docs.cloud.google.com/model-armor/manage-templates) .

### Deploy the agent to Agent Runtime (subtask 4)

The agent in `subtask4_agent_runtime/` handles each user turn as follows:

1.  The `screen_prompt_with_model_armor` callback runs before each model call and stops the turn if Model Armor detects prompt injection or a jailbreak attempt.
2.  The `search_knowledge_base` tool passes the query text and the caller's audience to the vector store client, where Cloud SQL embeds the query in SQL using `google_ml.embedding()` and joins `kb_chunks` with `kb_documents` to filter by audience. The tool reads the audience from the `user_audience` session state value, which your chat surface sets when it creates the session, so the model can't change it. If the value isn't set, the tool uses `All-Employees` . The tool only returns results with a similarity score of `0.65` or higher.
3.  If the search returns no results, the agent opens a ticket by using the `create_itsm_ticket` tool, records a `no_coverage` outcome, and tells the user that the issue was escalated.
4.  Otherwise, the agent returns the answer with a citation to the source heading and records a `confirmed_resolution` outcome.

The tools take the user ID and conversation ID from the session, not from the model, so tickets and telemetry are attributed to the real caller.

The agent uses Gemini 3.8 Flash ( `gemini-3.8-flash` ) through the global endpoint, where current Gemini models are served. In `agent.py` , the `Gemini` model sets `"location": "global"` in `client_kwargs` to route model calls globally, independently of the region where you deploy the agent.

The request schemas for each tool, such as `EnterpriseWikiSearchRequest` and `ITSMTicketRequest` , are Pydantic models in `mcp_tools.py` . Typed inputs prevent the model from inventing parameters for operational APIs.

To deploy the agent, do the following:

1.  Create a Cloud Storage bucket that Agent Runtime uses to stage the agent's code:

    ```
    gcloud storage buckets create gs://${PROJECT_ID}-agent-staging \
        --location=${REGION}
    ```

2.  Create a Private Service Connect interface so that the agent can reach your VPC network. Agent Runtime runs in a Google-managed network, so it connects to your VPC network through a network attachment in a dedicated subnet of at least `/28` with Private Google Access and `ACCEPT_MANUAL` enabled. Grant the Gemini platform Service Agent permission to authorize the managed runtime project on the attachment, and grant the DNS Peer role so that it can resolve private Cloud DNS zones:

    ```
    gcloud compute networks subnets create kb-agent-psc-subnet \
        --network=default \
        --region=${REGION} \
        --range=192.168.10.0/28 \
        --enable-private-ip-google-access
    gcloud compute network-attachments create kb-agent-attachment \
        --region=${REGION} \
        --connection-preference=ACCEPT_MANUAL \
        --subnets=kb-agent-psc-subnet
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform.iam.gserviceaccount.com" \
        --role="roles/compute.networkAdmin"
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform.iam.gserviceaccount.com" \
        --role="roles/dns.peer"
    ```

    If `192.168.10.0/28` overlaps a range that's already used in your network, choose another unused RFC 1918 range.

    > **Note:** Granting `roles/compute.networkAdmin` is convenient for testing, but for production deployments follow least privilege by creating a [custom role](https://docs.cloud.google.com/iam/docs/creating-custom-roles) with only `compute.networkAttachments.get` , `compute.networkAttachments.update` , and `compute.regionOperations.get` instead of `roles/compute.networkAdmin` . For more information, see [Using Private Service Connect interface with Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/private-service-connect-interface#using-with-vpc-shared-vpc) .

3.  Create global and regional Private Service Connect endpoints and private Cloud DNS zones for Google APIs. When you attach a Private Service Connect interface, outbound traffic from the agent routes through your VPC network. Pair Private Service Connect endpoints with [private DNS peering](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/private-service-connect-interface#dns-peering) so the agent reaches Google APIs privately without a Cloud NAT gateway or proxy VM:

    1.  Create a [global Private Service Connect endpoint for Google APIs](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis) ( `all-apis` ) using an internal IP address outside the `default` subnets (including auto-mode subnet ranges in `10.128.0.0/9` ), and create a private Cloud DNS zone for `googleapis.com.` :

        ```
        gcloud compute addresses create kb-apis-psc-ip \
            --global \
            --purpose=PRIVATE_SERVICE_CONNECT \
            --addresses=192.168.254.10 \
            --network=default
        gcloud compute forwarding-rules create kbapispsc \
            --global \
            --network=default \
            --address=kb-apis-psc-ip \
            --target-google-apis-bundle=all-apis
        gcloud dns managed-zones create kb-googleapis-zone \
            --description="Private zone for Google APIs PSC endpoint" \
            --dns-name="googleapis.com." \
            --visibility=private \
            --networks=default
        gcloud dns record-sets create googleapis.com. \
            --zone=kb-googleapis-zone \
            --type=A \
            --ttl=300 \
            --rrdatas=192.168.254.10
        gcloud dns record-sets create "*.googleapis.com." \
            --zone=kb-googleapis-zone \
            --type=CNAME \
            --ttl=300 \
            --rrdatas="googleapis.com."
        ```

        > **Note:** Forwarding rule names for the `all-apis` bundle must contain only 1–20 lowercase letters and numbers (no hyphens).

    2.  Create a [regional Private Service Connect endpoint](https://docs.cloud.google.com/vpc/docs/access-regional-google-apis-endpoints) and private Cloud DNS zone for Model Armor. Global `all-apis` endpoints exclude `*.rep.googleapis.com` regional service endpoints, so `modelarmor.${REGION}.rep.googleapis.com` requires its own regional endpoint and DNS zone:

        ```
        gcloud network-connectivity regional-endpoints create kb-modelarmor-psc \
            --region=${REGION} \
            --network=projects/${PROJECT_ID}/global/networks/default \
            --subnetwork=projects/${PROJECT_ID}/regions/${REGION}/subnetworks/default \
            --target-google-api=modelarmor.${REGION}.rep.googleapis.com
        export MODEL_ARMOR_PSC_IP=$(gcloud network-connectivity regional-endpoints describe \
            kb-modelarmor-psc \
            --region=${REGION} \
            --format='value(address)')
        gcloud dns managed-zones create kb-modelarmor-zone \
            --description="Private zone for regional Model Armor PSC endpoint" \
            --dns-name="modelarmor.${REGION}.rep.googleapis.com." \
            --visibility=private \
            --networks=default
        gcloud dns record-sets create "modelarmor.${REGION}.rep.googleapis.com." \
            --zone=kb-modelarmor-zone \
            --type=A \
            --ttl=300 \
            --rrdatas=${MODEL_ARMOR_PSC_IP}
        ```

4.  Install the Agent Platform SDK for Python with ADK support:

    ```
    pip install --upgrade "google-cloud-aiplatform[agent_engines,adk]>=1.112"
    pip install -r subtask4_agent_runtime/requirements.txt
    ```

    The second command installs the agent's own dependencies, because the deploy script imports the agent locally before it deploys it.

5.  Authenticate your local environment with Application Default Credentials so that the Agent Platform SDK can create the agent with your credentials:

    ```
    gcloud auth application-default login
    ```

6.  Grant runtime permissions to the default Agent Runtime service agent ( `service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com` ):

    ```
    gcloud secrets add-iam-policy-binding kb-db-password \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
        --role="roles/secretmanager.secretAccessor"
    for ROLE in roles/aiplatform.user roles/pubsub.publisher \
        roles/modelarmor.user; do
      gcloud projects add-iam-policy-binding ${PROJECT_ID} \
          --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
          --role="${ROLE}"
    done
    ```

    > **Note:** The default Agent Runtime service agent is shared across agents in your project. For production deployments with sensitive secrets, use an isolated [agent identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity) or a dedicated [custom service account](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#custom-service-account) instead.

7.  Deploy the agent by creating a `reasoningEngine` resource. Save the following code as `deploy_agent.py` in the sample's root directory. The code wraps the ADK agent in an `AdkApp` and deploys it to Agent Runtime:

    ```
    import os

    import vertexai
    from vertexai import agent_engines

    PROJECT_ID = os.environ["PROJECT_ID"]
    REGION = os.environ["REGION"]
    DB_HOST = os.environ["DB_HOST"]
    os.environ.setdefault("LOCATION", REGION)

    from subtask4_agent_runtime.agent import root_agent

    client = vertexai.Client(project=PROJECT_ID, location=REGION)

    remote_agent = client.agent_engines.create(
        agent=agent_engines.AdkApp(agent=root_agent),
        config={
            "display_name": "kb-support-agent",
            "requirements": "subtask4_agent_runtime/requirements.txt",
            "extra_packages": [
                "subtask2_chunking_embedding",
                "subtask3_vector_store",
                "subtask4_agent_runtime",
                "subtask5_closed_loop_eval",
            ],
            "staging_bucket": f"gs://{PROJECT_ID}-agent-staging",
            "psc_interface_config": {
                "network_attachment": "kb-agent-attachment",
                "dns_peering_configs": [
                    {
                        "domain": "googleapis.com.",
                        "target_project": PROJECT_ID,
                        "target_network": "default",
                    },
                ],
            },
            "env_vars": {
                "PROJECT_ID": PROJECT_ID,
                "LOCATION": REGION,
                "TELEMETRY_TOPIC": "agent-session-telemetry",
                "DB_HOST": DB_HOST,
                "DB_NAME": "knowledge_base",
                "DB_USER": "app_agent",
                "DB_PASSWORD": {"secret": "kb-db-password", "version": "latest"},
            },
        },
    )
    print(remote_agent.api_resource.name)
    ```

    Run the script with the `-i` flag. The flag keeps the Python session open after deployment so that you can test and delete the agent in later steps:

    ```
    python3 -i deploy_agent.py
    ```

    When deployment finishes, the script prints the agent's resource name, in the format `projects/PROJECT_NUMBER/locations/REGION/reasoningEngines/RESOURCE_ID` . Save this value. You need it to delete the agent if you close the Python session.

    The code reads `PROJECT_ID` , `REGION` , and `DB_HOST` from the environment variables that you exported earlier. `DB_PASSWORD` references the Secret Manager secret, so the password never appears in your code or deployment configuration. `dns_peering_configs` routes DNS lookups for `googleapis.com.` (including `modelarmor.${REGION}.rep.googleapis.com.` ) through the private Cloud DNS zones in your VPC network to the global and regional Private Service Connect endpoints. For more information, see [Environment variables](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent#environment-variables) .

    Deployment can take several minutes. For more information about deployment options, see [Deploy an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) .

    > **Note:** If the deployment fails with the error `The Reasoning Engine's container failed to start` and the agent has no runtime logs, check that the Gemini platform service agents have their default roles. Gemini platform normally grants these roles when you enable the API. To grant them, run the following commands, and then deploy the agent again:

    ```
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform.iam.gserviceaccount.com" \
        --role="roles/aiplatform.serviceAgent"
    gcloud projects add-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
        --role="roles/aiplatform.reasoningEngineServiceAgent"
    ```

The `psc_interface_config` setting connects the agent to your VPC network through the `kb-agent-attachment` network attachment so that it can reach the Cloud SQL Private Service Connect endpoint at `DB_HOST` and resolve the private Cloud DNS zones for Google APIs. You can't change the Private Service Connect interface of an existing agent without recreating it.

### Set up telemetry and gap detection (subtask 5)

The `TelemetryService` class in `subtask5_closed_loop_eval/telemetry.py` publishes each turn outcome to the `agent-session-telemetry` topic without blocking the response to the user. The `GapClusteringService` class in `gap_clusterer.py` takes a cluster of unanswered questions and prompts Gemini to draft a runbook that already includes the required frontmatter.

To store telemetry in BigQuery for analysis, do the following:

1.  Create a dataset and a table for turn events:

    ```
    bq mk --dataset ${PROJECT_ID}:agent_telemetry
    bq mk --table ${PROJECT_ID}:agent_telemetry.turn_events \
        data:STRING
    ```

2.  Let Pub/Sub write to the table. Create the Pub/Sub service agent if it doesn't exist yet, and then grant it the BigQuery Data Editor ( `roles/bigquery.dataEditor` ) role on the table:

    ```
    gcloud beta services identity create --service=pubsub.googleapis.com \
        --project=${PROJECT_ID}
    bq add-iam-policy-binding \
        --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com" \
        --role="roles/bigquery.dataEditor" \
        ${PROJECT_ID}:agent_telemetry.turn_events
    ```

    For more information, see [Create BigQuery subscriptions](https://docs.cloud.google.com/pubsub/docs/create-bigquery-subscription#service-account-roles) .

3.  Create a BigQuery subscription that writes messages from the topic to the table:

    ```
    gcloud pubsub subscriptions create agent-telemetry-to-bq \
        --topic=agent-session-telemetry \
        --bigquery-table=${PROJECT_ID}:agent_telemetry.turn_events
    ```

When a cluster of `no_coverage` turns grows past a threshold that you choose, run the gap clusterer to draft a runbook. Send the draft to the `Content_Owner` for review.

### Test the pipeline

1.  Create a file named `sample-runbook.md` with valid frontmatter:

    ```
    ---
    Target_Audience: All-Employees
    Last_Verified_Date: 2026-11-01
    Content_Owner: "@it-helpdesk"
    ---
    # ZTNA client: Reset your password

    ## Desktop

    1. Open the ZTNA client and click **Forgot password**.
    ```

    > **Note:** Update `Last_Verified_Date` to today's date if more than 540 days have passed since `2026-11-01` ; otherwise validation rejects the article.

2.  Send the runbook to the ingestion service:

    ```
    INGEST_URL=$(gcloud run services describe kb-ingest-service \
        --region=${REGION} --format='value(status.url)')
    curl -X POST "${INGEST_URL}/api/v1/ingest" \
        -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
        -H "Content-Type: application/json" \
        -d "$(jq -n --rawfile md sample-runbook.md \
            '{document_id: "kb-ztna-001",
              title: "ZTNA client: Reset your password",
              source_url: "https://wiki.example.com/kb-ztna-001",
              raw_markdown: $md}')"
    ```

    The response contains `"status": "VALIDATED_AND_CHUNKED"` . The `chunker_response` field contains `"status": "SUCCESS"` and the number of chunks that were written to the database, in `chunks_processed` . The runbook is now searchable.

3.  To see how validation works, change `Target_Audience` to an unsupported value, and then send the request again. The service returns HTTP `422` and an error message that lists the allowed values.

4.  In the Python session from the deploy step, send a question to the deployed agent:

    ```
    import asyncio

    async def query_agent():
        async for event in remote_agent.async_stream_query(
            user_id="USER_ID",
            message="How do I reset my ZTNA password on desktop?",
        ):
            print(event)

    asyncio.run(query_agent())
    ```

    Replace `USER_ID` with an identifier for the test user. The response cites the `ZTNA client: Reset your password > Desktop` heading.

## Clean up

To avoid incurring charges to your Google Cloud account for the resources used in this tutorial, either delete the project that contains the resources, or keep the project and delete the individual resources.

### Delete the project

> **Caution** : Deleting a project has the following effects:
>
> - **Everything in the project is deleted.** If you used an existing project for the tasks in this document, when you delete it, you also delete any other work you've done in the project.
> - **Custom project IDs are lost.** When you created this project, you might have created a custom project ID that you want to use in the future. To preserve the URLs that use the project ID, such as an `appspot.com` URL, delete selected resources inside the project instead of deleting the whole project.
>
> If you plan to explore multiple architectures, tutorials, or quickstarts, reusing projects can help you avoid exceeding project quota limits.

1.  In the Google Cloud console, go to the **Manage resources** page.
2.  In the project list, select the project that you want to delete, and then click **Delete** .
3.  In the dialog, type the project ID, and then click **Shut down** to delete the project.

### Delete individual resources

If you want to keep the project, delete the resources that you created:

1.  In the Python session from the deploy step, delete the agent from Agent Runtime:

    ```
    remote_agent.delete(force=True)
    ```

    > **Note:** If `gcloud compute network-attachments delete kb-agent-attachment` in the next step reports that the attachment is still in use, wait 1–2 minutes for the deleted agent's Private Service Connect interface to release, and then rerun the command.

    If you closed the Python session, delete the agent by using the REST API instead:

    ```
    curl -X DELETE \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        "https://${REGION}-aiplatform.googleapis.com/v1/AGENT_RESOURCE_NAME?force=true"
    ```

    Replace `AGENT_RESOURCE_NAME` with the resource name that `deploy_agent.py` printed. The `force=true` parameter also deletes the agent's sessions.

2.  Delete the remaining resources:

    > **Note:** The sample's Terraform configuration sets `deletion_protection = false` on the Cloud SQL instance. If you set it to `true` , for example for production, set it back to `false` and run `terraform apply` before you run `terraform destroy` .

    > **Note:** If you run cleanup in a new shell, set the `api_endpoint_overrides/modelarmor` property first as shown in [Configure Model Armor](https://docs.cloud.google.com/gemini-enterprise-agent-platform/tutorials/deploy-low-latency-support-agent#configure-model-armor) , and run `gcloud config unset` afterward so the override doesn't persist.

    ```
    export PROJECT_NUMBER=$(gcloud projects describe ${PROJECT_ID} \
        --format='value(projectNumber)')
    gcloud run services delete kb-ingest-service --region=${REGION} --quiet
    gcloud run services delete kb-chunk-embed-service --region=${REGION} --quiet
    gcloud iam service-accounts delete \
        kb-ingest-sa@${PROJECT_ID}.iam.gserviceaccount.com --quiet
    gcloud iam service-accounts delete \
        kb-chunk-embed-sa@${PROJECT_ID}.iam.gserviceaccount.com --quiet
    for ROLE in roles/compute.networkAdmin roles/dns.peer; do
      gcloud projects remove-iam-policy-binding ${PROJECT_ID} \
          --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform.iam.gserviceaccount.com" \
          --role="${ROLE}"
    done
    for ROLE in roles/aiplatform.user roles/pubsub.publisher roles/modelarmor.user; do
      gcloud projects remove-iam-policy-binding ${PROJECT_ID} \
          --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
          --role="${ROLE}"
    done
    gcloud projects remove-iam-policy-binding ${PROJECT_ID} \
        --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
        --role="roles/run.builder"
    gcloud pubsub subscriptions delete agent-telemetry-to-bq --quiet
    bq rm -r -f ${PROJECT_ID}:agent_telemetry
    gcloud storage rm --recursive gs://${PROJECT_ID}-agent-staging
    gcloud storage rm --recursive gs://${PROJECT_ID}-kb-schema
    gcloud model-armor templates delete default-safety-template \
        --location=${REGION} --quiet
    gcloud secrets delete kb-db-password --quiet
    gcloud secrets delete kb-writer-db-password --quiet
    gcloud dns record-sets delete "modelarmor.${REGION}.rep.googleapis.com." \
        --type=A --zone=kb-modelarmor-zone --quiet
    gcloud dns managed-zones delete kb-modelarmor-zone --quiet
    gcloud network-connectivity regional-endpoints delete kb-modelarmor-psc \
        --region=${REGION} --quiet
    gcloud dns record-sets delete "*.googleapis.com." \
        --type=CNAME --zone=kb-googleapis-zone --quiet
    gcloud dns record-sets delete googleapis.com. \
        --type=A --zone=kb-googleapis-zone --quiet
    gcloud dns managed-zones delete kb-googleapis-zone --quiet
    gcloud compute forwarding-rules delete kbapispsc --global --quiet
    gcloud compute addresses delete kb-apis-psc-ip --global --quiet
    gcloud compute network-attachments delete kb-agent-attachment \
        --region=${REGION} --quiet
    gcloud compute networks subnets delete kb-agent-psc-subnet \
        --region=${REGION} --quiet
    cd infra && terraform destroy \
        -var="project_id=${PROJECT_ID}" -var="region=${REGION}"
    gcloud config unset api_endpoint_overrides/modelarmor
    ```

    Because Terraform provisions Cloud SQL with Private Service Connect instead of private services access, `terraform destroy` removes `kb-sql-psc-endpoint` , `kb-sql-psc-ip` , and `kb-lowlatency-store` directly without needing manual VPC peering cleanup. For pricing, see [Private Service Connect pricing](https://cloud.google.com/vpc/pricing#psc-forwarding-rule-apis) .

## What's next

- Explore the complete source code in the [`enterprise-support-adk-pgvector`](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/enterprise-support-adk-pgvector) directory of the `devrel-demos` GitHub repository.
- Learn more about [Agent Development Kit](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk) .
- Learn how to [manage deployed agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) on Agent Runtime.
- Learn about [vector search in Cloud SQL for PostgreSQL](https://docs.cloud.google.com/sql/docs/postgres/generate-manage-vector-embeddings) .
- Learn how to [use Gemini platform models with Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/integrate-cloud-sql-with-vertex-ai) .
- Learn about [Model Armor](https://docs.cloud.google.com/model-armor/overview) .
