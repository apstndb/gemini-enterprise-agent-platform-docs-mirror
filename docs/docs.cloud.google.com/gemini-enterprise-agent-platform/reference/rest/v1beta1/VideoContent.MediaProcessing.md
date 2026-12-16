---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing
title: VideoContent.MediaProcessing
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

Fields

`type` `Union type`

The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`static` `object ( `[`VideoContent.StaticMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing#VideoContent.StaticMediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{

  // type
  "static": {
    object (VideoContent.StaticMediaProcessing)
  }
  // Union type
}
```

## VideoContent.StaticMediaProcessing

Fields

`startOffset` `string ( `[`Duration`](https://protobuf.dev/reference/protobuf/google.protobuf/#duration)` format)`

Optional. Segment start time. Specified as a decimal number of seconds followed by an 's' suffix, e.g., "10.5s". Must be non-negative.

A duration in seconds with up to nine fractional digits, ending with ' `s` '. Example: `"3.5s"` .

`endOffset` `string ( `[`Duration`](https://protobuf.dev/reference/protobuf/google.protobuf/#duration)` format)`

Optional. Segment end time. Specified as a decimal number of seconds followed by an 's' suffix, e.g., "30s". Must be non-negative and greater than `startOffset` if `startOffset` is set.

A duration in seconds with up to nine fractional digits, ending with ' `s` '. Example: `"3.5s"` .

`fps` `number`

Optional. Video frame-rate sampling density.

`contentLayers[]` `enum ( `[`VideoContent.StaticMediaProcessing.ContentLayer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing#VideoContent.StaticMediaProcessing.ContentLayer)` )`

Optional. Content layers to extract from the video.

**JSON representation**

```
{
  "startOffset": string,
  "endOffset": string,
  "fps": number,
  "contentLayers": [
    enum (VideoContent.StaticMediaProcessing.ContentLayer)
  ]
}
```

## VideoContent.StaticMediaProcessing.ContentLayer

| Enums                       |                                   |
|-----------------------------|-----------------------------------|
| `CONTENT_LAYER_UNSPECIFIED` | Default behavior, FRAMES + AUDIO. |
| `FRAMES`                    | Frames of the video.              |
| `AUDIO`                     | Audio of the video.               |
| `TRANSCRIPT`                | Transcript of the audio track.    |
