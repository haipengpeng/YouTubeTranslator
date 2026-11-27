# Local Model Request Logging Design

## Goal

Add diagnostic logs for requests sent through the local AI provider so users can compare the extension's actual request and response with a successful direct `curl` request.

## Scope

- Log only requests where the resolved provider is `local`.
- Cover both native Ollama `/api/generate` requests and local OpenAI-compatible requests.
- Cover connection tests and normal translation requests.


## Logging Behavior

Log from the background service worker's shared `requestJsonWithRetry` request layer, where the final URL and request options are available. Emit a request record for every attempt, including retries, with the URL, method, headers, and complete request body. Emit a result record with HTTP status, elapsed time, and the complete response body. For transport failures or timeouts, log elapsed time and the complete error details before preserving the existing retry/error behavior.

The `Authorization` header, including API keys or tokens, is intentionally logged without redaction per the user's explicit instruction. Logs may therefore contain credentials, prompts, subtitle text, and model output in the extension's background service worker console.

For successful responses, read the body through `response.clone()` so logging does not consume the response stream before existing JSON parsing. For non-success responses, log the response body while preserving the current error message and retry policy. Include a stable prefix such as `[YT Bilingual][Local Request]` so records can be filtered in DevTools.

## Components and Data Flow

1. `fetchOllama` determines whether the configured local endpoint uses native Ollama or the OpenAI-compatible fallback and builds its request.
2. Both local request variants enter `requestJsonWithRetry` with provider `local`.
3. The shared request layer logs each attempt's actual URL, method, headers, and body, then logs the complete response or transport error and elapsed time.
4. Existing validation, retries, return values, and settings UI behavior remain unchanged.

## Error Handling

Logging must be best-effort: inability to clone/read a response for diagnostics must not replace the existing translation result or error. Diagnostic code must not alter retry classification, retry counts, abort handling, or request timeout behavior. The original HTTP error message continues to use the existing truncated response body.

## Verification

- Run existing translation reliability tests and syntax checks.
- Verify with mocked fetch that local native and OpenAI-compatible requests emit request and response logs, including on retry and non-2xx responses.
- Verify a non-local provider does not emit these local-request logs.
- Verify successful response parsing still works after logging reads a cloned response body.

## Out of Scope

- Adding a settings toggle or persistent logging system.
- Logging cloud provider requests.
- Redacting credentials or prompt/response content.
- Changing the settings page or displaying logs in the extension UI.
