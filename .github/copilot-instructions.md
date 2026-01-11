<!-- Copilot instructions tailored to the civic-code-europe codebase -->
# Copilot instructions — civic-code-europe

Summary
- Purpose: quick, actionable guidance for AI coding agents to be productive in this repo.
- Stack: Angular 21 (client + SSR), Node/Express for server entry, TypeScript, Vitest for unit tests.

Important files & entry points
- `package.json`: scripts you can run. Notable scripts: `start` (dev: `ng serve`), `build` (`ng build`), `test` (`ng test`), and `serve:ssr:civic-code-europe` (runs built SSR bundle at `dist/civic-code-europe/server/server.mjs`).
- `angular.json`: shows SSR config: browser entry `src/main.ts`, server entry `src/main.server.ts` and `ssr.entry` -> `src/server.ts`.
- `src/server.ts`: Express server used for SSR and static file serving (serves `../browser` dist folder). Use this file to add/modify server-side endpoints.
- `src/main.ts` and `src/main.server.ts`: client and server bootstraps. `main.ts` uses `bootstrapApplication(App, appConfig)`.
- Application code: `src/app/` (app config files, routes, and pages). Example page: `src/app/pages/home/home.ts`.

Architecture & patterns to know
- SSR-enabled Angular app: builds produce a browser and server bundle. `angular.json` config contains `server` and `ssr` entries — follow these when changing build behavior.
- Runtime server: `src/server.ts` uses `@angular/ssr/node` helpers (`AngularNodeAppEngine`, `createNodeRequestHandler`). The file both serves static assets and invokes the Angular engine for other routes. When adding API routes, add them above the catch-all rendering middleware.
- Bootstrapping: app uses Angular's standalone `bootstrapApplication` via `src/main.ts` and `src/main.server.ts` (server export default bootstrap). Check `src/app/app.config.ts` and `src/app/app.config.server.ts` for platform-specific providers/config.
- Assets: `angular.json` maps `public/` to assets in the build; put static assets in `public/`.

Developer workflows (commands)
- Dev server (fast reload):
  - `npm start` (runs `ng serve`) — open http://localhost:4200
- Build (production):
  - `npm run build` (compiles browser + server per Angular config)
- Run built SSR bundle:
  - `npm run serve:ssr:civic-code-europe` (runs `node dist/civic-code-europe/server/server.mjs`)
- Tests:
  - `npm test` (runs `ng test` configured for Vitest)

Project-specific conventions
- File co-location: components, styles and specs are colocated (example: `src/app/pages/home/*` contains `home.ts`, `home.css`, `home.spec.ts`).
- Prettier settings live in `package.json`: `printWidth: 100` and `singleQuote: true`; HTML uses the `angular` parser — respect this formatting.
- TypeScript target and Angular versions: check `devDependencies` in `package.json` before upgrading packages.

What to modify and how
- Server changes: edit `src/server.ts`. Add Express endpoints above the Angular catch-all. Respect `isMainModule(import.meta.url)` pattern for conditional listen.
- App changes: prefer editing `src/app/*` and `src/main.ts` bootstraps for platform-specific providers. When adding routes, update `src/app/app.routes.ts` and corresponding page folders under `src/app/pages`.
- Assets: put public static files into `public/` so they are included in the build assets.

Testing & verification
- After edits that affect runtime/server behavior: run `npm run build` and then `npm run serve:ssr:civic-code-europe` to validate SSR output.
- Component/unit quick check: `npm test`.

Notes & caveats discovered in repo
- The project uses modern Angular standalone/bootstrap APIs; changes to providers or bootstrapping should be reflected in both `src/main.ts` and `src/main.server.ts`.
- `src/server.ts` uses `import.meta.dirname` to resolve the browser dist folder — keep path resolution consistent on edits.

If something is unclear
- Ask the human owner to point to additional runtime/deployment steps (CI, hosting) if they exist outside this repo (not discoverable here).

---
Please review the file and tell me which sections need more detail or any missing integration points to add.
