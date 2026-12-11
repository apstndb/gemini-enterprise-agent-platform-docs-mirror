---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/reference-topology
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/reference-topology
title: Governance reference topology
description: Review the end-to-end enterprise governance reference topology for Gemini platform, including ingress and egress gateway placement, the three-identity framework, policy layering, and Shared VPC project boundaries.
data_source: docs.cloud.google.com
---

This document provides an end-to-end enterprise reference architecture for governing AI agents on Gemini platform. It is intended for platform architects, cloud security engineers, and network administrators who design production landing zones, identity boundaries, and policy enforcement layers for agentic workloads.

Use this guide to design a multi-project governance topology that addresses four architectural requirements:

- **End-to-end traffic mediation** : Route inbound client requests and outbound Model Context Protocol (MCP) tool or Agent-to-Agent (A2A) calls through managed policy enforcement points.

- **Cryptographic identity separation** : Enforce least-privilege access across user identities, workload identities, and delegated user credentials at every trust boundary.

- **Hierarchical policy layering** : Combine organization-level guardrails with centralized platform governance and workload-specific access controls.

- **Separation of duties across projects** : Partition network infrastructure, security policy administration, and agent application development across dedicated Google Cloud projects.

## End-to-end governance reference topology

In a production deployment, Gemini platform separates governance into an organization-wide policy plane and three runtime trust boundaries that mediate traffic from the initiating client to downstream tools and data sources:

1.  **Organization and folder governance layer** : Establishes guardrails across the resource hierarchy using Organization Policy Service constraints, [Principal Access Boundary (PAB)](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies) policies, and [Model Armor floor settings](https://docs.cloud.google.com/model-armor/configure-floor-settings) .

2.  **Client and ingress boundary (Boundary 1)** : Governs north-south traffic from human users, enterprise applications, and external agents through [Apigee](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/what-apigee) for API management and an ingress [Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview) instance operating in `CLIENT_TO_AGENT` mode.

3.  **Agent runtime and identity broker boundary (Boundary 2)** : Isolates agent execution inside Agent Runtime or Gemini Enterprise, provisions a SPIFFE-compliant [Agent Identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-identity-overview) principal, and brokers outbound credentials through the Agent Identity auth manager.

4.  **Egress and target resource boundary (Boundary 3)** : Intercepts all outbound MCP tool calls and A2A requests at a centralized egress Agent Gateway instance operating in `AGENT_TO_ANYWHERE` mode. The egress gateway resolves destinations from [Agent Registry](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-registry) , evaluates Identity-Aware Proxy (IAP) `V2` authorization ( `REQUEST_AUTHZ` ) and content inspection ( `CONTENT_AUTHZ` ), and routes private traffic through an `AgentConnectivityTemplate` and a [Private Service Connect](https://docs.cloud.google.com/vpc/docs/private-service-connect) ( `networkAttachment` ) into a [Shared VPC](https://docs.cloud.google.com/vpc/docs/shared-vpc) host project.

The following diagram illustrates the end-to-end governance reference topology across these four layers:

**Figure 1.** End-to-end governance reference topology across the organization policy plane and three runtime trust boundaries.

### End-to-end request flow

The numbered stages in Figure 1 correspond to the following runtime execution sequence:

1.  **Client authentication** : A human user or calling service authenticates through Cloud Identity, Google Workspace, or [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) .

2.  **Ingress and API edge governance** : At the public or partner API boundary, Apigee terminates external API calls, applies consumer quotas and spike arrest policies, validates API product subscriptions, and routes traffic to your agent backend. When governing Agent Runtime `query` and `streamQuery` requests directly with an ingress Agent Gateway ( `CLIENT_TO_AGENT` ), the gateway screens inbound prompts and responses using a single `CONTENT_AUTHZ` policy (Model Armor—which sanitizes `streamQuery` requests and responses for Agent Development Kit agents—or Semantic Governance) before traffic reaches the agent workload.

3.  **Workload execution and identity attestation** : The agent executes in Agent Runtime or Gemini Enterprise under its own cryptographically attested Agent Identity SPIFFE certificate. When the agent needs to invoke a downstream MCP tool or peer agent, it requests outbound credentials from the Agent Identity auth manager and sends the request to the target's standard HTTPS endpoint URL.

4.  **Egress gateway mediation ( `AGENT_TO_ANYWHERE` )** : The outbound request is routed to the centralized egress Agent Gateway. The gateway matches the target hostname and URL against its associated Agent Registry catalog, evaluates `REQUEST_AUTHZ` policies (including IAP `V2` delegated evaluation of UAPs and Principal Access Boundary policies), and streams the JSON-RPC request and response bodies through `CONTENT_AUTHZ` extensions (Model Armor and Semantic Governance natural-language tool policies).

5.  **Private VPC egress and target invocation** : For private destinations, the egress Agent Gateway uses its bound `AgentConnectivityTemplate` to inject traffic through a Private Service Connect `networkAttachment` into the Shared VPC host project, resolves private hostnames through host-project Cloud DNS zones, and invokes the target MCP server or agent.

## Ingress and egress gateway placement

Agent Gateway acts as the policy enforcement point for agentic traffic and supports two distinct deployment modes:

- **Ingress ( `CLIENT_TO_AGENT` )** : Placed in front of an agent endpoint to screen inbound `query` and `streamQuery` prompts and responses for Agent Runtime.

- **Egress ( `AGENT_TO_ANYWHERE` )** : Bound to an agent runtime or application to govern every outbound MCP tool call, A2A delegation, and API request that the agent initiates.

The following table compares the architectural characteristics and placement constraints of both modes:

| Architectural dimension            | Ingress ( `CLIENT_TO_AGENT` )                                                                                                                                                                                                                        | Egress ( `AGENT_TO_ANYWHERE` )                                                                                                                                                                                                                                                                                                                                                                  |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Traffic direction**              | Inbound from clients, applications, or peer agents to a governed agent endpoint.                                                                                                                                                                     | Outbound from an agent workload to MCP servers, peer agents, Google Cloud APIs, or external endpoints.                                                                                                                                                                                                                                                                                          |
| **Supported agent platforms**      | Agent Runtime only. Not supported for Gemini Enterprise.                                                                                                                                                                                             | Both Agent Runtime and Gemini Enterprise.                                                                                                                                                                                                                                                                                                                                                       |
| **Workload binding field**         | `spec.deploymentSpec.agentGatewayConfig.clientToAgentConfig.agentGateway` on the Agent Runtime resource.                                                                                                                                             | `spec.deploymentSpec.agentGatewayConfig.agentToAnywhereConfig.agentGateway` (Agent Runtime) or `agentGatewaySetting.defaultEgressAgentGateway.name` (Gemini Enterprise).                                                                                                                                                                                                                        |
| **Project and regional placement** | Must reside in the **same project and region** as the governed Agent Runtime instance. All Runtime agents in a project and region must bind to the same ingress gateway, and gateways can't bind to reasoning engines created before April 29, 2026. | Must reside in the **same region** as the workload ( `us-central1` for `global` or `us` Gemini Enterprise apps; `europe-west1` for `eu` ). Supports **cross-project** centralization for both Agent Runtime and Gemini Enterprise. All Runtime agents in a project and region must bind to the same egress gateway, and gateways can't bind to reasoning engines created before April 29, 2026. |
| **Agent Registry resolution**      | Not applicable for `CLIENT_TO_AGENT` mode.                                                                                                                                                                                                           | Matches outbound target endpoint URLs and hostnames against the single regional Agent Registry instance in the same project and region as the gateway (up to 5,000 governed resources).                                                                                                                                                                                                         |
| **Policy chaining capacity**       | Up to **1 `CONTENT_AUTHZ`** policy (Model Armor or Semantic Governance, not both simultaneously). `REQUEST_AUTHZ` , delegated IAP `V2` extensions, and IAM UAPs are not supported on ingress.                                                        | Up to **4 `AuthzPolicy`** resources total across `REQUEST_AUTHZ` (evaluated first) and `CONTENT_AUTHZ` (evaluated second).                                                                                                                                                                                                                                                                      |
| **Private VPC connectivity**       | Not applicable (terminates inbound requests to the managed runtime endpoint).                                                                                                                                                                        | Supported through an `AgentConnectivityTemplate` ( `vpcEgress: PRIVATE_RANGES_ONLY` or `ALL_TRAFFIC` ) bound to a Private Service Connect `networkAttachment` .                                                                                                                                                                                                                                 |

### Ingress placement and Apigee integration

When exposing an agent built on Agent Runtime to enterprise applications, partner ecosystems, or external users, place Apigee at the public or partner API boundary and Agent Gateway ( `AGENT_TO_ANYWHERE` ) on the agent's outbound path, or use an ingress Agent Gateway ( `CLIENT_TO_AGENT` ) directly in front of Agent Runtime. Each layer operates at a different protocol and governance level:

- **Apigee (Enterprise API edge)** : Governs north-south API management at the public or partner boundary. Apigee provides developer portal onboarding, API product bundling, monetization, consumer API key or OAuth token verification, spike arrest, quota enforcement, and edge routing across multi-cloud or hybrid backends.

- **Ingress Agent Gateway ( `CLIENT_TO_AGENT` )** : Governs agent-specific content security directly in front of the Agent Runtime workload for `query` and `streamQuery` methods. When bound using `spec.deploymentSpec.agentGatewayConfig.clientToAgentConfig.agentGateway` , the ingress gateway enforces a single `CONTENT_AUTHZ` policy that inspects the inbound prompt and response bodies using either a Model Armor template (to block prompt injection, jailbreak attempts, sensitive data exposure, or malicious URLs on `streamQuery` requests and responses for Agent Development Kit agents) or a Semantic Governance policy engine ( [Preview](https://cloud.google.com/products#product-launch-stages) ; not both simultaneously). `REQUEST_AUTHZ` and IAM UAPs aren't supported on ingress.

### Egress placement and two-stage policy chaining

In an enterprise topology, bind Agent Runtime instances and Gemini Enterprise engines to an egress Agent Gateway ( `AGENT_TO_ANYWHERE` ). For Agent Runtime, binding an egress gateway routes outbound traffic through the gateway. For Gemini Enterprise, setting `defaultEgressAgentGateway` routes query-time traffic to Agent Registry-imported MCP servers and A2A agents, custom MCP servers configured with Agent Gateway VPC egress, and Agent Registry-backed action connectors; it doesn't route generative model inference calls, data store retrieval, built-in assistant tools, or non-registry URL connections.

When an agent initiates an outbound MCP or A2A call through an `AGENT_TO_ANYWHERE` gateway, the gateway processes the traffic through a deterministic pipeline:

1.  **Target matching in Agent Registry** : The agent sends requests to standard HTTPS endpoint URLs rather than custom logical schemes. The egress gateway matches the target hostname and URI against the single regional Agent Registry instance in the same project and region as the gateway to resolve governed resources and target metadata. Unregistered destinations are also reachable when an IAM UAP explicitly allows them using `destination.unregistered.host` . For Agent Runtime workloads, you must register—or allow through a scoped unregistered-endpoint rule—the essential platform APIs (including their mTLS and regional variants) documented in [Allowlist essential APIs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy#allowlist-essential-apis) so that model inference, identity, and telemetry calls are permitted through the gateway.

2.  **Stage 1 — `REQUEST_AUTHZ` evaluation** : Before inspecting message bodies or opening a downstream connection, the gateway evaluates `REQUEST_AUTHZ` policies against request headers and identity context:

    - **Delegated IAP `V2` evaluation** : An `AuthzPolicy` with `policyProfile: REQUEST_AUTHZ` references an `AuthzExtension` configured with `iapPolicyVersion: "V2"` in its `metadata` block to delegate access evaluation to IAP, which verifies that the caller and agent satisfy both Principal Access Boundary constraints and an IAM UAP ( [Preview](https://cloud.google.com/products#product-launch-stages) , except policies containing only `iap.googleapis.com/resources.egressViaIAP` , which are GA) granting the `iap.googleapis.com/resources.egressViaIAP` permission on the target resource. You can set `iamEnforcementMode: "DRY_RUN"` in the `AuthzExtension` `metadata` block during initial rollout to audit policy decisions in Cloud Logging without blocking traffic.

    - **Native MCP protocol rules** : `AuthzPolicy` `httpRules` can match MCP JSON-RPC methods ( `tools/call` , `resources/read` , `prompts/get` ) and specific tool names in `httpRules.to.operations.mcp` to allow or deny tool invocations at the protocol header layer.

3.  **Stage 2 — `CONTENT_AUTHZ` full-duplex evaluation** : If `REQUEST_AUTHZ` succeeds, the gateway streams the request and response payloads through the remaining `CONTENT_AUTHZ` policies, within the four-policy total across `REQUEST_AUTHZ` and `CONTENT_AUTHZ` (custom Service Extensions `AuthzExtension` resources require `FULL_DUPLEX_STREAMED` body processing):

    - **Model Armor inspection** : Screens outbound tool arguments and inbound tool responses against project templates (which must conform to any active organization or folder `FloorSetting` ) to prevent data exfiltration and indirect prompt injection from untrusted tool outputs.

    - **Semantic Governance ( `semanticGovernancePolicyEngine` , [Preview](https://cloud.google.com/products#product-launch-stages) )** : Evaluates natural-language constraint (NLC) policies against proposed tool calls, enforcing business rules that cannot be expressed as static header checks. Semantic Governance doesn't support streamed model responses.

## Three-identity framework across trust boundaries

Unlike standard microservices where a single service account often represents an entire application tier, agentic systems require strict separation between the human who initiated a task, the autonomous agent reasoning over the task, and the credentials used to access downstream systems.

Gemini platform implements a three-identity framework built on [Agent Identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-identity-overview) :

### The three principals

- **User identity (Human initiator)** : The authenticated end user who initiates a session or delegates authority to an agent. User identities are issued by Cloud Identity or Google Workspace ( `user: `` USER_EMAIL` ) or mapped from an external identity provider (such as Okta or Microsoft Entra ID) through [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) using the principal format: `principal://iam.googleapis.com/locations/global/workforcePools/ `` POOL_ID `` /subject/ `` SUBJECT` .

- **Agent identity (Workload principal)** : A strongly attested, cryptographic machine identity provisioned automatically for each deployed agent based on the SPIFFE standard: `spiffe://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/resources/ `` SERVICE `` / `` RESOURCE_PATH` . Each agent receives a unique X.509 workload certificate that is auto-provisioned and managed by the platform. Access tokens generated for Google Cloud are double-bound to the agent's X.509 certificate using mTLS and Demonstrating Proof-of-Possession (DPoP) under default Context-Aware Access policies, making stolen tokens unreplayable. Unlike service accounts, agent identities are never shared across workloads by default, can't be impersonated, and don't support downloadable long-lived keys. In IAM policies and UAPs, you can reference agent identities at three granularities:

  - **Individual Agent Runtime agent** : `principal://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/resources/aiplatform/projects/ `` PROJECT_NUMBER `` /locations/ `` REGION `` /reasoningEngines/ `` ENGINE_ID`

  - **Individual Gemini Enterprise agent** : `principal://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/resources/discoveryengine/projects/ `` PROJECT_NUMBER `` /locations/ `` LOCATION `` /collections/ `` COLLECTION_ID `` /engines/ `` ENGINE_ID`

  - **Project-scoped or organization-wide agent principal sets** : `principalSet://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/attribute.platformContainer/aiplatform/projects/ `` PROJECT_NUMBER` or `principalSet://agents.global.org- `` ORGANIZATION_ID `` .system.id.goog/*`

  When acting on its own authority, an agent uses 2-legged OAuth 2.0 client credentials or API keys stored in the Agent Identity auth manager, or platform-issued OIDC ID tokens requested directly by the agent.

- **Delegated identity (User-delegated 3-legged OAuth 2.0)** : The combined authority context when an agent acts on behalf of an end user. The Agent Identity auth manager stores and brokers 3-legged OAuth 2.0 credentials through regional `authProviders` resources ( `projects/ `` PROJECT_ID `` /locations/ `` LOCATION `` /authProviders/ `` AUTH_PROVIDER_ID` ), orchestrates the user consent flow, keeps refresh tokens outside the agent runtime, and mints scoped access tokens on the user's behalf when the agent invokes a downstream tool.

### Identity mapping across the three trust boundaries

The following table maps how each identity is verified, transformed, and logged across the three runtime trust boundaries:

| Trust boundary                                      | Active principals                                                                                | Security enforcement and credential handling                                                                                                                                                                                                                                                                                                                                                       | Audit and observability signal                                                                                                                                                                                      |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Boundary 1: Client and ingress boundary**         | **User identity** (human caller) or calling service identity.                                    | Apigee verifies external client tokens and API keys at the public or partner API boundary. When an ingress Agent Gateway ( `CLIENT_TO_AGENT` ) is placed directly in front of Agent Runtime, it inspects `query` and `streamQuery` prompts and responses using a single `CONTENT_AUTHZ` policy (Model Armor or Semantic Governance).                                                               | Apigee analytics and ingress Agent Gateway logs in Cloud Logging and Cloud Trace.                                                                                                                                   |
| **Boundary 2: Runtime and broker boundary**         | **Agent identity** (workload SPIFFE principal) + **User identity** (session context).            | Managed runtime provisions the agent's X.509 SPIFFE certificate ( `identity_type = "AGENT_IDENTITY"` ). The agent authenticates with its workload certificate to the Agent Identity auth manager to request a **delegated identity** ( `authProviders` ) without exposing raw refresh tokens or long-lived client secrets to the LLM context.                                                      | Cloud Logging audit logs record both the agent principal and the initiating user principal on auth manager token broker operations.                                                                                 |
| **Boundary 3: Egress and target resource boundary** | **Agent identity** + **User identity** + **Delegated identity** (user-delegated 3-legged OAuth). | Egress Agent Gateway ( `AGENT_TO_ANYWHERE` ) verifies that the **agent identity** satisfies Principal Access Boundary and UAPs ( `egressViaIAP` ) during `REQUEST_AUTHZ` , inspects tool payloads using `CONTENT_AUTHZ` , and forwards the authorized request using the **delegated identity** (for user-delegated 3-legged OAuth) or the agent's own credentials to the target MCP server or API. | Egress Agent Gateway logs, Model Armor security findings, and [topology graphs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/topology) correlate agent, user, and target tool invocations. |

## Organization-level and project-level policy layering

A resilient governance architecture layers coarse-grained guardrails at the Google Cloud organization or folder level while delegating catalog curation and tool-level policy authoring to project-level teams.

The following table summarizes which governance controls belong at each tier of the Google Cloud resource hierarchy:

| Hierarchy tier                 | Control plane resource                                                                                                                   | Governance purpose and enforcement behavior                                                                                                                                                                                                                                                                              |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Organization or Folder**     | `constraints/iam.managed.disableAccessPolicyBinding`                                                                                     | Managed Organization Policy Service constraint that must be set to `enforce: false` to allow IAM v3 UAPs ( `PolicyBinding` ) to be attached to projects and resources.                                                                                                                                                   |
| **Organization or Folder**     | Custom Organization Policy Service constraints ( `aiplatform.googleapis.com/ReasoningEngine` , `discoveryengine.googleapis.com/Engine` ) | Enforces structural invariants across all projects—for example, requiring Runtime agents to set `agentToAnywhereConfig.agentGateway` and `clientToAgentConfig.agentGateway` or Gemini Enterprise engines to set `agentGatewaySetting.defaultEgressAgentGateway.name` to approved gateways.                               |
| **Organization or Folder**     | Principal Access Boundary ( `PrincipalAccessBoundaryPolicy` )                                                                            | Defines the outer resource perimeter (organization, folders, or projects) that agent principals are eligible to access. Any outbound call outside the bound Principal Access Boundary perimeter is denied regardless of project-level IAM grants.                                                                        |
| **Organization or Folder**     | Model Armor `FloorSetting`                                                                                                               | Establishes minimum thresholds for prompt injection, jailbreak, Responsible AI (RAI) filters, Sensitive Data Protection (SDP), and malicious URIs; templates created or updated in child projects must conform to active floor settings (lower-level floor settings take precedence over conflicting higher-level ones). |
| **Central Governance Project** | Agent Gateway ( `AgentGateway` ) & `AgentConnectivityTemplate`                                                                           | Hosts centralized `AGENT_TO_ANYWHERE` gateway instances and `AgentConnectivityTemplate` resources ( `deploymentModel: CENTRALIZED` ) for private VPC connectivity shared with workload projects.                                                                                                                         |
| **Central Governance Project** | Agent Registry ( `Endpoint` , `McpServer` , `Agent` )                                                                                    | Maintains the curated enterprise catalog of approved MCP servers, peer agents, and platform API endpoints that governed agents are permitted to resolve.                                                                                                                                                                 |
| **Central Governance Project** | `AuthzPolicy` , `AuthzExtension` , and project-level or gateway-level UAPs                                                               | Binds `REQUEST_AUTHZ` (IAP `V2` evaluating `iap.googleapis.com/resources.egressViaIAP` in project-level or gateway-level UAPs, including `DENY` guardrails that override `ALLOW` rules) and `CONTENT_AUTHZ` (Model Armor templates and `semanticGovernancePolicyEngine` NLC policies) to the egress gateway.             |
| **Workload Service Project**   | Agent Runtime ( `ReasoningEngine` ), Gemini Enterprise ( `Engine` ), and ingress Agent Gateway                                           | Deploys agent workloads with `identity_type = "AGENT_IDENTITY"` , binds them to the central egress gateway, and optionally deploys a same-project ingress `CLIENT_TO_AGENT` gateway for exposed agent endpoints.                                                                                                         |

### Organization and folder guardrails

Organization security administrators configure three foundational guardrails at the organization or folder node before application teams deploy agents:

1.  **Enable UAP bindings and custom constraints** : Disable `constraints/iam.managed.disableAccessPolicyBinding` so that IAM v3 UAPs can be bound to projects and Agent Gateway instances. Create custom Organization Policy Service constraints on `aiplatform.googleapis.com/ReasoningEngine` ( `agentToAnywhereConfig.agentGateway` and `clientToAgentConfig.agentGateway` ) and `discoveryengine.googleapis.com/Engine` to prevent teams from deploying ungoverned engines or agents without approved gateways.

2.  **Bind Principal Access Boundary perimeters** : Create a `PrincipalAccessBoundaryPolicy` at the organization level and bind it to agent principal sets so that compromised or misconfigured agents cannot access resources outside approved Google Cloud organizations, folders, or projects.

3.  **Configure Model Armor floor settings** : Configure an organization or folder `FloorSetting` resource so that any project-level Model Armor template created or updated in a child folder or project must conform to the active floor setting's minimum confidence thresholds (lower-level floor settings take precedence over conflicting higher-level ones).

### Project-level policy execution

Within the boundaries established by the organization node, platform and security administrators manage operational governance in a central governance project (or per-environment governance projects for `prod` , `staging` , and `dev` ):

- **Catalog governance in Agent Registry** : Associate the Agent Gateway with the single regional Agent Registry instance in the same project and region as the gateway to govern registered endpoints. Unregistered destinations are reachable only when explicitly allowed through a UAP using `destination.unregistered.host` .

- **Conditional access and `DENY` guardrails with UAPs and CEL** : Bind UAPs to the governance project or directly to an Agent Gateway instance to grant or deny `iap.googleapis.com/resources.egressViaIAP` for specific agent identities ( `principal://agents.global...` ) or project agent sets ( `principalSet://agents.global...` ). Explicit `DENY` rules are evaluated before and override `ALLOW` rules, and UAPs enforce Domain Restricted Sharing on `ALLOW` rules. Using Common Expression Language (CEL) conditions, administrators can restrict tool access based on destination attributes such as MCP server names, tool names, read-only status, HTTP methods, and path prefixes. For details, see [CEL attributes for UAPs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/cel-attributes-uap) .

- **Defense-in-depth content and semantic policies** : Project administrators attach project-specific Model Armor templates (which can apply stricter thresholds than the organization `FloorSetting` ) alongside [Semantic Governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview) that validate natural-language tool constraints at runtime.

## Shared VPC host, governance, and service project responsibilities

When agents require private connectivity to internal MCP servers, private Google Kubernetes Engine (GKE) clusters, Internal Application Load Balancers, or on-premises networks over Cloud Interconnect or HA VPN, enterprise teams partition infrastructure across three project types:

1.  **Shared VPC host project** : Owned by the **Network Administrator (NetOps)** team. Centralizes VPC networks, subnets, Private Service Connect network attachments, private Cloud DNS zones, firewall rules, and VPC Service Controls perimeters.

2.  **Central governance project** : Owned by the **Security or Platform Administrator** team. Hosts centralized egress Agent Gateway instances, `AgentConnectivityTemplate` resources ( `deploymentModel: CENTRALIZED` ), the regional Agent Registry catalog, and `AuthzPolicy` / `AuthzExtension` bindings.

3.  **Workload service projects** : Owned by **Agent Developers and Application Teams** . Host Agent Runtime reasoning engines, Gemini Enterprise applications, and optional same-project ingress ( `CLIENT_TO_AGENT` ) gateways.

### Multi-project responsibility and IAM matrix

The following table defines the resource ownership and cross-project IAM bindings required across the three project tiers:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Project tier</th>
<th>Primary persona</th>
<th>Hosted resources</th>
<th>Required cross-project IAM bindings and allowlists</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Shared VPC Host Project</strong></td>
<td>Network Administrator (NetOps)</td>
<td><ul>
<li>VPC network ( <code>targetNetwork</code> ) and regional subnets ( <code>/28</code> minimum, <code>/26</code> or <code>/24</code> recommended) with Private Google Access enabled</li>
<li>Private Service Connect <code>networkAttachments</code> ( <code>ACCEPT_AUTOMATIC</code> , created in the service project referencing the host subnet or in the host project)</li>
<li>Private Cloud DNS managed zones (authoritative, forwarding, or peering)</li>
<li>VPC firewall rules, Cloud NAT gateways, and VPC Service Controls perimeter</li>
</ul></td>
<td>Grant the <strong>Central Governance Project's Agent Gateway Service Agent</strong> ( <code>service- </code><var translate="no"> GOVERNANCE_PROJECT_NUMBER </var><code> @gcp-sa-agentgateway.iam.gserviceaccount.com</code> ) on the host project:<br />
<br />

<ul>
<li><code>roles/compute.networkUser</code> when the <code>networkAttachment</code> resides in the governance service project (recommended), or <code>roles/compute.networkAdmin</code> (or custom role with <code>compute.networkAttachments.get</code> , <code>compute.networkAttachments.update</code> , <code>compute.regionOperations.get</code> , and for DNS peering <code>compute.networks.get</code> and <code>compute.subnetworks.get</code> ) when the <code>networkAttachment</code> resides in the host project</li>
<li><code>roles/compute.networkViewer</code> , <code>roles/dns.reader</code> , and <code>roles/dns.peer</code> when using private DNS peering (plus <code>roles/compute.networkViewer</code> on the governance service project if the <code>networkAttachment</code> resides there)</li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Central Governance Project</strong></td>
<td>Security / Platform Administrator</td>
<td><ul>
<li>Centralized egress <code>AgentGateway</code> ( <code>AGENT_TO_ANYWHERE</code> )</li>
<li><code>AgentConnectivityTemplate</code> ( <code>deploymentModel: CENTRALIZED</code> , <code>vpcEgress: PRIVATE_RANGES_ONLY</code> or <code>ALL_TRAFFIC</code> )</li>
<li>Curated regional Agent Registry catalog</li>
<li><code>AuthzPolicy</code> ( <code>REQUEST_AUTHZ</code> , <code>CONTENT_AUTHZ</code> ), <code>AuthzExtension</code> , UAPs, Model Armor templates, and Semantic Governance policies</li>
</ul></td>
<td>Grant on the central governance project:<br />
<br />

<ul>
<li>Each <strong>Workload Service Project's Runtime service agent</strong> ( <code>service- </code><var translate="no"> WORKLOAD_PROJECT_NUMBER </var><code> @gcp-sa-aiplatform.iam.gserviceaccount.com</code> ): <code>networkservices.agentGateways.get</code> , <code>networkservices.agentGateways.use</code> , and <code>networkservices.operations.get</code></li>
<li>Each <strong>Workload Service Project's Discovery Engine service agent</strong> ( <code>service- </code><var translate="no"> GE_PROJECT_NUMBER </var><code> @gcp-sa-discoveryengine.iam.gserviceaccount.com</code> ): <code>roles/networkservices.viewer</code> , <code>roles/agentregistry.viewer</code> , and <code>networkservices.agentGateways.use</code></li>
<li>Each <strong>Gemini Enterprise agent principal set</strong> ( <code>principalSet://agents.global.org-ORGANIZATION_ID.system.id.goog/attribute.platformContainer/discoveryengine/projects/GE_PROJECT_NUMBER</code> ): <code>roles/agentregistry.viewer</code> (plus <code>roles/modelarmor.user</code> and <code>roles/dlp.user</code> if using Model Armor or Sensitive Data Protection)</li>
</ul>
Grant the <strong>Google-managed tenant project's Service Extensions service account</strong> ( <code>service- </code><var translate="no"> TENANT_PROJECT_NUMBER </var><code> @gcp-sa-dep.iam.gserviceaccount.com</code> , retrieved from <code>agentGatewayCard.serviceExtensionsServiceAccount</code> ):<br />
<br />

<ul>
<li><code>roles/modelarmor.calloutUser</code> and <code>roles/serviceusage.serviceUsageConsumer</code> on the gateway project</li>
<li><code>roles/modelarmor.user</code> on the Model Armor template project</li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>Workload Service Project</strong></td>
<td>Agent Developer / Application Team</td>
<td><ul>
<li>Agent Runtime instances ( <code>identity_type = "AGENT_IDENTITY"</code> ) referencing the central egress gateway in <code>agentToAnywhereConfig.agentGateway</code></li>
<li>Gemini Enterprise engines referencing the central egress gateway in <code>defaultEgressAgentGateway.name</code></li>
<li>Optional same-project ingress <code>AgentGateway</code> ( <code>CLIENT_TO_AGENT</code> ) in <code>clientToAgentConfig.agentGateway</code></li>
<li>Agent Identity auth manager <code>authProviders</code></li>
</ul></td>
<td>Grant the <strong>Agent Identity principals</strong> <code>iap.googleapis.com/resources.egressViaIAP</code> in UAPs on the central governance project's gateway.</td>
</tr>
</tbody>
</table>

### Network and VPC Service Controls design rules

When provisioning the Shared VPC host project and binding an `AgentConnectivityTemplate` to the central governance project's egress Agent Gateway, follow these architectural requirements:

- **Subnet sizing and Private Google Access** : Allocate a dedicated regional subnet in the Shared VPC host project for the Private Service Connect `networkAttachment` in the same region as the Agent Gateway. The subnet supports all valid VPC ranges; a `/28` subnet (12 usable IP addresses) is the minimum size required for a single gateway instance, and a `/26` or `/24` subnet is recommended when deploying multiple gateways in the same region. Enable Private Google Access ( `private_ip_google_access = true` ) on the subnet.

- **Automatic connection acceptance ( `ACCEPT_AUTOMATIC` )** : Configure the Private Service Connect `networkAttachment` with `--connection-preference=ACCEPT_AUTOMATIC` . Configure ingress and egress VPC firewall rules using the static CIDR range of the `networkAttachment` subnet as the source IP range.

- **Private Cloud DNS resolution** : Configure `dnsPeeringConfig.targetNetwork` to point to your Shared VPC host network or a separate central DNS hub network. `targetNetwork` can resolve queries directly using authoritative private zones, cross-project bound zones, or forwarding zones, or across up to two Cloud DNS peering hops (one transitive hop) through a peering zone.

- **Certificate Manager trust configuration for private CAs** : When internal MCP servers or enterprise APIs inside the VPC present TLS certificates signed by a private Certificate Authority (CA), configure a Certificate Manager `TrustConfig` resource containing your root and intermediate CA certificates and reference it in the `AgentConnectivityTemplate` ( `egressNetworkConfig.tlsConfig.trustConfig` ) so that the egress Agent Gateway validates upstream server certificates over HTTPS. If governed agents also call `*.googleapis.com` or other public HTTPS endpoints, set `egressNetworkConfig.tlsConfig.additionalRoots` to `PUBLICLY_TRUSTED_ROOTS` so that Agent Gateway trusts Google-signed and publicly trusted certificates.

- **VPC Service Controls and internet egress ( `ALL_TRAFFIC` )** : To protect agent workloads and private tools inside a [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview) service perimeter:

  1.  Place the Shared VPC host project, the central governance project, and the workload service projects inside the **same VPC Service Controls service perimeter** .

  2.  Set `vpcEgress: ALL_TRAFFIC` on the `AgentConnectivityTemplate` so that both private RFC 1918 traffic and public destination traffic traverse your Shared VPC network rather than exiting through Google-managed public egress.

  3.  Configure a private Cloud DNS zone for `googleapis.com.` in the Shared VPC host project pointing to `restricted.googleapis.com` ( `199.36.153.4/30` ) and include `googleapis.com.` in the `domains` field of `dnsPeeringConfig` in your `AgentConnectivityTemplate` so that Google Cloud API traffic remains inside the service perimeter.

  4.  Provision Cloud NAT (or outbound gateways or security appliances) in the Shared VPC host project if governed agents in `ALL_TRAFFIC` mode also need to reach approved external internet MCP servers.

## What's next

- [Set up Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-agent-gateway)

- [Set up Agent Gateway with VPC connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-vpc-connectivity)

- [Delegate authorization to IAP](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/delegate-authorization)

- [Route Agent Runtime traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy)

- [Route Gemini Enterprise traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-ge-deploy)

- [Configure Model Armor on a gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor)

- [Configure Semantic Governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance)
