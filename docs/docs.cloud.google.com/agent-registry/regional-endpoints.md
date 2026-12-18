---
name: documents/docs.cloud.google.com/agent-registry/regional-endpoints
uri: https://docs.cloud.google.com/agent-registry/regional-endpoints
title: Regional and multi-regional API endpoints
description: Learn how to configure and use regional and multi-regional API endpoints in Agent Registry.
data_source: docs.cloud.google.com
---

Agent Registry regional endpoints (REPs) and multi-regional endpoints (MREPs) let you route API and remote Model Context Protocol (MCP) requests to a specific region or multi-region to help you meet [data residency](https://docs.cloud.google.com/assured-workloads/docs/data-residency) requirements. You can configure these API endpoints and restrict global API endpoint usage with organization policies.

## Regional and multi-regional API endpoints overview

By default, Agent Registry uses the global Agent Registry API endpoint ( `https://agentregistry.googleapis.com` ). In contrast, regional and multi-regional API endpoints are scoped to a specific Google Cloud region or multi-region and terminate Transport Layer Security (TLS) sessions in the location specified by the endpoint.

Agent Registry supports two types of location-scoped API endpoints:

- **Regional endpoints (REPs)** : scoped to a single Google Cloud region such as `us-central1` or `us-east4` , using the format `https://agentregistry. `` REGION `` .rep.googleapis.com` . Use a regional API endpoint to manage resources in that region. For example, use `https://agentregistry.us-central1.rep.googleapis.com` for resources in `us-central1` .
- **Multi-regional endpoints (MREPs)** : scoped to a multi-region such as `us` or `eu` , using the format `https://agentregistry. `` MULTI_REGION `` .rep.googleapis.com` . Use a multi-regional API endpoint to manage resources in that multi-region. For example, use `https://agentregistry.us.rep.googleapis.com` for resources in `us` , and `https://agentregistry.eu.rep.googleapis.com` for resources in `eu` .

For general networking, data residency, and compliance details, see [Regional and multi-regional API endpoints overview](https://docs.cloud.google.com/docs/security/compliance/about-regional-endpoints) .

## Limitations

Consider the following limitations when using regional and multi-regional API endpoints in Agent Registry:

- **Location matching** : regional API endpoints support only requests whose path location matches the region in the endpoint. Operations on `/locations/global/` , `/locations/us/` , `/locations/eu/` , or a different region aren't supported. Multi-regional API endpoints support only requests for that multi-region. Operations on `/locations/global/` , single regions such as `/locations/us-central1/` , or a different multi-region aren't supported.
- **Global resources** : you can't use regional or multi-regional API endpoints to manage resources in the `global` location, including automatically registered Google and Google Cloud remote MCP servers. To manage `global` resources, use the global Agent Registry API endpoint ( `https://agentregistry.googleapis.com` ), or manually register custom MCP servers in a region or multi-region for data residency. For more information, see [Governance scope across regional and global locations](https://docs.cloud.google.com/agent-registry/locations#governance-scope) .
- **Standalone skills** : standalone [skills](https://docs.cloud.google.com/agent-registry/skills-architecture) are available only in `global` , `us` , and `eu` , not in single regions. To route standalone skill requests through a location-scoped API endpoint, use a multi-regional API endpoint instead of a single-region API endpoint.
- **Model Armor on remote MCP endpoints** : depending on the individual MCP server's routing behavior, processing MCP traffic with Model Armor can route request and response payloads outside the endpoint's region or jurisdiction and affect data residency compliance. For details, see [Model Armor supported products](https://docs.cloud.google.com/mcp/model-armor-supported-products) .
- **Agent Development Kit (ADK) client** : the `AgentRegistry` client provided in ADK connects only to the global Agent Registry API endpoint ( `agentregistry.googleapis.com` ). To target a regional or multi-regional API endpoint programmatically, use [Google Cloud client libraries](https://docs.cloud.google.com/agent-registry/regional-endpoints#client-libraries) or direct [REST or RPC requests](https://docs.cloud.google.com/agent-registry/regional-endpoints#rest) .
- **mTLS on multi-regional API endpoints** : mutual Transport Layer Security (mTLS) hostnames ( `.rep.mtls.googleapis.com` ) are supported for regional API endpoints, not for multi-regional API endpoints.
- **Private access** : regional and multi-regional API endpoints aren't accessible through Private Google Access. To connect privately from a Virtual Private Cloud (VPC) network or within a [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview) perimeter, configure private API endpoints using [Private Service Connect](https://docs.cloud.google.com/docs/security/compliance/access-regional-google-apis-endpoints) .

## Supported locations

You can use regional and multi-regional API endpoints for the following Agent Registry locations:

- **Regional API endpoints** : available across supported Agent Registry single regions in the format `https://agentregistry. `` REGION `` .rep.googleapis.com` .
- **Multi-regional API endpoints** : available for the `us` ( `https://agentregistry.us.rep.googleapis.com` ) and `eu` ( `https://agentregistry.eu.rep.googleapis.com` ) multi-regions.

For the list of locations where Agent Registry is available, see [Agent Registry locations](https://docs.cloud.google.com/agent-registry/locations) . For the complete list of regional and multi-regional service API endpoint hostnames, see [Regional and multi-regional service endpoints](https://docs.cloud.google.com/docs/security/compliance/regional-service-endpoints) and [VPC regional and multi-regional service endpoints](https://docs.cloud.google.com/vpc/docs/regional-service-endpoints) , and filter the table by **Agent Registry** .

## Tools for using regional and multi-regional API endpoints

You can configure the gcloud CLI, REST and RPC APIs, the Agent Registry remote MCP server, Terraform, or client libraries to target a regional or multi-regional API endpoint.

### gcloud CLI

To configure the gcloud CLI to use a regional or multi-regional API endpoint, follow these steps:

1.  Set the `api_endpoint_overrides/agentregistry` property to the regional or multi-regional API endpoint that you want to use:

    ```bash
    gcloud config set api_endpoint_overrides/agentregistry \
      https://agentregistry.LOCATION.rep.googleapis.com/
    ```

    Replace `LOCATION` with a supported region, such as `us-central1` , or a supported multi-region. Make sure the `--location` flag in subsequent `gcloud agent-registry` commands matches `LOCATION` .

Alternatively, set the `CLOUDSDK_API_ENDPOINT_OVERRIDES_AGENTREGISTRY` environment variable for a single command:

```bash
CLOUDSDK_API_ENDPOINT_OVERRIDES_AGENTREGISTRY=https://agentregistry.LOCATION.rep.googleapis.com/ \
  gcloud agent-registry agents list --location=LOCATION
```

Before running commands against `global` resources or another location, revert to the global API endpoint:

```bash
gcloud config unset api_endpoint_overrides/agentregistry
```

### REST and RPC APIs

To send REST requests to a regional or multi-regional API endpoint, use the following base URI and replace `LOCATION` with a supported region or multi-region:

```
https://agentregistry.LOCATION.rep.googleapis.com
```

Make sure the location in the request path matches the API endpoint location:

- **Regional API endpoint example ( `us-central1` )** : `GET https://agentregistry.us-central1.rep.googleapis.com/v1/projects/ `` PROJECT_ID `` /locations/us-central1/agents`
- **Multi-regional API endpoint example ( `us` )** : `GET https://agentregistry.us.rep.googleapis.com/v1/projects/ `` PROJECT_ID `` /locations/us/skills`

Replace `PROJECT_ID` with your Google Cloud project ID. For gRPC clients using the [RPC API](https://docs.cloud.google.com/agent-registry/reference/rpc) , target the same hostname ( `agentregistry. `` LOCATION `` .rep.googleapis.com` ) on port `443` .

### Remote MCP server

To connect an MCP client to the [Agent Registry remote MCP server](https://docs.cloud.google.com/agent-registry/use-agentregistry-mcp) through a regional or multi-regional API endpoint, set the server URL to the following URI:

```
https://agentregistry.LOCATION.rep.googleapis.com/mcp
```

Replace `LOCATION` with a supported region, such as `us-central1` , or a supported multi-region.

> **Important:** Depending on the individual MCP server's routing behavior, processing MCP traffic with Model Armor can route request and response payloads outside the endpoint's region or jurisdiction and affect data residency compliance. For details, see [Model Armor supported products](https://docs.cloud.google.com/mcp/model-armor-supported-products) .

### Terraform

To use a regional or multi-regional API endpoint with Terraform, override the Agent Registry API endpoint by setting `agent_registry_custom_endpoint` in the `google` provider block or by setting the `GOOGLE_AGENT_REGISTRY_CUSTOM_ENDPOINT` environment variable.

When you configure a regional or multi-regional custom API endpoint, that provider block can manage only resources whose location matches the API endpoint. To manage resources in multiple locations or in `global` within the same Terraform configuration, declare separate `google` provider blocks with `alias` attributes and assign each resource's `provider` argument accordingly.

```terraform
provider "google" {
  project = "PROJECT_ID"
  region  = "us-central1"
  # Override the Agent Registry API endpoint to use a regional API endpoint
  agent_registry_custom_endpoint = "https://agentregistry.us-central1.rep.googleapis.com/v1/"
}
```

Replace `PROJECT_ID` with your Google Cloud project ID. To target a multi-regional API endpoint instead, set `agent_registry_custom_endpoint` to `https://agentregistry.us.rep.googleapis.com/v1/` or `https://agentregistry.eu.rep.googleapis.com/v1/` .

### Client libraries

To use a regional or multi-regional API endpoint with [Google Cloud client libraries](https://docs.cloud.google.com/agent-registry/reference/libraries) , override the `api_endpoint` property in the client options. The `AgentRegistry` client in ADK uses only the global API endpoint.

The following example uses the Python client library to target the `us-central1` regional API endpoint. To target a multi-regional API endpoint, set `endpoint` to, for example, `agentregistry.us.rep.googleapis.com` or `agentregistry.eu.rep.googleapis.com` .

```python
from google.api_core import client_options
from google.cloud import agentregistry_v1


def configure_regional_endpoint(
    endpoint: str = "agentregistry.us-central1.rep.googleapis.com",
) -> agentregistry_v1.AgentRegistryClient:
    """Creates a client for a regional or multi-regional API endpoint."""
    options = client_options.ClientOptions(api_endpoint=endpoint)
    client = agentregistry_v1.AgentRegistryClient(client_options=options)
    return client
```

## Restrict global API endpoint usage

To help enforce the use of regional and multi-regional API endpoints for the Agent Registry API, configure the `constraints/gcp.restrictEndpointUsage` organization policy constraint to deny the `in:global-agentregistry-endpoints` value group. Denying this value group blocks requests to the global Agent Registry API endpoints ( `agentregistry.googleapis.com` , `agentregistry.mtls.googleapis.com` , `content-agentregistry.googleapis.com` , and `content-agentregistry.mtls.googleapis.com` ). For instructions, see [Restrict endpoint usage](https://docs.cloud.google.com/docs/security/compliance/restrict-endpoint-usage) .

Denying global Agent Registry API endpoints also blocks operations on `global` resources, such as automatically registered Google and Google Cloud remote MCP servers, and prevents the ADK `AgentRegistry` client from connecting. Test the organization policy in dry-run mode before enforcing it on production projects.

You can combine `constraints/gcp.restrictEndpointUsage` with [resource location constraints](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations) ( `constraints/gcp.resourceLocations` ) to restrict both resource creation locations and global Agent Registry API endpoint usage.

## What's next

- See supported regions and multi-regions in [Agent Registry locations](https://docs.cloud.google.com/agent-registry/locations) .
- Read [Regional and multi-regional API endpoints overview](https://docs.cloud.google.com/docs/security/compliance/about-regional-endpoints) .
- View the full list of supported API endpoint hostnames in [Regional and multi-regional service endpoints](https://docs.cloud.google.com/docs/security/compliance/regional-service-endpoints) by filtering the table for **Agent Registry** .
- Configure private access using Private Service Connect in [Access regional Google APIs through private endpoints](https://docs.cloud.google.com/docs/security/compliance/access-regional-google-apis-endpoints) .
