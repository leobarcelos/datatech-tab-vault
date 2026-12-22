# DataTech Tab Vault (DTTV)

A local-first browser tab preservation, organization and session recovery project by **DataTech Labs**.

**Project status: architectural planning — no executable software is available yet.**

DTTV is intended to preserve browser sessions independently of the browser's own recovery mechanisms, combining a rotating recovery history with a curated permanent vault. Its initial target is Brave on Windows 11, with a modular design intended to support additional environments over time.

## Design objectives

- Preserve essential session data and progressively retain supported structural and contextual metadata.
- Balance automatic protection with deliberate, user-directed preservation.
- Separate temporary recovery snapshots from intentionally retained sessions and collections.
- Keep recovery and exports independent of the browser.
- Give the user control over local data, backups, updates and removal.

## Planned architecture

A Manifest V3 browser extension communicates with a Python native-messaging bridge; a modular Python core coordinates local SQLite persistence, a PySide6/Qt desktop interface, and backup/export facilities. These are approved design directions, not implemented features.

| Planning milestone | Status |
|---|---|
| R01 — Product definition | Approved, 6/6 decisions |
| R02 — Technical architecture | Approved, 6/6 decisions |
| R03 — Storage & Data Persistence | Next |
| R04–R07 | Pending |

## Documentation

- [Product scope and R01 decisions](docs/PRODUCT_SCOPE.md)
- [Architecture and R02 decisions](docs/ARCHITECTURE.md)
- [Distribution strategy](docs/DISTRIBUTION_STRATEGY.md)
- [Development status](docs/DEVELOPMENT_STATUS.md)
- [Roadmap](ROADMAP.md)
- [Project changelog](CHANGELOG.md)

There are no releases, installation instructions or functional demonstrations at this stage. The public repository records the design process; it does not certify implementation, security or interoperability.

## Licensing

A software license has not yet been selected.

Developed by DataTech Labs / [Leo Barcelos](https://github.com/leobarcelos).
