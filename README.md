# Nido: a real estate portal for Cuba

**Live site: [nidocuba.com](https://nidocuba.com/en)** · [See it in my portfolio](https://ernestoagg.github.io/en/#nido)

Nido connects people who sell or rent homes in Cuba with the people looking for them. It is my own product, designed and built end to end, and it is live with over 2,400 properties. This repository is a case study: the source code is private.

## The constraint that shaped it

Many visitors are on slow, high-latency and expensive mobile connections, often with modest phones. Page weight and the number of round trips matter more than server speed, and most of the technical decisions below follow from that.

## Features

- Search by location, operation and filters, with a map view
- Location autocomplete that tolerates missing accents and typos
- Listing pages with responsive photos, favorites and contact with the advertiser
- Step-by-step publishing flow with photo upload
- User dashboard with inquiries and listing statistics
- Real estate agency profiles and team accounts
- Guides and blog, listing reports and a moderation area
- Spanish and English versions

## Architecture

```mermaid
flowchart LR
    B[Browser] --> W["Web app<br/>Next.js, React, Tailwind CSS"]
    W --> A["REST API<br/>NestJS on Fastify"]
    A --> D[("PostgreSQL<br/>Prisma")]
    A --> S[("Object storage<br/>Cloudflare R2")]
    B -- "direct photo upload" --> S
    S -- "optimized images" --> B
    A -. "OpenAPI contract" .-> W
```

Two independent repositories, web and API, share no code. The contract between them is the OpenAPI document.

## Technical decisions

### 1. Hexagonal architecture, module by module
Each business module in the API is split into domain, application, infrastructure and presentation layers, with dependencies pointing inwards. **Why:** business rules can be tested with in-memory doubles, and adapters such as storage or email can be swapped without touching use cases. A dependency linter enforces the boundaries in every change.

### 2. A typed contract generated from the code
The API generates its OpenAPI document and the web app generates its TypeScript types from it. **Why:** a breaking change shows up as a type error instead of a runtime bug, without maintaining a shared package between repositories.

### 3. Photos are processed once and served light
The browser downsizes each photo and uploads it on its own, straight to object storage. A background job produces several widths in AVIF and WebP plus a tiny placeholder. **Why:** photos are most of a page's weight, and uploading them one by one means a dropped connection does not lose the whole batch.

### 4. Maps only when they are needed
A listing page shows a pre-rendered static map, and the interactive map library loads on demand. **Why:** the map library is one of the heaviest pieces of JavaScript in a portal like this, and many visits never interact with it.

### 5. Public pages that do not depend on who is asking
Public pages render without reading the session, so they can be cached and revalidated. Personal elements, such as the favorite button, load afterwards as small client components. Server Components are the default. **Why:** less JavaScript and faster repeat visits on slow networks.

Performance budgets for transferred bytes and initial JavaScript per route are part of the project, and the JavaScript budget is checked in CI.

## Testing and continuous integration

Over 1,100 automated tests across the API and the web app.

- **API:** unit tests with Jest for the use cases, end-to-end tests against a real PostgreSQL database and a dedicated security test suite.
- **Web:** unit and component tests with Vitest and Testing Library, and smoke tests with Playwright.
- **CI (GitHub Actions):** type checking, linting, architecture rules, tests and build on every pull request and push to main. The API pipeline also checks that the published OpenAPI contract is up to date; the web pipeline checks the JavaScript budget.

## Stack

TypeScript, Next.js, React, Tailwind CSS, MapLibre, NestJS, Fastify, Prisma, PostgreSQL, Cloudflare R2, Railway, GitHub Actions.

---

Built by [Ernesto García González](https://ernestoagg.github.io/en/).
