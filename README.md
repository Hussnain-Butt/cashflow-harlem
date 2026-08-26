# Cashflow Harlem

![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-components-000000?style=flat-square)

> Rapper • Poet • Storyteller • Author — from the streets to the stage.

Source code for the official website of **Cashflow Harlem**, an artist based in Harlem, New York. The site is a single-page React/TypeScript application presenting his story, music, and contact details.

## Overview

- Single-page marketing/portfolio site — no client-side routing, everything lives in one `App.tsx`.
- Sections: **Home** (hero), **About** (bio + stats), **Music** (track listing with a play/pause toggle), and **Contact** (booking & general inquiries, location).
- Dark, yellow-accented theme styled entirely with Tailwind CSS.
- Scaffolded with the [shadcn/ui](https://ui.shadcn.com/) component system ("new-york" style, built on Radix UI primitives), so a full library of accessible, pre-built components (dialogs, forms, tables, carousels, toasts, sidebar, etc.) is available under `src/components/ui` for extending the site beyond the current landing page.

> **Current scope:** this repository is front-end only — there is no backend, API, or database. The "Listen Now" / "Shop Merch" buttons and the per-track play toggle are currently presentational UI state; no audio playback or checkout flow is wired up yet.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 3 |
| UI components | shadcn/ui on Radix UI primitives |
| Icons | lucide-react |
| Forms & validation (available) | react-hook-form, zod, @hookform/resolvers |
| Other UI libraries (available) | recharts, embla-carousel-react, sonner, vaul, cmdk, date-fns |
| Linting | ESLint 9 + typescript-eslint |

*"Available" libraries above are installed as part of the shadcn/ui scaffold; they power components in `src/components/ui` but aren't all exercised by the current landing page yet.*

## Project Structure

The whole application lives inside the `frontend/` directory:

```
cashflow-harlem/
└── frontend/
    ├── public/                  # Static assets served as-is
    ├── src/
    │   ├── assets/               # Images/icons used by the app
    │   ├── components/
    │   │   └── ui/                # shadcn/ui component library
    │   ├── hooks/                 # use-mobile, use-toast
    │   ├── lib/                   # utils.ts (className/cn helper)
    │   ├── App.tsx                # The single-page site (Home/About/Music/Contact)
    │   ├── main.tsx                # React entry point
    │   ├── App.css / index.css    # Global + Tailwind styles
    │   └── vite-env.d.ts
    ├── components.json           # shadcn/ui configuration
    ├── tailwind.config.js
    ├── vite.config.ts
    ├── eslint.config.js
    ├── tsconfig.json / tsconfig.app.json / tsconfig.node.json
    └── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended) and npm

### Installation

```bash
git clone https://github.com/Hussnain-Butt/cashflow-harlem.git
cd cashflow-harlem/frontend
npm install
```

### Available Scripts

Run these from inside the `frontend/` directory:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server with hot module reload |
| `npm run build` | Type-check the project (`tsc -b`) and build for production |
| `npm run lint` | Run ESLint over the project |
| `npm run preview` | Preview the production build locally |

The dev server prints a local URL (default `http://localhost:5173`) to open in your browser.

## Features

- Fixed, blurred navigation bar with anchor links to Home / About / Music / Contact
- Hero section with primary call-to-action buttons
- About section with bio copy and stat counters (years active, performances, books published)
- Music section rendering a track list from local component state, with a play/pause toggle per track
- Contact section listing general and booking email addresses and location
- Fully responsive, mobile-first layout via Tailwind breakpoints
- `@/*` path alias configured to `src/*` for cleaner imports

## License

No license file is currently included in this repository. The site footer reads "© 2025 Cashflow Harlem. All rights reserved." — check with the repository owner before reuse or redistribution.
