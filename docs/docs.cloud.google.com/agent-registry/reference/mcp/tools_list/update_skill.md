---
name: documents/docs.cloud.google.com/agent-registry/reference/mcp/tools_list/update_skill
uri: https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/update_skill
title: 'MCP Tools Reference: agentregistry.googleapis.com'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Tool: `update_skill`

Update the configuration or metadata of an existing skill.

The following code sample shows how to use `curl` to call the `update_skill` MCP tool.

**Curl Request**

```bash
curl --location 'https://agentregistry.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "update_skill",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

Message requesting a metadata update of a Skill.

### UpdateSkillRequest

**JSON representation**

```
{
  "skill": {
    object (Skill)
  },
  "updateMask": string,
  "requestId": string
}
```

| Fields       |                                                                                                                                                                                                                                                                                 |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skill`      | `object ( `[`Skill`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Skill)` )` Required. Mutable Skill container config fields to write.                                                                                       |
| `updateMask` | `string ( `[`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask)` format)` Optional. Standard update target mask mapping relative fields. This is a comma-separated list of fully qualified names of fields. Example: `"user.displayName,photo"` . |
| `requestId`  | `string` Optional. Signed UUID request idempotency token.                                                                                                                                                                                                                       |

### Skill

**JSON representation**

```
{
  "name": string,
  "uid": string,
  "displayName": string,
  "description": string,
  "type": enum (Type),
  "state": enum (State),
  "targetState": enum (TargetState),
  "defaultRevision": string,
  "frontmatter": {
    object (Frontmatter)
  },
  "skillId": string,
  "createTime": string,
  "updateTime": string,
  "publisher": string,
  "initialRevision": {
    object (SkillRevision)
  },
  "scanningConfig": {
    object (ScanningConfig)
  }
}
```

| Fields            |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`            | `string` Identifier. Resource name of the Skill. Format: `projects/{project}/locations/{location}/skills/{skill}` The `{skill}` segment acts as the resource ID. If the skill is associated with a Publisher, this segment typically uses a hyphenated namespace prefix corresponding to the publisher (e.g., `google-workspace-create-docs` ).                                                                                  |
| `uid`             | `string` Output only. Universally unique identifier (UUID4) for the logical container.                                                                                                                                                                                                                                                                                                                                           |
| `displayName`     | `string` Optional. Human-readable display name of the skill. Maximum length is 128 characters.                                                                                                                                                                                                                                                                                                                                   |
| `description`     | `string` Optional. Brief summary describing the capabilities of the skill. Maximum length is 2048 characters.                                                                                                                                                                                                                                                                                                                    |
| `type`            | `enum ( `[`Type`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Type)` )` Required. Structural deployment type (SIMPLE leaf vs COMPOSITE bundle).                                                                                                                                                                                                                              |
| `state`           | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.State)` )` Output only. The system-managed state of the skill.                                                                                                                                                                                                                                                |
| `targetState`     | `enum ( `[`TargetState`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.TargetState)` )` Required. User-managed target state of the skill.                                                                                                                                                                                                                                      |
| `defaultRevision` | `string` Optional. The full resource name of the revision currently served by default (floating track). Format: `projects/{project}/locations/{location}/skills/{skill}/revisions/{revision}`                                                                                                                                                                                                                                    |
| `frontmatter`     | `object ( `[`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Frontmatter)` )` Output only. Lightweight frontmatter metadata attributes copied from the default revision.                                                                                                                                                                                           |
| `skillId`         | `string` Output only. A stable, globally unique logical identifier for the skill. It is securely constructed by the backend by combining the associated `publisher` 's verified namespace and the skill's resource ID to enforce strict ownership. For example, the prefix `google-` is reserved exclusively for first-party Google publishers to prevent namespace squatting. Example: `urn:skill:google-workspace:create-docs` |
| `createTime`      | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Create time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                  |
| `updateTime`      | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Update time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                  |
| `publisher`       | `string` Optional. The publisher resource associated with this skill. Format: `projects/{project}/locations/{location}/publishers/{publisher}` The publisher dictates the allowed namespace prefixes for the skill's name and logical `skill_id` (e.g., Publisher `google` authorizes the `google-*` prefix).                                                                                                                    |
| `initialRevision` | `object ( `[`SkillRevision`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.SkillRevision)` )` Optional. Input only. Optional nested initial revision payload to support standard one-shot creation. The server processes this field on input during creation but must never return it in responses.                                                                            |
| `scanningConfig`  | `object ( `[`ScanningConfig`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanningConfig)` )` Optional. Optional. Scanning configuration for the skill.                                                                                                                                                                                                                      |

### Frontmatter

**JSON representation**

```
{
  "name": string,
  "description": string,
  "license": string,
  "compatibility": string,
  "metadata": {
    string: string,
    ...
  }
}
```

| Fields          |                                                                                                                                                                                                                                                   |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`          | `string` Required. The name of the skill.                                                                                                                                                                                                         |
| `description`   | `string` Required. Functional description.                                                                                                                                                                                                        |
| `license`       | `string` Optional. License.                                                                                                                                                                                                                       |
| `compatibility` | `string` Optional. Environmental dependencies or companion services.                                                                                                                                                                              |
| `metadata`      | `map (key: string, value: string)` Optional. Extensible flattened map mapping custom tags, authors, and version parameters. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### MetadataEntry

**JSON representation**

```
{
  "key": string,
  "value": string
}
```

| Fields  |          |
|---------|----------|
| `key`   | `string` |
| `value` | `string` |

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

### SkillRevision

**JSON representation**

```
{
  "name": string,
  "state": enum (State),
  "sha256Hash": string,
  "frontmatter": {
    object (Frontmatter)
  },
  "createTime": string,
  "sizeBytes": string,
  "uid": string,
  "scanResult": {
    object (ScanResult)
  },

  // Union field source can be only one of the following:
  "gcsSource": {
    object (GcsSource)
  },
  "archiveUploadSource": {
    object (ArchiveUploadSource)
  }
  // End of list of possible types for union field source.
}
```

| Fields                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | `string` Identifier. Resource name of the SkillRevision. Format: `projects/{project}/locations/{location}/skills/{skill}/revisions/{revision}`                                                                                                                                                                                                                                                                  |
| `state`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.State_1)` )` Output only. The system-managed lifecycle state of this revision.                                                                                                                                                                                                               |
| `sha256Hash`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `string` Output only. Cryptographic SHA-256 integrity and deduplication digest of the payload zip.                                                                                                                                                                                                                                                                                                              |
| `frontmatter`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | `object ( `[`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Frontmatter)` )` Output only. Extracted YAML frontmatter configuration snapshot.                                                                                                                                                                                                     |
| `createTime`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Revision creation timestamp. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `sizeBytes`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Output only. Size of the compiled zip payload in bytes (assists client download progress).                                                                                                                                                                                                                               |
| `uid`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | `string` Output only. Universally unique identifier (UUID4) for the skill revision.                                                                                                                                                                                                                                                                                                                             |
| `scanResult`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | `object ( `[`ScanResult`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanResult)` )` Output only. Scan result of the skill revision.                                                                                                                                                                                                                       |
| Union field `source` . Output only. The storage location pointer. In standard listing, the raw zip bytes are completely excluded. They are streamed separately via a dedicated GetSkillRevision request with `?alt=media` . The physical source pointing to the executable payload. Exactly one source must be provided during creation; otherwise, the server will return an `INVALID_ARGUMENT` error. Size constraints: - Maximum compressed ZIP size: 500 KB - Maximum total uncompressed size: 10 MB - Maximum individual uncompressed file size: 1 MB `source` can be only one of the following: |                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `gcsSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | `object ( `[`GcsSource`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.GcsSource)` )` Optional. Immutable. Cloud Storage object generation URI.                                                                                                                                                                                                               |
| `archiveUploadSource`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | `object ( `[`ArchiveUploadSource`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ArchiveUploadSource)` )` Optional. Immutable. Direct write-only raw archive upload source.                                                                                                                                                                                   |
|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                 |

### GcsSource

**JSON representation**

```
{
  "uri": string,
  "generation": string
}
```

| Fields       |                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `uri`        | `string` Required. Cloud Storage object URI. Format: `gs://{bucket_name}/{object_name}`                                                                                               |
| `generation` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Optional. Cloud Storage object generation ID. If not specified, the latest generation is used. |

### ArchiveUploadSource

**JSON representation**

```
{
  "archiveContent": string
}
```

| Fields           |                                                                                                                                                                                                                  |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `archiveContent` | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Required. Input only. Write-only raw ZIP/TAR archive payload bytes containing the skill package. A base64-encoded string. |

### ScanResult

**JSON representation**

```
{
  "scanState": enum (ScanState),
  "scanTime": string,
  "errorMessage": string,
  "findings": [
    string
  ]
}
```

| Fields         |                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `scanState`    | `enum ( `[`ScanState`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.ScanState)` )` Output only. The state of the vulnerability check.                                                                                                                                                                                                                                 |
| `scanTime`     | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time when the scan was completed. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `errorMessage` | `string` Output only. The error message if the scan failed.                                                                                                                                                                                                                                                                                                                                                              |
| `findings[]`   | `string` Output only. The finding resource names for the skill revision.                                                                                                                                                                                                                                                                                                                                                 |

### ScanningConfig

**JSON representation**

```
{
  "policy": enum (Policy)
}
```

| Fields   |                                                                                                                                                                         |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `policy` | `enum ( `[`Policy`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/list_skills#Output.Schema.Policy)` )` Optional. The security scanning policy. |

### FieldMask

**JSON representation**

```
{
  "paths": [
    string
  ]
}
```

| Fields    |                                       |
|-----------|---------------------------------------|
| `paths[]` | `string` The set of field mask paths. |

### Type

The structural type of the Skill.

| Enums              |                                                                         |
|--------------------|-------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Default value. This value is unused.                                    |
| `SIMPLE`           | A standard, leaf executable skill containing natural language and code. |

### State

System-managed state.

| Enums                  |                                                                    |
|------------------------|--------------------------------------------------------------------|
| `STATE_UNSPECIFIED`    | Default value. This value is unused.                               |
| `STATE_CREATING`       | The skill is being created. It is not served.                      |
| `STATE_DRAFT`          | The skill is in draft, or lacks a valid payload. It is not served. |
| `STATE_ACTIVE`         | The skill is active and is served.                                 |
| `STATE_DISABLED`       | The skill is disabled and is not served.                           |
| `STATE_DEPRECATED`     | The skill is deprecated. It is served, but emits warnings.         |
| `STATE_DECOMMISSIONED` | The skill is decommissioned and is not served.                     |
| `STATE_DELETING`       | The skill is being deleted. It is not served.                      |

### TargetState

User-configurable target state.

| Enums                         |                                                                      |
|-------------------------------|----------------------------------------------------------------------|
| `TARGET_STATE_UNSPECIFIED`    | Default value. This value is unused.                                 |
| `TARGET_STATE_DRAFT`          | The skill is in draft and cannot be served.                          |
| `TARGET_STATE_ACTIVE`         | The skill is active and can be served.                               |
| `TARGET_STATE_DISABLED`       | The skill is disabled and cannot be served.                          |
| `TARGET_STATE_DEPRECATED`     | The skill is deprecated. It can still be served, but emits warnings. |
| `TARGET_STATE_DECOMMISSIONED` | The skill is decommissioned and cannot be served.                    |

### State

System-managed computed state.

| Enums               |                                           |
|---------------------|-------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.      |
| `CREATING`          | The revision is being created.            |
| `ACTIVE`            | The revision is active.                   |
| `FAILED`            | The revision failed to compile or ingest. |
| `DELETING`          | The revision is being deleted.            |

### ScanState

Represents the lifecycle state of the vulnerability scan.

| Enums                    |                                                                     |
|--------------------------|---------------------------------------------------------------------|
| `SCAN_STATE_UNSPECIFIED` | Should not be used.                                                 |
| `FAILED`                 | The underlying scanning system failed to execute the scan.          |
| `UNSUPPORTED_FORMAT`     | The uploaded artifact format is unsupported by the scanning system. |
| `SUCCEEDED`              | The scan has completed successfully.                                |
| `DISABLED`               | The scan was disabled.                                              |
| `RUNNING`                | The scan is running.                                                |

### Policy

Defines the policy for security scanning.

This enum is not frozen; new values may be added in the future.

| Enums                 |                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------|
| `POLICY_UNSPECIFIED`  | Default value. Inherits system default (ENABLED_BLOCKING).                          |
| `DISABLED`            | Bypasses scanning.                                                                  |
| `ENABLED_BLOCKING`    | Scans the skill package and blocks download if security or safety issues are found. |
| `ENABLED_NONBLOCKING` | Scans the skill package in audit mode without blocking downloads.                   |

## Output Schema

This resource represents a long-running operation that is the result of a network API call.

### Operation

**JSON representation**

```
{
  "name": string,
  "metadata": {
    "@type": string,
    field1: ...,
    ...
  },
  "done": boolean,

  // Union field result can be only one of the following:
  "error": {
    object (Status)
  },
  "response": {
    "@type": string,
    field1: ...,
    ...
  }
  // End of list of possible types for union field result.
}
```

| Fields                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                                                                                                                                                                                                          | `string` The server-assigned name, which is only unique within the same service that originally returns it. If you use the default HTTP mapping, the `name` should be a resource name ending with `operations/{unique_id}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `metadata`                                                                                                                                                                                                                                                                                                                      | `object` Service-specific metadata associated with the operation. It typically contains progress information and common metadata such as create time. Some services might not provide such metadata. Any method that returns a long-running operation should document the metadata type, if any. An object containing fields of an arbitrary type. An additional field `"@type"` contains a URI identifying the type. Example: `{ "id": 1234, "@type": "types.example.com/standard/id" }` .                                                                                                                                                                                                                     |
| `done`                                                                                                                                                                                                                                                                                                                          | `boolean` If the value is `false` , it means the operation is still in progress. If `true` , the operation is completed, and either `error` or `response` is available.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Union field `result` . The operation result, which can be either an `error` or a valid `response` . If `done` == `false` , neither `error` nor `response` is set. If `done` == `true` , exactly one of `error` or `response` can be set. Some services might not provide the result. `result` can be only one of the following: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `error`                                                                                                                                                                                                                                                                                                                         | `object ( `[`Status`](https://docs.cloud.google.com/agent-registry/reference/mcp/tools_list/create_service#Output.Schema.Status)` )` The error result of the operation in case of failure or cancellation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `response`                                                                                                                                                                                                                                                                                                                      | `object` The normal, successful response of the operation. If the original method returns no data on success, such as `Delete` , the response is `google.protobuf.Empty` . If the original method is standard `Get` / `Create` / `Update` , the response should be the resource. For other methods, the response should have the type `XxxResponse` , where `Xxx` is the original method name. For example, if the original method name is `TakeSnapshot()` , the inferred response type is `TakeSnapshotResponse` . An object containing fields of an arbitrary type. An additional field `"@type"` contains a URI identifying the type. Example: `{ "id": 1234, "@type": "types.example.com/standard/id" }` . |
|                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

### Any

**JSON representation**

```
{
  "typeUrl": string,
  "value": string
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `typeUrl` | `string` Identifies the type of the serialized Protobuf message with a URI reference consisting of a prefix ending in a slash and the fully-qualified type name. Example: type.googleapis.com/google.protobuf.StringValue This string must contain at least one `/` character, and the content after the last `/` must be the fully-qualified name of the type in canonical form, without a leading dot. Do not write a scheme on these URI references so that clients do not attempt to contact them. The prefix is arbitrary and Protobuf implementations are expected to simply strip off everything up to and including the last `/` to identify the type. `type.googleapis.com/` is a common default prefix that some legacy implementations require. This prefix does not indicate the origin of the type, and URIs containing it are not expected to respond to any requests. All type URL strings must be legal URI references with the additional restriction (for the text format) that the content of the reference must consist only of alphanumeric characters, percent-encoded escapes, and characters in the following set (not including the outer backticks): `/-.~_!$&()*+,;=` . Despite our allowing percent encodings, implementations should not unescape them to prevent confusion with existing parsers. For example, `type.googleapis.com%2FFoo` should be rejected. In the original design of `Any` , the possibility of launching a type resolution service at these type URLs was considered but Protobuf never implemented one and considers contacting these URLs to be problematic and a potential security issue. Do not attempt to contact type URLs. |
| `value`   | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Holds a Protobuf serialization of the type described by type_url. A base64-encoded string.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

### Status

**JSON representation**

```
{
  "code": integer,
  "message": string,
  "details": [
    {
      "@type": string,
      field1: ...,
      ...
    }
  ]
}
```

| Fields      |                                                                                                                                                                                                                                                                                                              |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `code`      | `integer` The status code, which should be an enum value of `google.rpc.Code` .                                                                                                                                                                                                                              |
| `message`   | `string` A developer-facing error message, which should be in English. Any user-facing error message should be localized and sent in the `google.rpc.Status.details` field, or localized by the client.                                                                                                      |
| `details[]` | `object` A list of messages that carry the error details. There is a common set of message types for APIs to use. An object containing fields of an arbitrary type. An additional field `"@type"` contains a URI identifying the type. Example: `{ "id": 1234, "@type": "types.example.com/standard/id" }` . |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ✅ \| Idempotent Hint: ❌ \| Read Only Hint: ❌ \| Open World Hint: ❌
