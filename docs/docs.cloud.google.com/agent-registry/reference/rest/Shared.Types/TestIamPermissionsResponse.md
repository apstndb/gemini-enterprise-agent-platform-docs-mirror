---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/Shared.Types/TestIamPermissionsResponse
uri: https://docs.cloud.google.com/agent-registry/reference/rest/Shared.Types/TestIamPermissionsResponse
title: TestIamPermissionsResponse
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/Shared.Types/TestIamPermissionsResponse#SCHEMA_REPRESENTATION)

Response message for `aiApplications.testIamPermissions` method.

**JSON representation**

```
{
  "permissions": [
    string
  ]
}
```

| Fields          |                                                                                       |
|-----------------|---------------------------------------------------------------------------------------|
| `permissions[]` | `string` A subset of `TestPermissionsRequest.permissions` that the caller is allowed. |
