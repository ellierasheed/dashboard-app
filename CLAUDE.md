# ContentHub Dashboard — CLAUDE.md

## Tech Stack

| Layer | Choice | Version |
|---|---|---|
| Framework | Next.js (App Router) | 15.x |
| Language | TypeScript | 5.x |
| Styling | Tailwind CSS | 4.x |
| Component Library | shadcn/ui | latest |
| Package Manager | npm | — |

## Folder Structure

```
src/
├── app/
│   ├── layout.tsx           # Root layout — sidebar + header shell
│   ├── globals.css          # Global styles + CSS variables (dark theme forced)
│   ├── page.tsx             # Overview / landing page
│   ├── instagram/
│   │   └── page.tsx         # Instagram Manager section
│   ├── analytics/
│   │   └── page.tsx         # Analytics section
│   ├── calendar/
│   │   └── page.tsx         # Content Calendar section
│   ├── competitors/
│   │   └── page.tsx         # Competitor Tracker section
│   └── news/
│       └── page.tsx         # News Consolidator section
├── components/
│   ├── app-sidebar.tsx      # Shared sidebar navigation (client component)
│   └── ui/                  # shadcn/ui generated components (do not edit manually)
│       ├── badge.tsx
│       ├── button.tsx
│       ├── card.tsx
│       ├── input.tsx
│       ├── separator.tsx
│       ├── sheet.tsx
│       ├── sidebar.tsx
│       ├── skeleton.tsx
│       └── tooltip.tsx
├── hooks/
│   └── use-mobile.ts        # shadcn hook for responsive sidebar behaviour
└── lib/
    └── utils.ts             # cn() utility (clsx + tailwind-merge)
```

## Dark Theme

- Dark mode is forced globally — the `dark` class is applied to the `<html>` element in both `layout.tsx` and `globals.css`.
- Do **not** add a light/dark toggle unless explicitly requested; this is a dark-only UI.
- Colour tokens come from the shadcn CSS variable system (oklch). Prefer semantic tokens (`bg-card`, `text-muted-foreground`, `border-border`) over raw Tailwind colour utilities.

## Component Conventions

- **shadcn/ui components** live in `src/components/ui/`. Add new ones via `npx shadcn@latest add <component>`. Never edit these files directly unless patching a bug — they are regenerated on updates.
- **App-level components** (e.g. `app-sidebar.tsx`) live in `src/components/` (not in `ui/`).
- **Page components** are in `src/app/<section>/page.tsx` and are Server Components by default. Add `"use client"` only when interactivity or hooks are required.
- **`app-sidebar.tsx`** is a Client Component because it uses `usePathname()` for active link highlighting.

## Routing

Uses the Next.js App Router. Each section maps to a top-level route:

| Section | Route |
|---|---|
| Overview | `/` |
| Instagram Manager | `/instagram` |
| Analytics | `/analytics` |
| Content Calendar | `/calendar` |
| Competitor Tracker | `/competitors` |
| News Consolidator | `/news` |

## Layout Architecture

```
RootLayout (layout.tsx)
└── TooltipProvider          # Required by shadcn Tooltip
    └── SidebarProvider      # Manages sidebar open/closed state
        ├── AppSidebar       # Fixed left navigation
        └── <main>
            ├── <header>     # Top bar with SidebarTrigger
            └── {children}   # Page content
```

## Key Decisions

1. **Dark-only theme** — applied via `class="dark"` on `<html>` rather than a media query, so it is always active regardless of OS preference.
2. **shadcn Sidebar component** — used for the navigation shell rather than a custom implementation. It handles responsive collapsing and keyboard accessibility out of the box.
3. **Placeholder pages first** — all sections are scaffolded with stat cards and empty-state UI. Real data integrations (Instagram API, RSS feeds, etc.) are deferred.
4. **Server Components by default** — pages are RSC unless they need client-side state. This keeps bundle size small as features are added.
5. **`src/` directory** — chosen during `create-next-app` to keep app code separate from root config files.
