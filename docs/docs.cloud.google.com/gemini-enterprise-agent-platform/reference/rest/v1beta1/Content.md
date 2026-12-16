---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content
title: Content
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The content of the response.

Fields

`type` `Union type`

The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`text` `object ( `[`TextContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#TextContent)` )`

`image` `object ( `[`ImageContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#ImageContent)` )`

`audio` `object ( `[`AudioContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent)` )`

`document` `object ( `[`DocumentContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent)` )`

`video` `object ( `[`VideoContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#VideoContent)` )`

`thought `**`(deprecated)`** `object ( ``ThoughtContent`` )`

> This item is deprecated!

`toolCall `**`(deprecated)`** `object ( ``ToolCallContent`` )`

> This item is deprecated!

`toolResult `**`(deprecated)`** `object ( ``ToolResultContent`` )`

> This item is deprecated!

End of mutually exclusive fields.

**JSON representation**

```
{

  // type
  "text": {
    object (TextContent)
  },
  "image": {
    object (ImageContent)
  },
  "audio": {
    object (AudioContent)
  },
  "document": {
    object (DocumentContent)
  },
  "video": {
    object (VideoContent)
  },
  "thought": {
    object (ThoughtContent)
  },
  "toolCall": {
    object (ToolCallContent)
  },
  "toolResult": {
    object (ToolResultContent)
  }
  // Union type
}
```

## TextContent

A text content block.

Fields

`text` `string`

Required. The text content.

`annotations[]` `object ( `[`TextContent.Annotation`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/TextContent.Annotation)` )`

Citation information for model-generated content.

**JSON representation**

```
{
  "text": string,
  "annotations": [
    {
      object (TextContent.Annotation)
    }
  ]
}
```

## ImageContent

An image content block.

Fields

`mimeTypeString` `string`

Flexible MIME type string of the image, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media.

`data_or_uri` `Union type`

The image content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The image content.

A base64-encoded string.

`uri` `string`

The URI of the image.

End of mutually exclusive fields.

**JSON representation**

```
{
  "mimeTypeString": string,
  "resolution": enum (MediaResolution),

  // data_or_uri
  "data": string,
  "uri": string
  // Union type
}
```

## AudioContent

An audio content block.

Fields

`mimeTypeString` `string`

Flexible MIME type string of the audio, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`channels` `integer`

The number of audio channels.

`sampleRate` `integer`

The sample rate of the audio.

`data_or_uri` `Union type`

The audio content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The audio content.

A base64-encoded string.

`uri` `string`

The URI of the audio.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this audio for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`processingType` `enum ( `[`AudioContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent.Processing)` )`

`processingConfig` `object ( `[`AudioContent.AudioMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent.AudioMediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{
  "mimeTypeString": string,
  "channels": integer,
  "sampleRate": integer,

  // data_or_uri
  "data": string,
  "uri": string
  // Union type

  // processing
  "processingType": enum (AudioContent.Processing),
  "processingConfig": {
    object (AudioContent.AudioMediaProcessing)
  }
  // Union type
}
```

## AudioContent.Processing

How the model processes input media for understanding.

| Enums                    |                                          |
|--------------------------|------------------------------------------|
| `PROCESSING_UNSPECIFIED` | Default. uses model-specific processing. |
| `STATIC`                 | All audio placed in context.             |

## AudioContent.AudioMediaProcessing

Fields

`type` `Union type`

The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`static` `object ( `[`AudioContent.AudioStaticMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#AudioContent.AudioStaticMediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{

  // type
  "static": {
    object (AudioContent.AudioStaticMediaProcessing)
  }
  // Union type
}
```

## AudioContent.AudioStaticMediaProcessing

Fields

`startOffset` `string ( `[`Duration`](https://protobuf.dev/reference/protobuf/google.protobuf/#duration)` format)`

Optional. Segment start time, relative to the start of the audio stream. Specified as a decimal number of seconds followed by an 's' suffix, e.g., "10.5s". Must be non-negative.

A duration in seconds with up to nine fractional digits, ending with ' `s` '. Example: `"3.5s"` .

`endOffset` `string ( `[`Duration`](https://protobuf.dev/reference/protobuf/google.protobuf/#duration)` format)`

Optional. Segment end time, relative to the start of the audio stream. Specified as a decimal number of seconds followed by an 's' suffix, e.g., "30s". Must be positive and greater than `startOffset` if `startOffset` is set.

A duration in seconds with up to nine fractional digits, ending with ' `s` '. Example: `"3.5s"` .

**JSON representation**

```
{
  "startOffset": string,
  "endOffset": string
}
```

## DocumentContent

A document content block.

Fields

`mimeTypeString` `string`

Flexible MIME type string of the document, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media. Applicable when PAGE_IMAGE is selected in contentLayers.

`data_or_uri` `Union type`

The document content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The document content.

A base64-encoded string.

`uri` `string`

The URI of the document.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this document for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`processingType` `enum ( `[`DocumentContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.Processing)` )`

`processingConfig` `object ( `[`DocumentContent.DocumentMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.DocumentMediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{
  "mimeTypeString": string,
  "resolution": enum (MediaResolution),

  // data_or_uri
  "data": string,
  "uri": string
  // Union type

  // processing
  "processingType": enum (DocumentContent.Processing),
  "processingConfig": {
    object (DocumentContent.DocumentMediaProcessing)
  }
  // Union type
}
```

## DocumentContent.Processing

How the model processes input media for understanding.

| Enums                    |                                          |
|--------------------------|------------------------------------------|
| `PROCESSING_UNSPECIFIED` | Default. uses model-specific processing. |
| `STATIC`                 | All extracted pages placed in context.   |

## DocumentContent.DocumentMediaProcessing

Fields

`type` `Union type`

The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`static` `object ( `[`DocumentContent.DocumentStaticMediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.DocumentStaticMediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{

  // type
  "static": {
    object (DocumentContent.DocumentStaticMediaProcessing)
  }
  // Union type
}
```

## DocumentContent.DocumentStaticMediaProcessing

Fields

`format_options` `Union type`

Format-specific processing options. Must match the document MIME type. If not set, defaults to `page_options` with `[PAGE_IMAGE]` for paginated documents and `spreadsheet_options` with `[DATA, FORMULAS]` for spreadsheets. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`pageOptions` `object ( `[`DocumentContent.PageProcessingOptions`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.PageProcessingOptions)` )`

Options for paginated documents. Only valid for paginated document MIME types (e.g. PDF, Office documents, and presentations).

`spreadsheetOptions` `object ( `[`DocumentContent.SpreadsheetProcessingOptions`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.SpreadsheetProcessingOptions)` )`

Options for spreadsheets. Only valid for spreadsheet MIME types (.xlsx, .xls, .ods).

End of mutually exclusive fields.

**JSON representation**

```
{

  // format_options
  "pageOptions": {
    object (DocumentContent.PageProcessingOptions)
  },
  "spreadsheetOptions": {
    object (DocumentContent.SpreadsheetProcessingOptions)
  }
  // Union type
}
```

## DocumentContent.PageProcessingOptions

Processing options for paginated documents, such as PDFs, Office documents, and presentations.

Fields

`startPage` `integer`

Optional. 1-indexed start page, inclusive.

`endPage` `integer`

Optional. 1-indexed end page, inclusive. Must be \>= `startPage` if `startPage` is set.

`contentLayers[]` `enum ( `[`DocumentContent.PageProcessingOptions.ContentLayer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.PageProcessingOptions.ContentLayer)` )`

Optional. Content layers to extract from a paginated document.

**JSON representation**

```
{
  "startPage": integer,
  "endPage": integer,
  "contentLayers": [
    enum (DocumentContent.PageProcessingOptions.ContentLayer)
  ]
}
```

## DocumentContent.PageProcessingOptions.ContentLayer

| Enums                       |                                                         |
|-----------------------------|---------------------------------------------------------|
| `CONTENT_LAYER_UNSPECIFIED` | Default to PAGE_IMAGE when page options are configured. |
| `PAGE_IMAGE`                | A rendered image of the page.                           |
| `PAGE_TEXT`                 | The text of the page.                                   |

## DocumentContent.SpreadsheetProcessingOptions

Processing options for spreadsheets.

Fields

`visibleCells` `string`

Optional. The range of cells to extract, in A1 notation (e.g. "A1:D10"). If not set, the full occupied area of the sheet is used.

`sheetIndex` `integer`

Optional. The 1-indexed index of the sheet to extract, in workbook order. If not set, all sheets are extracted.

`contentLayers[]` `enum ( `[`DocumentContent.SpreadsheetProcessingOptions.ContentLayer`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#DocumentContent.SpreadsheetProcessingOptions.ContentLayer)` )`

Optional. Content layers to extract from a spreadsheet.

**JSON representation**

```
{
  "visibleCells": string,
  "sheetIndex": integer,
  "contentLayers": [
    enum (DocumentContent.SpreadsheetProcessingOptions.ContentLayer)
  ]
}
```

## DocumentContent.SpreadsheetProcessingOptions.ContentLayer

| Enums                       |                                                                        |
|-----------------------------|------------------------------------------------------------------------|
| `CONTENT_LAYER_UNSPECIFIED` | Default to \[DATA, FORMULAS\] when spreadsheet options are configured. |
| `VISUAL`                    | A rendered image of the sheet.                                         |
| `DATA`                      | Cell values, merges, and formats.                                      |
| `FORMULAS`                  | Formula expressions and their computed results.                        |

## VideoContent

A video content block.

Fields

`mimeTypeString` `string`

Flexible MIME type string of the video, superseding mimeType = 1. Note: Bespoke logic in the GAOS parser/serializer maps this to the "mimeType" JSON key.

`resolution` `enum ( `[`MediaResolution`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/MediaResolution)` )`

The resolution of the media.

`name` `string`

A user-defined name for this content block. Can be referenced by the model in the final response.

`data_or_uri` `Union type`

The video content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`data` `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)`

The video content.

A base64-encoded string.

`uri` `string`

The URI of the video.

End of mutually exclusive fields.

`processing` `Union type`

How the model processes this video for understanding. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`processingType` `enum ( `[`VideoContent.Processing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.Processing)` )`

`processingConfig` `object ( `[`VideoContent.MediaProcessing`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/VideoContent.MediaProcessing)` )`

End of mutually exclusive fields.

**JSON representation**

```
{
  "mimeTypeString": string,
  "resolution": enum (MediaResolution),
  "name": string,

  // data_or_uri
  "data": string,
  "uri": string
  // Union type

  // processing
  "processingType": enum (VideoContent.Processing),
  "processingConfig": {
    object (VideoContent.MediaProcessing)
  }
  // Union type
}
```

## FunctionCallContent

> This item is deprecated!

A function tool call content block.

Fields

`name` `string`

Required. The name of the tool to call.

`arguments` `object ( `[`Struct`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Struct)` )`

Required. The arguments to pass to the function.

**JSON representation**

```
{
  "name": string,
  "arguments": {
    object (Struct)
  }
}
```

## CodeExecutionCallContent

> This item is deprecated!

code execution content.

Fields

`arguments` `object ( `[`CodeExecutionCallContent.CodeExecutionCallArguments`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/CodeExecutionCallContent.CodeExecutionCallArguments)` )`

Required. The arguments to pass to the code execution.

**JSON representation**

```
{
  "arguments": {
    object (CodeExecutionCallContent.CodeExecutionCallArguments)
  }
}
```

## UrlContextCallContent

> This item is deprecated!

URL context content.

Fields

`arguments` `object ( `[`UrlContextCallContent.UrlContextCallArguments`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/UrlContextCallContent.UrlContextCallArguments)` )`

Required. The arguments to pass to the URL context.

**JSON representation**

```
{
  "arguments": {
    object (UrlContextCallContent.UrlContextCallArguments)
  }
}
```

## McpServerToolCallContent

MCPServer tool call content.

Fields

`name` `string`

Required. The name of the tool which was called.

`serverName` `string`

Required. The name of the used MCP server.

`arguments` `object ( `[`Struct`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Struct)` )`

Required. The JSON object of arguments for the function.

**JSON representation**

```
{
  "name": string,
  "serverName": string,
  "arguments": {
    object (Struct)
  }
}
```

## GoogleSearchCallContent

> This item is deprecated!

Google Search content.

Fields

`arguments` `object ( `[`GoogleSearchCallContent.GoogleSearchCallArguments`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleSearchCallContent.GoogleSearchCallArguments)` )`

Required. The arguments to pass to Google Search.

`searchType` `enum ( `[`GoogleSearch.SearchType`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleSearch.SearchType)` )`

The type of search grounding enabled.

**JSON representation**

```
{
  "arguments": {
    object (GoogleSearchCallContent.GoogleSearchCallArguments)
  },
  "searchType": enum (GoogleSearch.SearchType)
}
```

## FileSearchCallContent

This type has no fields.

> This item is deprecated!

File Search content.

## GoogleMapsCallContent

> This item is deprecated!

Google Maps content.

Fields

`arguments` `object ( `[`GoogleMapsCallContent.GoogleMapsCallArguments`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleMapsCallContent.GoogleMapsCallArguments)` )`

The arguments to pass to the Google Maps tool.

**JSON representation**

```
{
  "arguments": {
    object (GoogleMapsCallContent.GoogleMapsCallArguments)
  }
}
```

## FunctionResultContent

> This item is deprecated!

A function tool result content block.

Fields

`name` `string`

The name of the tool that was called.

`isError` `boolean`

Whether the tool call resulted in an error.

`result` `Union type`

The result of the tool call. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`structResult` `object ( `[`Struct`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Struct)` )`

`contentList` `object ( `[`FunctionResultSubcontentList`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#FunctionResultSubcontentList)` )`

`stringResult` `string`

End of mutually exclusive fields.

**JSON representation**

```
{
  "name": string,
  "isError": boolean,

  // result
  "structResult": {
    object (Struct)
  },
  "contentList": {
    object (FunctionResultSubcontentList)
  },
  "stringResult": string
  // Union type
}
```

## FunctionResultSubcontentList

Fields

`contents[]` `object ( `[`FunctionResultSubcontent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#FunctionResultSubcontent)` )`

**JSON representation**

```
{
  "contents": [
    {
      object (FunctionResultSubcontent)
    }
  ]
}
```

## FunctionResultSubcontent

Fields

`type` `Union type`

The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`text` `object ( `[`TextContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#TextContent)` )`

`image` `object ( `[`ImageContent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#ImageContent)` )`

End of mutually exclusive fields.

**JSON representation**

```
{

  // type
  "text": {
    object (TextContent)
  },
  "image": {
    object (ImageContent)
  }
  // Union type
}
```

## CodeExecutionResultContent

> This item is deprecated!

code execution result content.

Fields

`result` `string`

Required. The output of the code execution.

`isError` `boolean`

Whether the code execution resulted in an error.

**JSON representation**

```
{
  "result": string,
  "isError": boolean
}
```

## UrlContextResultContent

> This item is deprecated!

URL context result content.

Fields

`result[]` `object ( `[`UrlContextResultContent.UrlContextResult`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/UrlContextResultContent.UrlContextResult)` )`

Required. The results of the URL context.

`isError` `boolean`

Whether the URL context resulted in an error.

**JSON representation**

```
{
  "result": [
    {
      object (UrlContextResultContent.UrlContextResult)
    }
  ],
  "isError": boolean
}
```

## GoogleSearchResultContent

> This item is deprecated!

Google Search result content.

Fields

`result[]` `object ( `[`GoogleSearchResultContent.GoogleSearchResult`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleSearchResultContent.GoogleSearchResult)` )`

Required. The results of the Google Search.

`isError` `boolean`

Whether the Google Search resulted in an error.

**JSON representation**

```
{
  "result": [
    {
      object (GoogleSearchResultContent.GoogleSearchResult)
    }
  ],
  "isError": boolean
}
```

## McpServerToolResultContent

MCPServer tool result content.

Fields

`name` `string`

name of the tool which is called for this specific tool call.

`serverName` `string`

The name of the used MCP server.

`result` `Union type`

The output from the MCP server call. Can be simple text or rich content. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`structResult` `object ( `[`Struct`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Struct)` )`

`contentList` `object ( `[`FunctionResultSubcontentList`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/Content#FunctionResultSubcontentList)` )`

`stringResult` `string`

End of mutually exclusive fields.

**JSON representation**

```
{
  "name": string,
  "serverName": string,

  // result
  "structResult": {
    object (Struct)
  },
  "contentList": {
    object (FunctionResultSubcontentList)
  },
  "stringResult": string
  // Union type
}
```

## FileSearchResultContent

> This item is deprecated!

File Search result content.

Fields

`result[]` `object ( `[`FileSearchResultContent.FileSearchResult`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/FileSearchResultContent.FileSearchResult)` )`

The results of the File Search.

**JSON representation**

```
{
  "result": [
    {
      object (FileSearchResultContent.FileSearchResult)
    }
  ]
}
```

## GoogleMapsResultContent

> This item is deprecated!

Google Maps result content.

Fields

`result[]` `object ( `[`GoogleMapsResultContent.GoogleMapsResult`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleMapsResultContent.GoogleMapsResult)` )`

Required. The results of the Google Maps.

**JSON representation**

```
{
  "result": [
    {
      object (GoogleMapsResultContent.GoogleMapsResult)
    }
  ]
}
```
