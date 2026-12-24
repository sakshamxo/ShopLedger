# Repository Guidelines

## Project Structure

- `server.js` serves `public/`, mounts the four routers in `routes/` under `/api`, and handles printable invoices.
- `lib/` holds inventory, pricing, GST, orders, Khata, reports, and JSON persistence. Shop settings live in `config.js`. Application state lives in `data/db.json`.
- Browser assets live in `public/` and module tests in `test/`. See [the architecture diagram](docs/architecture.svg) for checkout and cancellation.

## Local Development

- `npm install` installs the dependencies declared in `package.json`.
- `npm start` runs `node server.js` on port 3000 by default. Set `PORT` to use another port.
- `node --check lib/inventory.js` checks syntax without starting the app.
- `node --test` runs the test suite. The `npm test` script is a placeholder, and the project has no build step.

## Coding and Change Rules

Use two-space indentation, single quotes, semicolons, CommonJS imports and exports, and camelCase function names. Keep HTTP handling in `routes/` and reusable business logic in `lib/`. No linter or formatter is configured.

Write characterization tests before changing behaviour. Prefix tests that capture a known bug with `CURRENT BEHAVIOUR:`. Make the smallest fix within the ticket's allowed files and add no dependencies.

## Ticket Scopes

| Ticket | Allowed files |
| --- | --- |
| 1. Invoice total and GST mismatch | `lib/invoice.js`, `lib/pricing.js` for the saved discount only, `lib/tax.js` only if needed, and `test/invoice.test.js`. |
| 2. Order dates and Khata settlements | `lib/orders.js` (`list()` only), `lib/dates.js`, `lib/ledger.js`, `routes/customers.js`, and `test/orders-ledger.test.js`. |
| 3. Last sellable unit and stock restoration on cancellation | `lib/inventory.js`, `lib/orders.js` (`cancel()` only), and `test/inventory.test.js`. |

## Testing and Data

Use `node:test` and `node:assert/strict` in `test/<module>.test.js`. There is no coverage threshold. Tests must use in-memory fixtures and must never read or write `data/db.json`.

Use a disposable project copy for manual checks that save records. Check mixed GST and capped coupons, cross-month date ranges, numeric and string settlements, stock boundaries, and repeat cancellation as appropriate. Keep customer records and export credentials out of fixtures and screenshots.

## Commits and Pull Requests

Use short, focused subjects like those in Git history. In PRs, summarize the change, link the issue when available, list the checks run, and note effects on stored records. Include screenshots for visible changes.
