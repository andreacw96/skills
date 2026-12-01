# Sessions with httpOnly cookies

Implements golden rules 3, 4 and 5. Code for `requireToken` and the session middleware is in `snippets.md`.

## Cookies

- Two cookies: a short-lived access token and a long-lived refresh token. Set both only from `server/`.
- Flags: `httpOnly: true`, `secure: !import.meta.dev`, `sameSite: 'lax'`, `path: '/'`, no `domain`. Use `'strict'` only if no flow arrives from another site, such as an OAuth callback or an email link that must land signed in.
- Consider the `__Host-` name prefix in production. It makes the browser refuse the cookie unless it is `Secure`, has `Path=/` and has no `Domain`. Use a plain name in dev, where cookies are not `Secure`.
- `maxAge`: about the token's own lifetime. The access cookie can outlive the token slightly, since an expired token is refreshed anyway.
- Short-lived flow state (OAuth `state`, a pending 2FA token, a link ticket) gets its own httpOnly cookie with a lifetime of minutes. Delete it once used.

## Server side

- `requireToken(event)` returns a valid access token or throws:
  - A cookie that is valid for 30 more seconds and belongs to this app is returned as is.
  - Otherwise it refreshes. The result is memoized on `event.context`, so every upstream call in one request shares one refresh.
  - No refresh cookie: 401.
  - Identity provider unreachable, 5xx or 429: throw that status and keep the cookies.
  - Refresh refused: clear the cookies and throw 401.
- Refresh tokens that rotate on every use need single-flight per token. Parallel requests that arrive with the same old token must get the same new pair. Keep a short in-memory map from old token to the pending or settled result. Size its lifetime in minutes, not seconds, because a page can fire several calls before the browser stores the new cookie.
- Reading claims from your own httpOnly cookie without verifying the signature is acceptable only for display and expiry checks. The upstream must verify the token on every call. If the BFF itself authorizes on claims, verify the signature against the provider's JWKS.
- Check the token is for this app (audience, client or tenant claim) before setting cookies. Close any session you won't use: a token pair you drop stays valid upstream until it expires.
- On login, revoke the previous session in the cookie before setting the new one.
- Logout revokes upstream, then clears every session cookie. It never fails because the upstream is down.

## Refresh on the page request

During SSR, `Set-Cookie` headers from internal `/api` calls made by `useFetch` never reach the browser. If such a call rotates the refresh token, the browser keeps the old one and the next request replays it. Many providers then revoke the whole token family.

So refresh in a server middleware on the page request itself:

1. Only for GET requests that accept `text/html`, carry a refresh cookie, and are not API or asset paths.
2. Call `requireToken(event)` and swallow errors. The page's own calls report 401 or 503.
3. The new cookies go out on the HTML response, and the internal calls in the same render reuse the result.

## Client state

- One composable, for example `useAuth()`, backed by `useState('auth-user')` that holds profile fields only. `undefined` means not asked yet; `null` means signed out.
- Load it through `useAsyncData('auth-user', ...)`. Components rendered in parallel during SSR then share one `/api/auth/me` call.
- Fetch with `useRequestFetch()` so SSR forwards the cookie.
- Only 401 means signed out. Throw any other status so the error page shows "service unavailable" instead of a login form.
- Logout: `POST /api/auth/logout`, set the user to `null`, call `clearNuxtData()` so the next account doesn't see cached data, then navigate home.
- After an action that revokes every session upstream (password change, 2FA change, account deletion), do the same and show a one-time message on the next page.
- Don't replace the global `$fetch` to catch 401s. Handle them in the auth middleware and in the composable that made the call.

## Route middleware

- `app/middleware/auth.ts` loads the user if it is `undefined`, then redirects a signed-out visitor to login with `?redirect=<to.fullPath>`.
- A status other than 401 while loading the user aborts with that status (`abortNavigation(createError(...))`). It does not redirect.
- Extra gates (terms, onboarding) run after the user check. Skip them for the pages that resolve them and for account settings, so the user can always sign out or delete the account.
- This middleware is UX. The server routes behind the page check the session again.

## OAuth and email links

- The server builds the provider URL, puts a random `state` plus the post-login target in an httpOnly cookie, and redirects. The callback compares `state` before anything else, which prevents login CSRF.
- Keep the provider's internal and public base URLs as two config values. The browser only ever sees the public one.
- The post-login target goes through `safeRedirect`.
- Pages opened from an email link with a one-time token remove it from the URL with `router.replace` before any other call, set `referrer: no-referrer`, and are excluded from analytics and the sitemap.
