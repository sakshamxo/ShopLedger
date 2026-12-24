# ShopLedger

ShopLedger is a Node.js and Express point-of-sale app for retail and wholesale
billing, inventory, Khata credit accounts and printable GST invoices.

[Live demo](https://shopledger-5fdj.onrender.com/) runs on a [free Render instance](https://render.com/docs/free).
The first load after inactivity can take up to a minute. Demo data resets on restart.

## Run locally

From the project directory with Node.js and npm installed, run

```sh
npm install
npm start
```

Open [localhost:3000](http://localhost:3000) unless you set `PORT`.
Run `node --test` from the same directory to execute the tests.

## Tickets

### 1. Invoice totals and GST [#647](https://github.com/JayanGupta/ShopLedger/pull/647)

Printed totals differed from checkout because invoices used separate GST and coupon calculations.
Invoices now reuse checkout pricing, apply capped discounts before GST at each item's HSN rate,
and use the saved discount on reprints when available.

### 2. Order history and Khata [#662](https://github.com/JayanGupta/ShopLedger/pull/662)

Comparing day-first date strings broke sorting and filters. String payments could concatenate with settled totals.
Orders now use year-first comparison keys. Settlements validate numeric amounts and round the updated total to two decimals.

### 3. Stock and cancellation [#672](https://github.com/JayanGupta/ShopLedger/pull/672)

Checkout rejected the last unit. Cancellation looked for `productId` instead of `id` and adjusted reserved units.
Checkout now combines duplicate lines and allows the exact sellable quantity.
Cancellation restores physical stock once and leaves reservations unchanged.

## Review fixes

- Reject payments with more than two decimal places before changing the ledger.
- Sort orders on the same date by numeric ID, highest first.
- Correct the [cancellation diagram](docs/architecture.svg) to show `inventory.restoreStock()`.

## Known limitations

- Reprints use current GST slabs when order lines lack saved rates.
- Creating an order with status `cancelled` still deducts stock.
- Orders cancelled before the stock fix do not regain stock automatically.

## Recorded Codex sessions

| Stage | Model | Reasoning effort |
| --- | --- | --- |
| Ticket 1 | gpt-6.2-sol | medium |
| Ticket 2 | gpt-6.2-sol | medium |
| Ticket 3 | gpt-6.2-sol | medium |
| Initial three-branch merge | gpt-6.2-sol | medium |
| Completed code review | gpt-6.3-astra | low |
| Review fixes and merge | gpt-6.3-astra | low |

## Codex evidence

[Latest evidence pack](docs/codex-evidence-pack.md)
