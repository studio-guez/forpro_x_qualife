# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is the Nuxt 3 SSR frontend for "Les rendez-vous des formateur·rices d'apprenti·es" (rendezvousdesformateurs.ch), a single-page event listing for Fondation ForPro and Fondation Qualife in Geneva. All user-facing copy is French and uses inclusive writing (formateur·rices, apprenti·es). Keep that style.

Content comes from a headless Kirby CMS in the sibling repo `../forpro_x_qualife.cms`; in production it runs at cms.rendezvousdesformateurs.ch.

## Commands

Development runs in Docker (Node 24), so no local Node is needed.

```bash
cp .env.example .env                        # NUXT_API_URL=http://cms-app (internal), NUXT_API_PUBLIC_URL (browser-facing)
docker-compose up                           # dev server with hot reload: http://localhost:3000
docker-compose exec dev npm run build       # production build; `prebuild` runs `nuxt cleanup` first
docker-compose --profile production up app  # production SSR server: http://localhost:3001
docker-compose exec dev npm audit
```

Outside Docker, use `npm run dev`, `npm run build` and `npm run preview`.

There are no tests, linter or type-check scripts.

`docker-compose.yml` joins the **external** network `forpro_shared`, and the CMS repo's compose file is what creates it. Start the CMS first, or run `docker network create forpro_shared`. Otherwise `docker-compose up` fails.

`nuxt.config.ts` reads `process.env` at build time. At runtime you override the values through Nuxt's naming convention, for example `NUXT_PUBLIC_API_URL` and `NUXT_PUBLIC_API_PUBLIC_URL`.

## Architecture

The whole site is [pages/index.vue](pages/index.vue). Data flows like this:

1. The page calls `useFetch('/api/CMS_KQLRequest')`, with a KQL (Kirby Query Language) query object as the POST body.
2. [server/api/CMS_KQLRequest.ts](server/api/CMS_KQLRequest.ts) is a generic proxy. It forwards the body unchanged to `${apiUrl}/api/query` on the CMS. To fetch a new field, edit the query in the page; the server route stays as it is.
3. In the JSON response, the proxy replaces every occurrence of `apiUrl` (the internal Docker hostname) with `apiPublicUrl`, so file and image URLs resolve in the browser.
4. Each child page of the CMS site (`site.children()`) is one event. The page compares `datetime` with the current date to split events into "au Programme" (upcoming) and "Archives" (past, grouped by year).

[server/routes/llms.txt.ts](server/routes/llms.txt.ts) serves `/llms.txt`. It runs its own KQL query directly against the CMS and builds Markdown with hard-coded French copy. If the CMS can't be reached, it still serves the page without events.

SEO is split across two places:

- [nuxt.config.ts](nuxt.config.ts) holds the static meta tags and JSON-LD (WebSite, Organization, WebPage).
- `useHead` in `pages/index.vue` generates one `Event` JSON-LD entry per event.

The sitemap comes from `@nuxtjs/sitemap`, which uses `site.url`.

### Adding or renaming an event field

An event field is defined in three places, and all three must match:

- the CMS blueprint `../forpro_x_qualife.cms/site/blueprints/pages/default.yml`
- the KQL query and the `fetchedEvent` type in `pages/index.vue`
- the KQL query and the `KQLEvent` type in `server/routes/llms.txt.ts`

Site-wide fields (intro, information blocks, header images) come from `site/blueprints/site.yml` in the CMS.

### Gotchas

- KQL returns Kirby toggle fields as the strings `'true'` and `'false'`, not booleans. The `registration` toggle is `'false'` when an event is full ("Complet").
- Both server routes read `config.apiAuthEmail` and `config.apiAuthPassword`, but `nuxt.config.ts` declares the keys as `secret_API_AUTH_EMAIL` and `secret_API_AUTH_PASSWORD`. As a result the Basic auth header is `undefined:undefined`. This works only because the CMS turns off auth (`kql.auth: false`, `api.basicAuth: false`). Fix the key names before enabling auth on the CMS.
- `composable/` (singular) and `shared/` are not auto-imported. Import from them explicitly, for example `~/composable/cms_api` and `~/shared/date_formatter`.
- Global styles live in `assets/_main.scss`: the `--app-color--*` variables, the `.app-button*` classes and the Jungka font. Components use scoped SCSS with BEM-style `v-<component>__<element>` class names.

## Git

Work happens on `preprod` and is merged into `main` through pull requests.
