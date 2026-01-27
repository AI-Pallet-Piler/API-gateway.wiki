# Middleware

Behavior:
- `CustomMiddleware` (subclass of `BaseHTTPMiddleware`) logs response metadata such as `status_code`, `headers` and `content-type`.
- Current implementation calls `setup_logging()` inside `dispatch` — move this to app startup to avoid repeated reconfiguration.

Implementation notes:
- Accessing response body reliably may require reading streaming responses or buffering; avoid relying on `response.body` for large/streamed responses.
- Keep middleware fast and non-blocking; prefer logging metadata, not full payloads, in synchronous handlers.
- Avoid reading full response bodies in middleware for large/streamed responses.
- Keep middleware non-blocking and minimal.