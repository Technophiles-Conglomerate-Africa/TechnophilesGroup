<p align="center"><img src="src/assets/technophiles_official_logo.png" alt="Technophiles Conglomerate Africa logo" width="420"></p>

# Technophiles Group monorepo

One repository for Technophiles Conglomerate Africa: the group website plus a folder for every venture and group arm. Founder: [Perminus Nyangena](https://perminusnyangena.com). The website code stays at the root, so the existing build keeps working unchanged.

## Ventures and arms

| Folder | Business |
| --- | --- |
| [`ventures/AgroEvolution`](ventures/AgroEvolution) | AgroEvolution |
| [`ventures/RealArtisan`](ventures/RealArtisan) | Real Artisan |
| [`ventures/EcoCircular`](ventures/EcoCircular) | EcoCircular |
| [`ventures/SheRise`](ventures/SheRise) | SheRise |
| [`ventures/HealthConnect`](ventures/HealthConnect) | HealthConnect |
| [`ventures/FinCleanTech`](ventures/FinCleanTech) | Fin Clean Tech |
| [`ventures/PrimeSustainable`](ventures/PrimeSustainable) | Prime Sustainable |
| [`arms/TechnophilesAdvisory`](arms/TechnophilesAdvisory) | Technophiles Advisory |
| [`arms/FundiAfricaFoundation`](arms/FundiAfricaFoundation) | Fundi Africa Foundation |
| [`arms/YouthRise`](arms/YouthRise) | YouthRise |

Each venture and arm also has its own repository in the [Technophiles Conglomerate Africa organisation](https://github.com/Technophiles-Conglomerate-Africa).

## Website code

The website code at the root (`src`, `public`, `supabase`, `drizzle`) was imported from [Perminus-Nyangena/TechnophilesAfrica](https://github.com/Perminus-Nyangena/TechnophilesAfrica), which stays synced with Lovable. Changes made in Lovable land there first.

## About the website

Source of [technophilesafrica.com](https://technophilesafrica.com), the public site of
Technophiles Conglomerate Africa. Founder: **[Perminus Nyangena](https://perminusnyangena.com)**.

Most of the group is being built. Technophiles Advisory is the only part already working
with clients. The site describes recorded demand and confirmed orders, not completed sales.

## What the site covers

Seven ventures:

| Venture | Area |
| --- | --- |
| AgroEvolution | Agriculture — all types of farming |
| Real Artisan | Export craft |
| EcoCircular | Circular economy |
| SheRise | Women's enterprise |
| HealthConnect | Digital health |
| Fin Clean Tech | Clean infrastructure |
| Prime Sustainable | Inclusive finance |

Three group arms:

| Arm | Area |
| --- | --- |
| Technophiles Advisory | Operator led advisory — operating since July 2024 |
| Fundi Africa Foundation | Producer skills and training |
| YouthRise | Independent youth arm |

The site also carries an investor area, an AI Advisor, enquiry forms, a seller listing
flow (`/sell`) with owner approval before listings become public, and a shop.

## Tech stack

- React 18 + Vite 5 + TypeScript 5
- Tailwind CSS v3 and shadcn/ui components
- Lovable Cloud (Supabase) for the database, authentication, storage and edge functions

## Running it locally

```sh
bun install       # or: npm install
bun run dev       # or: npm run dev
```

The site is served at the address Vite prints. Environment values for the backend live in
`.env` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`); these are publishable keys,
safe in a browser build.

## Layout

```text
src/
  assets/        logos, photographs and other bundled media
  components/    home page sections, owner inboxes, shared UI
  data/          approved site copy and venture facts
  lib/           shared helpers (contacts, payment rules, site directory)
  pages/         routed pages: group, arm, venture, Real Artisan, shop, sell, privacy
  test/          vitest checks that lock approved copy and rules
supabase/
  functions/     edge functions: enquiries, payments, product checks, alerts
  migrations/    database schema and access policies
drizzle/migrations/  SQL migrations applied to the database
```

## Tests

```sh
bun run test          # or: npx vitest run
```

The tests lock approved figures and wording — venture demand numbers, contact addresses,
payment rules and the site directory — so an edit that changes them fails loudly.

## Contact

- Investors: perminus@technophilesafrica.com
- All other enquiries: contact@technophilesafrica.com
- Phone / WhatsApp: +254 722 714 516

## Notes

- `roadmap.md` and `.lovable/` are internal working notes and are not part of this repository.
- `.env` is not committed; supply your own values when running locally.
