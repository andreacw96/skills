# Data fetching and state

Implements golden rules 8 and 12.

## Keys

- Every `useAsyncData` call gets an explicit key. `useFetch` builds one from the URL and options. Pass `key` yourself when two calls to the same URL must stay separate, or when the URL is built inside a function.
- The key changes whenever an input changes: route params, query, locale, the signed-in user. Use a getter key, `useAsyncData(() => \`item:${id.value}\`, ...)`, or pass reactive `query` to `useFetch`. A fixed string key over reactive inputs serves the first result to every later input.
- Calls that share a key share their data. They must use the same `pick`, `transform` and `default`, or the first caller decides the shape for all of them.
- If the response depends on the language, put the locale in the query or the key.

## SSR and cookies

- During SSR, the global `$fetch` to a relative `/api` path makes an internal call without the browser's cookies, so the page renders as anonymous. `useFetch` forwards them. In `useAsyncData`, composables and route middleware, use `const fetcher = useRequestFetch()`.
- `useRequestHeaders()` with no list includes the cookie. Never pass its result to a call that leaves your server.

## First render vs later calls

- Data the first render needs comes from `useFetch`/`useAsyncData` in `setup`. A bare `await $fetch` in `setup` runs on the server and again on hydration, and its result is not in the payload.
- Event handlers and mutations use `$fetch`. After a mutation, call `refreshNuxtData(key)` (or the `refresh` the composable returned) instead of patching a local copy.
- One-off side effects that must not repeat on hydration (seeding a store, one analytics call per render) use `callOnce`.
- Independent calls in one page run in parallel with `Promise.all([useFetch(a), useFetch(b)])`.
- A call whose failure should not break the page sets a `default` and the template handles the empty state. Decide per call which failures are fatal. A public page that renders without its data still answers 503 to crawlers if the main content is missing.
- Use `useLazyFetch` or `lazy: true` only when the page has a real loading state for that block.

## Errors in pages

- Read the status and the stable code from the error (`snippets.md`, `apiErrorKey`). Never show `error.message`.
- A 404 for the page's main resource throws `createError({ statusCode: 404, statusMessage: 'Not found', fatal: true })` so `error.vue` renders with the right status.

## State: `useState` first

- Shared client state (current user profile, theme, a flag) goes in `useState` behind a composable that exposes actions. It is SSR-safe and needs no dependency.
- Use Pinia when the state is a domain of its own: several writers, actions with logic, devtools or persistence needs. Write setup stores (`defineStore('cart', () => { ... })`), one per domain, in `app/stores/`.
- Neither holds server data that `useAsyncData` already caches. Nuxt's data cache is the server-state cache; stores hold client state.
- Neither holds tokens.
- Keys of `useState` are global. Prefix them by feature (`auth-user`, `cart-items`).
- Clear user-specific state and data on logout: reset the states and call `clearNuxtData()`.
