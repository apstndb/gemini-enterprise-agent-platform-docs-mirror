---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_ai_applications
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_ai_applications
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `list_ai_applications`

Return a paginated list of AI Applications within a specified Google Cloud project and location.

The following code sample shows how to use `curl` to call the `list_ai_applications` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "list_ai_applications",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Message for requesting a list of AiApplications.

### ListAiApplicationsRequest

**JSON representation**

```
{
  "parent": string,
  "pageSize": integer,
  "pageToken": string,
  "filter": string,
  "orderBy": string
}
```

| Fields      |                                                                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`    | `string` Required. Parent project and location to query. Format: `projects/{project}/locations/{location}`                                      |
| `pageSize`  | `integer` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `pageToken` | `string` Optional. A token identifying a page of results the server should return.                                                              |
| `filter`    | `string` Optional. Filtering results.                                                                                                           |
| `orderBy`   | `string` Optional. Hint for how to order the results.                                                                                           |

## Output Schema

Message for response to listing AiApplications.

### ListAiApplicationsResponse

**JSON representation**

```
{
  "aiApplications": [
    {
      object (AiApplication)
    }
  ],
  "nextPageToken": string,
  "unreachable": [
    string
  ]
}
```

| Fields             |                                                                                                                                                                                    |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `aiApplications[]` | `object ( `[`AiApplication`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.AiApplication)` )` The list of AiApplications. |
| `nextPageToken`    | `string` A token identifying a page of results the server should return.                                                                                                           |
| `unreachable[]`    | `string` Unordered list. Locations that could not be reached.                                                                                                                      |

### AiApplication

**JSON representation**

```
{
  "name": string,
  "displayName": string,
  "description": string,
  "uid": string,
  "createTime": string,
  "updateTime": string,
  "state": enum (State),
  "attributes": {
    object (Attributes)
  },
  "applicationProperties": {
    object (ApplicationProperties)
  }
}
```

| Fields                  |                                                                                                                                                                                                                                                                                                                                                                                                      |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                  | `string` Identifier. Resource name of the AI Application. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}`                                                                                                                                                                                                                                                          |
| `displayName`           | `string` Optional. User-defined name for the AI Application.                                                                                                                                                                                                                                                                                                                                         |
| `description`           | `string` Optional. User-defined description of the AI Application.                                                                                                                                                                                                                                                                                                                                   |
| `uid`                   | `string` Output only. Universally unique identifier (UUID4) for the AI Application.                                                                                                                                                                                                                                                                                                                  |
| `createTime`            | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Creation time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .    |
| `updateTime`            | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Last update time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `state`                 | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.State)` )` Output only. The current state of the AI Application.                                                                                                                                                                                                           |
| `attributes`            | `object ( `[`Attributes`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.Attributes)` )` Optional. Consumer provided attributes.                                                                                                                                                                                                             |
| `applicationProperties` | `object ( `[`ApplicationProperties`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ApplicationProperties)` )` Output only. Properties of an underlying cloud resource that can comprise an AI Application.                                                                                                                                  |

### Timestamp

**JSON representation**

```
{
  "seconds": string,
  "nanos": integer
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `seconds` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be between -62135596800 and 253402300799 inclusive (which corresponds to 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z).                            |
| `nanos`   | `integer` Non-negative fractions of a second at nanosecond resolution. This field is the nanosecond portion of the duration, not an alternative to seconds. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be between 0 and 999,999,999 inclusive. |

### Attributes

**JSON representation**

```
{
  "criticality": {
    object (Criticality)
  },
  "environment": {
    object (Environment)
  },
  "developerOwners": [
    {
      object (ContactInfo)
    }
  ],
  "operatorOwners": [
    {
      object (ContactInfo)
    }
  ],
  "businessOwners": [
    {
      object (ContactInfo)
    }
  ]
}
```

| Fields              |                                                                                                                                                                                                                                   |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `criticality`       | `object ( `[`Criticality`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.Criticality)` )` Optional. User-defined criticality information.                                |
| `environment`       | `object ( `[`Environment`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.Environment)` )` Optional. User-defined environment information.                                |
| `developerOwners[]` | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ContactInfo)` )` Optional. Developer team that owns development and coding.                     |
| `operatorOwners[]`  | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ContactInfo)` )` Optional. Operator team that ensures runtime and operations.                   |
| `businessOwners[]`  | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ContactInfo)` )` Optional. Business team that ensures user needs are met and value is delivered |

### Criticality

**JSON representation**

```
{
  "type": enum (Type)
}
```

| Fields |                                                                                                                                                                |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.Type)` )` Required. Criticality Type. |

### Environment

**JSON representation**

```
{
  "type": enum (Type)
}
```

| Fields |                                                                                                                                                                  |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.Type_1)` )` Required. Environment Type. |

### ContactInfo

**JSON representation**

```
{
  "displayName": string,
  "email": string
}
```

| Fields        |                                                                                |
|---------------|--------------------------------------------------------------------------------|
| `displayName` | `string` Optional. Contact's name. Can have a maximum length of 63 characters. |
| `email`       | `string` Required. Email address of the contacts.                              |

### ApplicationProperties

**JSON representation**

```
{
  "extendedMetadata": {
    string: {
      object (ExtendedMetadata)
    },
    ...
  }
}
```

| Fields             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `extendedMetadata` | `map (key: string, value: object ( `[`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ExtendedMetadata)` ))` Output only. Additional metadata specific to the App Hub application. The key is a string that identifies the type of metadata and the value is the metadata contents specific to that type. Key format: `apphub.googleapis.com/{metadataType}` An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### ExtendedMetadataEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (ExtendedMetadata)
  }
}
```

| Fields  |                                                                                                                                                              |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                                                     |
| `value` | `object ( `[`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/get_ai_application#Output.Schema.ExtendedMetadata)` )` |

### ExtendedMetadata

**JSON representation**

```
{
  "metadataStruct": {
    object
  }
}
```

| Fields           |                                                                                                                                      |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `metadataStruct` | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Output only. The metadata contents. |

### Struct

**JSON representation**

```
{
  "fields": {
    string: value,
    ...
  }
}
```

| Fields   |                                                                                                                                                                                                                                                                                          |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fields` | `map (key: string, value: value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format))` Unordered map of dynamically typed values. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": value
}
```

| Fields  |                                                                                               |
|---------|-----------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                      |
| `value` | `value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format)` |

### Value

**JSON representation**

```
{

  // Union field kind can be only one of the following:
  "nullValue": null,
  "numberValue": number,
  "stringValue": string,
  "boolValue": boolean,
  "structValue": {
    object
  },
  "listValue": array
  // End of list of possible types for union field kind.
}
```

| Fields                                                                           |                                                                                                                                                                                                                                                |
|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Union field `kind` . The kind of value. `kind` can be only one of the following: |                                                                                                                                                                                                                                                |
| `nullValue`                                                                      | `null` Represents a JSON `null` .                                                                                                                                                                                                              |
| `numberValue`                                                                    | `number` Represents a JSON number. Must not be `NaN` , `Infinity` or `-Infinity` , since those are not supported in JSON. This also cannot represent large Int64 values, since JSON format generally does not support them in its number type. |
| `stringValue`                                                                    | `string` Represents a JSON string.                                                                                                                                                                                                             |
| `boolValue`                                                                      | `boolean` Represents a JSON boolean ( `true` or `false` literal in JSON).                                                                                                                                                                      |
| `structValue`                                                                    | `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)` Represents a JSON object.                                                                                                                     |
| `listValue`                                                                      | `array ( `[`ListValue`](https://protobuf.dev/reference/protobuf/google.protobuf/#list-value)` format)` Represents a JSON array.                                                                                                                |
|                                                                                  |                                                                                                                                                                                                                                                |

### ListValue

**JSON representation**

```
{
  "values": [
    value
  ]
}
```

| Fields     |                                                                                                                                           |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `values[]` | `value ( `[`Value`](https://protobuf.dev/reference/protobuf/google.protobuf/#value)` format)` Repeated field of dynamically typed values. |

### State

The lifecycle states of an AI Application.

| Enums               |                                                  |
|---------------------|--------------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.             |
| `CREATING`          | The resource is being provisioned or created.    |
| `ACTIVE`            | The resource is active and ready for use.        |
| `DELETING`          | The resource is in the process of being deleted. |

### Type

Criticality Type.

| Enums              |                                                    |
|--------------------|----------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                  |
| `MISSION_CRITICAL` | Mission critical service, application or workload. |
| `HIGH`             | High impact.                                       |
| `MEDIUM`           | Medium impact.                                     |
| `LOW`              | Low impact.                                        |

### Type

Environment Type.

| Enums              |                          |
|--------------------|--------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.        |
| `PRODUCTION`       | Production environment.  |
| `STAGING`          | Staging environment.     |
| `TEST`             | Test environment.        |
| `DEVELOPMENT`      | Development environment. |

### NullValue

Represents a JSON `null` .

`NullValue` is a sentinel, using an enum with only one value to represent the null value for the `Value` type union.

A field of type `NullValue` with any value other than `0` is considered invalid. Most ProtoJSON serializers will emit a `Value` with a `null_value` set as a JSON `null` regardless of the integer value, and so will round trip to a `0` value.

| Enums        |             |
|--------------|-------------|
| `NULL_VALUE` | Null value. |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ✅ \| Read Only Hint: ✅ \| Open World Hint: ❌
