---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview
title: Token management policies overview
description: Learn how token management policies let you monitor and attribute LLM token usage and enforce shared token budgets across AI agents.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

## Overview

Token management policies let you monitor and attribute large language model (LLM) token usage and enforce shared token budgets across your enterprise AI agents. To get started, see [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management) .

When AI agents interact with LLMs, request-count rate limiting such as requests per second or requests per minute isn't sufficient to control spend or capacity. A single HTTP request to an LLM can consume anywhere from a dozen to over 100,000 tokens. Without token-level governance, a single runaway agent loop can exhaust shared enterprise model quotas and cause unexpected cost spikes. To manage AI spend, enterprises also need to set model quota budgets for users and departments across their organization.

With token management policies, you can do the following:

- Calculate input and output token usage across governed agent-to-model interactions routed through Agent Gateway, including subcategories such as cached input and reasoning output tokens.
- Attribute token consumption and estimated cost to custom token groups and individual calling agents across models hosted on Gemini Enterprise Agent Platform or other model hosting platforms.
- Enforce shared token budgets in real time, emitting threshold alerts or returning HTTP `429 Too Many Requests` when a token pool's budget is exhausted.
- Export granular observability telemetry to Cloud Monitoring and aggregate token usage alerting in Cloud Logging.

## How it works

Figure 1 shows how token management policies evaluate LLM requests and responses at the gateway layer.

![**Figure 1.** Token management policies evaluate LLM traffic at the gateway layer (click to enlarge).](https://docs.cloud.google.com/static/gemini-enterprise-agent-platform/images/token-management-overview.svg)

### Token management policies

You configure two token management policies that work together to classify traffic and enforce token budgets:

- **Token aggregation policy ( `TokenAggregationPolicy` )** : Classifies incoming agent-to-model requests on a target regional self-managed Agent Gateway and aggregates their token consumption into logical **token groups** . You can group requests by HTTP request headers, model provider endpoints, or calling agent Identity and Access Management (IAM) principals. Don't rely on HTTP request headers for tenant isolation or enforcement unless a trusted proxy strips and overwrites them before traffic reaches the gateway. You can define up to 10 aggregation rules per policy, and each `tokenGroup` name must be unique.
- **Token budget policy ( `TokenBudgetPolicy` )** : Defines the **token pools** that apply token budgets across one or more token groups identified by your `TokenAggregationPolicy` . Each token pool specifies a maximum token count, a periodic reset window, an optional alert threshold, and an optional dry-run mode setting. Reset windows run `DAILY` at midnight US and Canadian Pacific Time ( `US/Pacific` ; UTC-8 standard, UTC-7 daylight saving) or `HOURLY` at the top of each UTC hour. Each token group can belong to at most one token pool.

Token management policies estimate token cost for the `ratelimiting.googleapis.com/gcp.token_management.token.estimated_cost` metric in Monitoring using default per-model pricing. This value is an informational estimate based on default list rates, not authoritative billing data, and might not reflect negotiated discounts, taxes, or recent provider pricing changes.

### Policy dependency and creation order

Token management policies enforce a strict dependency hierarchy across policy resources that are attached to the same target regional self-managed Agent Gateway in the following order:

1.  **`TokenAggregationPolicy` (required first)** : Classifies requests into token groups for the target Agent Gateway. This policy is the minimum requirement for granular, agent-level observability into token usage.
2.  **`TokenBudgetPolicy` (optional)** : Enforces token budgets against the token groups identified in your `TokenAggregationPolicy` .

For step-by-step instructions, see [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management) . Deletion follows the reverse order: `TokenBudgetPolicy` first, and then `TokenAggregationPolicy` .

### Rule evaluation and default matching

Within a `TokenAggregationPolicy` , the gateway evaluates rules in list order, and the first matching rule applies:

- **Matched traffic** : When a request matches all criteria fields configured on a rule (logical `AND` across source and destination fields), the gateway attributes its token usage to that rule's `tokenGroup` :
  - **Source principals** : Calling agent IAM principals are evaluated with logical `OR` .
  - **HTTP request headers** : Headers are evaluated with logical `AND` , using case-insensitive header names and exact values.
  - **Model provider endpoints** : Endpoints are evaluated with logical `OR` , using case-insensitive host matching.
- **Catch-all rule** : If you place a rule without a `match` block (or with an empty `match` object) at the end of your rules list, the gateway attributes all remaining traffic to that default token group, such as `Default` .
- **Unmatched traffic** : If there's no catch-all rule and a request doesn't match any rule, the gateway records its token consumption under the system `unmatched` group in Monitoring.
- **Undefined pool traffic** : If a request's token group isn't in any `TokenBudgetPolicy` pool, the gateway allows the request and records the token usage with the pool name `undefined` in Monitoring.

## Supported environments and models

Token management policies support the following agent runtimes, Agent Gateway deployments, and models:

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Component</th>
<th>Supported options</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>AI agent runtimes</strong></td>
<td><ul>
<li>Agents deployed on Google Kubernetes Engine (GKE).</li>
<li>Agents deployed on Cloud Run.</li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Agent Gateway deployments</strong></td>
<td><strong>Secure Web Proxy in your Google Cloud project</strong> : Enforces egress token governance for all agent-to-model requests.</td>
</tr>
<tr class="odd">
<td><strong>Models</strong></td>
<td><p>Gemini, Anthropic, and OpenAI API-compatible models on Agent Platform or compatible external model providers:</p>
<ul>
<li><strong>Gemini</strong> : Gemini models hosted on Agent Platform or Gemini endpoints, such as <code>aiplatform.googleapis.com</code> .</li>
<li><strong>Anthropic</strong> : Claude models hosted on Agent Platform or external Anthropic endpoints.</li>
<li><strong>OpenAI API-compatible models</strong> : OpenAI API-compatible models on Agent Platform or external providers, such as Amazon Bedrock and Azure AI Foundry.</li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Aggregation groupings</strong></td>
<td><ul>
<li>HTTP request headers (case-insensitive header names with exact values)</li>
<li>Target model provider endpoints</li>
<li>Calling agent IAM principals</li>
</ul></td>
</tr>
</tbody>
</table>

## Policy enforcement flow

With standard rate limiting, every request counts as one unit before it reaches the backend. With LLM calls, the total number of input and output tokens is known only after the model responds. To handle this, Agent Gateway processes each request in two phases:

1.  **Preflight budget check (request path)** :
    - An agent sends an inference request to an LLM endpoint through Agent Gateway.
    - The gateway evaluates the request against your `TokenAggregationPolicy` to identify the matching `tokenGroup` and looks up the associated `TokenPool` in your `TokenBudgetPolicy` .
    - If the pool's token budget is exhausted and dry-run mode is disabled ( `dryRun: false` ), the gateway rejects the request immediately with an HTTP `429` status code. If the pool has remaining budget or has dry-run mode enabled ( `dryRun: true` ), the gateway forwards the request to the LLM.
2.  **Token reconciliation and telemetry (response path)** :
    - When the LLM endpoint returns the completion response, the gateway extracts the actual input and output token counts from the response payload. In Monitoring, these counts are reported by granular subcategory using the `gen_ai.token.type` label.
    - Token management policies reconcile the consumed tokens against the pool's `maxTokens` budget.
    - If the updated consumption crosses your warning threshold or reaches 100% of the budget, the gateway writes a warning to Logging.
    - The gateway exports per-agent token consumption ( `gen_ai.client.token.usage` ) and estimated token cost ( `gcp.token_management.token.estimated_cost` ) metrics to Monitoring.

> **Note:** The gateway records output token counts only after an LLM response completes. Concurrent requests admitted before a pool reaches `maxTokens` can exceed the configured `maxTokens` budget before the gateway blocks later requests with an HTTP `429` status code. To help avoid unexpected throttling, set an `alertThreshold` such as `0.6` or `0.8` , and test policies in dry-run mode ( `dryRun: true` ) before enabling enforcement.

## Related governance controls

The following table shows how token management policies work with other Agent Platform and Google Cloud governance controls:

| Governance layer                  | Policy or mechanism                                                                                                                         | Purpose                                                                                                                                                   |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Access control**                | [IAM Unified Access Policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/iam-overview-uap)              | Controls which agent identities (SPIFFE IDs) are authorized to connect to specific MCP servers, tools, and model endpoints.                               |
| **Intent and business rules**     | [Semantic governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview) | Evaluates proposed tool calls against natural language constraints (NLC) and user intent before execution.                                                |
| **Content safety**                | [Model Armor](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor)                                  | Scans prompts and responses for prompt injection, jailbreaks, and sensitive data.                                                                         |
| **Request-count rate limiting**   | Service rate limiting ( `RateLimitPolicy` )                                                                                                 | Protects ingress load balancers and proxies from volumetric request floods by limiting HTTP requests per second or minute ( `countLimit` ).               |
| **LLM token and cost governance** | **Token management policies** ( `TokenAggregationPolicy` and `TokenBudgetPolicy` )                                                          | Monitors and attributes LLM token usage, estimates token cost, and enforces shared token budgets ( `maxTokens` ) across agent groups and model providers. |

## Limitations

Token management policies have the following limitations:

- You can create at most one `TokenAggregationPolicy` and one `TokenBudgetPolicy` per project. Each policy attaches to a single regional Agent Gateway in the same project and location.
- Each `TokenAggregationPolicy` supports up to 10 aggregation rules ( `rules` ) with unique `tokenGroup` names. Each `TokenBudgetPolicy` supports up to 10 token pools, and each token group can belong to at most one pool.
- Token pools support `DAILY` and `HOURLY` reset periods. `DAILY` pools reset at midnight US and Canadian Pacific Time ( `US/Pacific` ; UTC-8 standard, UTC-7 daylight saving), and `HOURLY` pools reset at the top of each UTC hour.
- Logging generates log entries only when a token pool crosses its configured `alertThreshold` or reaches 100% of `maxTokens` ( `token_management_alert_logs` ).
- Token management policies are unavailable in Google Cloud Dedicated universes.

> **Warning:** You can't use token management policies with Model Armor on the same Secure Web Proxy resource. Create token management policies and Model Armor policies on separate Secure Web Proxy resources.

## What's next

- Create policies in [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management) .
- Query usage metrics and threshold alerts in [Monitor token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-token-management) .
- Set up a regional self-managed gateway on GKE in [Set up Agent Gateway for governed agent outbound access on GKE](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-gke-egress) .
- Set up a regional self-managed gateway on Cloud Run in [Govern agents with Agent Gateway](https://docs.cloud.google.com/run/docs/securing/agent-gateway-cloud-run) .
