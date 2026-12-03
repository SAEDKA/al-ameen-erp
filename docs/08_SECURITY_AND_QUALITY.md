# SECURITY, TESTING & QUALITY STANDARD

## Security
- Secure password hashing using a modern approved algorithm.
- Secure session/token lifecycle.
- Server-side authorization on every protected endpoint.
- Least-privilege access.
- Protection against SQL injection, XSS, CSRF where applicable, IDOR and insecure file uploads.
- Rate limiting and login abuse protection.
- Secrets stored outside source control.
- Encryption in transit; protect sensitive data at rest as appropriate.
- Audit sensitive actions.
- Secure backup storage and tested restore procedures.
- Tenant/company isolation tests.
- Dependency and vulnerability checks.

## Testing
Every release must include appropriate:
- Unit tests.
- Integration tests.
- API tests.
- UI/E2E tests for critical flows.
- Permission tests.
- Regression tests.

For accounting and inventory:
- Test balanced and unbalanced entries.
- Test duplicate posting.
- Test reversals.
- Test closed accounting periods.
- Test currency precision and rounding.
- Test stock quantity and valuation.
- Reconcile operational documents with ledger and stock movements.

## Quality gates
Do not mark a release Accepted while:
- Critical or high-severity defects remain unresolved.
- Financial balances do not reconcile.
- Unauthorized access is possible.
- Migrations risk data loss.
- Critical workflows are untested.

## Evidence
Report only tests actually executed. Include command, environment, result and known limitations. Never fabricate test results.
