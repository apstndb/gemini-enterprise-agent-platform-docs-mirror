---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints
title: 'REST Resource: projects.locations.aiApplications.endpoints'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [Resource: Endpoint](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints#Endpoint)
  - [JSON representation](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints#Endpoint.SCHEMA_REPRESENTATION)
- [Methods](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints#METHODS_SUMMARY)

## Resource: Endpoint

Represents an Endpoint.

**JSON representation**

```
{
  "name": string,
  "endpointId": string,
  "displayName": string,
  "description": string,
  "interfaces": [
    {
      object (Interface)
    }
  ],
  "createTime": string,
  "updateTime": string,
  "attributes": {
    string: {
      object
    },
    ...
  }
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
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the Endpoint. Format: <code>projects/{project}/locations/{location}/endpoints/{endpoint}</code> .</p></td>
</tr>
<tr class="even">
<td><code>endpointId</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>displayName</code></td>
<td><p><code>string</code></p>
<p>Output only. Display name for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. Description of an Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>interfaces[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/Interface"><code>Interface</code></a><code> )</code></p>
<p>Required. The connection details for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>createTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Create time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>updateTime</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>Output only. Update time.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> format))</code></p>
<p>Output only. Attributes of the Endpoint.</p>
<p>Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."} - the URI of the underlying resource hosting the Endpoint, for example, the GKE Deployment.</li>
</ul>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

| Methods                                                                                                                                         |                                                                               |
|-------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`get`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/get)   | Gets an endpoint active within the localized dataplane of the AI Application. |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list) | Lists endpoints active within the localized dataplane of the AI Application.  |
