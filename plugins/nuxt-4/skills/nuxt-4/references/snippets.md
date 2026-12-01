# Snippets

Self-contained code for Nuxt 4 / Nitro 2 / h3 v1, relying on Nitro and Nuxt auto-imports. If the project already has an equivalent, use the project's. Names like `idp()` and `IdpError` stand for your identity provider client; adapt them.

## Session: `requireToken` (server/utils/session.ts)

```ts
import type { H3Event } from 'h3'

export const ACCESS_COOKIE = 'app_token'
export const REFRESH_COOKIE = 'app_refresh'
export const cookieOpts = { httpOnly: true, secure: !import.meta.dev, sameSite: 'lax' as const, path: '/' }

function claims(token: string): { exp?: number, aud?: string | string[] } | null {
  try { return JSON.parse(Buffer.from(token.split('.')[1] ?? '', 'base64url').toString('utf8')) }
  catch { return null }
}
// Display and expiry only. The upstream verifies the signature on every call.
const usable = (t: string) => {
  const c = claims(t)
  return typeof c?.exp === 'number' && c.exp * 1000 > Date.now() + 30_000
}

export function setSession(event: H3Event, pair: { accessToken: string, refreshToken: string }) {
  setCookie(event, ACCESS_COOKIE, pair.accessToken, { ...cookieOpts, maxAge: 60 * 60 })
  setCookie(event, REFRESH_COOKIE, pair.refreshToken, { ...cookieOpts, maxAge: 60 * 60 * 24 * 30 })
}

export function clearSession(event: H3Event) {
  for (const name of [ACCESS_COOKIE, REFRESH_COOKIE]) deleteCookie(event, name, cookieOpts)
}

/** A valid access token for this request; one refresh per request at most. */
export async function requireToken(event: H3Event): Promise<string> {
  if (event.context.accessToken) return event.context.accessToken
  const current = getCookie(event, ACCESS_COOKIE)
  if (current && usable(current)) return (event.context.accessToken = current)

  const refreshToken = getCookie(event, REFRESH_COOKIE)
  if (!refreshToken) throw createError({ statusCode: 401, statusMessage: 'Not signed in' })

  // idp().refresh must be single-flight per refresh token (see auth-session.md).
  const pair = await idp().refresh(refreshToken).catch((err: IdpError) => {
    if (!err.status || err.status >= 500 || err.status === 429) {
      // Provider down or throttling: the session is still alive, keep the cookies.
      throw createError({ statusCode: err.status === 429 ? 429 : 503, statusMessage: 'Sign-in service unavailable' })
    }
    clearSession(event)
    throw createError({ statusCode: 401, statusMessage: 'Session expired' })
  })
  setSession(event, pair)
  return (event.context.accessToken = pair.accessToken)
}
```

Add the "token is for this app" check from `auth-session.md` before `setSession` if the provider serves several apps.

## Session refresh on page requests (server/middleware/session.ts)

```ts
export default defineEventHandler(async (event) => {
  if (event.method !== 'GET' || event.path.startsWith('/api/') || event.path.startsWith('/_')) return
  if (!getRequestHeader(event, 'accept')?.includes('text/html')) return
  if (!getCookie(event, REFRESH_COOKIE)) return
  // New cookies go out on the HTML response; failures are left to the page's own calls.
  await requireToken(event).catch(() => {})
})
```

## Cross-site write guard (server/middleware/write-guard.ts)

```ts
const SAFE = new Set(['GET', 'HEAD', 'OPTIONS'])
const MB = 1024 * 1024
const CAPS: [RegExp, number][] = [[/^\/api\/uploads\b/, 20 * MB]]

export default defineEventHandler((event) => {
  if (SAFE.has(event.method)) return
  const path = event.path.split('?')[0] ?? ''
  if (!path.startsWith('/api/')) return

  const site = getRequestHeader(event, 'sec-fetch-site')
  if (site) {
    if (site !== 'same-origin' && site !== 'none') throw createError({ statusCode: 403, statusMessage: 'Cross-site request refused' })
  }
  else {
    const origin = getRequestHeader(event, 'origin')
    let host: string | null = null
    try { host = origin ? new URL(origin).host : null } catch {}
    if (origin && host !== getRequestHost(event, { xForwardedHost: true })) {
      throw createError({ statusCode: 403, statusMessage: 'Cross-site request refused' })
    }
  }

  const length = Number(getRequestHeader(event, 'content-length'))
  const cap = CAPS.find(([re]) => re.test(path))?.[1] ?? 1 * MB
  if (length > cap) throw createError({ statusCode: 413, statusMessage: 'Request body too large' })
})
```

Only pass `xForwardedHost: true` if your reverse proxy sets or overwrites `X-Forwarded-Host`.

## Upstream client with error mapping (server/utils/upstream.ts)

```ts
type Method = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'

export async function upstream<T>(method: Method, path: string, opts: { token?: string, body?: unknown, query?: Record<string, string> } = {}): Promise<T> {
  const { upstreamUrl } = useRuntimeConfig()
  if (!upstreamUrl) throw createError({ statusCode: 503, statusMessage: 'Service not configured' })
  const res = await $fetch.raw<any>(path, {
    baseURL: upstreamUrl,
    method,
    body: opts.body as any,
    query: opts.query,
    headers: opts.token ? { Authorization: `Bearer ${opts.token}` } : {},
    timeout: 8000,
    retry: 0,
  }).catch((err) => {
    const status: number | undefined = err?.response?.status
    if (!status) throw createError({ statusCode: 502, statusMessage: 'Bad gateway' })
    const code = typeof err?.data?.code === 'string' ? err.data.code : undefined
    throw createError({ statusCode: status, statusMessage: 'Upstream error', data: code ? { code } : undefined })
  })
  const body = res._data
  if (res.status === 204 || body == null) return null as T
  return (typeof body === 'object' && 'meta' in body ? body : body.data ?? body) as T
}
```

## Proxy validators (server/utils/proxy.ts)

```ts
import type { H3Event } from 'h3'

const bad = (message: string) => createError({ statusCode: 400, statusMessage: 'Bad request', message })
const SEGMENT = /^[\w.~-]{1,100}$/

/** The `[...path]` param as `/a/b`: plain segments, no dot segments, at most 8. */
export function proxyPath(event: H3Event): string {
  const raw = getRouterParam(event, 'path') ?? ''
  const parts = raw.split('/')
  if (!raw || parts.length > 8 || parts.some(p => !SEGMENT.test(p) || p === '.' || p === '..')) throw bad('Invalid path')
  return `/${parts.join('/')}`
}

/** Allowed query keys only, string values up to 200 characters. */
export function proxyQuery(event: H3Event, allowed: readonly string[]): Record<string, string> {
  const out: Record<string, string> = {}
  for (const [k, v] of Object.entries(getQuery(event))) {
    if (!allowed.includes(k)) throw bad(`Unknown query parameter: ${k.slice(0, 30)}`)
    if (typeof v !== 'string' || v.length > 200) throw bad(`Invalid value for ${k}`)
    out[k] = v
  }
  return out
}
```

Cached public pass-through, validated inside `getKey` so bad input never creates an entry:

```ts
const QUERY = ['q', 'page', 'limit', 'sort'] as const
export default defineCachedEventHandler(
  event => upstream('GET', `/public${proxyPath(event)}`, { query: proxyQuery(event, QUERY) }),
  {
    name: 'public',
    maxAge: 60,
    getKey: (event) => {
      const q = proxyQuery(event, QUERY)
      return `${proxyPath(event)}?${new URLSearchParams(Object.entries(q).sort()).toString()}`
    },
  },
)
```

## `safeRedirect` and `safeUrl` (shared/utils/urls.ts)

```ts
/** A same-site path for post-action navigation, or the fallback. */
export function safeRedirect(value: unknown, fallback = '/'): string {
  if (typeof value !== 'string' || value.length > 512) return fallback
  if (!value.startsWith('/') || value.startsWith('//') || /[\\\u0000-\u001F\u007F]/.test(value)) return fallback
  try {
    const url = new URL(value, 'http://same.invalid')
    return url.origin === 'http://same.invalid' ? url.pathname + url.search + url.hash : fallback
  }
  catch { return fallback }
}

/** An absolute http(s) URL from untrusted data, or null. */
export function safeUrl(value: unknown): string | null {
  if (typeof value !== 'string' || !value) return null
  try {
    const url = new URL(value)
    return url.protocol === 'http:' || url.protocol === 'https:' ? url.href : null
  }
  catch { return null }
}

export const EXTERNAL_REL = 'noopener noreferrer nofollow'
```

These have no Nuxt imports, so a plain test runner can load them. Test `//evil.example`, `/\evil.example`, `javascript:`, `data:`, and a normal path with query and hash.

## Error message map (app/utils/api-error.ts + composable)

```ts
interface FetchErrorLike { statusCode?: number, status?: number, data?: { data?: { code?: unknown } } }

/** i18n key for an API error: per-action override, then code, then status, then generic. */
export function apiErrorKey(err: unknown, has: (key: string) => boolean, overrides: Record<string, string> = {}): string {
  const e = err as FetchErrorLike | undefined
  const status = e?.statusCode ?? e?.status ?? 0
  const code = typeof e?.data?.data?.code === 'string' ? e.data.data.code : undefined
  if (code && overrides[code]) return overrides[code]
  if (overrides[status]) return overrides[status]
  if (code && has(`errors.code.${code}`)) return `errors.code.${code}`
  if (has(`errors.status.${status}`)) return `errors.status.${status}`
  return 'errors.generic'
}
```

```ts
// app/composables/useApiError.ts
export function useApiError() {
  const { t, te } = useI18n()
  return (err: unknown, overrides?: Record<string, string>) => t(apiErrorKey(err, k => te(k), overrides))
}
```

Without i18n, replace `t`/`te` with a lookup in one messages object.

## Baseline security headers (nuxt.config.ts)

```ts
const prod = process.env.NODE_ENV === 'production' // build-time value: allowed in nuxt.config

export default defineNuxtConfig({
  routeRules: {
    '/**': {
      headers: {
        'X-Frame-Options': 'DENY',
        'X-Content-Type-Options': 'nosniff',
        'Referrer-Policy': 'same-origin',
        'Content-Security-Policy': "frame-ancestors 'none'; base-uri 'self'; object-src 'none'; form-action 'self'"
          + (prod ? "; connect-src 'self'" : ''),
        ...(prod ? { 'Strict-Transport-Security': 'max-age=31536000; includeSubDomains' } : {}),
      },
    },
    '/account/**': { headers: { 'X-Robots-Tag': 'noindex' } },
  },
})
```

Add origins to `connect-src` for any third-party endpoint the browser must reach, and drop HSTS here if the reverse proxy already sends it.

## i18n key parity test (tests/i18n-keys.test.ts)

```ts
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { readFileSync } from 'node:fs'

const LOCALES = ['en', 'it']
const load = (code: string) => JSON.parse(readFileSync(new URL(`../i18n/locales/${code}.json`, import.meta.url), 'utf8'))
const flat = (o: Record<string, unknown>, p = ''): [string, unknown][] =>
  Object.entries(o).flatMap(([k, v]) => (v && typeof v === 'object' ? flat(v as Record<string, unknown>, `${p}${k}.`) : [[`${p}${k}`, v]]))

test('every locale has the same non-empty keys', () => {
  const [first, ...rest] = LOCALES.map(c => new Map(flat(load(c))))
  for (const [i, other] of rest.entries()) {
    assert.deepEqual([...other.keys()].sort(), [...first!.keys()].sort(), `${LOCALES[i + 1]} differs from ${LOCALES[0]}`)
  }
  for (const [i, m] of [first!, ...rest].entries()) {
    for (const [k, v] of m) assert.ok(typeof v === 'string' && v.trim(), `${LOCALES[i]}: ${k} is empty`)
  }
})
```
