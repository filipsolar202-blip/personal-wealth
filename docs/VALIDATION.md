# Validation · 1.3.0

Verified 2026-12-07.

- 47 automated tests cover existing finance/import logic plus cashflow groups, recurring date clamping, transfer conservation, balance minima, 2026 tax math and band-composition guards, account-number migration, stable opaque IDs, remembered rules and reviewed text/OCR parsing.
- Isolated Chrome exercised planned loan payment, text import, bulk classification, saved tax config and calculation, real OCR on a rendered Czech screenshot, HTML export with data and reopening that HTML, including offline OCR. Desktop cashflow and tax screenshots visually inspected; mobile width checked.
- Original supplied Excel and both bank PDFs imported through file controls: 22 portfolio entries, 15 historic snapshots and 87 transactions. Manual transaction edits survive repeated PDF imports. Repeated Excel and invalid PDF rollback pass. Import performs no external upload.
- Public build has blank state. User export embeds the current sanitized snapshot and bundled dependencies; screenshots/original files are not included. Independent export storage keys preserve imported snapshot state.

Limits: bank PDF adapters remain Air Bank/ČSOB CZK. Other bank formats can use mapped CSV or reviewed screenshot/text input. OCR is a draft and requires review; it does not certify completeness. Generic inputs preserve exact-repeat IDs and flag likely cross-source duplicates for review. Tax model is verified for 2026 only and requires explicit business-receipt/advance tags and user-confirmed eligibility; VAT and complex combined tax/insurance cases are not supported.
