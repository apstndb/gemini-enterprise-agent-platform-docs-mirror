---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list
title: 'Method: projects.locations.aiApplications.mcpServers.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.ListAiApplicationMcpServersResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers/list#try-it)

Lists McpServers under an AI Application.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{parent=projects/*/locations/*/aiApplications/*}/mcpServers`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                                                           |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. Parent value (AI Application) for ListAiApplicationMcpServersRequest. Format: `projects/{project}/locations/{location}/aiApplications/{aiApplication}` |

### Query parameters

| Parameters  |                                                                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `pageSize`  | `integer` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `pageToken` | `string` Optional. A token identifying a page of results the server should return.                                                              |

### Request body

The request body must be empty.

### Response body

Message for response to listing McpServers under an AI Application.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "mcpServers": [
    {
      object (McpServer)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                                                  |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcpServers[]`  | `object ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.mcpServers#McpServer)` )` The list of McpServers. |
| `nextPageToken` | `string` A token identifying a page of results the server should return.                                                                                                         |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.mcpServers.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
