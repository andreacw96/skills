# Backend-for-frontend in Nitro

Implements golden rules 1, 6, 7, 9 and 10. Ready code is in `snippets.md`.

```
browser ──(cookie)──▶ Nitro server/ ──(token, service key)──▶ upstream APIs
```

## Layout

- `server/utils/<upstream>.ts`: one client per upstream. Reads its base URL with `useRuntimeConfig(event)` (or `useRuntimeConfig()` in a utility called outside a request). Long-lived state, such as a cached service token, sits in a module-level variable created on first use.
- `server/api/**`: the routes pages call. One file per method: `items/index.get.ts`, `items/[id].patch.ts`.
- `server/routes/**`: endpoints outside the API base, such as OAuth callbacks, `/health` or a generated `sitemap.xml`.
- `server/middleware/**`: runs on every request, so keep it cheap. Use it for the cross-site write guard and session refresh.
- `shared/utils/**`: pure functions that both sides use, such as redirect checks or formatting.

If the public domain already serves `/api` from another service, move the BFF with `nitro.apiBaseURL` (for example `/_api`). Nuxt's error handler only answers JSON for paths under `/api/` or for requests that accept `application/json`. After moving the base, make sure your fetches send that header, or SSR calls get the HTML error page and lose `data.code`.

## Upstream calls

Every call:

- sets `timeout` (a few seconds) and `retry: 0`. Retrying a non-idempotent call can duplicate it.
- sends only headers you build: `Authorization`, `Accept`, `Content-Type`, and a client IP or user agent if the upstream needs them. Never spread `getHeaders(event)` or `useRequestHeaders()`.
- unwraps the response envelope if the upstream uses one. Return a paginated `{ data, meta }` whole, unwrap a single `{ data }`, and return `null` for a 204.
- rejects path input containing `#`, `?`, `..` or encoded slashes before building the URL.

## Error mapping

Map in the upstream client, once.

| Upstream result | BFF answers | `data` |
|---|---|---|
| No response (network, timeout) | 502, or 503 for a public read | none |
| 4xx with a string `code` | same status | `{ code, ...safe extra fields }` |
| 4xx without a code | same status | none |
| 401/403 on a service-to-service call | 503, and log it as misconfiguration | none |
| 5xx | same status, or 503 | none |

- Use `createError({ statusCode, statusMessage, data })`. `statusMessage` is a short generic phrase. It is not shown to users and never copies upstream text.
- The client reads the code at `error.data.data.code` from an `ofetch` error. Wrap that in one helper (`snippets.md`).
- An internal admin tool may show the upstream validation messages to its operators. A public app does not.
- Never put the upstream response body, a stack trace or a token into `data` or a log line.

## Catch-all proxy

Use a `[...path].ts` route only when the upstream surface is large and the same rules apply to all of it.

- Allow-list methods. Return 405 for anything else.
- Every segment matches `^[\w.~-]{1,100}$`. Reject `.` and `..`, and cap the segment count.
- Pin the upstream prefix (`/me` + path, not path alone), so the proxy cannot reach admin routes.
- Query keys come from an allow-list, values are strings with a length cap, and unknown keys are a 400.
- The body must be a JSON object or nothing.
- Handle special cases (a mutation that also updates a cookie) before the generic pass-through.

## Caching public reads

- `defineCachedEventHandler` or `defineCachedFunction` only for responses that are identical for every visitor.
- Give `getKey` every input (normalized path plus sorted query) and validate there. Bad input becomes a 400 before the cache lookup and never creates an entry.
- A cached handler sees only the request headers listed in `varies`. If the key depends on a cookie or header, list it, or don't cache.
- Nitro's default cache storage is an unbounded in-memory map. Bound it: `nitro: { storage: { cache: { driver: 'lru-cache', max: 2000 } } }`, or point it at a shared store.
- Errors are not cached. A public page whose data call fails still renders: hide the section and, for crawlers, answer 503 with `Retry-After`. Set that header from a Nitro `render:response` hook, not from `error.vue`.
- Cache raw upstream data once and map it per locale in the route, so the cache does not multiply by language.

## Validation

- h3 v1 has `readValidatedBody`, `getValidatedQuery` and `getValidatedRouterParams`. Each takes a function that returns the value or throws, so a schema library's `parse` works. Hand-written checks work too.
- One validation approach per app.
- Trim strings and cap their lengths. Never trim passwords.
- The BFF checks shape. The upstream stays the authority on business rules.

## Cross-site write guard

Session cookies with `SameSite=Lax` still go out on requests from another subdomain of the same site. A server middleware covers every state-changing request:

1. Skip GET, HEAD and OPTIONS.
2. If `Sec-Fetch-Site` is present, allow only `same-origin` and `none`.
3. Otherwise, if `Origin` is present, its host must equal the request host (`getRequestHost(event, { xForwardedHost: true })` behind a proxy that sets it).
4. Requests without either header are not from a browser. Let them through, since they carry no ambient cookies to abuse.
5. In the same middleware, cap `Content-Length` per route (for example 1 MB, more for upload routes) and answer 413.

## Rate limits

- Login, signup, password reset, 2FA, email resend, account deletion and data export are rate-limited per IP.
- Take the client IP from the header your own reverse proxy sets (for example `X-Real-IP`). Believe it only when the socket peer is that proxy. Never use the first `X-Forwarded-For` entry.
- An in-memory sliding window is fine for one instance. Mark it with a comment saying so, and move to a shared store before running replicas.
- Don't count a failure on your own side (upstream 5xx) against the visitor.
