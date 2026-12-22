# Architectural baseline

Project: DTTV-001  
Baseline: R02, approved 15 December 2026.  
Status: conceptual architecture; not implemented or tested.

## Approved decisions

All six decisions were approved under alternative D.

| Decision | Approved direction |
|---|---|
| DTTV-001-R02-D01 | Modular Hybrid Architecture |
| DTTV-001-R02-D02 | Adaptive Native Messaging |
| DTTV-001-R02-D03 | Python Modular Professional Stack |
| DTTV-001-R02-D04 | Adaptive Event-Driven Lifecycle |
| DTTV-001-R02-D05 | Resilient Transactional Protocol |
| DTTV-001-R02-D06 | Sovereign Modular Distribution |

## Proposed component boundaries

| Component | Planned responsibility | Technology direction |
|---|---|---|
| DTTV-EXT | Browser integration and session event capture | JavaScript / Manifest V3 |
| DTTV-BRG | Browser-to-local native messaging bridge | Python / Native Messaging |
| DTTV-CORE | Session processing, coordination and domain logic | Python |
| DTTV-UI | Local desktop interface | PySide6 / Qt |
| DTTV-DB | Local persistent store | SQLite |
| DTTV-BAK | Backup and independent export facilities | JSON / HTML / backups |

Conceptual flow:

```mermaid
flowchart LR
  EXT["DTTV-EXT"] <--> BRG["DTTV-BRG"]
  BRG <--> CORE["DTTV-CORE"]
  UI["DTTV-UI"] <--> CORE
  CORE <--> DB["DTTV-DB"]
  CORE <--> BAK["DTTV-BAK"]
```

The diagram summarizes architectural responsibilities; implementation boundaries and data contracts still require detailed specification.

## Communication and lifecycle

The approved direction uses adaptive native messaging and event-driven operation. The DTTV-CP communication protocol is intended to include acknowledgment, retry, a persistent queue, atomicity and idempotence. Protocol levels L0–L4 and error identifiers E001–E015 are designated in the design baseline. Their detailed operational behaviors are not reproduced or certified here.

## Engineering direction

Python, PySide6, SQLite, JavaScript/Manifest V3, pytest, Git/GitHub and PyInstaller are planned technical choices. PowerShell and cryptographic integrity verification with SHA-256 are part of distribution planning. Inno Setup is a candidate, not a finalized installer implementation.

## Outstanding work

Storage schema, retention, snapshot semantics, interface design, security details and implementation validation must proceed through the remaining planning rounds. No live browser integration, native host, database, interface, protocol or package exists at this baseline.
