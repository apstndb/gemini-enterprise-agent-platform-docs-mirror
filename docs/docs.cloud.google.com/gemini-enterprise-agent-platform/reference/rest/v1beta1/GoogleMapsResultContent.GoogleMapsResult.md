---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleMapsResultContent.GoogleMapsResult
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleMapsResultContent.GoogleMapsResult
title: GoogleMapsResultContent.GoogleMapsResult
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The result of the Google Maps.

Fields

`places[]` `object ( `[`GoogleMapsResultContent.GoogleMapsResult.Places`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/GoogleMapsResultContent.GoogleMapsResult#GoogleMapsResultContent.GoogleMapsResult.Places)` )`

The places that were found.

`widgetContextToken` `string`

Resource name of the Google Maps widget context token.

**JSON representation**

```
{
  "places": [
    {
      object (GoogleMapsResultContent.GoogleMapsResult.Places)
    }
  ],
  "widgetContextToken": string
}
```

## GoogleMapsResultContent.GoogleMapsResult.Places

Fields

`placeId` `string`

The id of the place, in `places/{placeId}` format.

`name` `string`

title of the place.

`url` `string`

URI reference of the place.

`reviewSnippets[]` `object ( `[`ReviewSnippet`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/ReviewSnippet)` )`

Snippets of reviews that are used to generate answers about the features of a given place in Google Maps.

**JSON representation**

```
{
  "placeId": string,
  "name": string,
  "url": string,
  "reviewSnippets": [
    {
      object (ReviewSnippet)
    }
  ]
}
```
