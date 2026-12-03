# DATABASE, DATA INTEGRITY & ACCOUNTING RULES

## Database design
- Relational database.
- Primary Keys and Foreign Keys.
- Unique constraints and appropriate indexes.
- Explicit decimal precision for monetary and quantity fields.
- UTC timestamps stored consistently, with localized display.
- Migrations under version control.
- Referential integrity.
- Soft delete only for suitable master data; never use it to erase posted financial history.
- Audit metadata: CreatedAt/By, UpdatedAt/By where applicable.
- CompanyId and BranchId scoping where required by the data model.
- Define document numbering scopes and concurrency-safe sequences.

## Multi-company and branch readiness
From R1, design data ownership and authorization boundaries so that future branches can be activated without redesign. Do not expose another company's data through APIs, reports, search, exports, or background jobs.

## Currency
- Use ISO 4217 currency codes.
- Store transaction currency and company base currency where relevant.
- Store the exchange rate used at transaction time.
- Never silently recalculate historical posted transactions using today's rate.
- Define rounding and precision rules.
- Realized/unrealized exchange differences require explicit accounting policy.

## Double-entry accounting
- Every posted journal entry must balance: total debit = total credit.
- Use database transactions for posting.
- Prevent duplicate posting.
- Posted entries are immutable; correct through reversal/adjustment documents.
- Closed periods cannot accept unauthorized postings.
- Every operational transaction must map to documented accounting rules.
- Maintain traceability from journal line to source document.
- Define account mapping and posting rules before enabling automatic posting.

## Inventory
- Distinguish on-hand, reserved, available, and in-transit quantities when those concepts are implemented.
- Record stock movements as traceable transactions.
- Define negative stock policy explicitly.
- Define costing method per company or inventory policy.
- Returns must reference original documents when possible.
- Stock and accounting effects must be atomic when posted together.

## Core entities to evaluate
Companies, Branches, Users, Roles, Permissions, UserCompanyAccess, Currencies, ExchangeRates, FiscalYears, AccountingPeriods, Accounts, JournalEntries, JournalLines, AuditLogs, Attachments.

Do not create every future table in R1 without need. Create only necessary schema plus deliberate extension points.
