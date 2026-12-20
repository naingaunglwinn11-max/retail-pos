# Retail POS 2.0

![Retail POS 2.0 — actual application screenshots](images/cover.png)

**Local-first retail management and provider administration** | Engineering portfolio

Retail POS brings checkout, stock control, customer accounts, purchasing and retail finance into a single shop workspace. A separate provider console manages customer onboarding, subscriptions, licensing, billing and support. The project is designed for small-shop desktop and landscape-tablet workflows.

## Application experience

![Retail POS sign-in](images/login.png)

The shop signs in through a dedicated retail workspace. Owner, manager and cashier permissions separate administrative and everyday sales operations. Account recovery is provider-assisted rather than public self-registration.

| Sales and checkout | Inventory and purchasing |
| --- | --- |
| ![Cashier checkout](images/u5-cashier.png) | ![Inventory workspace](images/inventory.png) |
| Cash, credit and split payments; receipt review | Product and variant records, stock availability and supplier purchasing |
| ![Daily sales report](images/sales-daily.png) | ![Consignment history](images/consignment-history.png) |
| Distinguish sales from incoming payments | Track supplier-owned goods through sale and settlement |

## Provider administration

| Customer management | Billing and revenue |
| --- | --- |
| ![Provider onboarding](images/customers.png) | ![Provider billing](images/billing.png) |
| Shop onboarding, subscriptions and licence administration | Invoices, payments, outstanding balances and service operations |

## System architecture

![Retail POS system architecture — local shop, provider service and planned AWS design](images/system-architecture.png)

The diagram distinguishes the tested local infrastructure from the proposed cloud deployment. The central arrows represent logical authorization and service exchanges, not continuous sales synchronization. Monitoring and cloud distribution are deployment design elements, not live hosted services.

| Layer | Implementation |
| --- | --- |
| Shop client | Python, browser-based HTML/CSS/JavaScript interface, local SQLite |
| Provider service | FastAPI, Uvicorn, PostgreSQL |
| Local infrastructure rehearsal | Docker, Nginx, HTTPS and database TLS |
| Commercial infrastructure design | AWS CloudFormation configuration; not deployed |

The Client keeps shop business data locally. A separate provider service handles the commercial relationship and signed installation authorizations. The local-first model supports operation during temporary loss of connectivity within valid licence rules. The final commercial offline policy is not approved yet.

## Customer and provider workflow

![Retail POS customer and provider workflow](images/customer-provider-workflow.png)

The provider prepares shop onboarding. After installation registration, signed activation and licence credentials authorize the shop; the owner sets private credentials and manages staff access. Daily retail operations remain local within valid licence rules. Support, renewals and release management belong to the separate provider console. The commercial distribution and offline policy remain subject to release acceptance.

### Engineering decisions

- **Financial consistency:** distinguish the recorded sale, collection and supplier obligation; protect stock and payments against duplicate processing.
- **Interrupted checkout:** encrypted pending-sale recovery supports explicit operator retry without counting a committed sale twice.
- **Access and licensing:** role-based Client access, signed activation, device-key and time-limited authorization trials; provider MFA and persistent session controls.
- **Recovery:** isolated backup/restore, credential rotation, session revocation and temporary service cleanup rehearsals.
- **Desktop experience:** landscape-first browser acceptance at 1280×800, 1440×900 and 1366×1024; unsigned portable macOS packaging rehearsed locally.

## Verification and release status

**Local engineering acceptance passed — 20 December 2026. Commercial release remains pending.**

| Evidence | Verified local results |
| --- | --- |
| Client backend | 444/444 tests passed |
| Provider Admin backend | 85/85 tests passed |
| Connected Client–Provider workflow | 60/60 checks passed, including licence renewal and replay rejection |
| Browser acceptance | 26 Client and 3 Admin test programs passed; three target landscape resolutions reviewed |
| Infrastructure and security controls | 54/54 TLS stack, 56/56 device transfer, 16/16 database privilege and 34/34 offline continuity checks passed |
| Distribution | Private macOS Apple Silicon package and rollback rehearsed; commercial signing, Windows and physical printer acceptance pending |

### Container security verification

The final Admin, PostgreSQL and Nginx images were scanned with Trivy using the same refreshed advisory database as the original images. Counts represent package/advisory occurrences, not unique CVEs.

| Severity | Original images | Final candidate images |
| --- | ---: | ---: |
| Critical | 0 | 0 |
| High | 71 | 0 |
| Medium | 118 | 26 |
| Low | 96 | 13 |
| Unknown | 12 | 4 |
| **Total** | **297** | **43** |

The tested container images showed a **100% reduction in reported High findings** and an **85.5% reduction in total findings**, with no new findings in the same-database comparison. The local review also exercised provider HTTPS signing, authentication, MFA, licence renewal, replay rejection, recovery and access-control boundaries. Test suites overlap and their counts are not additive.

These are point-in-time results for the tested images and local test environments, not a claim that the entire application is vulnerability-free. Lower-severity and unclassified findings, native-runtime advisory review, production signing, hardware acceptance and commercial policy decisions remain separate release gates.

Tests were conducted with synthetic fixtures and temporary local services. The cover is a composition of real application captures; individual screenshots show synthetic data and development builds. The software is an engineering preview, not an approved commercial release or live hosted service. AWS deployment has not been authorized.

**Proprietary software. All rights reserved.** This repository contains only portfolio documentation and application screenshots. No application source code or installation package is distributed. Third-party marks and components belong to their respective owners.
