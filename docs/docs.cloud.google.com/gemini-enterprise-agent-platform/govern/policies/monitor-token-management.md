---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management
title: Monitor token management policies
description: View Cloud Monitoring metrics and Cloud Logging threshold alert logs for token management policies, including token consumption, estimated cost, and pool budget alerts.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

Token management policies export metrics and logs when your governed AI agents interact with large language models (LLMs). Use [Cloud Monitoring](https://docs.cloud.google.com/monitoring/docs) to track token consumption and attribute estimated LLM costs across teams and models. Use [Cloud Logging](https://docs.cloud.google.com/logging/docs) to receive alerts when shared token pools approach or exhaust their configured budgets.

For conceptual background, see [Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview) .

## Before you begin

1.  Configure a `TokenAggregationPolicy` (and, optionally, a `TokenBudgetPolicy` for threshold alert logs) on an Agent Gateway. For instructions, see [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management) .

2.  Enable the Rate Limiting API ( `ratelimiting.googleapis.com` ), the Cloud Monitoring API ( `monitoring.googleapis.com` ), and the Cloud Logging API ( `logging.googleapis.com` ) in your Google Cloud project:

    ```
    gcloud services enable \
        ratelimiting.googleapis.com \
        monitoring.googleapis.com \
        logging.googleapis.com \
        --project=PROJECT_ID
    ```

    Replace `PROJECT_ID` with your Google Cloud project ID.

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

### Required roles

To get the permissions that you need to view token management metrics and threshold alert logs, ask your administrator to grant you the following IAM roles on your project:

- View metrics: [Monitoring Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/monitoring#monitoring.viewer) ( `roles/monitoring.viewer` )
- View alert logs: [Logs Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/logging#logging.viewer) ( `roles/logging.viewer` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Supported built-in metrics

Token management metrics are associated with the `ratelimiting.googleapis.com/Agent` (Agent) monitored resource and are identified by the following resource labels:

- `resource_container` : the consumer project number that's associated with this resource.
- `location` : the configured region where the gateway runs (for example, `us-central1` ).
- `agent_id` : the exact, case-sensitive IAM principal identifier of the calling agent, or `unknown` if unavailable. Valid values are service account principals ( `serviceAccount: `` SERVICE_ACCOUNT_EMAIL` ) or agent identity principals ( `principal://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/resources/ `` SERVICE `` / `` RESOURCE_PATH` , or `proj- `` PROJECT_NUMBER` when the project isn't in an organization). This label doesn't use bare email addresses, IAM v2 `principal://iam.googleapis.com/...` identifiers, Agent Uniform Resource Names (URNs), or Secure Production Identity Framework for Everyone (SPIFFE) IDs. For more information, see [Principal identifiers](https://docs.cloud.google.com/iam/docs/principal-identifiers#allow) .
- `target` : the policy target identifier (the consumer project number when `target_type` is `project` ).
- `target_type` : the resource type of the target (for example, `project` ).

The following table describes the supported built-in metrics:

| Metric                                                                  | Kind and type          | Unit      | What it measures                                                                        |
|-------------------------------------------------------------------------|------------------------|-----------|-----------------------------------------------------------------------------------------|
| `ratelimiting.googleapis.com/gen_ai.client.token.usage`                 | `DELTA` `DISTRIBUTION` | `{token}` | Number of input and output tokens consumed across governed agent-to-model requests.     |
| `ratelimiting.googleapis.com/gcp.token_management.token.estimated_cost` | `DELTA` `DISTRIBUTION` | `1` (USD) | Estimated cost of input and output tokens consumed, based on default per-model pricing. |

The `gcp.token_management.token.estimated_cost` metric provides an informational estimate based on default list rates, not authoritative billing data. It might not reflect negotiated discounts, taxes, or recent provider pricing changes.

### Metric labels

Each metric carries [OpenTelemetry generative AI semantic convention](https://opentelemetry.io/docs/specs/semconv/gen-ai/) labels and Google Cloud token management labels for filtering and aggregation. The following table lists the primary metric labels and representative example values:

| Label                             | Applies to                                       | Description and example values                                                                                                                                                                                   |
|-----------------------------------|--------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `gen_ai.provider.name`            | Both metrics                                     | The generative AI provider. For example, `gcp.vertex_ai` , `gcp.gemini` , `openai` , or `anthropic` .                                                                                                            |
| `gen_ai.token.type`               | Both metrics                                     | The granular type of token that's counted: `input_other` , `input_cache_read` , `input_cache_creation` , `output_other` , `output_reasoning` , or `input_estimated` (fallback when actual usage is unavailable). |
| `gen_ai.request.model`            | Both metrics                                     | The name of the generative AI model that's specified in the request. For example, `gemini-2.5-pro` or `gpt-4` .                                                                                                  |
| `gen_ai.response.model`           | Both metrics                                     | The name of the generative AI model that generated the response.                                                                                                                                                 |
| `server.address`                  | Both metrics                                     | The generative AI server address. For example, `aiplatform.googleapis.com` .                                                                                                                                     |
| `server.port`                     | Both metrics                                     | The generative AI server port. For example, `443` .                                                                                                                                                              |
| `gcp.token_management.group_name` | Both metrics                                     | The token group name that's matched from your `TokenAggregationPolicy` (for example, `Engineering` , `Finance` , or `Marketing` ). If the request doesn't match any rule, this label is set to `unmatched` .     |
| `gcp.token_management.pool_name`  | Both metrics                                     | The token pool ID that's matched from your `TokenBudgetPolicy` (for example, `premium-pool` or `Default` ). If the request doesn't match any token pool, this label is set to `undefined` .                      |
| `gcp.token_management.currency`   | `gcp.token_management.token.estimated_cost` only | The currency of the estimated token cost. For example, `USD` .                                                                                                                                                   |
| `cost_per_token`                  | `gcp.token_management.token.estimated_cost` only | The per-token price that's used to calculate the estimated cost (for example, `0.000001` , illustrative only—not an actual model price).                                                                         |

## Query token management metrics

You can query token management metrics using the [Monitoring API v3](https://docs.cloud.google.com/monitoring/api/v3) and [Prometheus Query Language (PromQL)](https://docs.cloud.google.com/monitoring/promql) .

### List available metric definitions

To list the token management metric descriptors, send a `GET` request to the `projects.metricDescriptors.list` method:

```
curl -G \
    "https://monitoring.googleapis.com/v3/projects/PROJECT_ID/metricDescriptors" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    --data-urlencode 'filter=metric.type=starts_with("ratelimiting.googleapis.com/")'
```

Replace `PROJECT_ID` with your Google Cloud project ID.

### Query usage and estimated cost using the REST API

To retrieve time series data for token consumption over a specific time window, send a `GET` request to the `projects.timeSeries.list` method:

```
curl -G "https://monitoring.googleapis.com/v3/projects/PROJECT_ID/timeSeries" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    --data-urlencode 'filter=metric.type="ratelimiting.googleapis.com/gen_ai.client.token.usage"' \
    --data-urlencode 'interval.startTime=START_TIME' \
    --data-urlencode 'interval.endTime=END_TIME'
```

To retrieve time series data for estimated token cost over a specific time window, filter on `ratelimiting.googleapis.com/gcp.token_management.token.estimated_cost` :

```
curl -G "https://monitoring.googleapis.com/v3/projects/PROJECT_ID/timeSeries" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    --data-urlencode 'filter=metric.type="ratelimiting.googleapis.com/gcp.token_management.token.estimated_cost"' \
    --data-urlencode 'interval.startTime=START_TIME' \
    --data-urlencode 'interval.endTime=END_TIME'
```

Replace the following:

- `START_TIME` : the start of the time interval in RFC 3339 format, such as `2026-10-16T00:00:00Z`
- `END_TIME` : the end of the time interval in RFC 3339 format, such as `2026-10-16T12:00:00Z`

### Query token usage by token group and token type

Run the following PromQL query in the Monitoring PromQL editor (see [PromQL in Monitoring](https://docs.cloud.google.com/monitoring/promql/promql-in-monitoring) ) to get the per-second token rate over a 5-minute rolling window, grouped by `gcp.token_management.group_name` and the granular [metric labels](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management#metric-labels) for `gen_ai.token.type` :

```
sum by ("gcp.token_management.group_name", "gen_ai.token.type") (
  rate(
    ratelimiting_googleapis_com:gen_ai_client_token_usage_sum{
      monitored_resource="ratelimiting.googleapis.com/Agent"
    }[5m]
  )
)
```

> **Note:** To identify which agents are sending traffic that doesn't match any rule in your `TokenAggregationPolicy` , filter on `"gcp.token_management.group_name"="unmatched"` in the selector and group by `agent_id` .

### Query estimated token cost by pool and model

Run the following PromQL query in the Monitoring PromQL editor to get the total estimated token cost in USD over a 1-hour window, grouped by `gcp.token_management.pool_name` and `gen_ai.request.model` :

```
sum by ("gcp.token_management.pool_name", "gen_ai.request.model") (
  increase(
    ratelimiting_googleapis_com:gcp_token_management_token_estimated_cost_sum{
      monitored_resource="ratelimiting.googleapis.com/Agent"
    }[1h]
  )
)
```

## View threshold alert logs

When a token pool's cumulative token usage crosses `alertThreshold` or reaches 100% of `maxTokens` , token management policies write a structured warning log entry to Logging with the following metadata:

- **Log name** : `projects/ `` PROJECT_ID `` /logs/ratelimiting.googleapis.com%2Ftoken_management_alert_logs`
- **Monitored resource** : `ratelimiting.googleapis.com/Target` (Rate Limiting Target), with resource labels `resource_container` , `location` , `target` , and `target_type`

### Query threshold alert logs

Select one of the following options:

### gcloud

To read token management threshold alert logs, run the `gcloud logging read` command:

```
gcloud logging read \
    'resource.type="ratelimiting.googleapis.com/Target" AND logName="projects/PROJECT_ID/logs/ratelimiting.googleapis.com%2Ftoken_management_alert_logs"' \
    --project=PROJECT_ID \
    --limit=10
```

Replace `PROJECT_ID` with your Google Cloud project ID.

### REST

To query token management threshold alert logs, send a `POST` request to the `entries.list` method:

```
curl -X POST "https://logging.googleapis.com/v2/entries:list" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    -d '{
      "resourceNames": ["projects/PROJECT_ID"],
      "filter": "resource.type=\"ratelimiting.googleapis.com/Target\" AND logName=\"projects/PROJECT_ID/logs/ratelimiting.googleapis.com%2Ftoken_management_alert_logs\"",
      "orderBy": "timestamp desc",
      "pageSize": 10
    }'
```

Replace `PROJECT_ID` with your Google Cloud project ID.

### Sample threshold alert log entry

The following example shows a `token_management_alert_logs` entry that's emitted when a token pool crosses `alertThreshold` :

```
{
  "logName": "projects/PROJECT_ID/logs/ratelimiting.googleapis.com%2Ftoken_management_alert_logs",
  "resource": {
    "type": "ratelimiting.googleapis.com/Target",
    "labels": {
      "resource_container": "PROJECT_NUMBER",
      "location": "LOCATION",
      "target": "PROJECT_NUMBER",
      "target_type": "project"
    }
  },
  "severity": "WARNING",
  "jsonPayload": {
    "status": "STATUS_ALERT_THRESHOLD_REACHED",
    "budget_policy": {
      "name": "projects/PROJECT_NUMBER/locations/LOCATION/tokenBudgetPolicies/my-token-budget-policy",
      "pool_name": "premium-pool",
      "configured_max_token_count": 5000000,
      "used_token_count": 3001250
    }
  }
}
```

This output includes the following values:

- `PROJECT_ID` : your Google Cloud project ID
- `PROJECT_NUMBER` : your Google Cloud project number
- `LOCATION` : the region for the gateway resources, such as `us-central1`

### Alert log payload fields

The following table describes the fields in the `jsonPayload` of a threshold alert log entry:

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
<td><code>jsonPayload.status</code></td>
<td>The threshold event that triggered the log entry:
<ul>
<li><code>STATUS_ALERT_THRESHOLD_REACHED</code> : Cumulative token usage in the pool crossed the configured <code>alertThreshold</code> fraction of <code>maxTokens</code> .</li>
<li><code>STATUS_FULL_THRESHOLD_REACHED</code> : Cumulative token usage in the pool reached 100% of <code>maxTokens</code> . If <code>dryRun</code> is set to <code>false</code> , the gateway rejects subsequent requests with an HTTP <code>429</code> status code until the next reset period.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>jsonPayload.budget_policy.name</code></td>
<td>The full resource name of the <code>TokenBudgetPolicy</code> that triggered the alert.</td>
</tr>
<tr class="odd">
<td><code>jsonPayload.budget_policy.pool_name</code></td>
<td>The ID of the token pool within the policy. For example, <code>premium-pool</code> .</td>
</tr>
<tr class="even">
<td><code>jsonPayload.budget_policy.configured_max_token_count</code></td>
<td>The pool's configured <code>maxTokens</code> budget for the reset period.</td>
</tr>
<tr class="odd">
<td><code>jsonPayload.budget_policy.used_token_count</code></td>
<td>The cumulative number of tokens that the pool consumed when it reached the threshold.</td>
</tr>
</tbody>
</table>

## Create alerts

You can configure automated notifications in Monitoring using either log-based alerts or metric-based alerting policies:

- **Log-based budget threshold alerts** : Create a [log-based alert policy](https://docs.cloud.google.com/logging/docs/alerting/log-based-alerts) that matches `logName:"ratelimiting.googleapis.com%2Ftoken_management_alert_logs"` and filters on `jsonPayload.status="STATUS_ALERT_THRESHOLD_REACHED"` or `jsonPayload.status="STATUS_FULL_THRESHOLD_REACHED"` . This policy notifies your team when a token pool approaches or exhausts its hourly or daily budget.

- **Metric-based spend and consumption spike alerts** : Create a [metric-based alerting policy](https://docs.cloud.google.com/monitoring/alerts/using-alerting-api) on `ratelimiting.googleapis.com/gen_ai.client.token.usage` or `ratelimiting.googleapis.com/gcp.token_management.token.estimated_cost` . Use this policy to detect spikes in token consumption or traffic in the `unmatched` token group ( `metric.labels."gcp.token_management.group_name"="unmatched"` ).

## What's next

- [Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview)
- [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management)
- [Monitor traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway)
