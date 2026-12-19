# GG Retail POS 2.0

![Checkout on a synthetic register](images/cover.png)

A retailer needs to answer three different questions after a busy shift. What sold? How much money came in? How much belongs to a supplier? GG Retail POS keeps the sale, collection and supplier obligation separate.

## A day on the shop floor

| At the counter | In the stockroom |
| --- | --- |
| ![Cashier checkout](images/u5-cashier.png) | ![Inventory](images/inventory.png) |
| Cash, credit and split payments with receipt review | Stock availability, purchases and supplier records |
| ![Daily sales](images/sales-daily.png) | ![Consignment history](images/consignment-history.png) |
| Compare recorded sales with incoming payments | Track supplier-owned goods through sale and settlement |

## Engineering decisions

The Client runs a browser interface over a local Python application with SQLite. A sale can commit just before a browser loses its connection. The recovery flow keeps an encrypted pending sale and lets the operator explicitly retry without counting the sale twice.

A separate provider console manages onboarding, licensing, billing and support. FastAPI and PostgreSQL run behind Nginx in the local Docker rehearsal. HTTPS and database transport were tested locally. AWS infrastructure remains configuration only.

![Provider billing with synthetic data](images/billing.png)

### What happens when the connection drops?

In a local test, I interrupted checkout immediately before and after a sale was recorded. The operator could revisit the pending receipt and retry deliberately. The tests checked both the sale count and inventory movement. In a separate macOS trial, a device key and time-limited authorization let a register work offline for a bounded period.

![Provider onboarding in a synthetic account](images/customers.png)

## Verification and status

The December 2026 baseline passed 444 Client and 85 Admin backend tests with synthetic fixtures. Chrome acceptance covered 26 Client suites and three Admin suites. In a follow-up test, an administrator verified a register and issued a time-limited authorization. After expiry, the register blocked new sales while the owner could still back up and close the drawer. The macOS preview was exercised in a temporary directory. Security remediation, commercial signing, physical printer testing and Windows verification remain open.

**Proprietary software. All rights reserved.** This showcase distributes documentation and synthetic screenshots only. Third-party marks and components belong to their respective owners.

