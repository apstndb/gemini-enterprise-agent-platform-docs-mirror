---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents
title: Get started governing agents
description: 'Get started governing AI agents on Gemini platform: an end-to-end command sequence for Agent Registry, Agent Gateway, Agent Identity, governance policies, and monitoring.'
data_source: docs.cloud.google.com
---

This guide walks platform and security administrators through the commands to put an Agent Runtime agent behind Agent Gateway with access control, content inspection, and monitoring. Run the steps in order to set up a working end-to-end configuration, and follow the links in each step when you need the full reference for a component.

By completing this guide, you configure the following resources:

1.  An Agent Registry catalog of the MCP servers and endpoints that your agents are allowed to reach.

2.  An Agent Gateway in Agent-to-Anywhere (egress) mode, with an IAP authorization policy that starts in dry-run mode.

3.  An Agent Runtime agent deployed with Agent Identity (a SPIFFE ID) and configured to route all outbound traffic through the gateway.

4.  IAM Unified Access Policies (UAPs), Model Armor content inspection, and optional Semantic governance policies (Preview).

5.  Log queries to verify gateway, IAP, Model Armor, and Semantic governance decisions before switching from dry-run mode to active enforcement.

The commands in this guide place the registry, the gateway, and the agent in a single project and region. If you use multiple projects or Gemini Enterprise, see the linked guides in each step for those configurations.

Agent Gateway and Agent Identity work together to govern access at two layers. The gateway inspects traffic and evaluates IAM egress policies tied to the agent's identity to decide which destinations the agent can reach. After a request reaches a destination, standard IAM roles on that resource control what the agent can do there—for example, whether it can read or write data in a database. You configure both layers in this guide.

This guide focuses on governing and observing your agents. To build, deploy, or evaluate agents, see [Build with Gemini platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build) , [Deploy an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) , and [Agent evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation) .

> **Note:** Agent Gateway is available for agents on Agent Runtime and Gemini Enterprise. Gemini Enterprise supports only Agent-to-Anywhere (egress) mode. For other runtimes, see the [Agent Gateway overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview) .

## Recommended order of operations

| Your goal                                                                                                                                                                                   | What you set up                                  | Why it comes at this point                                                                                                                                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Prepare your project](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#before-you-begin)                                         | APIs, regions, roles, and an organization policy | Later steps fail if required APIs, permissions, or organization policies aren't in place first.                                                                                                                                                                 |
| [1. List the tools and services your agents may use](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-1-agent-registry)      | Agent Registry                                   | An egress gateway requires at least one registry when you create it, and IAM egress policies grant access to the resources registered in it.                                                                                                                    |
| [2. Control what your agents can reach](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-2-agent-gateway)                    | Agent Gateway                                    | The gateway must exist before you can attach authorization policies or bind agents to it. You also need to decide whether to use VPC connectivity before creating the gateway, because you can't add it to an existing gateway later.                           |
| [3. Give each agent its own identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-3-agent-identity)                     | Agent Identity and the gateway binding           | Agent Identity is provisioned when you deploy the agent. You must set both `identity_type=AGENT_IDENTITY` and `agent_gateway_config` at deployment time—neither setting can be added to an existing agent later, and Semantic governance policies require both. |
| [4. Limit what your agents are allowed to do](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-4-policies)                   | UAPs, Model Armor, and Semantic governance       | Policies grant the agent's identity access to registered destinations and inspect prompts, responses, and tool calls passing through the gateway.                                                                                                               |
| [5. See what your agents are doing, then turn on enforcement](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-5-monitoring) | Logs, security findings, and enforcement modes   | Checking policy decisions in dry-run logs first lets you catch missing destinations or overly broad rules before blocking live traffic.                                                                                                                         |

------------------------------------------------------------------------

## Before you begin

1.  Choose a single region that supports all the components you plan to use. The agent, the gateway, and any Model Armor templates must all be in the same region. Check regional availability for each component:

    - [Agent Identity supported regions](https://docs.cloud.google.com/iam/docs/agent-identity-locations)
    - [Agent Registry locations](https://docs.cloud.google.com/agent-registry/locations) (manual registration isn't supported in the `us` and `eu` multi-regions)
    - [Model Armor locations](https://docs.cloud.google.com/model-armor/locations) (templates must be stored in the [same region as the gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor#configure-model-armor-gateway) )
    - [Semantic governance supported locations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#supported-locations)
    - [Route Gemini Enterprise traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-ge-deploy) , if you use Gemini Enterprise (the gateway region depends on the app location)

2.  Make sure that your account has the required IAM roles for each step:

    | Step                          | Roles                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
    |-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Organization policy           | Organization Policy Administrator ( `roles/orgpolicy.policyAdmin` ) to disable the access policy binding constraint                                                                                                                                                                                                                                                                                                                                                                                                              |
    | Enable APIs                   | Service Usage Admin ( `roles/serviceusage.serviceUsageAdmin` )                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
    | Agent Registry                | Agent Registry API Editor ( `roles/agentregistry.editor` ) to register MCP servers and endpoints, and Agent Registry API Admin ( `roles/agentregistry.admin` ) if you create authentication bindings                                                                                                                                                                                                                                                                                                                             |
    | Agent Gateway                 | A predefined or custom role that includes the permissions listed in [Required permissions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway#required-roles) . These span `networkservices.agentGateways.*` , `networksecurity.authzPolicies.*` , `networkservices.authzExtensions.*` , and read access to Agent Registry and Model Armor templates.                                                                                                                           |
    | Agent deployment              | Agent Platform User ( `roles/aiplatform.user` ) and Storage Admin ( `roles/storage.admin` ) for the staging bucket                                                                                                                                                                                                                                                                                                                                                                                                               |
    | Unified Access Policies       | Access Policy Admin ( `roles/iam.accessPolicyAdmin` ) and Project IAM Admin ( `roles/resourcemanager.projectIamAdmin` )                                                                                                                                                                                                                                                                                                                                                                                                          |
    | Model Armor                   | Model Armor Admin ( `roles/modelarmor.admin` )                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
    | Semantic governance (Preview) | Agent Platform Administrator ( `roles/aiplatform.admin` ) to provision the policy engine and create policies, Agent Registry API Viewer ( `roles/agentregistry.viewer` ) to list registered agents, and Project IAM Admin ( `roles/resourcemanager.projectIamAdmin` ) to grant roles to the Gemini platform service agent ( `gcp-sa-aiplatform` )                                                                                                                                                                                |
    | Monitoring                    | Logs Viewer ( `roles/logging.viewer` ) to query logs, and Private Logs Viewer ( `roles/logging.privateLogViewer` ) to view Cloud Audit Logs Data Access logs for IAP. To view the [Security page](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/view-security-findings#required-roles) , you also need Security Center Admin Viewer ( `roles/securitycenter.adminViewer` ), Observability View Accessor ( `roles/observability.viewAccessor` ), and Logs View Accessor ( `roles/logging.viewAccessor` ). |

3.  Sign in to the Google Cloud CLI with a Google Account managed through Cloud Identity or Google Workspace, set your default project, and configure Application Default Credentials (ADC) for the Python SDK:

    ```
    gcloud auth login
    gcloud config set project PROJECT_ID
    gcloud auth application-default login
    ```

    Replace `PROJECT_ID` with the ID of your project. Support for Workforce Identity Federation in Agent Registry and Agent Gateway is limited and in Preview.

4.  Disable enforcement of the **Disable binding access policy to resource** ( `constraints/iam.managed.disableAccessPolicyBinding` ) organization policy constraint. This constraint is enforced by default in new organizations and prevents you from binding UAPs in Step 4:

    ```
    cat >disable_binding_policy.yaml <<EOF
    name: projects/PROJECT_ID/policies/iam.managed.disableAccessPolicyBinding
    spec:
      rules:
      - enforce: false
    EOF

    gcloud org-policies set-policy disable_binding_policy.yaml
    ```

5.  Enable the required APIs for Agent Registry, Agent Gateway, and Agent Identity, along with the APIs for any optional features you plan to use:

    ```
    gcloud services enable \
        aiplatform.googleapis.com \
        agentidentity.googleapis.com \
        agentregistry.googleapis.com \
        apphub.googleapis.com \
        compute.googleapis.com \
        networksecurity.googleapis.com \
        networkservices.googleapis.com \
        iam.googleapis.com \
        iap.googleapis.com \
        --project=PROJECT_ID
    ```

    ```
    # Model Armor, Semantic governance (dns), and tracing
    gcloud services enable \
        modelarmor.googleapis.com \
        dns.googleapis.com \
        cloudtrace.googleapis.com \
        --project=PROJECT_ID
    ```

    Replace `PROJECT_ID` with the ID of your project.

    Enabling the Agent Platform API also provisions the Agent Identity trust domain for your organization or project. For the complete list of required and optional gateway APIs, see [Set up Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway#required-apis) .

6.  Install the Agent Platform SDK for Python. If you don't already have a Cloud Storage staging bucket, create one for deploying the agent in Step 3:

    ```
    pip install "google-cloud-agentplatform[adk,runtimes]"
    gcloud storage buckets create gs://BUCKET_NAME \
        --project=PROJECT_ID \
        --location=REGION
    ```

    A staging bucket is required when deploying from an agent object in Python. For details, see [Install and initialize the Agent Platform SDK for Python](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#sdk) and [Create a Cloud Storage bucket](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#storage) .

7.  Throughout this guide, replace the placeholders in the example commands with values for your environment:

    | Scope                  | Placeholders                                                                                                                                                                                                                                                                                                                                                   |
    |------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Project and location   | `PROJECT_ID` (project ID), `PROJECT_NUMBER` (project number), `ORGANIZATION_ID` (organization ID), `REGION` (for example, `us-central1` ), and `DISPLAY_NAME` (human-readable display name)                                                                                                                                                                    |
    | Step 1: Agent Registry | `SERVER_NAME` and `SERVER_URL` (MCP server ID and URL); `ENDPOINT_NAME` , `ENDPOINT_URL` , and `PROTOCOL` (endpoint ID, URL, and `http-json` , `grpc` , or `jsonrpc` )                                                                                                                                                                                         |
    | Step 2: Agent Gateway  | `AGENT_GATEWAY_NAME` (gateway name), `AUTHZ_EXTENSION_NAME` (IAP extension name), and `AUTHZ_POLICY_NAME` ( `REQUEST_AUTHZ` policy name)                                                                                                                                                                                                                       |
    | Step 3: Agent Identity | `BUCKET_NAME` (Cloud Storage staging bucket name) and `RESOURCE_ID` (deployed `reasoningEngines` resource ID)                                                                                                                                                                                                                                                  |
    | Step 4: Policies       | `ACCESS_POLICY_NAME` and `BINDING_NAME` (UAP and binding names); `TEMPLATE_ID` , `MA_EXTENSION_NAME` , and `MA_POLICY_NAME` (Model Armor template, extension, and policy names); `SGP_EXTENSION_NAME` , `SG_POLICY_ID` , `AGENT_ID` , and `NLC_TEXT` (Semantic governance extension name, policy ID, Agent Registry agent ID, and natural-language constraint) |

------------------------------------------------------------------------

## Step 1: List the tools and services your agents may use

**Goal:** Create a catalog of the MCP servers and endpoints that your agents are allowed to reach by registering them in Agent Registry.

Agent Registry catalogs the agents, MCP servers, tools, skills, and endpoints in a project. Because each registry is scoped to a single project, use a dedicated central project for your registry if you want to govern agents across an entire organization.

Registering a destination doesn't grant access on its own. In Agent-to-Anywhere mode, Agent Gateway blocks all outbound traffic by default. Registering destinations gives your IAM policies specific resources to allow in Step 4.

The following resources are registered automatically, so you don't need to register them manually:

- Agents deployed to Agent Runtime.
- Google and Google Cloud remote MCP servers, which appear in the `global` location. To route traffic to them through the gateway, include the `global` registry when you create the gateway in Step 2 and reference it in your IAM policies.
- MCP servers deployed on GKE or Cloud Run with the discovery labels or flags described in [Register MCP servers](https://docs.cloud.google.com/agent-registry/register-mcp-servers) .

### Register an external MCP server

Create a `toolspec.json` file that describes the server's tools (up to 10 KB), and then register the server:

```
gcloud agent-registry services create SERVER_NAME \
    --project=PROJECT_ID \
    --location=REGION \
    --display-name="DISPLAY_NAME" \
    --mcp-server-spec-type=tool-spec \
    --mcp-server-spec-content=toolspec.json \
    --interfaces=url=SERVER_URL,protocolBinding=jsonrpc
```

For the tool specification schema, see [Register MCP servers](https://docs.cloud.google.com/agent-registry/register-mcp-servers#prepare-tool-spec) .

### Register endpoints

Register each REST, gRPC, or JSON-RPC endpoint that your agent calls:

```
gcloud agent-registry services create ENDPOINT_NAME \
    --project=PROJECT_ID \
    --location=REGION \
    --display-name="DISPLAY_NAME" \
    --endpoint-spec-type=no-spec \
    --interfaces=url=ENDPOINT_URL,protocolBinding=PROTOCOL
```

Replace `PROTOCOL` with `http-json` , `grpc` , or `jsonrpc` .

### Register the essential Google APIs

Because an egress gateway mediates all outbound traffic from the agent, the agent can't reach foundational Google APIs—such as Cloud Logging, telemetry, and the Agent Platform API—unless you register and allow those hostnames. Gateway hostname matching is exact, so you must include every standard, regional, and mTLS hostname variant that the agent calls. You can group these hostnames into a single composite endpoint:

```
gcloud agent-registry services create core-google-apis \
    --project=PROJECT_ID \
    --location=REGION \
    --display-name="Core Google APIs" \
    --endpoint-spec-type=no-spec \
    --interfaces=protocolBinding=jsonrpc,url=https://aiplatform.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://aiplatform.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://REGION-aiplatform.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://REGION-aiplatform.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://aiplatform.REGION.rep.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://cloudresourcemanager.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://cloudresourcemanager.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://iamcredentials.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://iamcredentials.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://agentregistry.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://telemetry.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://telemetry.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://cloudtrace.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://cloudtrace.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://monitoring.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://monitoring.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://secretmanager.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://secretmanager.mtls.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://logging.googleapis.com \
    --interfaces=protocolBinding=jsonrpc,url=https://logging.mtls.googleapis.com
```

If your agent uses Sessions or Memory Bank, register those feature-specific endpoints as well. For details, see [Allowlist essential APIs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy#allowlist-essential-apis) .

### Optional tasks

- **Register agent skills (Preview)** : Run `gcloud alpha agent-registry skills create` . See [Register skills](https://docs.cloud.google.com/agent-registry/register-skills) .
- **Bind an authentication provider to a tool** : If an external or custom tool requires an API key or OAuth token, configure an authentication provider in the Agent Identity auth manager and bind it to the tool with `gcloud agent-registry bindings create` (Google Cloud tools don't require a binding). See [Authenticate toolsets](https://docs.cloud.google.com/agent-registry/authenticate-toolsets) and [Manage bindings](https://docs.cloud.google.com/agent-registry/manage-bindings) .

For more information, see the following guides:

- [Agent Registry overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-registry)
- [Set up Agent Registry](https://docs.cloud.google.com/agent-registry/setup)
- [Register MCP servers](https://docs.cloud.google.com/agent-registry/register-mcp-servers)
- [Register endpoints](https://docs.cloud.google.com/agent-registry/register-endpoints)
- [Register a composite Google APIs endpoint](https://docs.cloud.google.com/agent-registry/register-endpoints#google-apis-endpoint)

**What you have now:** A registry catalog of the external MCP servers, custom endpoints, and core Google APIs that your agents need to reach.

------------------------------------------------------------------------

## Step 2: Control what your agents can reach

**Goal:** Create an Agent Gateway so that all outbound agent traffic passes through a single enforcement point.

Agent Gateway is a Google-managed entry and exit point for agent traffic. It handles encrypted (mTLS) connections from your agents, understands agent protocols such as MCP and Agent2Agent (A2A), and enforces the authorization policies that you attach to it. Each gateway operates in one of two modes:

- **Agent-to-Anywhere (egress)** : governs outbound traffic from your agents to tools, MCP servers, endpoints, and other agents. This guide uses egress mode.
- **Client-to-Agent (ingress)** : governs inbound traffic from clients to agents on Agent Runtime. See [Configure a Client-to-Agent gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway#config-client-to-agent) .

### Create the gateway

1.  Create a YAML configuration file for the gateway. An egress gateway can reference up to two registries. If you specify two, one of them must be `global` .

    ```
    cat >my-agent-gateway-egress.yaml <<EOF
    name: AGENT_GATEWAY_NAME
    protocols:
      - MCP
    googleManaged:
      governedAccessPath: AGENT_TO_ANYWHERE
    registries:
      - //agentregistry.googleapis.com/projects/PROJECT_ID/locations/REGION
    EOF
    ```

2.  Import the configuration to create the gateway:

    ```
    gcloud network-services agent-gateways import AGENT_GATEWAY_NAME \
        --source=my-agent-gateway-egress.yaml \
        --location=REGION
    ```

If your agent needs to reach private destinations in a VPC network, enforce VPC Service Controls, or connect to a self-managed Semantic governance policy engine, configure the egress gateway with a Private Service Connect network attachment and an agent connectivity template when you create it. You can't add VPC connectivity to an existing gateway later without deleting and recreating it. Before creating the gateway, see [Set up Agent Gateway with VPC connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-vpc-connectivity#configure-vpc-connectivity) and the [Semantic governance networking requirements](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#provisioning-and-enablement) .

### Attach an IAP authorization policy in dry-run mode

Every gateway requires an authorization policy. To evaluate IAM policies on each request without blocking traffic yet, attach an IAP authorization extension with `iapPolicyVersion` set to `"V2"` (for UAPs) and `iamEnforcementMode` set to `"DRY_RUN"` .

1.  Create the authorization extension:

    ```
    cat >iap-request-authz-extension.yaml <<EOF
    name: AUTHZ_EXTENSION_NAME
    service: iap.googleapis.com
    failOpen: false
    timeout: 1s
    metadata:
      iapPolicyVersion: "V2"
      iamEnforcementMode: "DRY_RUN"
    EOF

    gcloud service-extensions authz-extensions import AUTHZ_EXTENSION_NAME \
        --source=iap-request-authz-extension.yaml \
        --location=REGION
    ```

2.  Create the authorization policy that binds the extension to your gateway:

    ```
    cat >iap-request-authz-policy.yaml <<EOF
    name: AUTHZ_POLICY_NAME
    target:
      resources:
        - "projects/PROJECT_ID/locations/REGION/agentGateways/AGENT_GATEWAY_NAME"
    policyProfile: REQUEST_AUTHZ
    action: CUSTOM
    customProvider:
      authzExtension:
        resources:
          - "projects/PROJECT_ID/locations/REGION/authzExtensions/AUTHZ_EXTENSION_NAME"
    EOF

    gcloud network-security authz-policies import AUTHZ_POLICY_NAME \
        --source=iap-request-authz-policy.yaml \
        --location=REGION
    ```

For more information, see the following guides:

- [Agent Gateway overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)
- [Set up Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)
- [Delegate authorization](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/delegate-authorization)
- [Set up Agent Gateway with VPC connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-vpc-connectivity)

**What you have now:** An egress gateway that evaluates every outbound request against IAP in dry-run mode, logging allow and deny decisions without blocking traffic.

------------------------------------------------------------------------

## Step 3: Give each agent its own identity

**Goal:** Deploy your agent with its own cryptographic identity and route its outbound traffic through the gateway.

Agent Identity assigns a unique, SPIFFE-based identity to an agent instead of relying on a shared service account. The identity is bound to the underlying runtime resource ( `reasoningEngines` on Agent Runtime) and backed by short-lived X.509 certificates that Google Cloud provisions and rotates automatically. Unlike service accounts, [Agent Identity principals](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-identity-overview) aren't shared across workloads by default, can't be impersonated, and don't allow long-lived service account keys.

You don't create an Agent Identity principal ahead of time. Instead, Agent Runtime provisions one automatically when you deploy an agent with `identity_type=AGENT_IDENTITY` . The resulting identity uses the following formats:

- SPIFFE ID: `spiffe://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/resources/aiplatform/projects/ `` PROJECT_NUMBER `` /locations/ `` REGION `` /reasoningEngines/ `` RESOURCE_ID`
- IAM principal: the same path with the `principal://` scheme.
- For projects that don't belong to an organization, the trust domain is `agents.global.proj- `` PROJECT_NUMBER `` .system.id.goog` .

### Deploy the agent

Deploy the agent with both `identity_type` and `agent_gateway_config` configured. You can't add either setting to an existing agent by updating it in place, and both are required if you plan to use Semantic governance policies.

If you haven't already configured Application Default Credentials in [Before you begin](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#before-you-begin) , run `gcloud auth application-default login` before running the following Python code:

```
import agentplatform
from agentplatform import types

client = agentplatform.Client(
    project="PROJECT_ID",
    location="REGION",
    http_options=dict(api_version="v1beta1"),
)

remote_agent = client.runtimes.create(
    agent=local_agent,
    config={
        "identity_type": types.IdentityType.AGENT_IDENTITY,
        "agent_gateway_config": {
            "agent_to_anywhere_config": {
                "agent_gateway": "projects/PROJECT_ID/locations/REGION/agentGateways/AGENT_GATEWAY_NAME"
            }
        },
        "requirements": ["google-cloud-agentplatform[adk,runtimes]"],
        "staging_bucket": "gs://BUCKET_NAME",
    },
)
print(remote_agent.api_resource.spec.effective_identity)
```

Replace `local_agent` with the agent object that you defined in your code (or wrapped with `AdkApp(agent=agent)` ). For a complete example, see [Build an agent with ADK and Agents CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/quickstart-adk) and [Use Agent Identity with Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity#create-agent-identity) .

> **Note:** By default, Agent Identity uses Context-Aware Access (CAA) certificate-bound tokens. Opting out with `"env_vars": {"GOOGLE_API_PREVENT_AGENT_TOKEN_SHARING_FOR_GCP_SERVICES": "false"}` is strongly discouraged because it leaves the agent vulnerable to credential theft. Set it only if agents must share tokens or as a temporary workaround when an agent calls a non-mTLS Google API endpoint. For details, see [Opt out of Context-Aware Access](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity#opt-out-caa) and [Troubleshoot Agent Runtime setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/runtime-setup#401-errors) .

> **Caution:** After an agent is bound to an enforcing gateway, all of its outbound traffic—including internal platform calls—routes through the gateway. If the essential Google APIs aren't allowed by an active policy, every agent invocation fails with a `498` error. Keep the IAP extension in `DRY_RUN` mode until you finish [Step 4](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-4-policies) and verify your logs in [Step 5](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/recipes/get-started-governing-agents#step-5-monitoring) .

### Verify the identity and the gateway binding

The deployment prints the agent's identity from `spec.effective_identity` . To confirm that the agent is bound to the gateway, inspect the deployed resource:

```
curl -s \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://REGION-aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/REGION/reasoningEngines/RESOURCE_ID" \
    | jq '.spec.deploymentSpec.agentGatewayConfig'
```

If the output is `null` , the agent isn't bound to the gateway.

### Grant baseline roles to agents

By default, an Agent Identity principal can access its own logging, metrics, model access, sessions, memories, and sandboxes (Preview) through the default `roles/aiplatform.agentContextEditor` and `roles/aiplatform.agentDefaultAccess` roles. To grant other common roles—such as `roles/serviceusage.serviceUsageConsumer` —to all agents in a project, grant them to the project's principal set. A principal set is an IAM identifier that matches a group of identities—in this case, every agent in the project that has Agent Identity. Because redeploying an agent creates a new resource ID (and therefore a new individual `principal://` identifier), granting baseline roles to the principal set avoids having to re-grant them after each deployment. Reserve individual `principal://` grants for sensitive, agent-specific permissions.

```
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="principalSet://agents.global.org-ORGANIZATION_ID.system.id.goog/attribute.platformContainer/aiplatform/projects/PROJECT_NUMBER" \
    --role=roles/serviceusage.serviceUsageConsumer
```

If your project doesn't belong to an organization, replace `agents.global.org- `` ORGANIZATION_ID` with `agents.global.proj- `` PROJECT_NUMBER` in this command and in the IAM policy in Step 4.

For recommended roles and alternative deployment methods (Agents CLI, ADK, Terraform, and Cloud Run), see the following guides:

- [Agent Identity overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-identity-overview)
- [Use Agent Identity with Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity)
- [Route Agent Runtime traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy#route-traffic)
- [Route Gemini Enterprise traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-ge-deploy#route-traffic)

**What you have now:** A deployed agent with its own SPIFFE identity and all outbound traffic routed through your gateway.

------------------------------------------------------------------------

## Step 4: Limit what your agents are allowed to do

**Goal:** Define policies that control which destinations the agent can reach, screen prompts and responses for safety, and validate tool calls against your business rules.

Governance policies attach to the gateway through authorization extensions and authorization policies. When an agent sends a request, the gateway evaluates access control (IAP, using the `REQUEST_AUTHZ` profile) before running content and tool-call inspection (Model Armor and Semantic governance, using the `CONTENT_AUTHZ` profile).

> **Note:** To track LLM token consumption and enforce shared token budgets across agents, you can also request access to [Token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview) (early preview, requires sign-up).

### Allow access only to approved destinations

In Agent-to-Anywhere mode, the gateway blocks outbound requests unless an IAM UAP grants the agent the `iap.resources.egressViaIAP` permission for the target destination. Each UAP rule specifies an `ALLOW` or `DENY` effect, the agent principals it applies to, and conditions matching the destination. `DENY` rules always override `ALLOW` rules.

1.  Save your policy rules to a JSON file. The following rule allows all agents in the project to reach any resource registered in your regional registry, including the `core-google-apis` endpoint from Step 1:

    ```
    cat >agent-access-policy.json <<EOF
    [
      {
        "description": "Allow agents in the project to reach registered destinations in REGION",
        "effect": "ALLOW",
        "principals": [
          "principalSet://agents.global.org-ORGANIZATION_ID.system.id.goog/attribute.platformContainer/aiplatform/projects/PROJECT_NUMBER"
        ],
        "operation": {
          "permissions": ["iap.googleapis.com/resources.egressViaIAP"]
        },
        "conditions": {
          "iap.googleapis.com": {
            "expression": "destination.is_registered == true && destination.agent_registry.location == 'REGION'"
          }
        }
      }
    ]
    EOF
    ```

    To scope access more narrowly—for example, restricting a single agent to one endpoint or specific MCP tools—see [Example policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-iam-policies-uap#example-policies) .

2.  Create the access policy:

    ```
    gcloud iam access-policies create ACCESS_POLICY_NAME \
        --details-rules=agent-access-policy.json \
        --project=PROJECT_ID \
        --location=global
    ```

3.  Bind the policy to your project so that it takes effect:

    ```
    gcloud iam policy-bindings create BINDING_NAME \
        --policy="projects/PROJECT_ID/locations/global/accessPolicies/ACCESS_POLICY_NAME" \
        --target-resource="//cloudresourcemanager.googleapis.com/projects/PROJECT_ID" \
        --project=PROJECT_ID \
        --location=global
    ```

### Screen prompts and responses for harmful content

Model Armor inspects text and JSON prompts and responses passing through the gateway for prompt injection, jailbreaks, sensitive data exposure, and malicious URLs (binary documents such as PDFs aren't inspected).

1.  Create a Model Armor template in the same region as your gateway. Setting `enforcement_type` to `INSPECT_ONLY` logs findings without blocking traffic, and enabling `log_sanitize_operations` writes the sanitize operation logs that you query in Step 5:

    ```
    curl -X POST \
        -H "Content-Type: application/json" \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        -d '{
          "filter_config": {
            "pi_and_jailbreak_filter_settings": {
              "filter_enforcement": "ENABLED",
              "confidence_level": "HIGH"
            },
            "malicious_uri_filter_settings": {"filter_enforcement": "ENABLED"}
          },
          "template_metadata": {
            "enforcement_type": "INSPECT_ONLY",
            "log_sanitize_operations": true
          }
        }' \
        "https://modelarmor.REGION.rep.googleapis.com/v1/projects/PROJECT_ID/locations/REGION/templates?template_id=TEMPLATE_ID"
    ```

    > **Caution:** Setting `log_sanitize_operations` to `true` logs the full text of prompts and responses. See [Configure logging for Model Armor](https://docs.cloud.google.com/model-armor/configure-logging) .

2.  Grant the Service Extensions service agent permission to invoke the template:

    ```
    gcloud projects add-iam-policy-binding PROJECT_ID \
        --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-dep.iam.gserviceaccount.com" \
        --role=roles/modelarmor.calloutUser

    gcloud projects add-iam-policy-binding PROJECT_ID \
        --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-dep.iam.gserviceaccount.com" \
        --role=roles/serviceusage.serviceUsageConsumer

    gcloud projects add-iam-policy-binding PROJECT_ID \
        --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-dep.iam.gserviceaccount.com" \
        --role=roles/modelarmor.user
    ```

    If your template is in a different project or you also configure a Client-to-Agent (ingress) gateway—where the Agent Runtime service agent ( `service- `` PROJECT_NUMBER `` @gcp-sa-aiplatform-re.iam.gserviceaccount.com` ) requires `roles/modelarmor.calloutUser` and `roles/modelarmor.user` —see [Configure Model Armor on a gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor#configure-model-armor-gateway) .

3.  Create the Model Armor authorization extension and a `CONTENT_AUTHZ` authorization policy targeting your gateway:

    ```
    cat >ma-content-authz-extension.yaml <<EOF
    name: MA_EXTENSION_NAME
    service: modelarmor.REGION.rep.googleapis.com
    metadata:
      model_armor_settings: '[
        {
        "response_template_id": "projects/PROJECT_ID/locations/REGION/templates/TEMPLATE_ID",
        "request_template_id": "projects/PROJECT_ID/locations/REGION/templates/TEMPLATE_ID"
        }
      ]'
    failOpen: false
    timeout: 1s
    EOF

    gcloud service-extensions authz-extensions import MA_EXTENSION_NAME \
        --source=ma-content-authz-extension.yaml \
        --location=REGION

    cat >ma-content-authz-policy.yaml <<EOF
    name: MA_POLICY_NAME
    target:
      resources:
        - "projects/PROJECT_ID/locations/REGION/agentGateways/AGENT_GATEWAY_NAME"
    policyProfile: CONTENT_AUTHZ
    action: CUSTOM
    customProvider:
      authzExtension:
        resources:
          - "projects/PROJECT_ID/locations/REGION/authzExtensions/MA_EXTENSION_NAME"
    httpRules:
      - to:
          operations: [ { "paths": [ { "prefix": "/" } ] } ]
        when: >
          request.headers['content-type'].startsWith('application/json') ||
          request.headers['content-type'].startsWith('text/')
    EOF

    gcloud network-security authz-policies import MA_POLICY_NAME \
        --source=ma-content-authz-policy.yaml \
        --location=REGION
    ```

### Keep tool calls within your business rules (Preview)

Semantic governance policies (Preview) evaluate traffic between the agent and the LLM against natural-language rules—for example, blocking a tool call that issues a refund above a specified limit or doesn't match the user's request.

To set up Semantic governance in dry-run mode, complete the steps in [Configure Semantic governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance) :

1.  [Grant roles to the Gemini platform service agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#grant-p4sa-iam) .

2.  Provision the policy engine with `gcloud beta ai semantic-governance-policy-engine update` , using either [Google-managed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#google-managed) or [self-managed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#self-managed) networking.

3.  [Connect the policy engine to the gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#connect-policy-engine) using an authorization extension and a `CONTENT_AUTHZ` authorization policy.

4.  Enable dry-run mode on the authorization extension:

    ```
    curl -X PATCH \
        "https://networkservices.googleapis.com/v1beta1/projects/PROJECT_ID/locations/REGION/authzExtensions/SGP_EXTENSION_NAME?updateMask=metadata" \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        -H "Content-Type: application/json" \
        -d '{"metadata": {"sgpEnforcementMode": "DRY_RUN"}}'
    ```

5.  Point `gcloud` at your regional endpoint and create a Semantic governance policy for the agent:

    ```
    gcloud config set api_endpoint_overrides/aiplatform https://REGION-aiplatform.googleapis.com/

    gcloud beta ai semantic-governance-policies create SG_POLICY_ID \
        --location=REGION \
        --display-name="DISPLAY_NAME" \
        --agent=projects/PROJECT_ID/locations/REGION/agents/AGENT_ID \
        --natural-language-constraint="NLC_TEXT" \
        --project=PROJECT_ID
    ```

    Replace `AGENT_ID` with the agent's Agent Registry ID (run `gcloud alpha agent-registry agents list` to find it). To restore the default endpoint later, run `gcloud config unset api_endpoint_overrides/aiplatform` .

For more information, see the following guides:

- [Policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/overview)
- [IAM Unified Access Policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/iam-overview-uap)
- [Create IAM Unified Access Policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-iam-policies-uap)
- [Configure Model Armor on a gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor)
- [Delegate authorization to Model Armor](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/delegate-authorization#configure-authz-ma)
- [Semantic governance policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview)

**What you have now:** Destination access, content safety, and tool-call governance policies attached to your gateway, all operating in dry-run or inspect-only mode.

------------------------------------------------------------------------

## Step 5: See what your agents are doing, then turn on enforcement

**Goal:** Verify in the logs that your policies allow legitimate agent traffic, and then switch each policy engine from dry-run to active enforcement.

Send representative test requests to your agent, and then check the logs for each policy engine to make sure no legitimate calls are being denied or flagged unexpectedly.

### Check the logs

In Logs Explorer, run the following queries:

- **Gateway requests** :

  ```
  resource.type="networkservices.googleapis.com/Gateway"
  resource.labels.location="REGION"
  resource.labels.gateway_name="AGENT_GATEWAY_NAME"
  ```

- **IAP decisions in dry-run mode** :

  ```
  protoPayload.serviceName="iap.googleapis.com"
  protoPayload.authorizationInfo.permission:"egressViaIAP"
  (protoPayload.metadata.iamEnforcementMode="DRY_RUN" OR protoPayload.metadata.dryRun=true OR protoPayload.request.dryRun=true)
  ```

  IAP egress decisions are written to [Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) for `iap.googleapis.com` , which are disabled by default. Enable Data Access audit logs on your project before running this query, or it returns no results. If `labels."iap.googleapis.com/audited_resource_name"` is `unregisteredResource` , the destination isn't registered in Agent Registry.

- **Model Armor findings** :

  ```
  logName="projects/PROJECT_ID/logs/modelarmor.googleapis.com%2Fsanitize_operations"
  ```

- **Semantic governance verdicts** :

  ```
  logName="projects/PROJECT_ID/logs/semantic-governance-policy"
  ```

You can also view authorization attempts, authorization failure rates, and requests per second on the gateway's **Observability** tab after you upgrade the `_Default` log bucket to use Observability Analytics. For setup details, see [Observability dashboard](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway#observability-dashboard) .

### Review security findings

In the Google Cloud console, open the **Security** page in Gemini platform to review posture findings and threat detections across your agents. Vulnerability assessments and attack path simulations require Security Command Center Premium or Enterprise, and Model Armor insights (Preview) require both Model Armor on the gateway and tracing enabled on the agent. See [View security findings](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/view-security-findings#configure-scc-features) .

### Turn on enforcement

After you confirm in the logs that legitimate agent requests succeed, switch each policy engine from dry-run to active enforcement:

1.  **IAP** : Remove `iamEnforcementMode: "DRY_RUN"` from `iap-request-authz-extension.yaml` , and then re-import the extension:

    ```
    gcloud service-extensions authz-extensions import AUTHZ_EXTENSION_NAME \
        --source=iap-request-authz-extension.yaml \
        --location=REGION
    ```

2.  **Model Armor** : Update the template's `template_metadata.enforcement_type` field to `INSPECT_AND_BLOCK` (see [Update a template](https://docs.cloud.google.com/model-armor/manage-templates#update-ma-template) ):

    ```
    curl -X PATCH \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        -H "Content-Type: application/json" \
        -d '{"template_metadata": {"enforcement_type": "INSPECT_AND_BLOCK"}}' \
        "https://modelarmor.REGION.rep.googleapis.com/v1/projects/PROJECT_ID/locations/REGION/templates/TEMPLATE_ID?updateMask=template_metadata.enforcement_type"
    ```

3.  **Semantic governance** : Clear the `sgpEnforcementMode` metadata field on the extension:

    ```
    curl -X PATCH \
        "https://networkservices.googleapis.com/v1beta1/projects/PROJECT_ID/locations/REGION/authzExtensions/SGP_EXTENSION_NAME?updateMask=metadata" \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        -H "Content-Type: application/json" \
        -d '{"metadata": {}}'
    ```

    > **Caution:** Using `updateMask=metadata` with `{"metadata": {}}` replaces the entire `metadata` map on the authorization extension and clears any other keys you configured, such as `"sgpUserIntentMatching": "DISABLED"` . Include every key that you want to keep in the `metadata` object.

For more information, see the following guides:

- [Monitor traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway)
- [Monitor content security](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/monitor-content-security)
- [Monitor Semantic governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/monitor-semantic-governance)
- [View security findings](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/view-security-findings)
- [Observability overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/observability/overview)

**What you have now:** A governed agent whose outbound requests, prompts, responses, and tool calls are inspected, logged, and enforced through Agent Gateway.

------------------------------------------------------------------------

## Clean up

To remove the resources that you created in this guide, delete them in reverse dependency order:

1.  Delete the deployed Agent Runtime agent (include `?force=true` if the agent has child resources such as sessions, and see [Delete a deployed agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents#delete) ):

    ```
    curl -X DELETE \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        "https://REGION-aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/REGION/reasoningEngines/RESOURCE_ID?force=true"
    ```

2.  If you configured Semantic governance, delete the policy, deprovision the policy engine, and reset the `gcloud` endpoint override (see [Manage policy configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance#manage-sgp-configuration) ):

    ```
    gcloud beta ai semantic-governance-policies delete SG_POLICY_ID \
        --location=REGION \
        --project=PROJECT_ID

    gcloud beta ai semantic-governance-policy-engine deprovision \
        --location=REGION \
        --project=PROJECT_ID

    gcloud config unset api_endpoint_overrides/aiplatform
    ```

    Also delete the Semantic governance `CONTENT_AUTHZ` authorization policy and `SGP_EXTENSION_NAME` authorization extension before deleting the gateway.

3.  Delete the Model Armor and IAP authorization policies, and then delete their authorization extensions:

    ```
    gcloud network-security authz-policies delete MA_POLICY_NAME \
        --location=REGION \
        --project=PROJECT_ID

    gcloud network-security authz-policies delete AUTHZ_POLICY_NAME \
        --location=REGION \
        --project=PROJECT_ID

    gcloud service-extensions authz-extensions delete MA_EXTENSION_NAME \
        --location=REGION \
        --project=PROJECT_ID

    gcloud service-extensions authz-extensions delete AUTHZ_EXTENSION_NAME \
        --location=REGION \
        --project=PROJECT_ID
    ```

4.  Delete the Model Armor template (see [Delete a Model Armor template](https://docs.cloud.google.com/model-armor/manage-templates#delete-ma-template) ):

    ```
    curl -X DELETE \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        "https://modelarmor.REGION.rep.googleapis.com/v1/projects/PROJECT_ID/locations/REGION/templates/TEMPLATE_ID"
    ```

5.  Delete the IAM UAP binding, and then delete the access policy:

    ```
    gcloud iam policy-bindings delete BINDING_NAME \
        --location=global \
        --project=PROJECT_ID

    gcloud iam access-policies delete ACCESS_POLICY_NAME \
        --location=global \
        --project=PROJECT_ID
    ```

6.  Delete the Agent Gateway:

    ```
    gcloud network-services agent-gateways delete AGENT_GATEWAY_NAME \
        --location=REGION \
        --project=PROJECT_ID
    ```

7.  Delete the services that you registered in Agent Registry (see [Remove an MCP server](https://docs.cloud.google.com/agent-registry/manage-mcp-tools#remove-server) and [Remove an endpoint](https://docs.cloud.google.com/agent-registry/manage-endpoints#remove-endpoint) ):

    ```
    gcloud agent-registry services delete SERVER_NAME \
        --location=REGION \
        --project=PROJECT_ID

    gcloud agent-registry services delete ENDPOINT_NAME \
        --location=REGION \
        --project=PROJECT_ID

    gcloud agent-registry services delete core-google-apis \
        --location=REGION \
        --project=PROJECT_ID
    ```

------------------------------------------------------------------------

## What's next

- Work through a complete scenario in the [Govern agentic workloads with Agent Platform codelab](https://codelabs.developers.google.com/cloudnet-agent-gateway) .

- Configure [Agent Gateway egress from Agent Runtime to Google MCP servers](https://codelabs.developers.google.com/agw-cuj-arun-egress-gmcp) .

- Review [Troubleshoot Agent Gateway connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/troubleshoot-agent-gateway) .

- Measure agent quality with [Agent evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation) .

- Manage the agents that you deploy in [Manage deployed agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents) .
