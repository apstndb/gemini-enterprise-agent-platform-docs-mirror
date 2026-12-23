---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create
title: 'Method: decisions.create'
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

**Full name** : projects.locations.decisions.create

Evaluates a batch of structured decision questions against a shared context state.

### Endpoint

post `https: / /{service-endpoint} /v1beta1 /{parent} /decisions:create`  

Where `{service-endpoint}` is one of the [supported service endpoints](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest#rest_endpoints) .

### Path parameters

`parent` `string`

Required. The location to evaluate the decisions in. Format: `projects/{project}/locations/{location}`

Supported only by the Vertex API.

### Request body

The request body contains data with the following structure:

Fields

`model` `string`

Required. The name of the `Model` used for evaluating the decisions.

`input[].text.text` `string`

Required. The text content.

`input[].text.annotations[].startIndex` `integer`

Start of segment of the response that is attributed to this source.

Index indicates the start of the segment, measured in bytes.

`input[].text.annotations[].endIndex` `integer`

End of the attributed segment, exclusive.

`input[].text.annotations[].urlCitation.url` `string`

The URL.

`input[].text.annotations[].urlCitation.title` `string`

The title of the URL.

`input[].image.mimeTypeString` `string`

Flexible MIME type string of the image, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`input[].image.resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media.

`input[].audio.mimeTypeString` `string`

Flexible MIME type string of the audio, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`input[].audio.channels` `integer`

The number of audio channels.

`input[].audio.sampleRate` `integer`

The sample rate of the audio.

`input[].document.mimeTypeString` `string`

Flexible MIME type string of the document, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`input[].document.resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media. Applicable when PAGE_IMAGE is selected in contentLayers.

`input[].video.mimeTypeString` `string`

Flexible MIME type string of the video, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`input[].video.resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media.

`input[].video.name` `string`

A user-defined name for this content block. Can be referenced by the model in the final response.

`questions` `map (key: string, value: object ( `[`CreateDecisionRequest.Question`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionRequest.Question)` ))`

Required. The decision questions to evaluate, keyed by caller-defined unique question identifiers (at least 1 question).

`type` `Union type`

The type of annotation. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].text.annotations[].urlCitation` `object ( `[`UrlCitation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/TextContent.Annotation#UrlCitation)` )`

NOTE: We use these instead of the Citation message for historical reasons. A URL citation annotation.

`input[].text.annotations[].fileCitation` `object ( `[`FileCitation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/TextContent.Annotation#FileCitation)` )`

A file citation annotation.

`input[].text.annotations[].placeCitation` `object ( `[`PlaceCitation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/TextContent.Annotation#PlaceCitation)` )`

A place citation annotation.

`input[].text.annotations[].wordInfo` `object ( `[`WordInfo`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/TextContent.Annotation#WordInfo)` )`

word-level ASR annotation with timing and speaker info.

End of mutually exclusive fields.

`data_or_uri` `Union type`

The image content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].image.data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The image content.

A base64-encoded string.

`input[].image.uri` `string`

The URI of the image.

End of mutually exclusive fields.

`data_or_uri` `Union type`

The audio content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].audio.data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The audio content.

A base64-encoded string.

`input[].audio.uri` `string`

The URI of the audio.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this audio for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].audio.processingType` `enum ( `[`AudioContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent.Processing)` )`

`input[].audio.processingConfig` `object ( `[`AudioContent.AudioMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent.AudioMediaProcessing)` )`

End of mutually exclusive fields.

`data_or_uri` `Union type`

The document content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].document.data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The document content.

A base64-encoded string.

`input[].document.uri` `string`

The URI of the document.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this document for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].document.processingType` `enum ( `[`DocumentContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.Processing)` )`

`input[].document.processingConfig` `object ( `[`DocumentContent.DocumentMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.DocumentMediaProcessing)` )`

End of mutually exclusive fields.

`data_or_uri` `Union type`

The video content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].video.data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The video content.

A base64-encoded string.

`input[].video.uri` `string`

The URI of the video.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this video for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`input[].video.processingType` `enum ( `[`VideoContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.Processing)` )`

`input[].video.processingConfig` `object ( `[`VideoContent.MediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing)` )`

End of mutually exclusive fields.

### Response body

Response message for `decisions.create` .

If successful, the response body contains data with the following structure:

Fields

`answers` `map (key: string, value: object ( `[`CreateDecisionResponse.Answer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.Answer)` ))`

Output only. Decision answers keyed by the question identifiers from `CreateDecisionRequest.questions` .

`usage` `object ( `[`Interaction.Usage`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Interaction.Usage)` )`

Output only. token usage statistics for this decision evaluation request.

`promptFeedback` `object ( `[`CreateDecisionResponse.PromptFeedback`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.PromptFeedback)` )`

Output only. Feedback from input content filters. If `promptFeedback.block_reason` is set, the prompt ( `input` and question text) was blocked by the input policy, no decisions were evaluated, and `answers` is empty.

**JSON representation**

```
{
  "answers": {
    string: {
      object (CreateDecisionResponse.Answer)
    },
    ...
  },
  "usage": {
    object (Interaction.Usage)
  },
  "promptFeedback": {
    object (CreateDecisionResponse.PromptFeedback)
  }
}
```

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `aiplatform.endpoints.predict`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

## CreateDecisionRequest.Question

A single decision question.

Fields

`instructions[]` `object ( `[`Content`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content)` )`

Required. Human-readable decision guidelines, rubrics, or criteria evaluated against the shared `input` . At least one content block is required.

`type` `Union type`

Variant-specific question definition. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`noul` `object ( `[`CreateDecisionRequest.NoulQuestion`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionRequest.NoulQuestion)` )`

Populated when asking a binary (true / false) question.

`choice` `object ( `[`CreateDecisionRequest.ChoiceQuestion`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionRequest.ChoiceQuestion)` )`

Populated when asking a single-select categorical question.

`score` `object ( `[`CreateDecisionRequest.ScoreQuestion`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionRequest.ScoreQuestion)` )`

Populated when asking a quantitative rubric scoring question.

End of mutually exclusive fields.

**JSON representation**

```
{
  "instructions": [
    {
      object (Content)
    }
  ],

  // type
  "noul": {
    object (CreateDecisionRequest.NoulQuestion)
  },
  "choice": {
    object (CreateDecisionRequest.ChoiceQuestion)
  },
  "score": {
    object (CreateDecisionRequest.ScoreQuestion)
  }
  // Union type
}
```

## CreateDecisionRequest.NoulQuestion

A binary (true / false) decision question.

Fields

`criteria` `object ( `[`CreateDecisionRequest.NoulQuestion.Criteria`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionRequest.NoulQuestion.Criteria)` )`

Optional. Optional criteria for the `true` and `false` outcomes.

**JSON representation**

```
{
  "criteria": {
    object (CreateDecisionRequest.NoulQuestion.Criteria)
  }
}
```

## CreateDecisionRequest.NoulQuestion.Criteria

Criteria descriptions for the `true` and `false` outcomes.

Fields

`trueDescription` `string`

Optional. Optional criteria or description for the `true` outcome.

`falseDescription` `string`

Optional. Optional criteria or description for the `false` outcome.

**JSON representation**

```
{
  "trueDescription": string,
  "falseDescription": string
}
```

## CreateDecisionRequest.ChoiceQuestion

A single-select categorical decision question over mutually exclusive options.

Fields

`criteria` `map (key: string, value: string)`

Required. Mutually exclusive options to choose from (between 2 and 255 options), mapping option id to optional description or rubric criteria. Option IDs must be non-empty with no control characters or leading/trailing whitespace.

**JSON representation**

```
{
  "criteria": {
    string: string,
    ...
  }
}
```

## CreateDecisionRequest.ScoreQuestion

A quantitative rubric scoring question over discrete numeric levels.

Fields

`criteria[]` `string`

Required. Discrete score levels in the rubric (between 2 and 255 non-empty levels), where 0-based index `i` corresponds to numeric level value `i` and rubric description `criteria[i]` .

**JSON representation**

```
{
  "criteria": [
    string
  ]
}
```

## CreateDecisionResponse.Answer

Decision answer for a single `CreateDecisionRequest.Question` .

Fields

`confidence` `number`

Required. Output only. Closed-world confidence score in `[0, 1]` : - `NoulAnswer` : `max(noul, 1 - noul)` - `ChoiceAnswer` : `p_max` (the probability of `choice` ) - `ScoreAnswer` : depending on the model, either how tightly predictions cluster around `score` , or `p_max` (the highest probability in `probabilities` ).

`type` `Union type`

Variant-specific answer output matching the question `type` . The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`noul` `object ( `[`CreateDecisionResponse.NoulAnswer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.NoulAnswer)` )`

Populated when the question was a `NoulQuestion` .

`choice` `object ( `[`CreateDecisionResponse.ChoiceAnswer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.ChoiceAnswer)` )`

Populated when the question was a `ChoiceQuestion` .

`score` `object ( `[`CreateDecisionResponse.ScoreAnswer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.ScoreAnswer)` )`

Populated when the question was a `ScoreQuestion` .

End of mutually exclusive fields.

**JSON representation**

```
{
  "confidence": number,

  // type
  "noul": {
    object (CreateDecisionResponse.NoulAnswer)
  },
  "choice": {
    object (CreateDecisionResponse.ChoiceAnswer)
  },
  "score": {
    object (CreateDecisionResponse.ScoreAnswer)
  }
  // Union type
}
```

## CreateDecisionResponse.NoulAnswer

Calibrated result for a `NoulQuestion` .

Fields

`noul` `number`

Required. Output only. Calibrated probability `P(true)` in `[0, 1]` .

**JSON representation**

```
{
  "noul": number
}
```

## CreateDecisionResponse.ChoiceAnswer

Calibrated result for a `ChoiceQuestion` .

Fields

`choice` `string`

Required. Output only. The option id with the highest probability.

`probabilities` `map (key: string, value: number)`

Required. Output only. Closed-world normalized probability in `[0, 1]` for each option id.

**JSON representation**

```
{
  "choice": string,
  "probabilities": {
    string: number,
    ...
  }
}
```

## CreateDecisionResponse.ScoreAnswer

Calibrated result for a `ScoreQuestion` .

Fields

`score` `number`

Required. Output only. probability-weighted expected score ( `sum_k k * probability_k` ).

`probabilities` `map (key: integer, value: number)`

Required. Output only. Closed-world normalized probability in `[0, 1]` for each 0-based level index.

`legend` `map (key: integer, value: string)`

Required. Output only. Rubric description for each non-empty 0-based level index.

**JSON representation**

```
{
  "score": number,
  "probabilities": {
    integer: number,
    ...
  },
  "legend": {
    integer: string,
    ...
  }
}
```

## CreateDecisionResponse.PromptFeedback

Feedback from input content filters.

Fields

`blockReason` `enum ( `[`CreateDecisionResponse.PromptFeedback.BlockReason`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.decisions/create#CreateDecisionResponse.PromptFeedback.BlockReason)` )`

Optional. If set, the input was blocked and no answers are returned.

`blockReasonMessage` `string`

Optional. Optional message detailing the reason for blocking.

**JSON representation**

```
{
  "blockReason": enum (CreateDecisionResponse.PromptFeedback.BlockReason),
  "blockReasonMessage": string
}
```

## CreateDecisionResponse.PromptFeedback.BlockReason

Specifies the reason why the prompt ( `input` and question text) was blocked.

| Enums                      |                                                                 |
|----------------------------|-----------------------------------------------------------------|
| `BLOCK_REASON_UNSPECIFIED` | Default value. This value is unused.                            |
| `SAFETY`                   | Prompt was blocked due to safety reasons.                       |
| `OTHER`                    | Prompt was blocked due to unknown reasons.                      |
| `BLOCKLIST`                | Prompt was blocked due to terms from the terminology blocklist. |
| `PROHIBITED_CONTENT`       | Prompt was blocked due to prohibited content.                   |
| `IMAGE_SAFETY`             | Prompt was blocked due to unsafe image content.                 |
