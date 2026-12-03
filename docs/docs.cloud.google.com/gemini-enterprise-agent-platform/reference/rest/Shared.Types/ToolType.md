---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/ToolType
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/ToolType
title: ToolType
description: Gemini Enterprise Agent Platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The type of tool in the function call.

| Enums                   |                                                                          |
|-------------------------|--------------------------------------------------------------------------|
| `TOOL_TYPE_UNSPECIFIED` | Unspecified tool type.                                                   |
| `GOOGLE_SEARCH_WEB`     | Google search tool, maps to Tool.google_search.search_types.web_search.  |
| `GOOGLE_SEARCH_IMAGE`   | Image search tool, maps to Tool.google_search.search_types.image_search. |
| `URL_CONTEXT`           | URL context tool, maps to Tool.url_context.                              |
| `GOOGLE_MAPS`           | Google maps tool, maps to Tool.google_maps.                              |
| `MEDIA_PROCESSING`      | Media Processing tool types (e.g. video, audio, etc.).                   |
