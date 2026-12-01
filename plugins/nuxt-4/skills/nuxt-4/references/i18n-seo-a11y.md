# i18n, SEO, accessibility and front-end details

Production details for public pages. Implements golden rule 13, the "Add a public page" procedure and its `[high]` checklist items.

## i18n (`@nuxtjs/i18n` 10)

- `strategy: 'prefix_except_default'` for public sites. Choose the default locale by audience. Use `no_prefix` only for apps with no indexable URLs.
- Locale objects use `language` with a BCP 47 tag (`'en-US'`, `'it-IT'`). It drives `<html lang>`, `hreflang` and `og:locale`. Don't use the old `iso` key.
- Set `baseUrl` to the public origin, overridable per environment, so `hreflang` and canonical links are absolute.
- Browser language detection: `detectBrowserLanguage: { useCookie: true, redirectOn: 'root', fallbackLocale: <default> }`. Only the first visit to the home redirects. Deep links never move, and the cookie keeps the choice. Don't set `alwaysRedirect`.
- Crawlers should see the default locale at `/`. A tiny server middleware can drop `accept-language` for known bot user agents.
- Call `useLocaleHead()` in `app.vue` and apply its `htmlAttrs`, `link` and `meta` with `useHead`. Do the same in `error.vue`, which renders outside `app.vue`. Its SEO tags are on by default in v10.
- Every key exists in every locale file. A test that compares the key sets of all files, and fails on empty strings, catches the silent fallbacks.
- Split big catalogs into one file per feature per locale (`files: [...]`).
- Internal links use `useLocalePath()` or `<NuxtLinkLocale>`. Never hand-write a `/en/` prefix.
- Server redirects that land on a page (OAuth callback, email link) keep the locale the visitor started in: read it from the path prefix or the i18n cookie.
- Never render messages with `v-html`, and keep `compilation.strictMessage` on (see `security.md`).

## SEO

- Set `site: { url, name }` and `app.head.titleTemplate` (`'%s · Name'`) in config.
- Use one app composable, such as `useSeo({ title, description, path, image })`, that sets the title, description, canonical, `og:*` and `twitter:*`, with absolute URLs built from the public origin. Pages call it right after `definePageMeta`.
- Every indexable page has its own title and description.
- OG images: a static file in `public/og/` for fixed pages, a generated image for data-driven pages. If the generator signs its URLs, keep the signing secret stable across deploys, or crawlers hold broken links.
- Sitemap: static routes from the pages or the i18n `pages` map, dynamic ones from a server source. Leave out private areas, auth pages and pages with tokens.
- `noindex`: error pages (`useSeoMeta({ robots: 'noindex' })`), private areas and token pages (`X-Robots-Tag` in `routeRules` headers). Put `noindex` on everything in internal tools and non-production environments.
- JSON-LD: build a typed object and pass it through `useHead` with `JSON.stringify`, or use a schema.org module if installed. Never hand-write JSON strings in templates.
- Favicons: `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`. Without a real `.ico`, `/favicon.ico` requests get the Nuxt fallback.

## Accessibility

- A skip link is the first focusable element, pointing at `#main`.
- Exactly one `<main id="main" tabindex="-1">` per page, in the layout. Pages don't add another.
- Add `<NuxtRouteAnnouncer />` to `app.vue`. If the title template adds a site suffix, strip it from the announced message.
- On a client-side path change, move focus to `#main` (a `page:finish` hook). Query-only and hash changes keep focus where it is.
- Focus is visible. Contrast is checked in every theme. Menus and dialogs close with Esc and return focus to their trigger.
- For dense UIs (tables, long forms, dialogs, date pickers), a UI kit's tested keyboard and ARIA behavior beats hand-rolled components. Use one kit per app, themed from your design tokens. Skip the kit on brand-driven marketing sites.

## Styling and fonts

- Design tokens live in one CSS file as custom properties. Components use `var(--token)`, never raw color values. A new token is defined for every theme.
- With two themes, follow the OS. If there is a toggle, store the choice in a cookie (for example `@nuxtjs/color-mode` with `storage: 'cookie'`) so SSR renders the right theme without a flash. Never use `localStorage` for it.
- Self-host fonts at build time, with only the weights and subsets in use. Keep `.woff2` files out of Vite's data-URI inlining (`build.assetsInlineLimit`), or small subsets end up in every page's HTML.
- Use one icon set per app.

## Motion

- CSS transitions first. Use a JS animation library only for effects CSS can't do, and give it its own chunk so pages without motion don't download it.
- Wrap the library in one helper that runs after mount, honors `prefers-reduced-motion`, scopes to a root element and reverts everything on unmount.
- Never hide the LCP element (hero image, page title) until JS runs: no initial `opacity: 0` on it. Animate transform or blur only.
- Page and view transitions also respect reduced motion.

## Build and deploy

- `nitro.compressPublicAssets: true`.
- Docker: multi-stage build with a frozen lockfile. The final stage copies only `.output/`, runs as a non-root user and starts `node server/index.mjs`. No `node_modules` or source in the image.
- Fully static sites (`nuxt generate`) don't need a Node server. The static server sets the security headers and caches `/_nuxt/` hashed files as immutable.
- CI runs install with a frozen lockfile, tests, `nuxt typecheck` and the build on every push.
- Tests target pure logic in `shared/utils` and `server/utils`: redirect checks, URL gates, error mapping, i18n key parity. Write those files without Nuxt auto-imports so a plain test runner can load them.
