# R10 SPECIFICATION — PLATFORM FOUNDATION

## Objective
Deliver the secure, multilingual, multi-currency-ready foundation for the Cloud ERP. R1 must not attempt to implement the full accounting, sales, purchasing or inventory workflows.

## Scope

### 1. Application shell
- Responsive application layout.
- Sidebar and top navigation.
- Dashboard foundation with clearly labelled placeholder metrics only where data is not yet available.
- User profile and logout.
- Company context display.

### 2. Authentication
- Login and logout.
- Secure password storage.
- Session/token handling.
- Password reset flow only if the required email infrastructure is configured.
- Login error handling and rate limiting.

### 3. Company settings
- Company legal/display name.
- Logo.
- Country.
- Default language.
- Base currency.
- Timezone.
- Contact details.
- Basic fiscal configuration placeholder; full accounting periods belong to R2.

### 4. Users and basic roles
- Create, edit, deactivate users.
- Assign roles.
- Initial roles: System Administrator, Company Administrator, Read Only.
- Server-side authorization.
- Company-scoped access.
- Fine-grained module permissions can expand in later releases.

### 5. Localization
- Arabic, Turkish and English.
- Native RTL/LTR switching.
- Locale-aware number, date and currency formatting.
- No hardcoded UI text.

### 6. Currency foundation
- ISO 4217 currency catalogue.
- Configure company base currency.
- Display currency symbols/codes correctly.
- Exchange-rate data model foundation.
- Historical rates and multi-currency accounting transactions are implemented in the relevant later releases, not falsely simulated in R1.

### 7. Audit foundation
- Record user, action, timestamp and affected entity for important R1 actions.
- Audit records must not be editable by ordinary users.

### 8. Backup and operations
- Environment configuration.
- Database migration workflow.
- Backup and restore plan documented and tested in a safe environment.
- Structured application logging.

## Out of scope
- General ledger and journal posting.
- Sales and purchase invoices.
- Stock movements.
- POS.
- Payroll.
- Manufacturing.
- AI features.

## Acceptance criteria
- A user can log in and log out securely.
- Unauthorized users cannot access protected routes or APIs.
- An administrator can manage company users and basic roles.
- Company settings persist in the database.
- Arabic RTL, Turkish LTR and English LTR work across the application shell.
- Base currency and locale formatting display correctly.
- Important R1 actions appear in the audit log.
- Database migrations run on a clean test database.
- Backup restoration is demonstrated in a non-production environment.
- Automated tests cover authentication, authorization and company data isolation.

## Required planning output before coding
1. R1 architecture proposal.
2. Chosen database and rationale.
3. ERD for R1 only.
4. Authentication and authorization flow.
5. Localization strategy.
6. Screen list and wireframes.
7. API endpoint list.
8. Migration plan.
9. Test cases.
10. Risks and open questions.

Do not begin implementation until the owner approves this plan.
