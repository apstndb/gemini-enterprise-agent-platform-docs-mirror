---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get
title: 'Method: projects.locations.aiApplications.mcpServers.get'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get#try-it)

Gets an MCP server active within the localized dataplane of the AI Application.

### HTTP request

`GET https://agentregistryendpoint.googleapis.com/v1/{name=projects/*/locations/*/aiApplications/*/mcpServers/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                                                           |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. The resource name of the MCP server, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}/mcpServers/{mcp_server}` . |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers#McpServer) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
