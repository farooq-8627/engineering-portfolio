# SAC Developers: real-estate showcase and operations platform

**Status:** private repository  
**Role:** architecture, implementation, UI, tests and deployment  
**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Convex, TanStack Table, react-hook-form, Zod, Playwright, Vitest, Biome

## Problem

A real-estate developer needed two things on one database:

- A public project site where buyers can explore a plot map and see live availability.
- An admin panel to manage projects, plots, customers, enquiries, site visits, bookings and payments.

Editing a plot status in admin had to update every open map without a manual refresh or a second sync job.

## Architecture

```text
Public site (/)
  Server Components render static project data
  Client components subscribe to Convex queries
  Interactive SVG plot map + plot overlay

Admin (/admin/*)
  Convex Auth password sign-in, single admin account
  Inline editing and tables
  Convex mutations update documents

Convex
  schema.ts: single source of truth (12 tables)
  queries: one read model per screen
  mutations: one per action, return updated document
  auth, file storage, realtime sync
```

### Plot map model

The map is deliberately simple:

- One uploaded SVG is the visual background (roads, parks, trees, boundary).
- Plot records are rows with status, size, area, facing, corner, road width, price and geometry.
- The renderer draws the SVG base and overlays plot polygons filled by live status color.
- Pan and zoom use `react-zoom-pan-pinch`.
- Hit-testing is a linear pass over plot geometry, which is fine for hundreds of plots.
- A status change in admin re-renders every open map through Convex realtime. No extra client code and no refetch loop.

### Inline editing

Text, number, select and toggle fields save on blur without a Save button. The admin has one account and no customer login. Route protection uses `convexAuthNextjsMiddleware`; admin routes redirect to sign-in when unauthenticated, and the sign-in route redirects to admin when already signed in.

### Data and media

- Server Components render the public shell and static project data.
- Client components use `useQuery` and `useMutation` from Convex.
- Media uploads to Convex file storage and stores the storage ID; URLs resolve through a shared `files.getUrls` query.
- Static public pages revalidate on published-change mutations.

## Testing

- Playwright end-to-end coverage.
- Vitest unit tests.
- Biome lint and format.
- Husky pre-commit checks.

## Trade-offs and decisions

- **Convex over a separate API and database.** Realtime sync, auth, file storage and server functions come from one backend. This removes a sync layer and a second cache.
- **SVG plus overlay, not a GIS engine.** The client draws the map. The app stores plot geometry and colors by status. This is enough for the product and much simpler to operate.
- **Co-located components.** Screen-specific components stay in the route's `_components/` folder until a second feature needs them. Shared folders stay small.
- **Single admin account.** The product has one operator. Customer accounts would add auth and permission surface with no current need.

## Code references

Private repository paths:

- `ARCHITECTURE.md`: stack, directory layout, routing, data flow, module architecture
- `CONVEX.md`: backend conventions
- `DESIGN.md`: component and design conventions
- `PERFORMANCE.md`: rendering and caching rules
- `convex/schema.ts`: data model
- `src/app/(main)/admin/`: admin screens and screen-owned components
- `src/middleware.ts`: auth route gate
- `e2e/`: Playwright tests
