# Itqan Al Amal: bilingual Arabic and English corporate site

**Status:** private repository  
**Role:** implementation, CMS modeling, i18n, performance and testing  
**Stack:** Next.js, React, TypeScript, Payload CMS, MongoDB Atlas, Tailwind CSS, Playwright, Docker, Vercel

## Problem

The site needed to serve Arabic and English readers with proper RTL support, a CMS the team could edit, and predictable rendering for every locale. The default Payload website template needed translation safety, locale-aware static generation and performance work.

## What I built

### Bilingual content and RTL

- Payload CMS collections and globals with localized content.
- Arabic and English routes generated per locale.
- RTL layout support at the component and page level.
- Translation safety guards so missing or unsafe translations fail visibly instead of rendering broken copy.
- Content blocks configured from the admin with a background selector and a small `bgMap` pattern, so editors choose light, muted or dark without touching components.

### Rendering and performance

- `generateStaticParams` for the homepage so all locales are pre-built.
- Vercel functions colocated with MongoDB Atlas in Mumbai to reduce database round-trip latency.
- On-demand revalidation and preview wiring from the Payload template kept intact.
- Next.js metadata, sitemap and redirects configured for both locales.

### Design system

- Layout primitives (`Section`, `Container`, `Stack`, `Split`, `Grid`, `Cluster`) instead of ad-hoc flex wrappers.
- Colours from design tokens only, no hardcoded hex values in components.
- A small animation vocabulary: fade-up, scale-in and scroll bounce. No parallax or decorative motion.
- Section background rhythm: background, muted, primary.

## Testing and delivery

- Playwright configuration for end-to-end checks.
- Docker and docker-compose setup for local and production runs.
- ESLint and Prettier configuration.
- Environment example file with no secrets committed.

## Trade-offs and decisions

- **Payload CMS over a custom admin.** The team edits pages, posts and blocks. Payload gives auth, access control, drafts, live preview and localization from one Next.js-native backend.
- **Static locale routes over client-side translation.** Pre-built locale pages are faster and better for SEO.
- **MongoDB Atlas colocated with Vercel functions.** The database round trip was the main latency source. Moving functions close to Atlas removed it.
- **Translation safety guards.** Missing translations should fail in CI or render a clear fallback, not silently show English in an Arabic page.

## Code references

Private repository paths:

- `AGENTS.md`: Payload and design system rules
- `TRANSLATION_QUICKSTART.md`: translation workflow
- `messages/`: locale messages
- `src/blocks/`: Payload blocks and components
- `next.config.js`, `redirects.js`, `next-sitemap.config.cjs`: routing, redirects and SEO
- `playwright.config.ts`: end-to-end setup
- `Dockerfile`, `docker-compose.yml`: container setup
