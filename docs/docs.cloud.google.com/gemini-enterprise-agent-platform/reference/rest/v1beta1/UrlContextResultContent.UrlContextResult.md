---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/UrlContextResultContent.UrlContextResult
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/UrlContextResultContent.UrlContextResult
title: UrlContextResultContent.UrlContextResult
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The result of the URL context.

Fields

`url` `string`

The URL that was fetched.

`status` `enum ( `[`UrlContextResultContent.UrlContextResult.Status`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/UrlContextResultContent.UrlContextResult#UrlContextResultContent.UrlContextResult.Status)` )`

The status of the URL retrieval.

**JSON representation**

```
{
  "url": string,
  "status": enum (UrlContextResultContent.UrlContextResult.Status)
}
```

## UrlContextResultContent.UrlContextResult.Status

The status of the URL retrieval.

| Enums                |                                                                |
|----------------------|----------------------------------------------------------------|
| `STATUS_UNSPECIFIED` | Unspecified status. This value should not be used.             |
| `SUCCESS`            | url retrieval is successful.                                   |
| `ERROR`              | url retrieval is failed due to error.                          |
| `PAYWALL`            | url retrieval is failed because the content is behind paywall. |
| `UNSAFE`             | url retrieval is failed because the content is unsafe.         |
