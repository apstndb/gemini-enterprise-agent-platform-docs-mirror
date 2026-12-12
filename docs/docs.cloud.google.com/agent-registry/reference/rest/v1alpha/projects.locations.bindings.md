---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings
title: 'REST Resource: projects.locations.bindings'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: Binding](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Binding)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Binding.SCHEMA_REPRESENTATION)
- [AuthProviderBinding](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#AuthProviderBinding)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#AuthProviderBinding.SCHEMA_REPRESENTATION)
- [Source](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Source)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Source.SCHEMA_REPRESENTATION)
- [Target](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Target)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Target.SCHEMA_REPRESENTATION)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#METHODS_SUMMARY)

## Resource: Binding

Represents a user-defined Binding.

**JSON representation**

```
{
  "name": string,
  "displayName": string,
  "description": string,
  "source": {
    object (Source)
  },
  "target": {
    object (Target)
  },
  "createTime": string,
  "updateTime": string,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "authProviderBinding": {
    object (AuthProviderBinding)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                        | `string` Required. Identifier. The resource name of the Binding. Format: `projects/{project}/locations/{location}/bindings/{binding}` .                                                                                                                                                                                                                                                                                          |
| `displayName`                                                                                                                                 | `string` Optional. User-defined display name for the Binding. Can have a maximum length of `63` characters.                                                                                                                                                                                                                                                                                                                      |
| `description`                                                                                                                                 | `string` Optional. User-defined description of a Binding. Can have a maximum length of `2048` characters.                                                                                                                                                                                                                                                                                                                        |
| `source`                                                                                                                                      | `object ( `[`Source`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Source)` )` Optional. The source Agent of the Binding.                                                                                                                                                                                                                                                     |
| `target`                                                                                                                                      | `object ( `[`Target`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#Target)` )` Required. The target Agent Registry Resource of the Binding.                                                                                                                                                                                                                                   |
| `createTime`                                                                                                                                  | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Timestamp when this binding was created. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .      |
| `updateTime`                                                                                                                                  | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. Timestamp when this binding was last updated. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| The configuration for the Binding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `authProviderBinding`                                                                                                                         | `object ( `[`AuthProviderBinding`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings#AuthProviderBinding)` )` The binding for AuthProvider.                                                                                                                                                                                                                                        |
| End of mutually exclusive fields.                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                  |

## AuthProviderBinding

The AuthProvider of the Binding.

**JSON representation**

```
{
  "authProvider": string,
  "scopes": [
    string
  ],
  "continueUri": string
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
<td><code>authProvider</code></td>
<td><p><code>string</code></p>
<p>Required. The resource name of the target AuthProvider. Format:</p>
<ul>
<li><code>projects/{project}/locations/{location}/authProviders/{authProvider}</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>scopes[]</code></td>
<td><p><code>string</code></p>
<p>Optional. The list of OAuth2 scopes of the AuthProvider.</p></td>
</tr>
<tr class="odd">
<td><code>continueUri</code></td>
<td><p><code>string</code></p>
<p>Optional. The continue URI of the AuthProvider. The URI is used to reauthenticate the user and finalize the managed OAuth flow.</p></td>
</tr>
</tbody>
</table>

## Source

The source of the Binding.

**JSON representation**

```
{

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "identifier": string
  // End of mutually exclusive fields.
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
<td>The type of the source, currently only supports Agents. Potential future fields include 'tag', etc. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td>End of mutually exclusive fields.</td>
<td></td>
</tr>
</tbody>
</table>

## Target

The target of the Binding.

**JSON representation**

```
{

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "identifier": string
  // End of mutually exclusive fields.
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
<td>The type of the target, currently only supports an AgentRegistry Resource. Potential future fields include 'tag', etc. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="odd">
<td>End of mutually exclusive fields.</td>
<td></td>
</tr>
</tbody>
</table>

| Methods                                                                                                                            |                                                        |
|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| [`create`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/create)                 | Creates a new Binding in a given project and location. |
| [`delete`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/delete)                 | Deletes a single Binding.                              |
| [`fetchAvailable`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/fetchAvailable) | Fetches available Bindings.                            |
| [`get`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/get)                       | Gets details of a single Binding.                      |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/list)                     | Lists Bindings in a given project and location.        |
| [`patch`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.bindings/patch)                   | Updates the parameters of a single Binding.            |
