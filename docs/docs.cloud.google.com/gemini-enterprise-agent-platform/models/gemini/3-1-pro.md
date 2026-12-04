---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-1-pro
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-1-pro
title: Gemini 3.1 Pro
description: Learn about Gemini 3.1 Pro, our most advanced reasoning model, capable of solving complex problems across text, audio, images, video, PDFs, and code with a 1M token window.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This product or feature is a Generative AI Preview offering, subject to the "Pre-GA Offerings Terms" of the [Google Cloud Service Specific Terms](https://cloud.google.com/terms/service-terms) . For this Generative AI Preview offering, Customers may elect to use it for production or commercial purposes, or disclose Generated Output to third-parties, and may process personal data as outlined in the [Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum) , subject to the obligations and restrictions described in the agreement under which you access Google Cloud.

Gemini 3.1 Pro is our most advanced reasoning Gemini model, capable of solving complex problems. Gemini 3.1 Pro can comprehend vast datasets and challenging problems from different information sources, including text, audio, images, video, PDFs, and even entire code repositories with its 1M token context window.

For more information on using the latest Gemini models, see [Get started with Gemini 3](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/get-started-with-gemini-3) .

## Quality improvements

Gemini 3.1 Pro includes several quality improvements:

- **Improved SWE and agentic capabilities** : Improved software engineering behavior and usability, with agentic improvements in domains like finance and spreadsheet applications.
- **Improved token efficiency and thinking** : More efficient thinking across various use cases.
- **Expanded thinking levels** : Introduces `MEDIUM` as a `thinking_level` parameter for more options to optimize trade-offs between cost, performance, and speed.

## Custom tools endpoint

For those building with a mix of bash and custom tools, Gemini 3.1 Pro supports an additional endpoint: `gemini-3.1-pro-preview-customtools` . This endpoint is better at prioritizing custom tools (such as `view_file` or `search_code` ). As `gemini-3.1-pro-preview-customtools` is optimized for agentic workflows that use custom tools and bash, you may see quality fluctuations in some use cases which don't benefit from such tools.

Pricing for `gemini-3.1-pro-preview-customtools` is identical to Gemini 3.1 Pro. Provisioned Throughput (PT) isn't supported on `gemini-3.1-pro-preview-customtools` , and multimodal requests on `gemini-3.1-pro-preview-customtools` enforce legacy input limits (up to 30 MiB per image and 10 HTTP or HTTPS image URLs, 50 MiB and 1,000 pages per PDF, 7 MiB per plain-text file, and 1 HTTP or HTTPS audio or video URL per request).

[Try in Agent Studio](https://console.cloud.google.com/agent-platform/studio/multimodal?model=gemini-3.1-pro-preview) [View in Model Garden](https://console.cloud.google.com/agent-platform/publishers/google/model-garden/gemini-3.1-pro-preview) [Deploy example app](https://console.cloud.google.com/agent-platform/studio/multimodal?suggestedPrompt=How%20does%20AI%20work&deploy=true&model=gemini-3.1-pro-preview) [Pricing](https://cloud.google.com/model-garden/pricing)

Note: "Deploy example app" requires a Google Cloud project with billing and Agent Platform API enabled.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<th>Model ID</th>
<th><code>gemini-3.1-pro-preview</code></th>
<td></td>
</tr>
<tr class="even">
<th>Modalities</th>
<th>description
Text<br />
Input and output
photo
Image<br />
Input only
mic
Audio<br />
Input only
videocam
Video<br />
Input only</th>
<td></td>
</tr>
<tr class="odd">
<th>Token limits</th>
<th>Context window</th>
<td>1,048,576</td>
</tr>
<tr class="even">
<th>Maximum output tokens</th>
<th>65,536</th>
<td></td>
</tr>
<tr class="odd">
<th>Capabilities</th>
<th><ul>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/thinking">Thinking</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/system-instruction-introduction">System instructions</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/control-generated-output">Structured output</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/context-cache/context-cache-overview">Context caching</a><br />
Implicit context caching (in-memory), explicit context caching<br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/rag-engine/rag-overview">RAG Engine</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/tuning">Tuning</a><br />
Not supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/video-understanding#agentic-video-processing">Agentic video understanding</a><br />
Not supported</li>
</ul></th>
<td></td>
</tr>
<tr class="even">
<th>Tools</th>
<th><ul>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/overview">Grounding</a><br />
Google Search, Parallel Web Search, Exa Web Search, Web Grounding for Enterprise<br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/tools/code-execution">Code execution</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/tools/function-calling">Function calling</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/url-context">URL context</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/computer-use">Computer use</a><br />
Not supported</li>
</ul></th>
<td></td>
</tr>
<tr class="odd">
<th>APIs</th>
<th><ul>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference">GenerateContent API</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/interactions">Interactions API</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api">Gemini Live API</a><br />
Not supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/get-token-count">Count Tokens API</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/migrate/openai/overview">Chat Completions API</a><br />
Supported</li>
</ul></th>
<td></td>
</tr>
<tr class="even">
<th>Consumption options</th>
<th><ul>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput">Provisioned Throughput</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/batch-inference">Batch inference</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deploy/consumption-options">Pay-as-you-go</a><br />
Standard PayGo, Flex PayGo, Priority PayGo<br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deferred-tier">Deferred tier</a><br />
Supported</li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/quotas">Fixed quota</a><br />
Not supported</li>
</ul></th>
<td></td>
</tr>
<tr class="odd">
<th>Input size limit</th>
<th><ul>
<li>GenerateContent API: 500 MiB compressed</li>
<li>Interactions API: 256 MiB compressed (synchronous or streaming); 9.75 MiB uncompressed (deferred, when background and store are true)</li>
</ul></th>
<td></td>
</tr>
<tr class="even">
<th>Interactions API URI limit</th>
<th>Up to 100 distinct Cloud Storage ( <code>gs://</code> ) URIs per request across all modalities on the <a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/interactions">Interactions API</a> , including URIs carried forward from earlier turns using <code>previous_interaction_id</code> . <code>generateContent</code> supports <code>gs://</code> URIs up to the per-modality model item limits (up to 6,500 combined multimodal files when including plain-text files).</th>
<td></td>
</tr>
<tr class="odd">
<th>Technical specifications</th>
<th><strong>Image</strong></th>
<td><ul>
<li>Maximum images per prompt: 3,000 (images and PDFs combined)</li>
<li>Maximum inline part size (GenerateContent API): 256 MB</li>
<li>Maximum file size per file from Cloud Storage: 2 GiB minus 500 KiB</li>
<li>Maximum file size per file from public HTTP or HTTPS URLs: 15 MiB</li>
<li>Maximum file size per file for direct local uploads in the console: 7 MiB inline (up to 50 MiB staged to Cloud Storage)</li>
<li>Maximum file size per file for Google Drive imports in the console: 7 MB (10 MB total)</li>
<li>Default resolution tokens: 1,120</li>
<li>Supported MIME types:
<code>image/png</code> , <code>image/jpeg</code> , <code>image/webp</code> , <code>image/heic</code> , <code>image/heif</code></li>
</ul></td>
</tr>
<tr class="even">
<th><strong>Text</strong></th>
<th><ul>
<li>Maximum number of files per prompt: 3,000 PDFs (shared with images; up to 6,500 total files when including plain text)</li>
<li>Maximum number of pages per file: 3,000</li>
<li>Maximum inline part size (GenerateContent API): 256 MB</li>
<li>Maximum file size per file from Cloud Storage: 2 GiB minus 500 KiB</li>
<li>Maximum file size per file from public HTTP or HTTPS URLs: 15 MiB</li>
<li>Maximum file size per file for direct local uploads in the console: 7 MiB inline (up to 50 MiB staged to Cloud Storage)</li>
<li>Maximum file size per file for Google Drive imports in the console: 7 MB (10 MB total)</li>
<li>Default resolution tokens: 560</li>
<li>OCR for scanned PDFs: Not used by default</li>
<li>Supported MIME types:
<code>application/pdf</code> , <code>text/plain</code></li>
</ul></th>
<td></td>
</tr>
<tr class="odd">
<th><strong>Video</strong></th>
<th><ul>
<li>Maximum video length (with audio): Approximately 45 minutes</li>
<li>Maximum video length (without audio): Approximately 1 hour</li>
<li>Maximum number of videos per prompt: 10</li>
<li>Maximum inline part size (GenerateContent API): 256 MB</li>
<li>Maximum file size per file from Cloud Storage: 2 GiB minus 500 KiB</li>
<li>Maximum file size per file from public HTTP or HTTPS URLs: 15 MiB</li>
<li>Default resolution tokens per frame: 70</li>
<li>Supported MIME types:
<code>video/x-flv</code> , <code>video/quicktime</code> , <code>video/mpeg</code> , <code>video/mpegs</code> , <code>video/mpg</code> , <code>video/mp4</code> , <code>video/webm</code> , <code>video/wmv</code> , <code>video/3gpp</code></li>
</ul></th>
<td></td>
</tr>
<tr class="even">
<th><strong>Audio</strong></th>
<th><ul>
<li>Maximum audio length per prompt: Approximately 8.4 hours, or up to 1 million tokens</li>
<li>Maximum number of audio files per prompt: 1,000</li>
<li>Maximum inline part size (GenerateContent API): 256 MB</li>
<li>Maximum file size per file from Cloud Storage: 2 GiB minus 500 KiB</li>
<li>Maximum file size per file from public HTTP or HTTPS URLs: 15 MiB</li>
<li>Speech understanding for: Audio summarization, transcription, and translation</li>
<li>Supported MIME types:
<code>audio/x-aac</code> , <code>audio/flac</code> , <code>audio/mp3</code> , <code>audio/m4a</code> , <code>audio/mpeg</code> , <code>audio/mpga</code> , <code>audio/mp4</code> , <code>audio/ogg</code> , <code>audio/pcm</code> , <code>audio/wav</code> , <code>audio/webm</code></li>
</ul></th>
<td></td>
</tr>
<tr class="odd">
<th><strong>Parameter defaults</strong></th>
<th><ul>
<li>Temperature: 0.0-2.0 (default 1.0)</li>
<li>topP: 0.0-1.0 (default 0.95)</li>
<li>topK: 64 (fixed)</li>
<li>candidateCount: 1–8 (default 1)</li>
</ul></th>
<td></td>
</tr>
<tr class="even">
<th>Supported regions</th>
<th><p><strong><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations">Model availability</a></strong></p></th>
<td><ul>
<li>Global: <code>global</code></li>
</ul></td>
</tr>
<tr class="odd">
<th>Versions</th>
<th><ul>
<li><code>gemini-3.1-pro-preview</code>
<ul>
<li>Launch stage: Public preview</li>
<li>Release date: February 19, 2026</li>
</ul></li>
<li><code>gemini-3.1-pro-preview-customtools*</code>
<ul>
<li>Launch stage: Public preview</li>
<li>Release date: February 23, 2026</li>
</ul></li>
</ul></th>
<td></td>
</tr>
</tbody>
</table>

<sup>\*</sup> Provisioned Throughput (PT) isn't supported for this endpoint, and legacy multimodal file size, page, and HTTP or HTTPS URL limits apply (see [Custom tools endpoint](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-1-pro#custom-tools-endpoint) ).
