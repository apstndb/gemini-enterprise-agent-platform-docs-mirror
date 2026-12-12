---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/FunctionResponsePart.MediaProcessing
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/FunctionResponsePart.MediaProcessing
title: FunctionResponsePart.MediaProcessing
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The strategy used by the model to process input media for understanding.

| Enums                          |                                                                                                                     |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `MEDIA_PROCESSING_UNSPECIFIED` | Default value. The model uses its specific default processing strategy.                                             |
| `STATIC`                       | Fixed-rate frame extraction. The model extracts frames at a fixed rate and places all of them into the context.     |
| `AGENTIC`                      | Model-driven dynamic navigation. The model dynamically navigates the media. This is recommended for most use cases. |
