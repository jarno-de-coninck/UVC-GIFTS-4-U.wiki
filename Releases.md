# Release schedule

## Sprints

| Sprint | Period | Length |
|---|---|---|
| Sprint 1 | Tue 17-11-2026 - Mon 30-11-2026 | 2 weeks |
| Sprint 2 | Tue 01-12-2026 - Mon 14-12-2026 | 2 weeks | 
| Sprint 3 | Tue 15-12-2026 - Mon 11-01-2027 | 2 weeks (holiday excluded) |

## When we release

We release **on the Tuesday morning after a sprint ends**. Monday is for the sprint review and wrapping up. Tuesday is still early in the week, so if something breaks there are several working days left to fix it.

**Rules**

- **Never release on a Friday.** If a release breaks on Friday, nobody is around to fix it over the weekend.
- **Preferably on Monday or Tuesday.** Wednesday is the latest acceptable day.
- **No release after Thursday 12:00.** That includes hotfixes, unless the system is down.
- If a release slips, it moves to the **next Monday or Tuesday**, never to Friday.

## Planned releases

| Release | Date | Sprint | Scope |
|---|---|---|---|
| **v1.0.0** | **Tue 01-12-2026** | Sprint 1 | Foundation: all 8 services build and pass CI (lint and tests), RabbitMQ messaging test between services, and the webshop publishes an *order received* event that the warehouse receives. |
| **v2.0.0** | **Tue 15-12-2026** | Sprint 2 | The core happy flow of Must Haves, from order to delivery: place an order in the webshop (Webshop FR001–FR003, FR008), reserve stock in the warehouse (Warehouse FR002, FR003), print (PRINTZ FR001–FR003), ship (DHL FR001, FR004), and show the live order overview in the Control Tower (Control Tower FR001–FR003). |
| **v3.0.0** | **Tue 29-12-2026** | Sprint 3 | Exceptions and insight: scenario buttons for exceptions in PRINTZ, DHL and HK Export, exceptions and delays shown in the Control Tower (FR004, FR014–FR016), stock risk per SKU (FR011, FR012), and automatic restocking (Warehouse FR007). |

## Release checklist

1. All PRs for the sprint are merged into `develop`.
2. CI is green for **all** services (lint and tests).
3. `docker compose up` starts the complete system (TR004).
4. Smoke test: place one order in the webshop and follow it through to the Control Tower (if logic is implemented).
5. Merge `develop` into `master` via a PR, with a review from one teammate.
6. Tag the release on `master` (e.g. `v1.2.0`) and write short release notes listing the closed issues.

## Hotfixes
Look at our [[Branching Strategy]] wiki page.