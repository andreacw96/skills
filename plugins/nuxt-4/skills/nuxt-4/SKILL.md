---
name: nuxt-4
description: Conventions for building and reviewing production Nuxt 4 apps as a backend-for-frontend. The browser talks only to Nitro, sessions live in httpOnly cookies refreshed on the server, and SSR never leaks secrets, tokens or another user's data. Use when editing nuxt.config, runtimeConfig, server/api, server/routes or server/middleware handlers, Nitro caching or routeRules, route middleware, useFetch, useAsyncData or $fetch calls, cookies, login or session code, error.vue, i18n, SEO or head tags, and when reviewing Nuxt code. Do not use for a plain Vue SPA without Nuxt, for Nuxt 2 or Nuxt 3-only projects, or for Nuxt 5 (Nitro 3, h3 v2), which is out of scope for this skill.
---

# Nuxt 4

Production rules for Nuxt apps that render on the server and sit in front of one or more backend APIs. This skill does not teach Vue or Nuxt basics; for those, use a Vue skill or the official docs. These are this skill's choices: if the project already does something differently and consistently, follow the project and point out the difference.

## Assumptions

- Nuxt 4 with SSR on Node, Nitro 2, h3 v1, TypeScript, `<script setup>`.
- Nuxt 5 (Nitro 3, h3 v2) is not covered. Do not use its APIs here: `nuxt/server` imports, `event.res.headers`, `event.url`, web `Request`/`Response` handlers. In Nuxt 4, `createError` takes `statusCode` and `statusMessage`.
- `@nuxtjs/i18n` 10 when the app is multilingual.
- Any package manager. Use the one the lockfile says.
- One or more upstream HTTP APIs and, for signed-in apps, an identity provider that issues access and refresh tokens. This skill does not pick either.

Check `package.json` first. If a major version differs, say so before applying version-specific advice.

This skill changes source code and config files. It never changes a deployed environment. When a change needs new env values or a redeploy, tell the user what to set.

## Golden rules

1. **The browser talks only to Nitro.** Upstream URLs, service keys and user tokens live in `server/`. Pages call `/api/...` routes of this app, never an upstream directly.
2. **`runtimeConfig.public` is public.** It ends up in every HTML page. Only put there what you would print in the footer. Server keys get empty defaults in `nuxt.config.ts` and real values from `NUXT_<KEY>` at runtime. `process.env` is only for build-time values inside `nuxt.config.ts`.
3. **Tokens live only in httpOnly cookies.** Never in a JS-readable `useCookie`, `useState`, Pinia, the SSR payload or a route response. Routes return profile fields, never a token.
4. **Refresh on the server.** Refresh in a server middleware on the page request, so the rotated cookie reaches the browser. An upstream that is down or rate-limiting is not an expired session: keep the cookies and answer 503 or 429. Only a refused refresh answers 401 and clears them.
5. **`server/` is the authorization gate.** Route middleware and `definePageMeta` are UX. Every server route checks the session itself, and private data is scoped to the caller there or upstream.
6. **Never an open proxy.** A catch-all `[...path]` route needs a method allow-list, a segment pattern and a query allow-list. Build upstream headers from scratch: never spread or forward the incoming ones.
7. **Cache only what is the same for everyone.** No `swr`, `isr`, `cache`, `prerender` or `defineCachedEventHandler` on output that depends on cookies, auth or user headers. User responses send `Cache-Control: private, no-store`.
8. **Everything in SSR state is in the HTML.** `useState`, Pinia and `useAsyncData` results are serialized into the page. Trim data in the Nitro route; `pick` and `transform` are not a security boundary.
9. **Errors carry a status and a stable code, never upstream text.** The BFF maps upstream failures to a status plus `data.code`. The UI picks its message from a local map by code, then status. `error.vue` shows copy chosen by status only.
10. **Validate at the handler boundary.** Use `readValidatedBody`, `getValidatedQuery` and `getValidatedRouterParams`. State changes use POST, PUT, PATCH or DELETE with a JSON body and pass a cross-site write guard.
11. **Untrusted URLs and HTML go through one gate.** `safeUrl` for `href`/`src`, `safeRedirect` for `?redirect=`, server-side sanitizing before any `v-html`.
12. **Key data by every input.** A `useFetch`/`useAsyncData` key includes each value the request depends on, locale included. In SSR, use `useFetch` or `useRequestFetch()` so the request's cookies are forwarded.
13. **A public page is not done until it is indexable, translated and accessible.** Own title and description, absolute canonical and `og:image`, `noindex` on private, legal-only and non-production pages. Every string in every locale, `<html lang>` set (in `error.vue` too). Skip link, exactly one `<main>`, focus moved on route change, visible focus, keyboard and contrast checked in every theme. Details in `references/i18n-seo-a11y.md`.

## Procedures

### Add a BFF route

1. Put the upstream client in `server/utils/<upstream>.ts`: base URL from `useRuntimeConfig(event)`, a timeout, `retry: 0`, envelope unwrapped, errors mapped as in `references/bff.md`.
2. Create `server/api/<path>.<method>.ts`. Validate params, query and body first.
3. If the route is private, get the token with `requireToken(event)` (`references/auth-session.md`) and send `Cache-Control: private, no-store`.
4. Return only the fields the page renders.
5. Public reads that are the same for everyone can use `defineCachedEventHandler` with an explicit `getKey` that validates input before the lookup.
6. Login, signup, reset, 2FA, export and delete routes get a per-IP rate limit.

### Add a protected page

1. Add `definePageMeta({ middleware: 'auth' })`. The middleware sends 401 to login with `?redirect=`; any other status shows the error page.
2. Load data with `useFetch` or `useAsyncData` and a key that includes the route params.
3. After a mutation with `$fetch`, call `refreshNuxtData(key)` instead of patching local copies.
4. Exclude the page from the sitemap and analytics, and add `noindex`.

### Add a public page

1. `definePageMeta`, then one SEO call with a title, a description, an absolute canonical URL and an absolute `og:image`.
2. Every string goes into every locale file. Internal links use `useLocalePath()`.
3. A slow upstream hides its section instead of failing the page.

### Add a config value

1. Server-only: add it to `runtimeConfig` with an empty default and a comment naming `NUXT_<KEY>`.
2. Public: add it under `public` only if it is safe in page source.
3. Fail closed: if a required server value is empty, the route answers 503.

### Verify

- Run `nuxt typecheck` (needs `vue-tsc` and `typescript` as dev dependencies) and the build.
- After a build, search `.output/public` for each secret's value or env name to confirm none shipped. Any match is a `[critical]` finding.
- Check visible changes in every locale, every theme and on a mobile width.

## Review checklist

Report findings in severity order: `[critical]`, then `[high]`, then `[medium]`.

- [ ] `[critical]` No secret, internal URL or token in `runtimeConfig.public`, a route response, `useState`, Pinia or a readable cookie.
- [ ] `[critical]` Every private server route checks the session and scopes data to the caller; page middleware is not the only check.
- [ ] `[critical]` No cache, `swr`, `isr` or prerender on cookie- or user-dependent output.
- [ ] `[critical]` Catch-all proxies validate method, path segments and query keys; no incoming headers forwarded upstream.
- [ ] `[critical]` `?redirect=` and upstream URLs pass `safeRedirect` / `safeUrl`; no `v-html` on unsanitized data or translated messages.
- [ ] `[high]` Session cookies are `httpOnly`, `secure` in production, `sameSite: 'lax'` or stricter, `path: '/'`.
- [ ] `[high]` Cookie-authenticated mutations pass a `Sec-Fetch-Site` / `Origin` check.
- [ ] `[high]` A down identity provider keeps the session (503); only a refused refresh signs out.
- [ ] `[high]` Server routes trim upstream data to what the page renders.
- [ ] `[high]` Auth routes are rate-limited by a client IP taken from a trusted proxy header.
- [ ] `[high]` No upstream error message reaches the UI; `error.vue` is status-driven.
- [ ] `[high]` Public pages have their own title and description, absolute canonical and `og:image`; private and non-production pages are `noindex`.
- [ ] `[high]` Every locale file has the same keys; `<html lang>`, `hreflang` and `og:locale` come from `useLocaleHead()`, in `error.vue` too.
- [ ] `[high]` Skip link, exactly one `<main>`, focus moved on route change, visible focus and keyboard access.
- [ ] `[medium]` `useFetch`/`useAsyncData` keys cover every input, locale included; no setup-time `$fetch` for first-render data.
- [ ] `[medium]` Security headers are set (`references/security.md`).
- [ ] `[medium]` No `process.env` outside `nuxt.config.ts`; outgoing calls have a timeout.

## References

Load a reference only when the task touches its area.

| File | Load when |
|---|---|
| `references/bff.md` | Writing server routes, upstream clients, error mapping, proxies, Nitro caching, rate limits |
| `references/auth-session.md` | Login, logout, refresh, session cookies, OAuth callbacks, the client auth state, auth middleware |
| `references/security.md` | Security headers, CSRF, payload leaks, `v-html`, redirects, header forwarding, logging, or any security review |
| `references/data-fetching.md` | `useFetch`, `useAsyncData`, keys, SSR cookies, mutations, `callOnce`, Pinia vs `useState` |
| `references/i18n-seo-a11y.md` | Locales, head tags, sitemap, robots, OG images, accessibility, fonts, motion, analytics |
| `references/snippets.md` | The project lacks a piece and needs ready code: `requireToken`, session middleware, write guard, proxy validators, `safeRedirect`, `safeUrl`, headers block, error-message map |
