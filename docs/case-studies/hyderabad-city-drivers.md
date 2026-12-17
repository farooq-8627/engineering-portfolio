# Hyderabad City Drivers: driver booking and dispatch platform

**Status:** private repository, live at hyderabadcitydrivers.com  
**Role:** full-stack implementation, admin CRM, deployment and support  
**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Firebase / Firestore, Maps, MSG91 SMS, Zod, React Hook Form, TanStack Query

## Problem

Customers needed to book a driver with a clear fare estimate and location picker. The operator needed a dispatch view to manage driver availability, assign drivers, track booking status and send SMS updates.

## What I built

### Customer booking

- Live map picker with Leaflet / React Leaflet.
- Dynamic fare estimate based on trip type and distance.
- Coupons and outstation / tourist packages.
- Booking form with Zod validation and React Hook Form.
- Booking status lifecycle and customer booking history.
- WhatsApp redirection logic and booking schedule fixes.

### Admin dispatch CRM

- Driver availability and assignment.
- Booking status lifecycle with audit-friendly transitions.
- Search and filters over bookings and drivers.
- Reports and summaries.
- SMS alerts through MSG91.
- Auth checks and Firestore security rules.

### Data and platform

- Firestore collections for bookings, drivers, customers and settings.
- Firebase security rules and indexes checked into the repository.
- Next.js App Router with server and client components.
- TanStack Query for client data fetching and cache invalidation.
- Responsive UI built from shadcn-style primitives and Tailwind tokens.

## Trade-offs and decisions

- **Firestore over a relational database.** Booking reads and writes are document-shaped and the realtime listener model fits the dispatch screen. The trade-off is weaker relational constraints, so validation and security rules carry more weight.
- **Maps in the client, fare logic in code.** The fare estimate is deterministic and does not depend on a model.
- **SMS for status updates.** SMS works for customers without an app or email habit. The provider sits behind a small server boundary so it can be replaced.
- **Single operator admin.** The dispatch UI is built for the team running the service, not for a multi-tenant SaaS.

## Code references

Private repository paths:

- `src/app/`: customer and admin routes
- `src/components/`: UI and booking components
- `src/lib/`: fare, booking and helper logic
- `firestore.rules`, `firestore.indexes.json`: security rules and indexes
- `scripts/`: operational scripts
- `FIREBASE_SETUP.md`: Firebase setup notes
