---
name: documents/docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha
uri: https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha
title: Package google.cloud.apphub.v1alpha
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Index

- [`ApplicationProperties`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ApplicationProperties) (message)
- [`Attributes`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Attributes) (message)
- [`Channel`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Channel) (message)
- [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ContactInfo) (message)
- [`Criticality`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Criticality) (message)
- [`Criticality.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Criticality.Type) (enum)
- [`Environment`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Environment) (message)
- [`Environment.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Environment.Type) (enum)
- [`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ExtendedMetadata) (message)

## ApplicationProperties

Additional system properties of an Application.

| Fields              |                                                                                                                                                                                                                                                                                                                                                                                                                             |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `extended_metadata` | `map<string, `[`ExtendedMetadata`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ExtendedMetadata)` >` Output only. Additional metadata specific to the App Hub application. The key is a string that identifies the type of metadata and the value is the metadata contents specific to that type. Key format: `apphub.googleapis.com/{metadataType}` |

## Attributes

Consumer provided attributes.

| Fields               |                                                                                                                                                                                                                                |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `criticality`        | [`Criticality`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Criticality) Optional. User-defined criticality information.                                |
| `environment`        | [`Environment`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Environment) Optional. User-defined environment information.                                |
| `developer_owners[]` | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ContactInfo) Optional. Developer team that owns development and coding.                     |
| `operator_owners[]`  | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ContactInfo) Optional. Operator team that ensures runtime and operations.                   |
| `business_owners[]`  | [`ContactInfo`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ContactInfo) Optional. Business team that ensures user needs are met and value is delivered |

## Channel

Separate message to accommodate custom formats across IRC and Slack.

| Fields |                                        |
|--------|----------------------------------------|
| `uri`  | `string` Required. URI of the channel. |

## ContactInfo

Contact information of stakeholders.

| Fields         |                                                                                                                                                                                          |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `display_name` | `string` Optional. Contact's name. Can have a maximum length of 63 characters.                                                                                                           |
| `email`        | `string` Required. Email address of the contacts.                                                                                                                                        |
| `channel`      | [`Channel`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Channel) Optional. Communication channel of the contacts. |

## Criticality

Criticality of the Application, Service, or Workload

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
<td><code>mission_critical </code><strong><code>(deprecated)</code></strong></td>
<td><p><code>bool</code></p>
<blockquote>
<p>This item is deprecated!</p>
</blockquote>
<p>Optional. Indicates mission-critical Application, Service, or Workload. Deprecated: Please refer to type instead.</p></td>
</tr>
<tr class="odd">
<td><code>type</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Criticality.Type"><code>Type</code></a></p>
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
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Environment.Type"><code>Type</code></a></p>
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

## ExtendedMetadata

Additional metadata for a Service or Workload.

| Fields            |                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------|
| `metadata_struct` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. The metadata contents. |
