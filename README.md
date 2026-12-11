# Next.js 15 SaaS Dashboard Template (Tailwind CSS v4)

A starter for an admin or internal dashboard: a sidebar, four stats cards, one records table and one add-record form.

**Get the source: https://vedovino.gumroad.com/l/potwzv** ($12, one-time, MIT licence)

- Next.js 15.5.29 (App Router), React 19, TypeScript (strict), Tailwind CSS v4
- Sample data only. Rows live in the browser; nothing is saved

## Install

```bash
npm install
npm run dev        # http://localhost:3000
```

Production check: `npm run build`, then `npm run start`.

## File tree (in the paid zip)

```
template/
  app/        globals.css, layout.tsx, page.tsx
  components/ dashboard.tsx, sidebar.tsx, stats-cards.tsx, records-table.tsx, add-record-form.tsx
  lib/        data.ts (types, sample records, totals, currency)
  postcss.config.mjs, next.config.mjs, tsconfig.json, package.json
skills/SKILL.md   how to add a table, card or form to this layout
README.md, LICENSE
```

## Licence

MIT. The source code is in the Gumroad zip, not in this repository.

## What is not included

- Authentication, sessions or user accounts
- A database, an ORM or an API layer
- Persistence (a reload resets the rows)
- Payments, billing or email
- Charts, dark mode or a component library
- Tests (`npm run lint` is a TypeScript check only)
- More than this one dashboard page
