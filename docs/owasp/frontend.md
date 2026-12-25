# 7 · Frontend (Next.js)

Even as a backend-leaning contributor you need to read Nest's frontend, because GraphQL changes are full-stack changes. Stack: **Next.js 16** (App Router), **React 19**, **TypeScript**, **Apollo Client 4**, **HeroUI** components, **Tailwind CSS 4**, **NextAuth** (GitHub OAuth), **Jest + Testing Library**, **Playwright** (separate `e2e/` package), **pnpm**.

## React from first principles
- UI = function(state). Components return JSX; React re-renders when **props** or **state** change.
- **Hooks**: `useState`, `useEffect` (side effects after render; deps array!), `useMemo`/`useCallback` (memoise), custom hooks (`frontend/src/hooks`), context (`frontend/src/contexts`).
- Keys in lists, controlled inputs, lifting state up, avoiding derived state.

## Next.js App Router
- File-system routing under `frontend/src/app/`: `projects/page.tsx` → `/projects`, `projects/[projectKey]/page.tsx` → `/projects/:projectKey`; `layout.tsx` wraps child routes.
- **Server Components** (default) run on the server: they can fetch data and never ship their code to the browser. **Client Components** start with `'use client'` and can use hooks and browser APIs.
- `generateMetadata` (server) produces SEO tags per page.
- Nest's project page shows both: `layout.tsx` (server) queries `GetProjectMetadataDocument` through `server/apolloClient` to build metadata; `page.tsx` (`'use client'`) uses `useQuery(GetProjectDocument, ...)` to render.

## Data layer
```text
frontend/src/server/
├── apolloClient.ts          Apollo client for server-side queries
├── queries/*.ts             GraphQL operations per domain (projectQueries, chapterQueries, ...)
├── mutations/               GraphQL mutations
├── fetchCsrfToken(.Server).ts   get CSRF token before mutations
└── fetchAlgoliaData.ts      search via backend /idx/
frontend/src/types/__generated__/   codegen output: typed documents (e.g. GetProjectDocument)
```
Flow: write/modify an operation in `server/queries/*` → `make graphql-codegen` (with Nest running) → import the generated typed `...Document` → `useQuery` returns fully typed `data`.

### Apollo concepts
- Normalised **cache** keyed by `__typename` + `id`; **fetch policies** (`cache-first`, `network-only`…).
- `loading` / `error` / `data` states — Nest routes errors through `handleAppError` / `ErrorDisplay` in `app/global-error`.
- Mutations need the **CSRF token** header and session cookie.

## Styling & components
HeroUI (`@heroui/react`) primitives, Tailwind utility classes, shared cards in `components/cards/*` (`Header`, `Summary`, `Contributors`, `Leaders`, `RepositoriesModules`…). Reuse cards before creating new ones; keep dark mode and responsiveness working.

## Testing
- **Jest + Testing Library** in `frontend/__tests__/unit` with mock data in `__tests__/mockData`; also **a11y** tests (`__tests__/a11y`). Test behaviour through the DOM (roles, text), not implementation details.
- **Playwright** in `e2e/` (`playwright.config.ts`, `pages`, `components`) against a full stack with the e2e data dump.
- Lint/format: ESLint (custom rules in `frontend/eslint-rules`), Prettier, cspell. Lighthouse CI checks performance budgets.

## Accessibility basics (reviewers check)
Semantic HTML first, labels for inputs, keyboard reachability and visible focus, sufficient contrast, `alt` text, ARIA only when semantics aren't enough.

## Check yourself
- [ ] Why is the project page metadata built in a server component but the body in a client component?
- [ ] You add `healthScore` to `GetProject`. List every file you touch, front to back.
- [ ] Write a Testing Library test asserting the project page shows "Archived" for inactive projects.
