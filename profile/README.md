# BetterLucenaCity

![Better Lucena City](../assets/better-lucena-city-branding.png)

**Transparent. Accessible. Para sa mamamayan.**

BetterLucenaCity is a community-driven platform that makes Lucena City's government information and public services more accessible, transparent, and easy to navigate.

Non-partisan. Facts-first. Built in the spirit of _bayanihan_.

> **Notice:** This repository has moved from `RyannKim327/BetterLucenaCity` to the [Better Lucena City GitHub organization](https://github.com/Better-Lucena-City/BetterLucenaCity). The project may also be moved from the current Next.js stack to **Rust (Axum) + ReactJS**, which is currently in [Draft PR #40](https://github.com/Better-Lucena-City/BetterLucenaCity/pull/40).

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Design Philosophy](#design-philosophy)
- [Project Structure](#project-structure-high-level)
- [Getting Started](#getting-started)
- [Data Sources](#data-sources)
- [Contributing](#contributing)
- [License](#license)

## Logo Development

[The Logo is developed with figma](https://www.figma.com/design/Y3hn9jY0V5M7VaGOIE3QWO/Better-Lucena-City-Logo?node-id=0-1&m=dev&t=ztF4642Hx8EHXm4b-1)

## Features

- **Services directory** — LGU services with requirements, fees, and office locations
- **Transparency dashboard** — budget and project data surfaced from public sources
- **Ordinances & legal documents** — searchable local legislation
- **Announcements** — city advisories and bulletins
- **Live civic data** — server-proxied feeds for weather (Open-Meteo), earthquakes (Phivolcs), and DPWH infrastructure projects
- **Interactive map** — Leaflet map of Lucena City with boundary data
- **Contributor portal** — authenticated community member profiles with role-based access
- **User management & moderation** — role-based contributor profiles and moderation

## Tech Stack

- [Next.js](https://nextjs.org) 16+ (App Router) · React 19 · TypeScript
- Tailwind CSS v4 with a minimalist Material Design 3-inspired design system
- Leaflet / react-leaflet for mapping
- Supabase (Postgres + Auth) for contributor profiles
- Server Components by default; live data fetched server-side with `revalidate` caching

> **Planned migration:** The project is exploring a move to **Rust (Axum) + ReactJS** (see [Draft PR #40](https://github.com/Better-Lucena-City/BetterLucenaCity/pull/40)). The stack above reflects the current implementation.

## Design Philosophy

BetterLucenaCity is built around a few civic-minded principles:

- **Minimalist Material Design 3 (Material You).** Clean surfaces, ample whitespace, restrained color, and purposeful motion. A deep teal/forest green primary with warm amber secondary reflects Lucena City's identity.
- **Accessible by default.** Clear typographic hierarchy, high contrast, and keyboard-friendly components so the platform works for every citizen.
- **Server-first, light on the client.** Server Components do the heavy lifting; only interactive pieces (maps, live feeds, forms) are Client Components to keep pages fast and resilient.
- **Facts-first, never invented data.** Government details, hotlines, and records are verified before publishing. Where verified values are unavailable, placeholders are clearly marked rather than guessed.
- **Bayanihan over partisanship.** The project is non-partisan and community-driven, designed to invite contribution while maintaining data accuracy and accountability.

## Project Structure (high level)

The current codebase is a Next.js App Router project. Key areas include:

- `src/app/` — pages and API route handlers (public pages, contribute/admin/maintainer flows, live data proxies)
- `src/components/` — UI, layout, map, live data, and transparency components
- `src/lib/` — data, external source clients, Supabase helpers, and role/permission logic
- `public/` — logos, seals, and PWA assets
- `supabase/migrations/` — SQL schema, RLS policies, and triggers

> Note: Structure and implementation details may change as the project evolves (including the planned Rust Axum + ReactJS migration).

## Getting Started

```bash
git clone https://github.com/Better-Lucena-City/BetterLucenaCity.git
cd BetterLucenaCity
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other Scripts

```bash
npm run build   # production build
npm run start   # serve the production build
npm run lint    # eslint
npm run gh-test # eslint + next build (run before pushing)
```

> **Note:** If you plan to work on features that use authentication or contributor data, you'll also need to configure Supabase and apply the SQL migrations in `supabase/migrations/`. See the project docs/source for the required environment variables.

## Data Sources

External data is proxied through our own route handlers with attribution included:

| Feed                    | Source                                  |
| ----------------------- | --------------------------------------- |
| Weather                 | Open-Meteo                              |
| Earthquakes             | earthquakeapi.forestparty223            |
| Infrastructure projects | DPWH Infrastructure Transparency Portal |

Official service details, hotline numbers, and records are verified before publishing. Placeholders are clearly marked when verified values are unavailable — never invent government data.

## Contributing

Salamat sa pag-contribute! See [CONTRIBUTING.md](../CONTRIBUTING.md) for how to get started, our code style rules, and data accuracy guidelines.

> **Beyond code:** This project lives on trustworthy public information. You can contribute by **gathering, verifying, validating, and sharing** data — no coding needed. Anyone is welcome to submit a report via [`/contribute`](/contribute) **as long as it is valid, from a reliable source, and includes supporting documents** (link, PDF, photo, or reference no.) whenever possible.

- **Data & transparency reports** — submit via the private in-app `/contribute` form (sign-in required) — **do not use GitHub Issues** for data. See [CONTRIBUTING.md — Contributing Data & Reports](../CONTRIBUTING.md#contributing-data--reports-no-code-needed).
- **Corrections & large datasets → private 3-way discussion on the website (not GitHub)** — these submissions open a private thread between the **Source** (you), the **Data Validator**, and the **Head Maintainer** (admin) where questions, supporting documents, and the final decision stay contained. Kept off GitHub Issues to protect contributor privacy and mental health.
- **Want to do more? Register for a role** — after signing in you may request to become a **Data Collaborator** (regular data gatherer) or **Data Validator** (reviews submissions before publication). **Both roles are strictly non-partisan** — collaborators and validators must gather/approve all verifiable public-interest data equally, no cherry-picking to favor or oppose any political party; validators additionally require research knowledge to prevent false information. See [CONTRIBUTING.md — Data Validator requirements](../CONTRIBUTING.md#create-an-account--data-gathering--validator-roles).
- **Privacy — username & email:** contributors are shown publicly by **username only** on [`/contributors`](../../contributors) (opt-in/out to give credit). Email is never displayed and is used **only for system notifications via the Head Maintainer’s account** — validators never email you directly.
- Report **code bugs** via [Issues](../../issues) — for **data inaccuracies**, use the private [`/contribute`](../../contribute) form (with sources + supporting documents) so the discussion stays between you, the Validator, and the Head Maintainer for privacy
- Harassed by another contributor? See [Code of Conduct](../CODE_OF_CONDUCT.md) and report privately via [`/report`](../../report) with screenshot/proof — we follow **RA 11313 (Anti-Bastos Law)**, investigate without bias before judging, and sanctions range to ban/disqualification (records may be used as legal evidence with consent)
- Please review our [Code of Conduct](../CODE_OF_CONDUCT.md)
- Security vulnerabilities: see [SECURITY.md](../SECURITY.md) — do not open public issues for them
- Discussion Board: To welcome all contributors, please read this [Discussion](https://github.com/Better-Lucena-City/BetterLucenaCity/discussions/19) for more details.

## License

Distributed under the [MIT License](../LICENSE.md).
