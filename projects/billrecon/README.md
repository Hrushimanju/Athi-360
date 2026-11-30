# BillRecon (Billing Reconciliation Bridge)

**Status:** Live

## The problem

UK trades and service companies record completed work in job-management software (such as ServiceM8, Tradify, Jobber, Simpro, or spreadsheets) and raise invoices separately in accounting software (such as Xero, QuickBooks, Sage, or FreeAgent). Between the job sheet and the ledger, completed billable jobs go uninvoiced, sync retries create duplicate invoices, customer payments sit unallocated, paid invoices remain marked overdue, and VAT, CIS (20%/30%), retention, or card-fee deductions leave unexplained gaps.

## Who it is for

UK trades, contractors, and service businesses (plumbers, electricians, heating engineers, builders, and maintenance teams) alongside their bookkeepers and accountants checking monthly job exports against sales ledgers.

## What it does today

A live deterministic, zero-AI monthly billing reconciliation engine at billrecon.athi360.uk. Companies export two standard files (.CSV, .XLSX, or .JSON up to 5 MB) from their job system and accounting ledger with no software installations or passwords required. Integer-pence rule-based code matches every completed job in temporary Cloudflare Worker memory (no AI reads the data, no files saved to disk), separating potentially unbilled completed work to chase immediately from bookkeeping discrepancies (duplicate invoices, paid-showing-unpaid, unallocated payments, and amount mismatches) to check with an accountant, enforced by strict row accounting (rows received = rows processed + rows needing review + rows unreadable) across 130 internal UK scenarios.

## What it could mean later

Monthly audit pilots with UK trade businesses and bookkeeping practices, additional direct export presets for specialist field-service software, and accountant hand-off packs.

## Links

- Site: [billrecon.athi360.uk](https://billrecon.athi360.uk)
- [Changelog](CHANGELOG.md)
- [Latest version data](latest.json)
