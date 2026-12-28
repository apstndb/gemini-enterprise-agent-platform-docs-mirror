---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/api-errors
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/api-errors
title: API errors
description: Troubleshoot Agent Platform API errors on {{dynamic_data.site_values.cloud_name}}, retry transient failures, and capture x-goog-request-id or responseId values for support.
data_source: docs.cloud.google.com
---

This guide provides a list of errors that you might encounter from using generative AI components of the Agent Platform API. The errors follow the [error model](https://docs.cloud.google.com/apis/design/errors) of the Google Cloud API, which recommends that we provide guidance on the causes and the solutions specific to the generative AI models.

## API errors

This table provides API error codes and descriptions.

| HTTP error code | Canonical error code                     | Cause                                                                                                                                                                                                                        | Example                                                                                                      | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-----------------|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 400             | `INVALID_ARGUMENT / FAILED_PRECONDITION` | Request fails API validation, or you tried to access a model that requires allowlisting or is disallowed by the organization's policy.                                                                                       | Request exceeds the model's input token limit.                                                               | Review the model-specific limits. See [Google models](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models) .                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 401             | `UNAUTHENTICATED`                        | Request isn't authenticated due to a missing, invalid, or expired OAuth token.                                                                                                                                               | Request has invalid authentication credentials.                                                              | Verify that the Authorization header contains a valid access token. If you're using the Google Cloud CLI, run `gcloud auth print-access-token` to generate a valid token.                                                                                                                                                                                                                                                                                                                                                                                              |
| 403             | `PERMISSION_DENIED`                      | Client doesn't have sufficient permission to call the API.                                                                                                                                                                   | Service account doesn't have permission to access the Cloud Storage bucket hosting image or video resources. | 1\. Verify that all necessary APIs are enabled, and the service account has the right permission to access the selected Agent Platform service. See [Access control](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/access-control) . 2. Agent Platform per-product, per-project service account (P4SA) is granted the necessary permission to access resources referenced in the input.                                                                                                                                                        |
| 404             | `NOT_FOUND`                              | No valid object is found from the designated URL.                                                                                                                                                                            | Image file not found in the storage URL.                                                                     | Check and fix the file location.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 429             | `RESOURCE_EXHAUSTED`                     | Depending on the error message, the error could be caused by the following: 1. API quota over the limit. 2. Server overload due to shared server capacity. 3. You've reached the daily limit for requests using `logprobs` . | Gemini API exceeds request per minute limit.                                                                 | 1\. Check [Generative AI on Agent Platform quota limits](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/quotas) . If needed, apply for a higher quota. 2. Retry after a few seconds. If the error persists after a prolonged period of time (hours), contact [Agent Platform support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/support/getting-support) . 3. Consider purchasing [Provisioned Throughput](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deploy/error-code-429) . |
| 499             | `CANCELLED`                              | Request is cancelled by the client.                                                                                                                                                                                          |                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 500             | `UNKNOWN / INTERNAL`                     | Server error due to overload or dependency failure.                                                                                                                                                                          | Request is throttled, because the service is temporarily overloaded.                                         | Retry after a few seconds. If the error persists after a prolonged period of time (hours), contact [Agent Platform support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/support/getting-support) .                                                                                                                                                                                                                                                                                                                                 |
| 503             | `UNAVAILABLE`                            | Service is temporarily unavailable.                                                                                                                                                                                          | Server isn't responding to the incoming requests.                                                            | The unavailable status might be temporary. However, if the error persists, contact [Agent Platform support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/support/getting-support) .                                                                                                                                                                                                                                                                                                                                                 |
| 504             | `DEADLINE_EXCEEDED`                      | The request didn't finish within the deadline. If the client sets a deadline shorter than the server's default deadline, it might cause 504 errors.                                                                          | Client sets a deadline of 10 seconds, which is too short for the requests to finish.                         | Remove the deadline setting to use the server default, or set a longer deadline.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## Handle errors

Avoid spikes in traffic. Spikes are sudden and significant increases in the number of requests within a very short period of time. Sometimes, spikes in traffic might cause issues for quota enforcement and might increase the chance of server overloading.

Be careful about retrying an event. We recommend retrying no more than two times. The minimum delay is one second with subsequent requests backing up exponentially. For more information, see [Retry strategy](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/retry-strategy) .

If errors persist after retries, see [Identify requests for support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/api-errors#identify-requests) to capture the `x-goog-request-id` header or `responseId` field before contacting support.

## Identify requests for support

When you open a support case, a request identifier lets Cloud Customer Care locate the exact `generateContent` or `streamGenerateContent` call instead of matching approximate timestamps and metadata. Capture the identifier when you receive a response, because you can't look up the value later in Data Access audit logs or model observability dashboard metrics.

You don't need to open a support case for transient errors that recover on retry. Share a captured request identifier with Customer Care in the following situations:

- Persistent or intermittent `5xx` errors ( `500` , `503` , or `504` ) and `429` errors that continue after retries.
- Unexpected backend `4xx` errors (such as `400` , `403` , or `404` ) that you need to escalate.
- Streaming calls that fail before the first chunk or stop mid-stream.
- Successful ( `200 OK` ) calls with unexpected behavior that you want to investigate.

For Gemini models, `generateContent` and `streamGenerateContent` return this unique identifier at no additional charge when the prediction backend responds. On successful `generateContent` responses, the `x-goog-request-id` HTTP response header carries the same value as `GenerateContentResponse.responseId` . Error responses don't include a `responseId` field in the body. Instead, the `x-goog-request-id` header supplies the identifier on `generateContent` backend errors and on `streamGenerateContent` backend errors before the first chunk.

Copy and store the request identifier exactly as returned, and don't parse its value or rely on its length or encoding. Use a case-insensitive lookup for the `x-goog-request-id` header, because the header name can appear in lowercase or mixed case. You don't need additional quota or Identity and Access Management (IAM) permissions to receive the header. The identifier contains no prompt content, model output, credentials, project ID, or user personally identifiable information (PII). You can log the identifier in your applications and include the value in support cases.

The `x-goog-request-id` header applies only to `generateContent` and `streamGenerateContent` on `v1` and `v1beta1` . Supported endpoints include `global` , regional endpoints, the `us` and `eu` multi-regions, and express mode. Other APIs don't return `x-goog-request-id` as an HTTP response header, including OpenAI-compatible Chat Completions, the Interactions API, and the Gemini Live API. This header is also absent on `countTokens` , `embedContent` , `batchEmbedContents` , partner `rawPredict` endpoints, `predictLongRunning` , and batch prediction jobs.

Use `x-goog-request-id` and `responseId` for application logging and support cases. The `request_id` column in BigQuery request-response logging is a different value.

### When request IDs are returned

Whether a call returns `x-goog-request-id` or `responseId` depends on the method and where a failure occurs. Successful streaming responses don't include `x-goog-request-id` , because the service sends HTTP headers with the first chunk, before the request finishes. Instead, each streamed chunk includes `responseId` .

The following table summarizes when the service returns `x-goog-request-id` or `responseId` :

| Scenario                                                                                                                                                | Example HTTP status                                   | `x-goog-request-id` header | `responseId` field        | How to capture                                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|----------------------------|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `generateContent` success                                                                                                                               | `200 OK`                                              | Present                    | Present (same value)      | Read either the `x-goog-request-id` header or the `responseId` body field.                                                                          |
| `generateContent` backend error                                                                                                                         | `400` , `403` , `404` , `429` , `500` , `503` , `504` | Present                    | Absent                    | Read the `x-goog-request-id` HTTP response header.                                                                                                  |
| `streamGenerateContent` success                                                                                                                         | `200 OK`                                              | Absent                     | Present on every chunk    | Read `responseId` from any streamed chunk.                                                                                                          |
| `streamGenerateContent` backend error before the first chunk                                                                                            | `400` , `403` , `404` , `429` , `500` , `503` , `504` | Present                    | Absent                    | Read the `x-goog-request-id` HTTP response header.                                                                                                  |
| `streamGenerateContent` mid-stream error after the first chunk                                                                                          | `200 OK` , then inline `500` , `503` , or `504`       | Absent                     | Present on earlier chunks | Use the `responseId` saved from a chunk received before the error.                                                                                  |
| Rejection before the request reaches the prediction backend (authentication, IAM, service perimeter, disabled API, malformed URL or JSON, or API quota) | `400` , `401` , `403` , `404` , `429`                 | Absent                     | Absent                    | Use the [fallback support details](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/api-errors#when-no-request-id) . |
| Timeout before the prediction backend responds (for example, when the request deadline is too short)                                                    | `504`                                                 | Absent                     | Absent                    | Use the [fallback support details](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/api-errors#when-no-request-id) . |

### Capture request IDs

Capture the `x-goog-request-id` header or `responseId` field on successful and failed requests so your application logs retain an identifier for support. The following examples use the `global` endpoint and `gemini-3.8-flash` .

Before using the following examples, replace this placeholder:

- `PROJECT_ID` : your Google Cloud project ID (for example, `my-project-id` ).

### Python

The following sample uses the `google-genai` package. When a request fails, `errors.APIError` exposes the HTTP response headers in `err.response.headers` .

```python
import logging

from google import genai
from google.genai import errors

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def call_gemini(project_id: str, prompt: str, stream: bool = False) -> str:
    client = genai.Client(vertexai=True, project=project_id, location="global")
    model = "gemini-3.8-flash"
    request_id: str | None = None
    try:
        if stream:
            parts: list[str] = []
            for chunk in client.models.generate_content_stream(
                model=model, contents=prompt
            ):
                request_id = chunk.response_id or request_id
                if chunk.text:
                    parts.append(chunk.text)
            logger.info("Stream request_id=%s", request_id)
            return "".join(parts)
        response = client.models.generate_content(model=model, contents=prompt)
        logger.info("generateContent request_id=%s", response.response_id)
        return response.text or ""
    except errors.APIError as err:
        if err.response is not None:
            request_id = (
                err.response.headers.get("x-goog-request-id") or request_id
            )
        logger.error("API error %s (request_id=%s)", err.code, request_id)
        raise


print(call_gemini("PROJECT_ID", "Hello"))
```

### REST

Pass `-i` to `curl` to print HTTP response headers along with the response body.

Send a `generateContent` request:

```bash
curl -i -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/global/publishers/google/models/gemini-3.8-flash:generateContent" \
  -d '{"contents":[{"role":"user","parts":[{"text":"Hello"}]}]}'
```

Send a `streamGenerateContent` request:

```bash
curl -i -N -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/global/publishers/google/models/gemini-3.8-flash:streamGenerateContent?alt=sse" \
  -d '{"contents":[{"role":"user","parts":[{"text":"Hello"}]}]}'
```

A successful `generateContent` response includes the `x-goog-request-id` header and matching `responseId` field, as in this synthetic example:

```
HTTP/2 200
content-type: application/json; charset=UTF-8
x-goog-request-id: a1b2c3d4e5f6g7h8

{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": [{"text": "Hello! How can I help you today?"}]
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 1,
    "candidatesTokenCount": 9,
    "totalTokenCount": 10
  },
  "modelVersion": "gemini-3.8-flash",
  "createTime": "2026-11-20T17:00:00.000000Z",
  "responseId": "a1b2c3d4e5f6g7h8"
}
```

Other Google Gen AI SDK languages expose `responseId` and headers on successful calls, whereas error exceptions omit HTTP response headers. The following table summarizes how to capture request IDs in each SDK:

| SDK                                           | On success                                                                                                                                                                          | On errors                                                                                                                                                                                                  |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JavaScript and TypeScript ( `@google/genai` ) | Read `response.responseId` or `response.sdkHttpResponse?.headers?.['x-goog-request-id']` (v1.12.0 or later), or `chunk.responseId` on streams.                                      | `ApiError` omits headers. Pass a custom `fetch` wrapper in `httpOptions.fetch` (v2.23.0 or later) to read `res.headers.get('x-goog-request-id')` when `!res.ok` , or use REST.                             |
| Go ( `google.golang.org/genai` )              | Read `resp.ResponseID` or `resp.SDKHTTPResponse.Headers.Get("x-goog-request-id")` (v1.18.0 or later), or `chunk.ResponseID` on streams.                                             | `genai.APIError` omits headers. Set `genai.ClientConfig.HTTPClient` with a custom `http.RoundTripper` that preserves authentication to read `resp.Header.Get("x-goog-request-id")` on errors, or use REST. |
| Java ( `com.google.genai` )                   | Read `response.responseId()` or `response.sdkHttpResponse()` headers (v1.13.0 or later for `generateContent` ; v1.26.0 or later for streaming), or `chunk.responseId()` on streams. | `ApiException` omits headers. Attach an OkHttp `Interceptor` using `ClientOptions.customHttpClient` (v1.58.0 or later) to read `response.header("x-goog-request-id")` on errors, or use REST.              |

### When no request ID is returned

If a call returns neither `x-goog-request-id` nor `responseId` , the request didn't reach the prediction backend, or it timed out before the prediction backend responded. Include the following details when you [contact Customer Care](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/support/getting-support) :

- UTC timestamp of the failed request
- Project ID or project number
- Region or endpoint (such as `global` )
- Model ID
- HTTP status code and error message

## What's next

- Generative AI on Gemini platform has some limitations. To learn more, see [Model limitations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/responsible-ai#limitations) .
- Try a quickstart tutorial using [Vertex AI Studio](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/quickstart) or the [Agent Platform API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start) .
- Explore pretrained models in [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-garden/explore-models) .
- Learn about [quotas and limits](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/quotas) .
- Learn about [pricing](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing) .
