# 11 · The web-app on top

`openMF/web-app` is the Angular back-office UI for Fineract: Angular 20, TypeScript, SCSS, Angular Material, RxJS 7, `@ngx-translate`, lodash + moment, Jest, Playwright and Cypress. Base branch: **`dev`**. Read its `AGENTS.md`, `skills/SKILL.md` and `AI.md` before generating code.

## How it talks to Fineract
- **Only REST.** Payload shapes come from the Fineract API.
- `core/http/api-prefix.interceptor.ts` prefixes relative URLs with the configured server URL (`SettingsService.serverUrl`), and handles versioned (`/v1/...`) and `/actuator/` paths.
- `core/authentication/` holds the auth service, guard and interceptor (Basic and OAuth2/OIDC; tokens; session sync across tabs).
- `core/http/error-handler.interceptor.ts` turns Fineract errors into UI alerts.
- Dev proxy: `npm start` uses `proxy.conf.js` (remote demo); `ng serve --proxy-config proxy.localhost.conf.js` targets a local Fineract on `localhost:8443`.

## Structure
- Feature modules mirror Fineract's domain: `clients`, `groups`, `centers`, `loans`, `savings`, `deposits`, `shares`, `accounting`, `products`, `organization`, `system`, `reports`, `tasks` (maker-checker inbox), `configuration-wizard`, `collections`…
- `core/` (shell, auth, http, i18n, maker-checker, error handling), `shared/` (reusable components), `pipes/`, `directives/`.
- Lazy-loaded modules with their own routing (`loans-routing.module.ts`).

## Data flow pattern: resolvers + services
State is not in a store like NgRx; it flows through **route resolvers** and **services** returning Observables.

```text
Route .../loans-accounts/:loanId/general
  → a resolver in loans/common-resolvers/ (most extend LoanBaseResolver, which also
    switches between regular and working-capital loans via ?productType=) calls
  → LoansService.getLoanAccountDetails(...) / getLoanAccountAssociationDetails(...)  →  GET /loans/{id}?associations=...
  → component reads route.data, renders Material components
Action button "Disburse"
  → LoansService.loanActionButtons(loanId, 'disburse')   →  GET template
  → form (Reactive Forms) → submitLoanActionButton(...) →  POST /loans/{id}?command=disburse
```
`loans/loans.service.ts` is the best single file to map UI actions to Fineract commands.

## Fineract conventions the UI must honour
- Every write with dates/numbers sends **`locale`** and **`dateFormat`** — Fineract parses strings with them.
- Forms are seeded from **template endpoints** (`/loans/template`, `?template=true`) — if a dropdown is empty, check the template response first.
- **Maker-checker**: a write can return "pending approval" rather than applying; the `tasks` module shows the checker inbox.
- Permissions: hide/disable actions the user can't perform; the backend still enforces them.

## House rules (from `AGENTS.md` / `SKILL.md`)
- Angular Material components only where they exist; 8 px grid; SCSS variables from `src/main.scss` and `src/theme/mifosx-theme.scss`.
- **Reactive Forms** (`FormBuilder`), never template-driven `ngModel`.
- **No hard-coded English**: `{{ 'Key.Name' | translate }}`, then `npm run translations:extract`.
- Data loading in resolvers or services, not heavy logic in `ngOnInit`.
- New files need MPL-2.0 headers: `npm run headers:add` / `headers:check`.
- Reuse lodash/moment; don't add dependencies for what they already do.
- `npx prettier --write .` and `npm run lint` (eslint, stylelint, prettier, htmlhint) must pass; `npm run test` for Jest.
- Branch `WEB-<id>-desc`, one squashed commit `WEB-<id>: Description`, **before/after screenshots** for UI changes.

## RxJS theory you need here
- Observables are lazy; nothing runs until subscribed. `HttpClient` observables complete after one emission.
- **Subscriptions leak** when components subscribe to long-lived streams (form `valueChanges`, route params, intervals) and never unsubscribe. Fix with `takeUntilDestroyed()`, the `async` pipe, or explicit teardown. Re-subscribing on every validation call (a real WEB ticket: `passwords-utility.ts`) is the same bug in disguise.
- Flattening: `switchMap` (cancel previous — search boxes), `mergeMap` (parallel), `concatMap` (in order), `exhaustMap` (ignore while busy — submit buttons).
- `forkJoin` for parallel one-shot loads (common in resolvers).

## Backend-aware debugging checklist
When a web-app screen is wrong:
1. Open devtools → Network. Is the **request** right (URL, params, `locale`, `dateFormat`)?
2. Is the **response** right? If not, it's a Fineract issue — reproduce with curl/Swagger and file it against Fineract.
3. If the response is right, it's a UI mapping/display issue — fix in the web-app.

## Check yourself
- [ ] Which service method and which Fineract command does "Undo Disbursal" use?
- [ ] A new form field must be translated in 10 languages. What's the workflow?
- [ ] Explain why `exhaustMap` is the right operator for a "Submit repayment" button.
