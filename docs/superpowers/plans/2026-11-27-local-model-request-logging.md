# Local Model Request Logging Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add complete diagnostic logging for local AI requests and responses in the extension background service worker, including Authorization credentials as explicitly requested.

**Architecture:** Log from `requestJsonWithRetry`, which receives the final URL and init object for both native Ollama and local OpenAI-compatible requests. For `provider === 'local'`, log each attempt's request and response/error; clone successful responses before reading their bodies so existing parsing and retry behavior remain intact. No settings UI, persistence, provider routing, or retry policy changes.

**Tech Stack:** Browser extension service worker JavaScript, Node.js built-in test runner (`node:test`), VM-based background-script tests with mocked `fetch`.

## Global Constraints

- Log only requests with resolved provider `local`.
- Cover native Ollama `/api/generate` and local OpenAI-compatible requests, including connection tests and normal translation.
- Log URL, method, full headers, full request body, HTTP status, elapsed time, and full response body for every attempt.
- Log the `Authorization` header without redaction, as explicitly requested.
- Logging is best-effort and must not alter endpoint selection, request parameters, response validation, retry classification/counts, abort handling, timeout behavior, return values, or UI behavior.
- Keep the existing HTTP error message's response-body truncation unchanged.
- Use `[YT Bilingual][Local Request]` as the stable log prefix.

---

## File Structure

- Modify `background/background.js` in `requestJsonWithRetry` to emit local-only per-attempt logs and to read successful response text through a clone.
- Modify `tests/translation_reliability.test.js` to capture console output, provide cloneable fake responses, and verify local request, response, retry, failure, and provider-filtering behavior.
- No production changes to `options/options.js`, `lib/storage.js`, `manifest.json`, or UI files are required: settings tests and normal translations already converge on the background request layer.

### Task 1: Add test instrumentation for local request logs

**Files:**
- Modify: `tests/translation_reliability.test.js`

**Interfaces:**
- `loadBackground()` returns an isolated VM sandbox. Add a local console spy there that captures `log`, `warn`, and `error` calls while retaining `console` for existing test compatibility; return captured entries and a clear/reset helper from the environment.
- `fakeResponse()` returns a response whose `clone()` produces an independent response with the same status, headers, and body, so clone reads do not consume the response used by current parsing logic.

- [ ] **Step 1: Capture background console calls and add cloneable mock responses**

In `loadBackground()`, create an array of captured console calls and provide sandbox console methods that append `{ level, args }`. Return the captured calls and a helper to clear them. Update `fakeResponse()` so each response tracks its own body-read state and `clone()` returns a fresh response with the same input; leave `json()` returning the supplied `data` as the current tests expect.

- [ ] **Step 2: Run the existing focused reliability tests**

Run: `node --test --test-isolation=none tests/translation_reliability.test.js`
Expected: PASS; existing tests do not depend on a global console implementation or consumed response bodies.


### Task 2: Specify local request and successful response logs with failing tests

**Files:**
- Modify: `tests/translation_reliability.test.js`

**Interfaces:**
- Assert logs by matching the stable prefix `[YT Bilingual][Local Request]` and structured record labels/fields selected by implementation (request/result/error).
- Local native request input uses `fetchOllama(prompt, settings({ aiProvider: 'local', localEndpoint, localModel, ... }), numPredict)`.

- [ ] **Step 1: Add a native Ollama full-request/full-response logging test**

Invoke `fetchOllama()` with endpoint `http://localhost:11435/api/generate`, model `hp-trans-llama32:latest`, and prompt `你是什么角色`. Mock `fetch` to capture URL/init and return a successful response containing both `response` and `done`. Assert the call uses the exact endpoint, and assert captured local log entries include the exact URL, POST method, `Content-Type`, full JSON request body (including prompt/model/options), HTTP 200, and the complete raw response body. Also assert the function still returns the parsed model response.

- [ ] **Step 2: Run the focused test and verify it fails for missing logs**

Run: `node --test --test-isolation=none --test-name-pattern="native local requests log" tests/translation_reliability.test.js`
Expected: FAIL because request logging has not been implemented yet.

- [ ] **Step 3: Add a local OpenAI-compatible request logging test**

Call `fetchOllama()` with `localEndpoint: 'http://localhost:1234'` (no `/api/generate`), `localModel: 'local-test'`, and `apiKey: 'local-secret-test'`. Mock a valid OpenAI-compatible response. Assert logs contain the final URL with `/v1/chat/completions`, request method and full body, and complete response body. Assert the full `Authorization: Bearer local-secret-test` header appears unchanged in the captured request log. Assert existing result parsing remains successful.

- [ ] **Step 4: Run both focused tests and verify the expected logging failures**

Run: `node --test --test-isolation=none --test-name-pattern="local requests log" tests/translation_reliability.test.js`
Expected: FAIL only because local request/result log assertions are not met.

### Task 3: Add retry, HTTP error, transport error, and provider-scope tests

**Files:**
- Modify: `tests/translation_reliability.test.js`

**Interfaces:**
- Reuse the console capture helper and local test settings established in Task 1.
- Existing request policy settings control retry count and delay; set retry delay to zero in tests that retry.

- [ ] **Step 1: Test one request log per retry attempt and complete attempt results**

Set `translationMaxRetries: 1` and `translationRetryDelayMs: 0`; mock a 503 response body `busy`, then a successful local response. Assert two request-attempt logs and two result logs, preserving full `busy` body in diagnostics, and assert existing translation returns the second result.

- [ ] **Step 2: Test 403 diagnostics preserve current error behavior**

Mock status 403 with a non-empty JSON/text body. Assert a result log includes status 403 and the complete body; assert the thrown message remains `Local model error 403: ` plus at most the existing 300-character body, and no retry occurs with zero retries (or configured retry count, since 403 is non-retryable).

- [ ] **Step 3: Test transport failure logging and non-local provider exclusion**

For a local request, make mock `fetch` throw `Error('connection refused')`; assert the local log records the transport error and elapsed-time field while the original normalized request failure is still thrown. Separately call `fetchOpenAI()` with provider `openai`; assert no `[YT Bilingual][Local Request]` records are emitted.

- [ ] **Step 4: Run all focused logging tests and verify they fail before implementation**

Run: `node --test --test-isolation=none --test-name-pattern="local requests log|local request retry logs|local 403 logs|local transport logs|cloud requests do not log" tests/translation_reliability.test.js`
Expected: FAIL only on the new local-log assertions; existing request outcomes remain unchanged.

### Task 4: Implement best-effort local request and response logging

**Files:**
- Modify: `background/background.js:775` (`requestJsonWithRetry`)

**Interfaces:**
- Keep existing signature: `requestJsonWithRetry(url, init, settings, provider, requestOptions = {})`.
- Use the exact prefix `[YT Bilingual][Local Request]`.
- No new exports or settings fields.

- [ ] **Step 1: Add local-only request logs before each attempt**

Inside the retry loop, before invoking `fetchAttempt`, if `provider === 'local'`, emit one `console.log` with the stable prefix and a request record containing attempt number (1-based), URL, `init.method || 'GET'`, all `init.headers`, and the full `init.body` (or `null` if absent). Do not redact Authorization or alter the init object.

- [ ] **Step 2: Log response status, elapsed time, and complete response body**

Record `const startedAt = Date.now()` for each attempt. Once `fetchAttempt()` resolves, read the raw response body for local logging. For `response.ok`, use `await response.clone().text()`; for non-OK responses, read `await response.text()` once and use that same full string in diagnostics while preserving the existing error message's `body.slice(0, 300)`. Emit a result record with attempt, status, elapsed milliseconds, and full body before existing response parsing/HTTP error handling proceeds.

- [ ] **Step 3: Keep diagnostic reads best-effort and log transport errors**

Wrap only diagnostic serialization/body reads in try/catch so a logging failure does not replace translation behavior. If `fetchAttempt()` throws before a response is available, emit a local error record with attempt, elapsed milliseconds, and full error name/message/stack where available, then continue through the existing `normalizeTranslationError`, retry and throw logic. Do not catch or suppress request errors differently from current behavior.

- [ ] **Step 4: Run focused tests for all local logging cases**

Run: `node --test --test-isolation=none --test-name-pattern="local requests log|local request retry logs|local 403 logs|local transport logs|cloud requests do not log" tests/translation_reliability.test.js`
Expected: PASS, including full Authorization header output if exercised with an OpenAI-compatible local endpoint and an `apiKey` value.

### Task 5: Verify behavior and syntax across the repository

**Files:**
- No additional file changes expected.

**Interfaces:**
- Production request behavior remains compatible with the existing `fetchOllama` and `fetchOpenAI` consumers.

- [ ] **Step 1: Run the reliability test file**

Run: `node --test --test-isolation=none tests/translation_reliability.test.js`
Expected: PASS.

- [ ] **Step 2: Run syntax validation and full test suite**

Run: `npm run check`
Expected: syntax validation and all tests PASS.

- [ ] **Step 3: Review the final diff for scope and behavior preservation**

Run: `git diff --check && git diff -- background/background.js tests/translation_reliability.test.js`
Expected: no whitespace errors; diff contains only local request diagnostic logging and focused test support/coverage. Confirm no UI, storage, manifest, provider-selection, or retry-policy changes.

- [ ] **Step 5: Commit the implementation only when explicitly requested**

Do not create a commit as part of this plan unless the user explicitly asks for one. When requested, stage only `background/background.js` and `tests/translation_reliability.test.js`, then commit with:

```bash
git add background/background.js tests/translation_reliability.test.js
git commit -m "feat: log local model request details"
```
