---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/compliance-boundaries
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/compliance-boundaries
title: Keep agent traffic and data inside your compliance boundaries
description: Learn how to prevent agentic data leakage across regional, sovereign, and regulatory perimeters by using VPC Service Controls, Private Service Connect, and regional endpoints.
data_source: docs.cloud.google.com
---

Enterprise organizations often face strict data residency and sovereignty regulations, such as GDPR in the European Union, HIPAA in healthcare, or FedRAMP. These organizations must ensure that prompt text, tool responses, context caches, and Model Context Protocol (MCP) traffic stay within approved regional boundaries.

In Gemini platform, keeping agent traffic and data inside your compliance perimeters requires coordinating four security mechanisms:

1.  **VPC Service Controls perimeters** : Enclose project resources, managed runtimes, storage buckets, and Agent Gateway instances inside API service perimeters, preventing Google Cloud API data exfiltration to unauthorized cloud projects or external internet addresses.
2.  **Private Service Connect (PSC) interface and regional internal load balancing** : Attach Agent Gateway directly into your Shared VPC subnet and route tool traffic to regional internal load balancers where global access remains disabled by default.
3.  **Regional endpoints and resource locations** : Send API requests to regional endpoints, such as `modelarmor.europe-west3.rep.googleapis.com` , and create resources only in approved regions. Regional endpoints terminate the TLS session only within the region that the endpoint specifies. For more information, see [Regional endpoints overview](https://docs.cloud.google.com/docs/security/compliance/about-regional-endpoints) .
4.  **Cloud Next Generation Firewall (Cloud NGFW) policies and regional VPC routing** : Enforce network-layer egress and ingress boundaries inside your VPC. Because [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview#isolate) protects Google-managed APIs rather than packet routing within a customer VPC, pairing it with Cloud NGFW policies overrides the VPC network's [implied allow-all-egress rule](https://docs.cloud.google.com/firewall/docs/firewalls#default_firewall_rules) and prevents agent traffic from routing to unapproved regions, internal subnets, or external networks.

This guide demonstrates how to configure an end-to-end regional compliance boundary for an agentic workload.

## Before you begin

Before configuring your compliance boundary, ensure you have the following prerequisites in place:

- A [Shared VPC network](https://docs.cloud.google.com/vpc/docs/shared-vpc) ( `SHARED_VPC_NAME` ) in `HOST_PROJECT_ID` and an Access Context Manager [access policy](https://docs.cloud.google.com/access-context-manager/docs/create-access-policy) ( `ACCESS_POLICY_ID` ).
- The required APIs enabled across your projects: `aiplatform.googleapis.com` , `networkservices.googleapis.com` , `networksecurity.googleapis.com` , `agentregistry.googleapis.com` , `modelarmor.googleapis.com` , `iam.googleapis.com` , `iap.googleapis.com` , `compute.googleapis.com` , `dns.googleapis.com` , `networkconnectivity.googleapis.com` , `certificatemanager.googleapis.com` , `dlp.googleapis.com` , `accesscontextmanager.googleapis.com` , and `orgpolicy.googleapis.com` .
- An Agent Registry instance in `europe-west3` (see [Agent Registry overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-registry) ).
- Private Cloud DNS zones in `HOST_PROJECT_ID` mapping `*.googleapis.com` to `restricted.googleapis.com` ( `199.36.153.4/30` ) for standard and location-prefixed regional Google APIs (such as `europe-west3-aiplatform.googleapis.com` ), `corp.internal.` for your internal tool domains, and more-specific private DNS zones mapping `*.rep.googleapis.com` regional API endpoints (such as `modelarmor.europe-west3.rep.googleapis.com` or multi-regional `aiplatform.eu.rep.googleapis.com` ) to Private Service Connect regional endpoint IPs created with `gcloud network-connectivity regional-endpoints create` (because `restricted.googleapis.com` excludes `*.rep.googleapis.com` ; see [Access regional Google APIs through endpoints](https://docs.cloud.google.com/vpc/docs/access-regional-google-apis-endpoints) and [Set up Private Google Access with VPC Service Controls](https://docs.cloud.google.com/vpc/docs/configure-private-google-access#config-domain) ).
- Sensitive Data Protection to inspect and de-identify templates in `europe-west3` (see [Sensitive Data Protection overview](https://docs.cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview) ).
- Required IAM permissions to manage VPC Service Controls perimeters, organization policies, Agent Gateway resources, and Model Armor templates.

## Compliance perimeter architecture

The following diagram illustrates how VPC Service Controls, a Private Service Connect interface, a regional internal load balancer, and Cloud NGFW isolate an agentic application inside a European Union ( `europe-west3` ) compliance boundary:

```
┌── VPC Service Controls Perimeter (EU-Data-Perimeter) ──────────────────────────────────────────┐
│                                                                                                │
│  [ Workload Project (europe-west3) ]                                                           │
│     ├── Agent Runtime (EU regional endpoint)                                                   │
│     └── Storage / BigQuery (europe-west3)                                                      │
│             │                                                                                  │
│             ▼                                                                                  │
│  [ Central Gateway Project (europe-west3) ]                                                    │
│     └── Agent Gateway (regional instance)                                                      │
│            ├── Evaluates IAM Unified Access Policies (UAP)                                     │
│            └── Inspects payloads with Model Armor template                                     │
│                    │                                                                           │
│                    │ Private Service Connect (PSC) interface (eu-west3-agw-attachment)         │
│                    ▼                                                                           │
│  [ Shared VPC Network in europe-west3 (Cloud NGFW egress/ingress + Regional BGP routing) ]     │
│     └── Secure Tool Project (europe-west3)                                                     │
│            └── Regional Internal Load Balancer (global access disabled) ──► MCP Server         │
│                                                                                                │
└────────────────────────────────────────────────────────────────────────────────────────────────┘
                                  │
                        BLOCKED BY PERIMETER & FIREWALL:
                        ├── Cross-region calls (such as to us-central1)
                        └── Exfiltration to external internet endpoints
```

## Step 1: Enclose projects inside a VPC Service Controls perimeter

To prevent data exfiltration, place your agent workload project, central gateway project, Shared VPC host project, and tool projects inside a unified VPC Service Controls service perimeter.

Before enforcing a perimeter, create and test it in [dry-run mode](https://docs.cloud.google.com/vpc-service-controls/docs/dry-run-mode) so you don't inadvertently block console users, CI/CD pipelines, or other callers outside the perimeter. To permit authorized external callers, configure [ingress and egress rules](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules) or [access levels](https://docs.cloud.google.com/access-context-manager/docs/overview#access-levels) .

Run the following `gcloud access-context-manager perimeters create` command to create and enforce the service perimeter:

```
gcloud access-context-manager perimeters create eu_agent_perimeter \
    --policy=ACCESS_POLICY_ID \
    --title="EU Agent Data Perimeter" \
    --resources="projects/WORKLOAD_PROJECT_NUMBER,projects/GATEWAY_PROJECT_NUMBER,projects/HOST_PROJECT_NUMBER,projects/TOOL_PROJECT_NUMBER" \
    --restricted-services="aiplatform.googleapis.com,storage.googleapis.com,bigquery.googleapis.com,networkservices.googleapis.com,agentregistry.googleapis.com,modelarmor.googleapis.com,networksecurity.googleapis.com,compute.googleapis.com,dns.googleapis.com,dlp.googleapis.com"
```

Replace the following:

- `ACCESS_POLICY_ID` : the numeric ID of your organization's access policy.
- `WORKLOAD_PROJECT_NUMBER` : the project number hosting your agent runtime.
- `GATEWAY_PROJECT_NUMBER` : the project number hosting Agent Gateway.
- `HOST_PROJECT_NUMBER` : the project number hosting your Shared VPC network.
- `TOOL_PROJECT_NUMBER` : the project number hosting downstream MCP servers.

Including `HOST_PROJECT_NUMBER` prevents `NETWORK_NOT_IN_SAME_SERVICE_PERIMETER` errors when Agent Gateway attaches to the Shared VPC network. If your load balancer URL maps reference backend services or backend buckets in other projects, also configure an `allowedValues` allowlist on `constraints/compute.restrictCrossProjectServices` (for example, `under:projects/ `` TOOL_PROJECT_ID` ) to limit authorized cross-project backends (note that this constraint governs URL map backends, not PSC service attachments). Any API request originating inside the perimeter that targets an unauthorized external resource is blocked with a `Request is prohibited by organization's policy` error and a `vpcServiceControlsUniqueIdentifier` (see [VPC Service Controls troubleshooting](https://docs.cloud.google.com/vpc-service-controls/docs/troubleshooting) ).

## Step 2: Deploy regional Agent Gateway instances with VPC connectivity

To satisfy data residency requirements, provision Agent Gateway in the same region where your data and runtime reside, and configure it in `AGENT_TO_ANYWHERE` egress mode with `vpcEgress: ALL_TRAFFIC` :

1.  In your gateway project, create a Private Service Connect network attachment pointing to the Shared VPC subnet with `--connection-preference=ACCEPT_AUTOMATIC` :

    ```
    gcloud compute network-attachments create eu-west3-agw-attachment \
        --project=GATEWAY_PROJECT_ID \
        --region=europe-west3 \
        --subnets=projects/HOST_PROJECT_ID/regions/europe-west3/subnetworks/GATEWAY_SUBNET \
        --connection-preference=ACCEPT_AUTOMATIC
    ```

    Replace the following:

    - `GATEWAY_PROJECT_ID` : your gateway project ID.
    - `HOST_PROJECT_ID` : your Shared VPC host project ID.
    - `GATEWAY_SUBNET` : the dedicated `/28` or larger subnet in `europe-west3` with Private Google Access (PGA) enabled.

    Grant the Agent Gateway service agent ( `service-GATEWAY_PROJECT_NUMBER@gcp-sa-agentgateway.iam.gserviceaccount.com` ) the following roles on `HOST_PROJECT_ID` : Compute Network User ( `roles/compute.networkUser` ), Compute Network Viewer ( `roles/compute.networkViewer` ), DNS Reader ( `roles/dns.reader` ), and DNS Peer ( `roles/dns.peer` ), plus Compute Network Viewer ( `roles/compute.networkViewer` ) on `GATEWAY_PROJECT_ID` . Ensure the network attachment creator has `roles/compute.networkUser` on `HOST_PROJECT_ID` , and the provisioning identity importing the gateway has `roles/compute.networkViewer` , `roles/dns.reader` , `roles/networkconnectivity.regionalEndpointAdmin` , and `roles/networkconnectivity.consumerNetworkAdmin` on `HOST_PROJECT_ID` plus `compute.networkAttachments.use` (for example, `roles/compute.networkAdmin` ) on `GATEWAY_PROJECT_ID` . For details, see [Set up Agent Gateway with VPC connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-vpc-connectivity#required-permissions) .

2.  In the gateway project, create a connectivity template file named `agw-connectivity-template.yaml` to route egress through the network attachment and enable private DNS resolution for restricted Google APIs:

    ```
    name: projects/GATEWAY_PROJECT_NUMBER/locations/europe-west3/agentConnectivityTemplates/eu-connectivity-template
    accessPath: AGENT_TO_ANYWHERE
    deploymentModel: CENTRALIZED
    egressNetworkConfig:
      networkAttachment: projects/GATEWAY_PROJECT_NUMBER/regions/europe-west3/networkAttachments/eu-west3-agw-attachment
      dnsPeeringConfig:
        domains:
          - "googleapis.com."
          - "corp.internal."
        targetNetwork: projects/HOST_PROJECT_ID/global/networks/SHARED_VPC_NAME
      vpcEgress: ALL_TRAFFIC
      tlsConfig:
        trustConfig: projects/GATEWAY_PROJECT_NUMBER/locations/europe-west3/trustConfigs/TRUST_CONFIG_NAME
        additionalRoots: PUBLICLY_TRUSTED_ROOTS
    ```

    Replace `TRUST_CONFIG_NAME` with the name of your Certificate Manager `TrustConfig` resource in `europe-west3` (needed for HTTPS connections to internal endpoints such as `https://mcp.corp.internal/mcp` ). Note that `tlsConfig.trustConfig` is immutable once configured on a connectivity template; to change TLS settings later, create a new connectivity template.

    Before importing the template, ensure private Cloud DNS zones already exist in `HOST_PROJECT_ID` : map `*.googleapis.com` to `restricted.googleapis.com` ( `199.36.153.4/30` ), create `corp.internal.` for internal tool domains, and create more-specific private DNS zones pointing regional API endpoints ( `*.rep.googleapis.com` ) to the IP addresses of Private Service Connect regional endpoints provisioned in `europe-west3` (since `restricted.googleapis.com` doesn't support `*.rep.googleapis.com` ).

3.  Import the connectivity template:

    ```
    gcloud network-services agent-connectivity-templates import eu-connectivity-template \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=agw-connectivity-template.yaml
    ```

4.  Define and import the regional Agent Gateway resource in a file named `eu-central-gateway.yaml` :

    ```
    name: eu-central-gateway
    protocols:
      - MCP
    googleManaged:
      governedAccessPath: AGENT_TO_ANYWHERE
    agentConnectivityTemplate: projects/GATEWAY_PROJECT_NUMBER/locations/europe-west3/agentConnectivityTemplates/eu-connectivity-template
    registries:
      - //agentregistry.googleapis.com/projects/GATEWAY_PROJECT_ID/locations/europe-west3
    ```

    Import the gateway:

    ```
    gcloud network-services agent-gateways import eu-central-gateway \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=eu-central-gateway.yaml
    ```

5.  Grant the workload project's Agent Runtime service agent ( `service- `` WORKLOAD_PROJECT_NUMBER `` @gcp-sa-aiplatform.iam.gserviceaccount.com` ) a custom role on `GATEWAY_PROJECT_ID` with `networkservices.agentGateways.get` , `networkservices.agentGateways.use` , and `networkservices.operations.get` so agents in `WORKLOAD_PROJECT_ID` can route traffic through `eu-central-gateway` (see [Route Agent Runtime traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy#route-traffic) ).

6.  Restrict egress routing within `SHARED_VPC_NAME` using Cloud NGFW firewall policies and regional dynamic routing:

    While [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview#isolate) prevents data exfiltration across Google-managed APIs, it doesn't block network-layer egress routing within your VPC network. When `vpcEgress: ALL_TRAFFIC` is enabled, Agent Gateway routes all outbound traffic into `GATEWAY_SUBNET` inside `SHARED_VPC_NAME` . Because Google Cloud VPC networks exchange system-generated subnet routes globally across all regions—including both [RFC 1918 and non-RFC 1918 internal IP ranges](https://docs.cloud.google.com/vpc/docs/subnets#valid-ranges) (such as RFC 6598 shared address space, privately used public IPv4 addresses, and IPv6 ranges)—and include an [implied allow-all-egress rule](https://docs.cloud.google.com/firewall/docs/firewalls#default_firewall_rules) , you must lock down egress routing inside `SHARED_VPC_NAME` :

    - **Enforce allowlist-only regional egress firewall rules** : Attach a [regional network firewall policy](https://docs.cloud.google.com/firewall/docs/regional-firewall-policies) (see [Create regional firewall policies and rules](https://docs.cloud.google.com/firewall/docs/use-regional-firewall-policies) ) or an organization/folder-level [hierarchical firewall policy](https://docs.cloud.google.com/firewall/docs/firewall-policies) (see [Use a hierarchical firewall policy to allow egress traffic](https://docs.cloud.google.com/firewall/docs/quickstarts/configure-hfwpolicy-allow-egress-vpc) ) that allows egress from `GATEWAY_SUBNET` only to your regional `TOOL_SUBNET` range, `restricted.googleapis.com` ( `199.36.153.4/30` ), and the IP addresses of your `europe-west3` Private Service Connect regional endpoints for `*.rep.googleapis.com` , followed by a lower-priority rule denying all other egress ( `0.0.0.0/0` and `::/0` ). Using a default-deny egress rule ensures that traffic can't route to other regions or external destinations regardless of whether your VPC subnets use RFC 1918, non-RFC 1918, or privately used public IP ranges.
    - **Filter required external egress by geolocation or FQDN** : If your agents must reach approved external endpoints within your sovereign jurisdiction, use Cloud NGFW [geolocation objects](https://docs.cloud.google.com/firewall/docs/geolocation-objects-overview) (see [Restrict egress traffic by geolocation](https://docs.cloud.google.com/firewall/docs/tutorials/configure-fwpolicy-deny-egress-geolocation) ) and [FQDN objects](https://docs.cloud.google.com/firewall/docs/quickstarts/configure-nwfwpolicy-fqdn-egress) to restrict outbound connections by country code and domain name.
    - **Keep VPC dynamic routing mode set to regional** : Configure `SHARED_VPC_NAME` to use [regional dynamic routing mode](https://docs.cloud.google.com/vpc/docs/vpc#routing_for_hybrid_networks) so that Cloud Routers attached to Cloud Interconnect or HA VPN tunnels in other regions don't program cross-region hybrid BGP routes into your regional routing table (see [Effects of dynamic routing mode on learned routes](https://docs.cloud.google.com/network-connectivity/docs/router/concepts/learned-routes#dynamic-routing-mode-effects-on-learned-routes) ).

## Step 3: Route tool traffic through a regional internal load balancer

Don't assign external public IP addresses to backend Model Context Protocol (MCP) servers or tool services. Front your MCP servers in `TOOL_PROJECT_ID` with a regional internal load balancer in `SHARED_VPC_NAME` and restrict inbound access using Cloud NGFW firewall rules:

1.  Configure a regional internal load balancer in `europe-west3` on `TOOL_SUBNET` , and map its internal IP address in your `corp.internal.` private Cloud DNS zone:

    - [Regional internal passthrough Network Load Balancer](https://docs.cloud.google.com/load-balancing/docs/internal) (see [Set up an internal passthrough Network Load Balancer](https://docs.cloud.google.com/load-balancing/docs/internal/setting-up-internal) )
    - [Regional internal Application Load Balancer](https://docs.cloud.google.com/load-balancing/docs/l7-internal) (see [Set up a regional internal Application Load Balancer with VM instance group backends](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setting-up-l7-internal) or [Shared VPC deployments](https://docs.cloud.google.com/load-balancing/docs/l7-internal/l7-internal-shared-vpc) )
    - [Regional internal proxy Network Load Balancer](https://docs.cloud.google.com/load-balancing/docs/tcp/internal-proxy) (see [Set up a regional internal proxy Network Load Balancer](https://docs.cloud.google.com/load-balancing/docs/tcp/set-up-int-tcp-proxy-migs) )

    By default, global access is disabled on regional internal load balancer forwarding rules (see [internal passthrough global access](https://docs.cloud.google.com/load-balancing/docs/internal/setting-up-internal#ilb-global-access) and [internal Application Load Balancer global access](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setting-up-l7-internal#global-access) ). Leave this default in place so that only workloads and gateways in `europe-west3` can reach the load balancer, and the VPC data plane drops cross-region packets from any other region in `SHARED_VPC_NAME` .

2.  In your [regional network firewall policy](https://docs.cloud.google.com/firewall/docs/regional-firewall-policies) on `SHARED_VPC_NAME` , restrict inbound access so only `GATEWAY_SUBNET` can invoke the MCP tool service:

    - **For a regional internal passthrough Network Load Balancer** : Because passthrough load balancers preserve the client's source IP address and backend VMs enforce the VPC network's [default deny-all-ingress rule](https://docs.cloud.google.com/firewall/docs/firewalls#default_firewall_rules) , configure [backend ingress rules](https://docs.cloud.google.com/load-balancing/docs/internal/setting-up-internal#configure_firewall_rules) on `TOOL_SUBNET` that allow traffic only from `GATEWAY_SUBNET` and [health check probe ranges](https://docs.cloud.google.com/load-balancing/docs/health-check-concepts#ip-ranges) .
    - **For a regional internal Application Load Balancer or internal proxy Network Load Balancer** : Unlike VM instances, managed Envoy proxies allow all ingress traffic by default. Create [ingress firewall rules that target the load balancer forwarding rule](https://docs.cloud.google.com/firewall/docs/regional-network-app-lb) with a higher-priority `allow` rule for `GATEWAY_SUBNET` and [frontend health check probe ranges](https://docs.cloud.google.com/load-balancing/docs/health-check-concepts#ip-ranges-mes-frontends) , followed by a lower-priority `deny` rule for `0.0.0.0/0` .

3.  Register the private internal load balancer URI (such as `https://mcp.corp.internal/mcp` ) in Agent Registry. When the agent executes a tool call, traffic routes privately from `GATEWAY_SUBNET` to `TOOL_SUBNET` inside `europe-west3` without traversing other regions or the public internet.

## Step 4: Restrict resource locations and endpoints with organization policies

To prevent developers from accidentally deploying agents, gateways, or storage resources to unapproved geographic regions, enforce the Resource Location Restriction ( `constraints/gcp.resourceLocations` ) and Restrict Endpoint Usage ( `constraints/gcp.restrictEndpointUsage` ) constraints at the folder level (or at the organization level if you want the policy applied across every project in your organization). Test organization policies in [dry-run mode](https://docs.cloud.google.com/organization-policy/test-policies) before enforcing them:

1.  Create a policy file named `restrict-eu-locations.yaml` restricting resource creation to `europe-west3` :

    ```
    name: folders/FOLDER_ID/policies/gcp.resourceLocations
    spec:
      rules:
      - values:
          allowedValues:
          - "in:europe-west3-locations"
    ```

2.  Create a policy file named `restrict-eu-endpoints.yaml` using [Restrict Endpoint Usage](https://docs.cloud.google.com/docs/security/compliance/restrict-endpoint-usage) to block global and non-EU regional endpoints while preserving access to the other Google Cloud services required in your folder:

    ```
    name: folders/FOLDER_ID/policies/gcp.restrictEndpointUsage
    spec:
      rules:
      - values:
          deniedValues:
          - "in:non-eu-aiplatform-endpoints"
          - "in:global-modelarmor-endpoints"
          - "in:global-storage-endpoints"
          - "in:global-bigquery-endpoints"
          - "in:global-bigquerystorage-endpoints"
          - "in:global-dlp-endpoints"
          - "modelarmor.us.rep.googleapis.com"
          - "modelarmor.us-central1.rep.googleapis.com"
          - "modelarmor.us-east1.rep.googleapis.com"
          - "modelarmor.us-east4.rep.googleapis.com"
          - "modelarmor.us-west1.rep.googleapis.com"
          - "modelarmor.europe-west2.rep.googleapis.com"
          - "modelarmor.asia-northeast1.rep.googleapis.com"
          - "modelarmor.asia-northeast3.rep.googleapis.com"
          - "modelarmor.asia-south1.rep.googleapis.com"
          - "modelarmor.asia-southeast1.rep.googleapis.com"
          - "modelarmor.australia-southeast2.rep.googleapis.com"
          - "modelarmor.northamerica-northeast2.rep.googleapis.com"
          - "modelarmor.southamerica-east1.rep.googleapis.com"
    ```

    Add any other non-EU endpoints (including `.rep.mtls.` and `content-` variants) that your workloads must not call to `deniedValues` (or, for a strict allowlist using `allowedValues` restricted to approved EU endpoints, test in dry-run mode first so you include all required Google Cloud service endpoints and variants such as `compute` , `networkservices` , `agentregistry` , `iap` , `dns` , and `dlp` ).

3.  Apply both organization policy constraints:

    ```
    gcloud org-policies set-policy restrict-eu-locations.yaml
    gcloud org-policies set-policy restrict-eu-endpoints.yaml
    ```

For [services that support resource location restrictions](https://docs.cloud.google.com/organization-policy/reference/restrict-locations-supported-services) (such as [Cloud Storage bucket locations](https://docs.cloud.google.com/storage/docs/locations) and [BigQuery dataset locations](https://docs.cloud.google.com/bigquery/docs/locations) ), attempts to provision resources outside `europe-west3` are blocked at creation time. For `aiplatform.googleapis.com` , `constraints/gcp.resourceLocations` is enforced only in the Agent Studio UI and doesn't block generative AI SDKs or REST API calls, so pairing it with `constraints/gcp.restrictEndpointUsage` is essential to block non-regional API traffic. You can also pair these constraints with [Principal Access Boundary policies](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies) to limit which resources agent identities are eligible to access.

## Step 5: Attach Model Armor templates for PII de-identification

To reduce the risk of exposing personally identifiable information (PII) to third-party tools or external models, de-identify sensitive fields before traffic leaves the gateway.

1.  In Model Armor, set the regional endpoint override for `europe-west3` (so `gcloud` doesn't default to `us-central1` , which Step 4 blocks) and configure a template using Advanced Sensitive Data Protection (SDP) inspect and de-identify templates to de-identify PII:

    ```
    gcloud config set api_endpoint_overrides/modelarmor "https://modelarmor.europe-west3.rep.googleapis.com/"

    gcloud model-armor templates create eu-pii-masker \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --advanced-config-inspect-template=projects/GATEWAY_PROJECT_ID/locations/europe-west3/inspectTemplates/PII_INSPECT_TEMPLATE \
        --advanced-config-deidentify-template=projects/GATEWAY_PROJECT_ID/locations/europe-west3/deidentifyTemplates/PII_DEIDENTIFY_TEMPLATE
    ```

    You can run `gcloud config unset api_endpoint_overrides/modelarmor` after creating the template if you want to clear the override.

2.  Retrieve the Google-managed tenant project service account for `eu-central-gateway` ( `agentGatewayCard.serviceExtensionsServiceAccount` ) and grant it the permissions required to invoke the Model Armor template and consume Google Cloud APIs:

    ```
    AGW_SERVICE_ACCOUNT=$(gcloud network-services agent-gateways describe eu-central-gateway \
        --location=europe-west3 \
        --project=GATEWAY_PROJECT_ID \
        --format="value(agentGatewayCard.serviceExtensionsServiceAccount)")

    gcloud projects add-iam-policy-binding GATEWAY_PROJECT_ID \
        --member="serviceAccount:${AGW_SERVICE_ACCOUNT}" \
        --role="roles/modelarmor.calloutUser"

    gcloud projects add-iam-policy-binding GATEWAY_PROJECT_ID \
        --member="serviceAccount:${AGW_SERVICE_ACCOUNT}" \
        --role="roles/serviceusage.serviceUsageConsumer"

    gcloud projects add-iam-policy-binding GATEWAY_PROJECT_ID \
        --member="serviceAccount:${AGW_SERVICE_ACCOUNT}" \
        --role="roles/modelarmor.user"
    ```

    If your organization enforces `constraints/iam.allowedPolicyMemberDomains` , granting roles to the Google-managed tenant project service account fails with `FAILED_PRECONDITION` . For resolution steps, see [Domain-restricted sharing for the gateway service agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/delegate-authorization#domain-restricted-sharing) .

3.  Configure the authorization extensions in two separate YAML files. To ensure IAM Unified Access Policies (UAP) and Principal Access Boundary (PAB) rules are evaluated before content sanitization, configure both a `REQUEST_AUTHZ` extension for IAP and a `CONTENT_AUTHZ` extension for Model Armor.

    Create `iap-authz-ext.yaml` . Start with `iamEnforcementMode: "DRY_RUN"` under `metadata` to audit policy decisions before enforcing (see [Audit dry-run policy violations across controls](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/dry-run-report) ):

    ```
    name: eu-iap-request-authz-ext
    service: iap.googleapis.com
    metadata:
      iapPolicyVersion: "V2"
      iamEnforcementMode: "DRY_RUN"
    failOpen: false
    timeout: 1s
    ```

    Create `ma-authz-ext.yaml` :

    ```
    name: eu-ma-content-authz-ext
    service: modelarmor.europe-west3.rep.googleapis.com
    metadata:
      model_armor_settings: '[
        {
          "response_template_id": "projects/GATEWAY_PROJECT_ID/locations/europe-west3/templates/eu-pii-masker",
          "request_template_id": "projects/GATEWAY_PROJECT_ID/locations/europe-west3/templates/eu-pii-masker"
        }
      ]'
    failOpen: false
    timeout: 1s
    ```

    Import both extensions:

    ```
    gcloud service-extensions authz-extensions import eu-iap-request-authz-ext \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=iap-authz-ext.yaml

    gcloud service-extensions authz-extensions import eu-ma-content-authz-ext \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=ma-authz-ext.yaml
    ```

4.  Define authorization policies binding both extensions to the gateway.

    Create `iap-authz-policy.yaml` to enforce identity and IAM authorization:

    ```
    name: eu-iap-request-authz-policy
    target:
      resources:
        - "projects/GATEWAY_PROJECT_ID/locations/europe-west3/agentGateways/eu-central-gateway"
    policyProfile: REQUEST_AUTHZ
    action: CUSTOM
    customProvider:
      authzExtension:
        resources:
          - "projects/GATEWAY_PROJECT_ID/locations/europe-west3/authzExtensions/eu-iap-request-authz-ext"
    ```

    Create `ma-authz-policy.yaml` with `httpRules` that exclude `application/grpc` traffic (so HTTP/2 gRPC calls during Agent Runtime startup aren't prematurely terminated) while routing all other requests to Model Armor without allowing `Content-Type` header variations to bypass inspection:

    ```
    name: eu-ma-content-authz-policy
    target:
      resources:
        - "projects/GATEWAY_PROJECT_ID/locations/europe-west3/agentGateways/eu-central-gateway"
    policyProfile: CONTENT_AUTHZ
    action: CUSTOM
    customProvider:
      authzExtension:
        resources:
          - "projects/GATEWAY_PROJECT_ID/locations/europe-west3/authzExtensions/eu-ma-content-authz-ext"
    httpRules:
      - to:
          operations:
            - paths:
                - prefix: "/"
        when: "!('content-type' in request.headers) || !request.headers['content-type'].matches('(?i)^application/grpc')"
    ```

    Import both authorization policies:

    ```
    gcloud network-security authz-policies import eu-iap-request-authz-policy \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=iap-authz-policy.yaml

    gcloud network-security authz-policies import eu-ma-content-authz-policy \
        --project=GATEWAY_PROJECT_ID \
        --location=europe-west3 \
        --source=ma-authz-policy.yaml
    ```

    When authoring your IAM Unified Access Policy (UAP) rules for `eu-central-gateway` , include a CEL condition in each rule's `conditions["iap.googleapis.com"].expression` field (rather than on `PolicyBinding.condition` ) verifying that the destination is registered in `europe-west3` , and avoid separate `ALLOW` rules for arbitrary unregistered destinations:

    ```
    destination.is_registered == true && destination.agent_registry.location == 'europe-west3'
    ```

    This condition ensures that agents can't invoke tool servers registered in non-EU regions even if an authorization extension permits the tool call.

    Creating and binding IAM UAPs requires `iam.googleapis.com` enabled and `constraints/iam.managed.disableAccessPolicyBinding` disabled (enforced by default on new organizations; see [Create IAM UAPs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-iam-policies-uap) ). Before switching `iamEnforcementMode` from `"DRY_RUN"` to enforcing mode, register or allowlist essential platform APIs ( `agentregistry` , `logging` , `telemetry` , `cloudtrace` , `monitoring` , `secretmanager` , `cloudresourcemanager` , `iamcredentials` , and regional `aiplatform` ) so Agent Runtime invocations don't fail with HTTP `498` (see [Allowlist essential platform APIs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy#allowlist-essential-apis) ).

Agent Gateway routes unary JSON and text payloads through Model Armor, which de-identifies sensitive fields (such as national identification numbers, credit card numbers, and email addresses) before passing prompt payloads to downstream MCP servers. However, Model Armor allows Streamable HTTP and Server-Sent Events (SSE) streams, `resources/*` , `tools/list` , `notifications/*` , and document uploads without sanitization, and skips execution on unary payloads that exceed filter token or 4 MB size limits (see [Supported and unsupported payloads](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor#supported-unsupported-payloads) ). Block unsupported transports or methods at your gateway or MCP server, and enforce application-layer sanitization and payload size limits.

## What you accomplished

By configuring this multi-layered compliance perimeter, you have established:

- **Google Cloud API perimeter** : Enclosed agent runtimes, gateways, Shared VPC hosts, and tools inside a VPC Service Controls perimeter, mitigating Google Cloud API data exfiltration risks.
- **Regional VPC networking** : Attached Agent Gateway directly to `SHARED_VPC_NAME` using a Private Service Connect interface, kept global access disabled by default on the regional internal load balancer, and enforced Cloud NGFW egress, geolocation, and ingress firewall policies.
- **Strict data residency** : Restricted resource provisioning to approved EU regions by using organization policies and regional gateway deployments.
- **Automated PII protection** : Attached Model Armor templates using Advanced Sensitive Data Protection to de-identify sensitive information before reaching downstream systems.

## What's next

- Learn how to [configure Model Armor on a gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/configure-model-armor) .
- Learn how to [set up Agent Gateway with VPC connectivity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/set-up-vpc-connectivity) .
- Learn how to [monitor traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway) .
- Learn how to [configure IAM policies on an Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-iam-policies-uap) .
- Learn how to restrict VPC egress routing with [regional network firewall policies](https://docs.cloud.google.com/firewall/docs/regional-firewall-policies) , [hierarchical firewall policies](https://docs.cloud.google.com/firewall/docs/firewall-policies) , and [geolocation objects](https://docs.cloud.google.com/firewall/docs/geolocation-objects-overview) .
- Read the overviews for [internal passthrough Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/internal) , [regional internal Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/l7-internal) , and [regional internal proxy Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/tcp/internal-proxy) .
- Review [valid subnet IP ranges](https://docs.cloud.google.com/vpc/docs/subnets#valid-ranges) and [VPC dynamic routing mode for hybrid networks](https://docs.cloud.google.com/vpc/docs/vpc#routing_for_hybrid_networks) .
