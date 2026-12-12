---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications
title: 'REST Resource: projects.locations.aiApplications'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: AiApplication](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#AiApplication)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#AiApplication.SCHEMA_REPRESENTATION)
- [State](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#State)
- [Attributes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Attributes)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Attributes.SCHEMA_REPRESENTATION)
- [Criticality](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Criticality)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Criticality.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Type)
- [Environment](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Environment)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Environment.SCHEMA_REPRESENTATION)
- [Type](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Type_1)
- [ContactInfo](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ContactInfo)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ContactInfo.SCHEMA_REPRESENTATION)
- [Channel](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Channel)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Channel.SCHEMA_REPRESENTATION)
- [ApplicationProperties](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ApplicationProperties)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ApplicationProperties.SCHEMA_REPRESENTATION)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#METHODS_SUMMARY)

## Resource: AiApplication

Represents an AI Application.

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
| `name`                  | `string` Identifier. Resource name of the AI Application. Format: `projects/{project}/locations/{location}/aiApplications/{aiApplication}`                                                                                                                                                                                                                                                           |
| `displayName`           | `string` Optional. User-defined name for the AI Application.                                                                                                                                                                                                                                                                                                                                         |
| `description`           | `string` Optional. User-defined description of the AI Application.                                                                                                                                                                                                                                                                                                                                   |
| `uid`                   | `string` Output only. Universally unique identifier (UUID4) for the AI Application.                                                                                                                                                                                                                                                                                                                  |
| `createTime`            | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Creation time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .    |
| `updateTime`            | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Last update time. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| `state`                 | `enum ( `[`State`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#State)` )` Output only. The current state of the AI Application.                                                                                                                                                                                                            |
| `attributes`            | `object ( `[`Attributes`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Attributes)` )` Optional. Consumer provided attributes.                                                                                                                                                                                                              |
| `applicationProperties` | `object ( `[`ApplicationProperties`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ApplicationProperties)` )` Output only. Properties of an underlying cloud resource that can comprise an AI Application.                                                                                                                                   |

## State

The lifecycle states of an AI Application.

| Enums               |                                                  |
|---------------------|--------------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.             |
| `CREATING`          | The resource is being provisioned or created.    |
| `ACTIVE`            | The resource is active and ready for use.        |
| `DELETING`          | The resource is in the process of being deleted. |

## Attributes

Consumer provided attributes.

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

| Fields              |                                                                                                                                                                                                                                  |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `criticality`       | `object ( `[`Criticality`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Criticality)` )` Optional. User-defined criticality information.                                |
| `environment`       | `object ( `[`Environment`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Environment)` )` Optional. User-defined environment information.                                |
| `developerOwners[]` | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ContactInfo)` )` Optional. Developer team that owns development and coding.                     |
| `operatorOwners[]`  | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ContactInfo)` )` Optional. Operator team that ensures runtime and operations.                   |
| `businessOwners[]`  | `object ( `[`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#ContactInfo)` )` Optional. Business team that ensures user needs are met and value is delivered |

## Criticality

Criticality of the Application, Service, or Workload

**JSON representation**

```
{
  "level": string,
  "missionCritical": boolean,
  "type": enum (Type)
}
```

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>level </code><strong><code>(deprecated)</code></strong></td>
<td><p><code>string</code></p>
<blockquote>
<p>This item is deprecated!</p>
</blockquote>
<p>Optional. Criticality level. Can contain only lowercase letters, numeric characters, underscores, and dashes. Can have a maximum length of 63 characters. Deprecated: Please refer to type instead.</p></td>
</tr>
<tr class="even">
<td><code>missionCritical </code><strong><code>(deprecated)</code></strong></td>
<td><p><code>boolean</code></p>
<blockquote>
<p>This item is deprecated!</p>
</blockquote>
<p>Optional. Indicates mission-critical Application, Service, or Workload. Deprecated: Please refer to type instead.</p></td>
</tr>
<tr class="odd">
<td><code>type</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Type"><code>Type</code></a><code> )</code></p>
<p>Required. Criticality Type.</p></td>
</tr>
</tbody>
</table>

## Type

Criticality Type.

| Enums              |                                                    |
|--------------------|----------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                  |
| `MISSION_CRITICAL` | Mission critical service, application or workload. |
| `HIGH`             | High impact.                                       |
| `MEDIUM`           | Medium impact.                                     |
| `LOW`              | Low impact.                                        |

## Environment

Environment of the Application, Service, or Workload

**JSON representation**

```
{
  "environment": string,
  "type": enum (Type)
}
```

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>environment </code><strong><code>(deprecated)</code></strong></td>
<td><p><code>string</code></p>
<blockquote>
<p>This item is deprecated!</p>
</blockquote>
<p>Optional. Environment name. Can contain only lowercase letters, numeric characters, underscores, and dashes. Can have a maximum length of 63 characters. Deprecated: Please refer to type instead.</p></td>
</tr>
<tr class="even">
<td><code>type</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Type_1"><code>Type</code></a><code> )</code></p>
<p>Required. Environment Type.</p></td>
</tr>
</tbody>
</table>

## Type

Environment Type.

| Enums              |                          |
|--------------------|--------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.        |
| `PRODUCTION`       | Production environment.  |
| `STAGING`          | Staging environment.     |
| `TEST`             | Test environment.        |
| `DEVELOPMENT`      | Development environment. |

## ContactInfo

Contact information of stakeholders.

**JSON representation**

```
{
  "displayName": string,
  "email": string,
  "channel": {
    object (Channel)
  }
}
```

| Fields        |                                                                                                                                                                                            |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `displayName` | `string` Optional. Contact's name. Can have a maximum length of 63 characters.                                                                                                             |
| `email`       | `string` Required. Email address of the contacts.                                                                                                                                          |
| `channel`     | `object ( `[`Channel`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications#Channel)` )` Optional. Communication channel of the contacts. |

## Channel

Separate message to accommodate custom formats across IRC and Slack.

**JSON representation**

```
{
  "uri": string
}
```

| Fields |                                        |
|--------|----------------------------------------|
| `uri`  | `string` Required. URI of the channel. |

## ApplicationProperties

Additional system properties of an Application.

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

| Fields             |                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `extendedMetadata` | `map (key: string, value: object ( ``ExtendedMetadata`` ))` Output only. Additional metadata specific to the App Hub application. The key is a string that identifies the type of metadata and the value is the metadata contents specific to that type. Key format: `apphub.googleapis.com/{metadataType}` An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

| Methods                                                                                                                                          |                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [`get`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications/get)                               | Gets details of a single AI Application.                         |
| [`getIamPolicy`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications/getIamPolicy)             | Gets the access control policy for a resource.                   |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications/list)                             | Lists AI Applications in a given project and location.           |
| [`setIamPolicy`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications/setIamPolicy)             | Sets the access control policy on the specified resource.        |
| [`testIamPermissions`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications/testIamPermissions) | Returns permissions that a caller has on the specified resource. |
