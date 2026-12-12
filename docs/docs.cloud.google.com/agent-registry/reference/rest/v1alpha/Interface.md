---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface
title: Interface
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface#SCHEMA_REPRESENTATION)
- [ProtocolBinding](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface#ProtocolBinding)

Represents the connection details for an Agent or MCP Server.

**JSON representation**

```
{
  "url": string,
  "protocolBinding": enum (ProtocolBinding)
}
```

| Fields            |                                                                                                                                                                                  |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `url`             | `string` Required. The destination URL.                                                                                                                                          |
| `protocolBinding` | `enum ( `[`ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/Interface#ProtocolBinding)` )` Required. The protocol binding of the interface. |

## ProtocolBinding

The protocol binding of the interface.

| Enums                          |                                 |
|--------------------------------|---------------------------------|
| `PROTOCOL_BINDING_UNSPECIFIED` | Unspecified transport protocol. |
| `JSONRPC`                      | JSON-RPC specification.         |
| `GRPC`                         | gRPC specification.             |
| `HTTP_JSON`                    | HTTP+JSON specification.        |
