<p align="center">
  <img src="https://raw.githubusercontent.com/andreacw96/skills/main/plugins/nuxt-4/docs/brand/banner.png" width="500" alt="nuxt-4, a Claude Code plugin" />
</p>

# nuxt-4

A Claude Code skill for building and reviewing production Nuxt 4 apps that sit in front of one or more APIs. It makes Nitro the only thing the browser talks to: server routes hold the upstream URLs and keys, sessions live in httpOnly cookies refreshed on the server, and nothing private ends up in the SSR payload.

It is not a Nuxt tutorial. Strong models already know `useFetch` and Vue. They don't reliably know where a token leaks into the HTML, why a cached page can serve one user's data to another, or why a rotated refresh token gets lost during SSR. Those are the rules this skill adds and checks for in reviews.

## Install

In Claude Code:

```
/plugin marketplace add andreacw96/skills
/plugin install nuxt-4@andreacw96-skills
```

With the [skills CLI](https://github.com/vercel-labs/skills), which also works with other agents (Cursor, Codex, and more):

```bash
npx skills add andreacw96/skills --skill nuxt-4
```

To install it without any tool, copy the skill folder by hand:

```bash
git clone https://github.com/andreacw96/skills /tmp/andreacw96-skills && mkdir -p ~/.claude/skills && cp -r /tmp/andreacw96-skills/plugins/nuxt-4/skills/nuxt-4 ~/.claude/skills/
```

## Use

The skill loads on its own when you work on a Nuxt 4 app: `nuxt.config`, `runtimeConfig`, server routes and middleware, Nitro caching, `useFetch`/`useAsyncData`, login and cookies, error pages, i18n or SEO, or when you ask for a review. As a slash command it is `/nuxt-4:nuxt-4` when installed as a plugin and `/nuxt-4` when copied by hand.

Then work as usual, for example: *"Add a server route that lists the signed-in user's orders."* or *"Review the auth flow."*

It stays out of the way on plain Vue SPAs, on Nuxt 2 and Nuxt 3-only projects, and on Nuxt 5.

## How it works

`SKILL.md` is short: golden rules, procedures for common changes, a verify step and a review checklist. Detail lives in reference files that Claude loads only when the task needs them.

| Reference | Covers |
|-----------|--------|
| `bff.md` | Server route layout, upstream clients, error mapping, catch-all proxy rules, caching public reads, validation, cross-site write guard, rate limits |
| `auth-session.md` | Cookie flags, server-side refresh and token rotation, refresh on page requests, client auth state, route middleware, OAuth state, email links |
| `security.md` | Config and secrets, SSR payload leaks, caching vs personalization, authorization, CSRF, security headers and CSP, `v-html`, redirects, header forwarding, client IP, logging, analytics |
| `data-fetching.md` | Keys, cookies in SSR, first render vs mutations, `callOnce`, error handling in pages, `useState` vs Pinia |
| `i18n-seo-a11y.md` | `@nuxtjs/i18n` setup, SEO composable, sitemap and robots, accessibility, fonts and themes, motion, build and deploy |
| `snippets.md` | Ready code: `requireToken`, session middleware, write guard, upstream client, proxy validators, `safeRedirect`, `safeUrl`, error-message map, headers block, i18n parity test |

These are one opinionated set of conventions. When a project already does something differently and consistently, Claude follows the project and points out the difference.

## Compatibility

Written for Nuxt 4 with SSR on Node, Nitro 2, h3 v1 and `@nuxtjs/i18n` 10. Works with any package manager. Nuxt 5 (Nitro 3, h3 v2) is out of scope: its server APIs differ. For Vue and Nuxt basics, use a general Vue or Nuxt skill alongside this one.

## License

MIT.
