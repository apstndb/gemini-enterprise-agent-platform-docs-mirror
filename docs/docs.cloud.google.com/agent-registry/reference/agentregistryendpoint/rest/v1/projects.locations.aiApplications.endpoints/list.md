---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list
title: 'Method: projects.locations.aiApplications.endpoints.list'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.response_body)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.ListAiApplicationEndpointsResponse.SCHEMA_REPRESENTATION)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list#try-it)

Lists endpoints active within the localized dataplane of the AI Application.

### HTTP request

`GET https://agentregistryendpoint.googleapis.com/v1/{parent=projects/*/locations/*/aiApplications/*}/endpoints`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                        |
|------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. The parent resource name, in the format `projects/{project}/locations/{location}/aiApplications/{ai_application}` . |

### Query parameters

| Parameters  |                                                                                                                                                                                                                                                     |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pageSize`  | `integer` Optional. The maximum number of endpoints to return. The service may return fewer than this value. If unspecified or set to `0` , at most 50 endpoints are returned. The maximum value is 100; values above 100 are coerced to 100.       |
| `pageToken` | `string` Optional. A page token, received from a previous `endpoints.list` call. Provide this to retrieve the subsequent page. When paginating, all other parameters provided to `endpoints.list` must match the call that provided the page token. |

### Request body

The request body must be empty.

### Response body

Response message for listing endpoints active within the localized dataplane.

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "endpoints": [
    {
      object (Endpoint)
    }
  ],
  "nextPageToken": string
}
```

| Fields          |                                                                                                                                                                                               |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `endpoints[]`   | `object ( `[`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints#Endpoint)` )` The list of endpoints. |
| `nextPageToken` | `string` A token, which can be sent as `pageToken` to retrieve the next page. If this field is omitted, there are no subsequent pages.                                                        |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
