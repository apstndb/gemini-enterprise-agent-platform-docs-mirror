---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1
title: Package google.cloud.agentregistryendpoint.v1
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Index

- [`AgentRegistryEndpoint`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.AgentRegistryEndpoint) (interface)
- [`GetAiApplicationEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.GetAiApplicationEndpointRequest) (message)
- [`GetAiApplicationMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.GetAiApplicationMcpServerRequest) (message)
- [`ListAiApplicationAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationAgentsRequest) (message)
- [`ListAiApplicationAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationAgentsResponse) (message)
- [`ListAiApplicationEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationEndpointsRequest) (message)
- [`ListAiApplicationEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationEndpointsResponse) (message)
- [`ListAiApplicationMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationMcpServersRequest) (message)
- [`ListAiApplicationMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationMcpServersResponse) (message)

## AgentRegistryEndpoint

The localized dataplane API for Agent Registry.

This service provides access to the local catalog of agents and tools, allowing agents at runtime to quickly and securely look up peer agents or tools without querying the global control plane.

**GetAiApplicationEndpoint**

`rpc GetAiApplicationEndpoint( `[`GetAiApplicationEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.GetAiApplicationEndpointRequest)` ) returns ( `[`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Endpoint)` )`

Gets an endpoint active within the localized dataplane of the AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**GetAiApplicationMcpServer**

`rpc GetAiApplicationMcpServer( `[`GetAiApplicationMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.GetAiApplicationMcpServerRequest)` ) returns ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer)` )`

Gets an MCP server active within the localized dataplane of the AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**ListAiApplicationAgents**

`rpc ListAiApplicationAgents( `[`ListAiApplicationAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationAgentsRequest)` ) returns ( `[`ListAiApplicationAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationAgentsResponse)` )`

Lists agents active within the localized dataplane of the AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**ListAiApplicationEndpoints**

`rpc ListAiApplicationEndpoints( `[`ListAiApplicationEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationEndpointsRequest)` ) returns ( `[`ListAiApplicationEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationEndpointsResponse)` )`

Lists endpoints active within the localized dataplane of the AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**ListAiApplicationMcpServers**

`rpc ListAiApplicationMcpServers( `[`ListAiApplicationMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationMcpServersRequest)` ) returns ( `[`ListAiApplicationMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistryendpoint.v1#google.cloud.agentregistryendpoint.v1.ListAiApplicationMcpServersResponse)` )`

Lists MCP servers active within the localized dataplane of the AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

## GetAiApplicationEndpointRequest

Request message for getting an endpoint active within the localized dataplane of the AI Application.

| Fields |                                                                                                                                                                      |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The resource name of the endpoint, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}/endpoints/{endpoint}` . |

## GetAiApplicationMcpServerRequest

Request message for getting an MCP server active within the localized dataplane of the AI Application.

| Fields |                                                                                                                                                                           |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The resource name of the MCP server, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}/mcpServers/{mcp_server}` . |

## ListAiApplicationAgentsRequest

Request message for listing agents active within the localized dataplane.

| Fields       |                                                                                                                                                                                                                                                                       |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The parent resource name, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}` .                                                                                                                                |
| `page_size`  | `int32` Optional. The maximum number of agents to return. The service may return fewer than this value. If unspecified or set to `0` , at most 50 agents are returned. The maximum value is 100; values above 100 are coerced to 100.                                 |
| `page_token` | `string` Optional. A page token, received from a previous `ListAiApplicationAgents` call. Provide this to retrieve the subsequent page. When paginating, all other parameters provided to `ListAiApplicationAgents` must match the call that provided the page token. |

## ListAiApplicationAgentsResponse

Response message for listing agents active within the localized dataplane.

| Fields            |                                                                                                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agents[]`        | [`Agent`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Agent) The list of agents. |
| `next_page_token` | `string` A token, which can be sent as `page_token` to retrieve the next page. If this field is omitted, there are no subsequent pages.                                           |

## ListAiApplicationEndpointsRequest

Request message for listing endpoints active within the localized dataplane.

| Fields       |                                                                                                                                                                                                                                                                             |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The parent resource name, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}` .                                                                                                                                      |
| `page_size`  | `int32` Optional. The maximum number of endpoints to return. The service may return fewer than this value. If unspecified or set to `0` , at most 50 endpoints are returned. The maximum value is 100; values above 100 are coerced to 100.                                 |
| `page_token` | `string` Optional. A page token, received from a previous `ListAiApplicationEndpoints` call. Provide this to retrieve the subsequent page. When paginating, all other parameters provided to `ListAiApplicationEndpoints` must match the call that provided the page token. |

## ListAiApplicationEndpointsResponse

Response message for listing endpoints active within the localized dataplane.

| Fields            |                                                                                                                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `endpoints[]`     | [`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.Endpoint) The list of endpoints. |
| `next_page_token` | `string` A token, which can be sent as `page_token` to retrieve the next page. If this field is omitted, there are no subsequent pages.                                                    |

## ListAiApplicationMcpServersRequest

Request message for listing MCP servers active within the localized dataplane.

| Fields       |                                                                                                                                                                                                                                                                               |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The parent resource name, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}` .                                                                                                                                        |
| `page_size`  | `int32` Optional. The maximum number of MCP servers to return. The service may return fewer than this value. If unspecified or set to `0` , at most 50 MCP servers are returned. The maximum value is 100; values above 100 are coerced to 100.                               |
| `page_token` | `string` Optional. A page token, received from a previous `ListAiApplicationMcpServers` call. Provide this to retrieve the subsequent page. When paginating, all other parameters provided to `ListAiApplicationMcpServers` must match the call that provided the page token. |

## ListAiApplicationMcpServersResponse

Response message for listing MCP servers active within the localized dataplane.

| Fields            |                                                                                                                                                                                                |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcp_servers[]`   | [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc/google.cloud.agentregistry.v1#google.cloud.agentregistry.v1.McpServer) The list of MCP servers. |
| `next_page_token` | `string` A token, which can be sent as `page_token` to retrieve the next page. If this field is omitted, there are no subsequent pages.                                                        |
