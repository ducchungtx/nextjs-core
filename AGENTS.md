# Project AI Guidelines (`nextis-core` / Next.js 16 App Router)

This repository is a Next.js 16 App Router (`app/`) dashboard application using React 19, TypeScript (`strict: true`, `@/*` path alias to repo root), Ant Design v6 (`antd` + `@ant-design/nextjs-registry`), Tailwind CSS v4, and Zustand (`store/`).

## Core Architecture & Next.js Rules

- **Server Components by default**: Keep `app/**/page.tsx` and `app/**/layout.tsx` as Server Components whenever possible (export `metadata` here, fetch server data here) and push `'use client'` down to leaf interactive components under `components/`.
- **Route groups**: Authenticated/main dashboard routes belong in `app/(defaults)/`; auth/minimal layouts belong in `app/(auth)/`.
- **Path aliases**: Always use `@/` imports (configured in `tsconfig.json`: `"@/*": ["./*"]`). Avoid deep relative `../../../` imports.
- **No `any` in new code**: TypeScript `strict: true` is enabled. Define explicit interfaces/types for props, store state, form values, and API responses instead of copying legacy `any` patterns from template examples.

## Styling, Dark Mode & RTL

- **UI & Tailwind-first**: Prefer Ant Design v6 (`antd`) and `@headlessui/react` v2 with Tailwind CSS v4 utilities and the project's semantic color tokens in `tailwind.config.js` (`primary`, `secondary`, `success`, `danger`, `warning`, `info`, `dark`, `black`, `white`).
- **Shared Button**: Use `AppButton` (`@/components/ui/app-button`) as the shared Ant Design `Button` wrapper for consistent theming, semantic `tone` variants, and easy customization.
- **Dark mode**: Configured as `darkMode: 'class'` (toggled on `<body>` via `useThemeStore`, while Ant Design `ConfigProvider` in `App.tsx` syncs `darkAlgorithm`). Always include `dark:` variants when building custom UI.
- **RTL support**: Use `ltr:` / `rtl:` variants or logical utilities (`ms-*`, `me-*`, `ps-*`, `pe-*`) where layout direction matters (`App.tsx` also syncs `direction` on `ConfigProvider`).
- **Existing CSS primitives**: `styles/tailwind.css` provides `.panel`, `.btn`, `.btn-primary`, `.badge`, `.form-input`, `.form-select`, `.form-checkbox`, `.has-error`, `.has-success`. Reuse these where appropriate for visual consistency with existing pages.

## State & Data Fetching

- **Zustand (`store/useThemeStore.ts`)**: Use `useThemeStore` only for global layout/theme/UI preferences (`theme`, `isDarkMode`, `sidebar`, `rtlClass`, `menu`, `layout`, `navbar`, `animation`, `semidark`, `locale`). Do **not** store server/API cache manually in client stores; fetch in Server Components or use a dedicated server-state layer (e.g., `@tanstack/react-query`) when client caching/polling is needed.
- **i18n**: Currently handled by cookie-based `getTranslation()` in `i18n.ts` (`ni18n` in `components/layouts/provider-component.tsx` is disabled). Note that `i18n.ts` imports all locale JSONs statically — do not add large payloads to `public/locales/*.json`.

## Legacy Library Guardrails (Critical)

Several dependencies in `package.json` are DOM-imperative or SSR-unsafe:

1. **Always use `next/dynamic(..., { ssr: false })`** (not static imports) when rendering browser-only libraries in new code: `react-apexcharts`, `react-quill-new`, `@fullcalendar/*`.
2. **Do not introduce new usages** of legacy wrappers still present for existing template pages: `react-perfect-scrollbar`, `react-sortablejs`, `react-animate-height`. Prefer native Web APIs, CSS (`overflow-auto`, CSS transitions), `@headlessui/react` v2, or Ant Design v6 components documented in `.agents/skills/nextjs-project-dev/references/library-modernization.md`.

## Verification Before Finishing

Always run checks explicitly after edits (`pnpm` is the project package manager):

- `pnpm typecheck` (`tsc --noEmit`)
- `pnpm lint` (`eslint .`)
- `pnpm build` (when changing routes, layouts, dynamic imports, or configs)

## Project Skill

For step-by-step feature workflows, codebase conventions, and the full dependency upgrade roadmap, activate and read `.agents/skills/nextjs-project-dev/SKILL.md`.
