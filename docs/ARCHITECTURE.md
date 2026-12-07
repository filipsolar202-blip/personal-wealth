# Architecture and extension contracts

## Boundaries

- `src/domain.js`: pure money aggregation (integer CZK minor units), validation, category inference, account identity, transfer derivation, deduplication.
- `src/app.js`: Czech UI and dialogs, immutable edit-before-commit, localStorage persistence, JSON review/restore. Storage is written before replacing live state; failures preserve existing in-memory data and report the error. Corrupt storage is not overwritten automatically.
- `src/pdf-reader.js`: local PDF.js text extraction with coordinates and worker. Browser loads vendored modules; standalone release embeds those modules as Blob URLs. No document upload. Password-protected, invalid, scanned and over-limit PDFs fail explicitly.
- `src/importers.js`: Air Bank / ČSOB spatial parsers, SheetJS portfolio parser, pure merge functions. Pipeline: local extraction → bank/template detection → integer-money draft → source reconciliation → preview → validated atomic commit. A statement must match credits, debits and closing balance; ČSOB item count is checked as well. Fees attached to payments get a separate row, preserving gross income/expenses.
- `src/source-ui.js`: multi-file PDF queue, Excel preview, explicit commit, ownership confirmation, balance-update and merge choices. Pending drafts live only in memory; failed/cancelled imports never mutate stored state. Legacy metadata-only PDF rows are replaced after a successful re-upload.
- `scripts/build.cjs`: public asset allowlist.

## Data schema 1

`accounts`: `{id,name,number,currency:'CZK',amount:number|null,date,included,note}`. The own-account registry includes accounts excluded from valuation totals. Numbers/IBANs are normalized for whitespace/case. Domestic prefix/IBAN cross-equivalence is not implemented; record the matching format. Foreign currency handling requires a future explicit FX model; never sum different currencies.

`assets`, `liabilities`: `{id,name,kind,amount:number|null,date,note}`. Current balance snapshots; transactions do not mutate them.

`transactions`: `{id,accountId,date,amount,currency:'CZK',description,counterparty,category,transferOverride:'auto'|'internal'|'external',note,source?,sourceId?}`. Bank stable IDs must be namespaced by bank/account/period. When a bank lacks stable IDs, the future adapter must provide a documented collision-resistant identity that retains legitimate repeated payments. UI renders all source content escaped.

`history`: `{id,date,assets,liabilities,net,partial,note}`. Monetary values in integer minor units; `net = assets - liabilities`. Unknown values must keep `partial:true`. Historical records are explicit snapshots, never retroactively changed when editing assets.

`rules`: ordered `{match,category}`; manual transaction category precedes rules. Derived categories are recomputed, not persisted over user values.

`imports`: audit metadata, source reconciliation totals and pipeline state. PDFs are not embedded or uploaded.

`issues`: source caveats visible in UI. The private bootstrap retains provenance in notes and source fields.

Schema 1 remains compatible with 1.0 backups. Optional account fields `bank`, `aggregate`, `parentAggregateId`, `identityOnly` and record `sourceKey` describe import provenance and prevent double-counting. `imports.status` additionally accepts `portfolio`. Successful commits update `appVersion`; old records are never reset.

## Idempotency and merges

Bank IDs are namespaced by bank, account and bank source ID (ČSOB includes year/month). Legacy v1 records are matched by resolved account plus source ID. Existing transactions, including manually changed dates, values, categories and overrides, remain untouched. Preview reports conflicts. Repeated statements do not reset balances by default; newer balances are always preserved.

Excel identity uses sheet, collection, normalized label and occurrence index; legacy names are matched only when they lack import identity. Default merge adds missing items and dates, preserving existing valuations. Explicit update can replace same/older valuations but never newer ones. Historical records with matching dates are kept unless explicitly updating an Excel-origin snapshot. Empty cells stay null; source totals are compared with item sums and mismatches shown. Unknown years, non-money BJ rows and nonnumeric cells are reported. No arbitrary date correction is applied.

The Air Bank aggregate from the supplied spreadsheet is a valuation group. Statement subaccounts beneath it are excluded from totals regardless of import order. After complete individual balances are available, users can disable the aggregate and include the components.

## Transfer logic

An explicit manual choice wins. Otherwise a counterparty number matching a different registered own account establishes an internal transfer even when the second statement is missing or the flow is split through an intermediary. Such rows are excluded from both income and expenses. A unique equal/opposite amount in the same currency, within three days and in that target account may be paired. Equal amount alone never establishes ownership. Ambiguous matches remain unpaired. Derived results are rebuilt after every account/transaction edit, so no stale pair links survive.

For the supplied data the intermediary own account is known from both statements. Shared household accounts are not automatically classified as personal accounts merely because the holder's name matches; ownership changes must be explicit in the own-account registry.

## JSON transaction batch

The import screen supports full schema-1 backups or `{ "type":"transactions", "rows":[...] }` using the transaction shape above. The batch is reviewed and validated against known accounts before commit. Existing IDs are skipped, preserving manual corrections. Full backup restore replaces rather than merges state after confirmation. Backups with unsupported schema versions are rejected without modifying current data.

## Future CRM contract (inactive)

`crm.enabled = false`; `crm.externalRefs`, `crm.aumSnapshots`, `crm.expectedCommissions` are reserved arrays. A future adapter should return:

```ts
type ExternalRef = { provider: string; entity: string; externalId: string; localId: string; updatedAt: string };
type AumSnapshot = { id: string; asOf: string; currency: string; amountMinor: number; scope: 'client-assets'; source: ExternalRef };
type Commission = { id: string; expectedDate: string; amountMinor: number; currency: string; status: 'expected'|'received'|'cancelled'; receivedTransactionId?: string; source: ExternalRef };
```

Use idempotent upsert, sync cursors, source timestamps and conflict review. Expected commission is a forecast, not cash received. Link receipts to actual bank transactions to avoid duplicate income. Client AUM never contributes to personal net worth. Reconcile imported legacy commission receivables with future CRM records before adding anything to totals. Never embed CRM credentials in a static Pages app.

## Release and privacy

App SemVer is independent from data schema. Schema changes require migration functions and fixture tests; unsupported versions fail closed. Deploy updates at the same origin/path and preserve the storage key. Moving between local files, browsers and GitHub Pages requires backup/restore. No private financial data is committed or included in the build.

## Monthly valuation and planning (1.2)

`planning.js` extends the domain API with monthly snapshots, bank snapshot reconciliation, comparable-history linear regression, goal math and expense/wealth deltas. `planning-ui.js` provides the bulk editor, three-series chart, trends and goal screen. Both load before the main UI and are embedded in the standalone build.

Schema 1 adds optional `closed` on holdings, `plan` with target date/assets/debt and monthly asset growth/principal reduction (integer minor units), and `source: monthly` snapshots with immutable per-position copies. Closed positions are excluded from current totals; old snapshots retain them. A monthly update validates all values before mutating a cloned state and replaces a same-date point only after UI confirmation. Backdating before any active position's current date is rejected.

Statement balance confirmation updates the matching account in an exact-date monthly snapshot, independently of whether a newer current balance exists. Unrelated dates/accounts and aggregate bank balances are unchanged. Manually editing snapshot aggregate totals converts it to a manual point (disclosed in the editor), removing detail and forecast eligibility.

Forecast regression uses up to 12 consecutive complete monthly snapshots with identical position membership, at least 3 points over 2 months, and matching current membership. Incomplete current balances disable it. Historical spreadsheet aggregate points are charted but not forecast inputs. All projections are nominal, linear, and are clearly distinguished from a user's scenario; principal reduction is distinct from total loan payments. No affordability conclusion is inferred from cashflow, which already includes investment purchases and loan payments.

## Cashflow, OCR, embedded data and tax (1.3)

`cashflow.js` contains flow partitioning, explicit schedules, account minimum-balance simulation, opt-in tax tagging, tax calculations and account-number removal. `cashflow-ui.js` exposes monthly actual-vs-plan drilldown, schedules, rules and tax settings. `flexible-import.js` parses reviewed semicolon rows and runs bundled OCR; `flexible-ui.js` presents extraction/mapping/review and HTML export.

Schema 1 adds optional account role/reserve, transaction flowKind/taxTag/taxRate, flowRules, schedule and taxConfig. All amounts in the ledger remain minor-unit integers; tax-form values are explicitly CZK. Unknown balances remain unknown. Forecasts use explicit schedules only; no income is silently extrapolated. They start at last known balances and skip events on/before each account's balance date. Scheduled transfers add opposite legs; actual transfers are excluded only from consolidated cashflow.

Privacy migration removes account and counterparty fields and recognizable account/IBAN patterns from text; it preserves already proven own transfers as manual internal flags before removal. Stable opaque identifiers support repeat PDF imports and legacy source IDs. This is not a general PII detector; users should not enter identifiers in free text. Public distribution is a blank app. User-triggered HTML export embeds a sanitized snapshot in an inert JSON script, with a unique storage key; an existing saved copy cannot override a newly exported snapshot. Export is a new download, never an automatic rewrite of the source file. Each exported HTML is readable by anyone who receives it.

OCR is fully local, bundled Tesseract.js/core/Czech model. No paid services, uploads or remote CDNs. Image inputs do not update a bank balance or claim statement reconciliation; user reviews all proposed rows, optional start/end sums and possible cross-source duplicates. Exact repeated reviewed rows deduplicate. Ambiguous OCR lines are not guessed; raw text and source image remain available during review.

Tax 2026: flat tax eligibility is gated on user confirmation and the actual composition of explicitly tagged calendar-year income. Bands: 1m any / 1.5m at least 75% 60-or-80 / 2m at least 75% 80 for band I; 1.5m any or 2m at least 75% 60-or-80 for band II; 2m for band III. Annual first band uses revised 9,162/month after the retroactive 2026 change, not the pre-July payment schedule. Actual paid advances are separate. Bands II/III are 16,745/27,139. Standard estimate supports one OSVČ base, expense percentage caps, deductions, tax credit, social and health insurance; VAT, additional tax bases, employment insurance concurrence, pension discounts and child bonuses are not modeled. Only verified year 2026 is enabled.
