# Listory

Listory is a checklist app. Keep reusable **permanent lists**, then merge one or more of
them into a **checklist** you tick off.

PHP 8.3, SQLite and Elephentity on the server, React with tsquid, Relay and Astryx in the
client. Agents and contributors follow `AGENTS.md`.

## Develop locally

The scripts in `scripts/` run PHP, Composer, Rust and Node in throwaway containers, so the
host only needs podman or docker. Run each step from the repository root.

1. Install the PHP dependencies:

   ```sh
   scripts/php.sh composer install
   ```

2. Build the Elephentity generators. Repeat this whenever `server/composer.lock` changes:

   ```sh
   scripts/php.sh composer build-generators
   ```

3. Install and build the client:

   ```sh
   scripts/node.sh npm ci
   scripts/node.sh npm run build
   ```

4. Create the SQLite database in `.standalone/`:

   ```sh
   scripts/dev.sh install
   ```

5. Add a user. It prompts for the password (or reads it from piped stdin), and the role is `reader` or `editor`:

   ```sh
   scripts/dev.sh user:add alice editor
   ```

6. Serve the app at <http://localhost:18474>:

   ```sh
   scripts/dev.sh
   ```

   Set `LISTORY_DEV_PORT` to use a different port.

To run the browser tests against a disposable, seeded database, use
`scripts/test-browser.sh`.

## Client npm scripts

Run these from `client/`. They are defined in `client/package.json`.

| Script | Command | Purpose |
|---|---|---|
| `dev` | `npm run theme && vite` | Build the theme, then start the Vite dev server. |
| `build` | `npm run theme && tsc -b && vite build` | Build the theme, type-check, and create the production bundle. |
| `preview` | `vite preview` | Serve the production build locally. |
| `lint` | `eslint src --max-warnings 0 && tsquid-check-architecture` | Run ESLint with no warnings allowed, then check the tsquid architecture rules. |
| `lint:fix` | `eslint src --fix --max-warnings 0 && tsquid-check-architecture` | Same as `lint`, but apply ESLint fixes. |
| `theme` | `astryx theme build src/theme/ListoryTheme.ts --out src/theme/__generated__/listory.css` | Generate the Astryx theme CSS. |
| `relay` | `tsquid-relay persist relay.config.json` | Compile Relay queries and persist them. |
| `relay:check` | `relay-compiler relay.config.json --validate && tsquid-relay check relay.config.json` | Validate Relay output without writing it. |
| `routes` | `tsquid-codegen routes.json src/routes/__generated__/routes.ts` | Generate route code from `routes.json`. |
| `routes:check` | `tsquid-codegen routes.json src/routes/__generated__/routes.ts --check` | Check that the generated routes are up to date. |
| `check` | `npm run routes:check && npm run lint && npm run relay:check && npm run build && tsc -p tsconfig.e2e.json` | Run all checks: routes, lint, Relay, build and e2e type-check. Required for every PR. |
| `test:e2e` | `playwright test` | Run the Playwright browser tests. |
| `test:e2e:ui` | `playwright test --ui` | Run the browser tests in Playwright's UI mode. |
| `test:e2e:headed` | `playwright test --headed` | Run the browser tests in a visible browser. |

## Repository and CI

The source of truth is the Forgejo repository on kennl,
`ssh://git@kennl.loft.hsimah.com:2222/hsimah-services/listory.git`. GitHub is a
read-only push mirror; do not push to it or open pull requests there.

CI runs on Forgejo Actions from `.forgejo/workflows/ci.yml`, on pull requests to
`master` and pushes to `master`. Its `server` and `client` jobs run the same checks as
the definition of done in `AGENTS.md`. The browser tests (`scripts/test-browser.sh`)
need containers, which kennl's runner does not provide, so run them locally.
