---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management
title: Configure token management policies
description: Configure and manage token management policies (token aggregation policies and token budget policies) to govern LLM token consumption across your AI agents.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

This document explains how to create and manage token management policies ( `TokenAggregationPolicy` and `TokenBudgetPolicy` ) to enforce large language model (LLM) token budgets across your AI agents.

For a conceptual overview of how token management policies work together, see [Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview) .

## Limitations

Token management policies have the following limitations:

- You can create at most one `TokenAggregationPolicy` and one `TokenBudgetPolicy` per project.
- Each policy attaches to a single Agent Gateway ( `selfManaged` , backed by Secure Web Proxy) in the same project and location. Google-managed gateways ( `googleManaged` ) aren't supported.
- Each `TokenAggregationPolicy` supports up to 10 aggregation rules ( `rules` ), and each `TokenBudgetPolicy` supports up to 10 token pools ( `tokenPools` ).
- Token management policies are unavailable in Google Cloud Dedicated universes.

> **Warning:** You can't use token management policies with Model Armor.

For more details, see [Limitations for token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview#limitations) .

## Before you begin

Before you create token management policies, complete the following prerequisites.

### Set up authentication

Select the tab for how you plan to use the samples on this page:

### gcloud

In the Google Cloud console, activate Cloud Shell.

At the bottom of the Google Cloud console, a [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works) session starts and displays a command-line prompt. Cloud Shell is a shell environment with the Google Cloud CLI already installed and with values already set for your current project. It can take a few seconds for the session to initialize.

### REST

To use the REST API samples on this page in a local development environment, you use the credentials you provide to the gcloud CLI.

[Install](https://docs.cloud.google.com/sdk/docs/install) the Google Cloud CLI.

If you're using an external identity provider (IdP), you must first [sign in to the gcloud CLI with your federated identity](https://docs.cloud.google.com/iam/docs/workforce-log-in-gcloud) .

For more information, see [Authenticate for using REST](https://docs.cloud.google.com/docs/authentication/rest) in the Google Cloud authentication documentation.

To run the `gcloud alpha` commands in this guide, install or update the `alpha` component ( `gcloud components install alpha` or `gcloud components update` ).

### Enable required APIs

In your Google Cloud project, enable the Network Security API ( `networksecurity.googleapis.com` ) for policy management and the Rate Limiting API ( `ratelimiting.googleapis.com` ) for observability. Also enable the supporting networking and observability APIs:

```
gcloud services enable \
    networksecurity.googleapis.com \
    ratelimiting.googleapis.com \
    networkservices.googleapis.com \
    monitoring.googleapis.com \
    logging.googleapis.com \
    --project=PROJECT_ID
```

Replace `PROJECT_ID` with your Google Cloud project ID.

### Set up Agent Gateway

Route your outbound agent-to-model traffic from agents on Google Kubernetes Engine (GKE) or Cloud Run through your Agent Gateway.

For gateway setup instructions, see the guide for your runtime:

- **GKE** : [Set up Agent Gateway for governed agent outbound access on GKE](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-gke-egress)
- **Cloud Run** : [Govern agents with Agent Gateway](https://docs.cloud.google.com/run/docs/securing/agent-gateway-cloud-run)

### Required roles

To get the permissions that you need to configure or view token management policies, ask your administrator to grant you the following IAM roles on your project:

- Create, view, update, and delete policies: [Network Security Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/networksecurity#networksecurity.admin) ( `roles/networksecurity.admin` )
- View and list policies: [Network Security Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/networksecurity#networksecurity.viewer) ( `roles/networksecurity.viewer` )
- Bind a `TokenAggregationPolicy` to a gateway (in addition to Network Security Admin): [Network Services Admin](https://docs.cloud.google.com/iam/docs/roles-permissions/networkservices#networkservices.admin) ( `roles/networkservices.admin` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

Creating, updating (especially changing the target), or deleting a `TokenAggregationPolicy` manages an `ExtensionBinding` on the target Agent Gateway resource, which requires `networkservices` permissions that aren't included in `roles/networksecurity.admin` . To follow the principle of least privilege, use `roles/networkservices.admin` or a custom role that includes only the `networkservices` permissions in the following table. The [Compute Network Admin role](https://docs.cloud.google.com/iam/docs/roles-permissions/compute#compute.networkAdmin) ( `roles/compute.networkAdmin` ) also includes these binding permissions, but gives broader Compute Engine network administration permissions. The [Service Extensions Admin role](https://docs.cloud.google.com/iam/docs/roles-permissions/networkservices#networkservices.serviceExtensionsAdmin) ( `roles/networkservices.serviceExtensionsAdmin` ) doesn't include the required `networkservices.agentGateways.*` permissions.

To follow the principle of least privilege by using custom IAM roles, include the following permissions as needed:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Resource</th>
<th>Read-only permissions</th>
<th>Write permissions</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>TokenAggregationPolicy</code> and <code>TokenBudgetPolicy</code></td>
<td><ul>
<li><code>networksecurity.tokenManagementPolicies.get</code></li>
<li><code>networksecurity.tokenManagementPolicies.list</code></li>
</ul></td>
<td><ul>
<li><code>networksecurity.tokenManagementPolicies.create</code></li>
<li><code>networksecurity.tokenManagementPolicies.update</code></li>
<li><code>networksecurity.tokenManagementPolicies.delete</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>ExtensionBinding</code></td>
<td><ul>
<li><code>networkservices.extensionBindings.get</code></li>
<li><code>networkservices.extensionBindings.list</code></li>
</ul></td>
<td><ul>
<li><code>networkservices.extensionBindings.create</code></li>
<li><code>networkservices.extensionBindings.update</code></li>
<li><code>networkservices.extensionBindings.delete</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><code>AgentGateway</code></td>
<td><ul>
<li><code>networkservices.agentGateways.get</code></li>
</ul></td>
<td><ul>
<li><code>networkservices.agentGateways.use</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Long-running operations</td>
<td><ul>
<li><code>networksecurity.operations.get</code></li>
<li><code>networksecurity.operations.list</code></li>
<li><code>networkservices.operations.get</code></li>
</ul></td>
<td>None required</td>
</tr>
</tbody>
</table>

## Policy creation order

You must create token management policies in your project in the following order:

1.  [Create a `TokenAggregationPolicy`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management#create-aggregation-policy) to classify requests into token groups for the target Agent Gateway. This policy is the minimum requirement to get granular, agent-level observability into token usage.
2.  Optional: [Create a `TokenBudgetPolicy`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management#create-token-budget-policy) to define shared token pools and enforce token budgets across the token groups defined in your `TokenAggregationPolicy` .

If you create a `TokenBudgetPolicy` before a `TokenAggregationPolicy` exists for the same target Agent Gateway, the service returns a failed precondition error. After you create or update a policy, changes can take a few minutes to propagate to the gateway and Cloud Monitoring.

## Create a token aggregation policy

A `TokenAggregationPolicy` evaluates incoming agent-to-model requests against an ordered list of up to 10 aggregation rules ( `rules` ) and attributes each request's usage to a named `tokenGroup` . The gateway evaluates rules in list order and applies the first match. Each `tokenGroup` name must be unique within the policy.

### `TokenAggregationPolicy` fields

When a single rule specifies multiple match fields ( `agents` , `headers` , or `modelEndpoints` ), requests must satisfy all of them (logical `AND` ). To capture traffic that doesn't match earlier rules, add a catch-all rule at the end of `rules` by omitting `match` or specifying an empty `match` object ( `match: {}` ).

The following table describes the fields in a `TokenAggregationPolicy` :

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>target.resources</code></td>
<td>Required. A list with the full resource name of one Agent Gateway in the same project and location, using this format: <code>["//networkservices.googleapis.com/projects/ </code><var translate="no"> PROJECT_ID </var><code> /locations/ </code><var translate="no"> LOCATION </var><code> /agentGateways/ </code><var translate="no"> AGENT_GATEWAY_ID </var><code> "]</code> .</td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td>Optional. The description of the policy, up to 1,024 characters.</td>
</tr>
<tr class="odd">
<td><code>rules[].tokenGroup</code></td>
<td>Required. A unique logical token group name to which matching requests are assigned. For example, <code>Engineering</code> , <code>Finance</code> , <code>Marketing</code> , or <code>Default</code> .</td>
</tr>
<tr class="even">
<td><code>rules[].match.from.source.agents</code></td>
<td><p>Optional. A list of IAM principal identifiers for the calling agents—not an Agent Uniform Resource Name (URN) or Secure Production Identity Framework for Everyone (SPIFFE) ID. Entries are evaluated with logical <code>OR</code> . Use this field to isolate token budgets across teams or tenants.</p>
<p>The gateway matches values as exact, case-sensitive strings without normalization or configuration-time validation. If a value uses an unsupported format, the service still accepts the policy. However, requests don't match the rule and fall through to later rules (such as a catch-all <code>Default</code> rule). Use one of the following formats (for more information, see <a href="https://docs.cloud.google.com/iam/docs/principal-identifiers#allow">Principal identifiers</a> ):</p>
<ul>
<li><strong>Service account</strong> : <code>serviceAccount: </code><var translate="no"> SERVICE_ACCOUNT_EMAIL</var> (IAM v1 allow-policy format—not a bare email address or IAM v2 <code>principal://iam.googleapis.com/...</code> format).</li>
<li><strong>Agent identity</strong> : <code>principal:// agents.global.org- </code><var translate="no"> ORGANIZATION_ID </var><code> .system.id.goog/ resources/ </code><var translate="no"> SERVICE </var><code> / </code><var translate="no"> RESOURCE_PATH</var> (or <code>proj- </code><var translate="no"> PROJECT_NUMBER</var> when the project isn't in an organization).</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>rules[].match.to.destination.headers</code></td>
<td>Optional. A list of key-value pairs for HTTP request headers ( <code>headerField</code> and <code>value</code> ) to match on outbound requests. Entries are evaluated with logical <code>AND</code> , using a case-insensitive match for <code>headerField</code> and an exact match for <code>value</code> (for example, <code>{"headerField": "Team-Name", "value": "Engineering"}</code> ).</td>
</tr>
<tr class="even">
<td><code>rules[].match.to.destination.modelEndpoints</code></td>
<td>Optional. A list of target model provider endpoints ( <code>modelProviderEndpoint</code> ) to match on outbound requests. Entries are evaluated with logical <code>OR</code> using a case-insensitive host match. For example, <code>aiplatform.googleapis.com</code> , <code>api.anthropic.com</code> , or <code>api.openai.com</code> . Matching by individual model name isn't supported.</td>
</tr>
</tbody>
</table>

### Create the token aggregation policy

Select one of the following options:

### gcloud

1.  Create a YAML file named `token_aggregation_policy.yaml` that defines your target Agent Gateway and aggregation rules.

    The following example defines token groups that align with business priorities by using custom tags that are carried in the `Team-Name` HTTP request header. This configuration tracks usage individually for `Engineering` , `Finance` , and `Marketing` , and groups all remaining traffic under `Default` .

    ```
    target:
      resources:
        - "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
    rules:
      - tokenGroup: "Engineering"
        match:
          to:
            destination:
              headers:
                - headerField: "Team-Name"
                  value: "Engineering"
      - tokenGroup: "Finance"
        match:
          to:
            destination:
              headers:
                - headerField: "Team-Name"
                  value: "Finance"
      - tokenGroup: "Marketing"
        match:
          to:
            destination:
              headers:
                - headerField: "Team-Name"
                  value: "Marketing"
      - tokenGroup: "Default"
    ```

    To group traffic by model provider endpoint instead, use `modelEndpoints` in `match.to.destination` . For example, the following configuration tracks token usage and estimated cost for requests to `aiplatform.googleapis.com` separately from requests to other model providers:

    ```
    target:
      resources:
        - "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
    rules:
      - tokenGroup: "Vertex-AI"
        match:
          to:
            destination:
              modelEndpoints:
                - modelProviderEndpoint: "aiplatform.googleapis.com"
      - tokenGroup: "Other"
    ```

2.  Import the policy by running the `gcloud alpha network-security token-aggregation-policies import` command:

    ```
    gcloud alpha network-security token-aggregation-policies import \
        AGGREGATION_POLICY_ID \
        --location=LOCATION \
        --project=PROJECT_ID \
        --source=token_aggregation_policy.yaml
    ```

    Replace the following:

    - `PROJECT_ID` : the Google Cloud project ID.
    - `LOCATION` : the region for the gateway resources, such as `us-central1` .
    - `AGENT_GATEWAY_ID` : the ID of the target Agent Gateway.
    - `AGGREGATION_POLICY_ID` : a unique ID for the token aggregation policy, such as `my-token-aggregation-policy` .

    Changes can take a few minutes to propagate to the gateway and Monitoring.

### REST

The following example groups traffic by the `Team-Name` HTTP request header ( `Engineering` , `Finance` , and `Marketing` ) and assigns all remaining traffic to `Default` . To create the policy, send a `POST` request to the `tokenAggregationPolicies.create` method:

```
curl -X POST \
    "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenAggregationPolicies?tokenAggregationPolicyId=AGGREGATION_POLICY_ID" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    -d '{
      "description": "Aggregate agent token consumption by team",
      "target": {
        "resources": [
          "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
        ]
      },
      "rules": [
        {
          "tokenGroup": "Engineering",
          "match": {
            "to": {
              "destination": {
                "headers": [
                  {
                    "headerField": "Team-Name",
                    "value": "Engineering"
                  }
                ]
              }
            }
          }
        },
        {
          "tokenGroup": "Finance",
          "match": {
            "to": {
              "destination": {
                "headers": [
                  {
                    "headerField": "Team-Name",
                    "value": "Finance"
                  }
                ]
              }
            }
          }
        },
        {
          "tokenGroup": "Marketing",
          "match": {
            "to": {
              "destination": {
                "headers": [
                  {
                    "headerField": "Team-Name",
                    "value": "Marketing"
                  }
                ]
              }
            }
          }
        },
        {
          "tokenGroup": "Default",
          "match": {}
        }
      ]
    }'
```

Replace the following:

- `PROJECT_ID` : the Google Cloud project ID.
- `LOCATION` : the region for the gateway resources, such as `us-central1` .
- `AGGREGATION_POLICY_ID` : a unique ID for the token aggregation policy, such as `my-token-aggregation-policy` .
- `AGENT_GATEWAY_ID` : the ID of the target Agent Gateway.

This request returns a long-running operation. Before creating a dependent `TokenBudgetPolicy` , poll the operation until `"done": true` :

```
curl "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/operations/OPERATION_ID" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

Replace `OPERATION_ID` with the operation ID returned by the `POST` response. Changes can take a few minutes to propagate to the gateway and Monitoring.

## Optional: Create a token budget policy

After your `TokenAggregationPolicy` is active, create a `TokenBudgetPolicy` for the same Agent Gateway to define up to 10 shared token pools ( `tokenPools` ) and token budgets.

### `TokenBudgetPolicy` fields

The following table describes the fields in a `TokenBudgetPolicy` :

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>target.resources</code></td>
<td>Required. Must match the target Agent Gateway resource of your <code>TokenAggregationPolicy</code> : <code>["//networkservices.googleapis.com/projects/ </code><var translate="no"> PROJECT_ID </var><code> /locations/ </code><var translate="no"> LOCATION </var><code> /agentGateways/ </code><var translate="no"> AGENT_GATEWAY_ID </var><code> "]</code> .</td>
</tr>
<tr class="even">
<td><code>tokenPools[].id</code></td>
<td>Required. A unique identifier for the token pool within the policy. For example, <code>premium-pool</code> or <code>Default</code> .</td>
</tr>
<tr class="odd">
<td><code>tokenPools[].tokenGroupMemberships</code></td>
<td>Required. One or more <code>tokenGroup</code> names defined in your <code>TokenAggregationPolicy</code> that share this pool's budget. Each token group can belong to at most one token pool. For example, <code>["Engineering", "Finance", "Marketing"]</code> .</td>
</tr>
<tr class="even">
<td><code>tokenPools[].budget.maxTokens</code></td>
<td>Required. The maximum number of tokens allowed for the pool during each reset period. For example, <code>5000000</code> .</td>
</tr>
<tr class="odd">
<td><code>tokenPools[].budget.resetPeriod</code></td>
<td>Required. The interval at which the pool's token counter resets to zero:
<ul>
<li><code>DAILY</code> : resets daily at midnight US and Canadian Pacific Time ( <code>US/Pacific</code> ; UTC-8 standard, UTC-7 daylight saving).</li>
<li><code>HOURLY</code> : resets at the top of each UTC hour.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>tokenPools[].budget.alertThreshold</code></td>
<td>Optional. A floating-point fraction of <code>maxTokens</code> greater than <code>0.0</code> and less than <code>1.0</code> that triggers an early-warning log entry ( <code>STATUS_ALERT_THRESHOLD_REACHED</code> ) in Cloud Logging. For example, use <code>0.6</code> to alert at 60% of capacity. Setting <code>1.0</code> doesn't emit <code>STATUS_ALERT_THRESHOLD_REACHED</code> (only <code>STATUS_FULL_THRESHOLD_REACHED</code> fires at 100%).</td>
</tr>
<tr class="odd">
<td><code>tokenPools[].budget.dryRun</code></td>
<td>Optional. Controls whether the pool operates in dry-run mode:
<ul>
<li><code>false</code> (default): Enforces the token budget. When usage reaches 100% of <code>maxTokens</code> , the gateway logs <code>STATUS_FULL_THRESHOLD_REACHED</code> and rejects subsequent LLM requests with an HTTP <code>429 Too Many Requests</code> status code until the next reset period. Because the gateway records output tokens after responses complete, concurrent in-flight requests can exceed <code>maxTokens</code> before later requests are rejected.</li>
<li><code>true</code> : Enables dry-run (alert-only) mode. The gateway counts usage and emits threshold alert logs but doesn't block requests with an HTTP <code>429</code> status code when usage exceeds <code>maxTokens</code> .</li>
</ul></td>
</tr>
</tbody>
</table>

### Create the token budget policy

This example continues from the preceding `TokenAggregationPolicy` examples that group traffic into `Engineering` , `Finance` , `Marketing` , and `Default` . The policy sets a shared daily budget of 5,000,000 tokens for `Engineering` , `Finance` , and `Marketing` , and a daily budget of 100,000 tokens for `Default` . First, enable both pools in dry-run mode ( `dryRun: true` ) and set a 60% alert threshold ( `alertThreshold: 0.6` ). This configuration lets you evaluate usage and threshold alerts before the gateway rejects requests with an HTTP `429` status code.

For budget enforcement ( `dryRun: false` ), match attested IAM principals in your `TokenAggregationPolicy` unless a trusted proxy strips and overwrites HTTP request headers first.

Select one of the following options:

### gcloud

1.  Create a YAML file named `token_budget_policy.yaml` that maps your token groups to token pools:

    ```
    target:
      resources:
        - "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
    tokenPools:
      - id: "premium-pool"
        tokenGroupMemberships: ["Engineering", "Finance", "Marketing"]
        budget:
          maxTokens: 5000000
          resetPeriod: DAILY
          dryRun: true
          alertThreshold: 0.6
      - id: "Default"
        tokenGroupMemberships: ["Default"]
        budget:
          maxTokens: 100000
          resetPeriod: DAILY
          dryRun: true
          alertThreshold: 0.6
    ```

2.  Import the policy by running the `gcloud alpha network-security token-budget-policies import` command:

    ```
    gcloud alpha network-security token-budget-policies import \
        BUDGET_POLICY_ID \
        --location=LOCATION \
        --project=PROJECT_ID \
        --source=token_budget_policy.yaml
    ```

    Replace the following:

    - `PROJECT_ID` : the Google Cloud project ID
    - `LOCATION` : the region for the gateway resources, such as `us-central1`
    - `AGENT_GATEWAY_ID` : the ID of the target Agent Gateway
    - `BUDGET_POLICY_ID` : a unique ID for the token budget policy, such as `my-token-budget-policy`

    Changes can take a few minutes to propagate to the gateway and Monitoring.

### REST

To create a token budget policy, send a `POST` request to the `tokenBudgetPolicies.create` method:

```
curl -X POST \
    "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenBudgetPolicies?tokenBudgetPolicyId=BUDGET_POLICY_ID" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    -d '{
      "description": "Shared daily token budgets for enterprise teams",
      "target": {
        "resources": [
          "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
        ]
      },
      "tokenPools": [
        {
          "id": "premium-pool",
          "tokenGroupMemberships": [
            "Engineering",
            "Finance",
            "Marketing"
          ],
          "budget": {
            "maxTokens": "5000000",
            "resetPeriod": "DAILY",
            "dryRun": true,
            "alertThreshold": 0.6
          }
        },
        {
          "id": "Default",
          "tokenGroupMemberships": [
            "Default"
          ],
          "budget": {
            "maxTokens": "100000",
            "resetPeriod": "DAILY",
            "dryRun": true,
            "alertThreshold": 0.6
          }
        }
      ]
    }'
```

Replace the following:

- `PROJECT_ID` : the Google Cloud project ID
- `LOCATION` : the region for the gateway resources, such as `us-central1`
- `BUDGET_POLICY_ID` : a unique ID for the token budget policy, such as `my-token-budget-policy`
- `AGENT_GATEWAY_ID` : the ID of the target Agent Gateway

This request returns a long-running operation. Poll the operation endpoint shown in the [token aggregation policy creation step](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management#create-aggregation-policy-steps) until `"done": true` . Changes can take a few minutes to propagate to the gateway and Monitoring.

### Enable dry-run mode

Before strictly rejecting requests with an HTTP `429` status code in production, test token pools in dry-run mode by setting `dryRun: true` on the pool's `budget` .

When you enable dry-run mode, the following occurs:

- The gateway monitors token consumption and estimated costs and exports them to Monitoring across all matched token groups and pools.
- The gateway writes threshold alert logs ( `STATUS_ALERT_THRESHOLD_REACHED` and `STATUS_FULL_THRESHOLD_REACHED` ) to Logging when pool usage crosses `alertThreshold` or `maxTokens` .
- The gateway doesn't block agent requests with an HTTP `429` status code.

After you [query token management metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management#query-metrics-api) in Monitoring to verify your baseline token consumption, [update the policy](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management#update-policy) to set `dryRun: false` and enforce HTTP `429` rejections.

## Verify your token management policies

After you create your policies, wait a few minutes for propagation and then run the `describe` commands or `GET` requests in [List and describe policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management#list-describe-policies) . Confirm that the returned resources match your target Agent Gateway, `rules` , and `tokenPools` . For a REST `GET` request (or a `describe` command that includes `--format=json` ), the output is similar to the following:

```
{
  "name": "projects/PROJECT_NUMBER/locations/us-central1/tokenBudgetPolicies/my-token-budget-policy",
  "target": {
    "resources": [
      "//networkservices.googleapis.com/projects/PROJECT_NUMBER/locations/us-central1/agentGateways/my-gateway"
    ]
  },
  "tokenPools": [
    {
      "id": "premium-pool",
      "tokenGroupMemberships": ["Engineering", "Finance", "Marketing"],
      ...
    },
    ...
  ]
}
```

In this output, `PROJECT_NUMBER` is your numeric Google Cloud project number. The service returns the project number even if you created the policy by using a project ID.

## Manage token management policies

You can list, inspect, update, and delete your token management policies using the Google Cloud CLI or the REST API.

### List and describe policies

Select one of the following options:

### gcloud

To list all token aggregation policies in a location, run the `gcloud alpha network-security token-aggregation-policies list` command:

```
gcloud alpha network-security token-aggregation-policies list \
    --location=LOCATION \
    --project=PROJECT_ID
```

To list all token budget policies in a location, run the `gcloud alpha network-security token-budget-policies list` command:

```
gcloud alpha network-security token-budget-policies list \
    --location=LOCATION \
    --project=PROJECT_ID
```

To describe a specific token aggregation policy, run the `gcloud alpha network-security token-aggregation-policies describe` command:

```
gcloud alpha network-security token-aggregation-policies describe \
    AGGREGATION_POLICY_ID \
    --location=LOCATION \
    --project=PROJECT_ID
```

To describe a specific token budget policy, run the `gcloud alpha network-security token-budget-policies describe` command:

```
gcloud alpha network-security token-budget-policies describe \
    BUDGET_POLICY_ID \
    --location=LOCATION \
    --project=PROJECT_ID
```

Replace the following:

- `LOCATION` : the region for the gateway resources, such as `us-central1`
- `PROJECT_ID` : the Google Cloud project ID
- `AGGREGATION_POLICY_ID` : the ID of the token aggregation policy, such as `my-token-aggregation-policy`
- `BUDGET_POLICY_ID` : the ID of the token budget policy, such as `my-token-budget-policy`

### REST

To list all token aggregation policies or token budget policies in a location, send a `GET` request to the collection endpoint:

```
curl "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenAggregationPolicies" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

```
curl "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenBudgetPolicies" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

To retrieve a specific token aggregation policy, send the following `GET` request:

```
curl "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenAggregationPolicies/AGGREGATION_POLICY_ID" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

To retrieve a specific token budget policy, send the following `GET` request:

```
curl "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenBudgetPolicies/BUDGET_POLICY_ID" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

Replace the following:

- `PROJECT_ID` : the Google Cloud project ID
- `LOCATION` : the region for the gateway resources, such as `us-central1`
- `AGGREGATION_POLICY_ID` : the ID of the token aggregation policy, such as `my-token-aggregation-policy`
- `BUDGET_POLICY_ID` : the ID of the token budget policy, such as `my-token-budget-policy`

### Update a policy

Update your `TokenAggregationPolicy` to change `rules` , or update your `TokenBudgetPolicy` to change `tokenPools` (for example, to disable dry-run mode and enforce HTTP `429` rejections).

> **Caution:** Updating `rules` or `tokenPools` replaces the entire list in the policy. Include all existing entries that you want to retain in the YAML file or update payload. If you omit an entry, the service removes it from the policy.

Select one of the following options:

### gcloud

1.  Update `token_budget_policy.yaml` to set `dryRun: false` (and adjust `maxTokens` or `alertThreshold` as needed):

    ```
    target:
      resources:
        - "//networkservices.googleapis.com/projects/PROJECT_ID/locations/LOCATION/agentGateways/AGENT_GATEWAY_ID"
    tokenPools:
      - id: "premium-pool"
        tokenGroupMemberships: ["Engineering", "Finance", "Marketing"]
        budget:
          maxTokens: 5000000
          resetPeriod: DAILY
          alertThreshold: 0.6
          dryRun: false
      - id: "Default"
        tokenGroupMemberships: ["Default"]
        budget:
          maxTokens: 100000
          resetPeriod: DAILY
          alertThreshold: 0.6
          dryRun: false
    ```

    Replace `AGENT_GATEWAY_ID` with the ID of the target Agent Gateway resource.

2.  Reimport the policy by running the `gcloud alpha network-security token-budget-policies import` command:

    ```
    gcloud alpha network-security token-budget-policies import \
        BUDGET_POLICY_ID \
        --location=LOCATION \
        --project=PROJECT_ID \
        --source=token_budget_policy.yaml
    ```

    To update a `TokenAggregationPolicy` instead, edit `token_aggregation_policy.yaml` and run `gcloud alpha network-security token-aggregation-policies import` . Changes can take a few minutes to propagate.

### REST

To update a token budget policy, send a `PATCH` request with the `updateMask` query parameter:

```
curl -X PATCH \
    "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenBudgetPolicies/BUDGET_POLICY_ID?updateMask=tokenPools" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    -d '{
      "tokenPools": [
        {
          "id": "premium-pool",
          "tokenGroupMemberships": [
            "Engineering",
            "Finance",
            "Marketing"
          ],
          "budget": {
            "maxTokens": "5000000",
            "resetPeriod": "DAILY",
            "alertThreshold": 0.6,
            "dryRun": false
          }
        },
        {
          "id": "Default",
          "tokenGroupMemberships": [
            "Default"
          ],
          "budget": {
            "maxTokens": "100000",
            "resetPeriod": "DAILY",
            "alertThreshold": 0.6,
            "dryRun": false
          }
        }
      ]
    }'
```

To update a `TokenAggregationPolicy` instead, send a `PATCH` request to `tokenAggregationPolicies/ `` AGGREGATION_POLICY_ID `` ?updateMask=rules` with the full replacement `rules` array. Poll the returned long-running operation until `"done": true` ; changes can take a few minutes to propagate.

### Delete policies

Because of the policy dependency hierarchy, you must delete token management policies in the following order:

1.  Delete the `TokenBudgetPolicy` .
2.  Delete the `TokenAggregationPolicy` .

Deleting the `TokenAggregationPolicy` automatically removes its managed `ExtensionBinding` without deleting the underlying Agent Gateway or Secure Web Proxy resources.

> **Caution:** Don't manually modify or delete the managed `ExtensionBinding` resource while your `TokenAggregationPolicy` is active. Manually removing the binding stops token monitoring and budget enforcement on the gateway even though your policies still exist. To remove the binding, delete the `TokenAggregationPolicy` instead.

Select one of the following options:

### gcloud

1.  Delete the token budget policy:

    ```
    gcloud alpha network-security token-budget-policies delete \
        BUDGET_POLICY_ID \
        --location=LOCATION \
        --project=PROJECT_ID
    ```

2.  Delete the token aggregation policy:

    ```
    gcloud alpha network-security token-aggregation-policies delete \
        AGGREGATION_POLICY_ID \
        --location=LOCATION \
        --project=PROJECT_ID
    ```

### REST

1.  Delete the token budget policy and poll the returned long-running operation until `"done": true` :

    ```
    curl -X DELETE \
        "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenBudgetPolicies/BUDGET_POLICY_ID" \
        -H "Authorization: Bearer $(gcloud auth print-access-token)"
    ```

2.  Delete the token aggregation policy and poll the returned long-running operation until `"done": true` :

    ```
    curl -X DELETE \
        "https://networksecurity.googleapis.com/v1alpha1/projects/PROJECT_ID/locations/LOCATION/tokenAggregationPolicies/AGGREGATION_POLICY_ID" \
        -H "Authorization: Bearer $(gcloud auth print-access-token)"
    ```

## What's next

- [Monitor token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management)
- [Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview)
- [Set up Agent Gateway for governed agent outbound access on GKE](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-gke-egress)
- [Govern agents with Agent Gateway](https://docs.cloud.google.com/run/docs/securing/agent-gateway-cloud-run)
