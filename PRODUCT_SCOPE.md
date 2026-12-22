# Product scope

Project: DTTV-001  
Baseline: R01, approved 4 December 2026 (Brazil local date).  
Status: design specification; not implemented.

## Approved decisions

All six decisions were approved under alternative D.

| Decision | Approved direction |
|---|---|
| DTTV-001-R01-D01 | Hybrid Session Vault |
| DTTV-001-R01-D02 | Hybrid Adaptive Protection |
| DTTV-001-R01-D03 | Progressive Context Preservation |
| DTTV-001-R01-D04 | Dual Lifecycle Architecture |
| DTTV-001-R01-D05 | Operational Sovereignty |
| DTTV-001-R01-D06 | Progressive Ecosystem Expansion |

## Session preservation

The design combines automatic recovery with deliberate session preservation. Context is progressive: L1 Essential Data, L2 Structural Data and L3 Extended Context. The exact field definitions, availability and compatibility depend on later specifications and browser validation. A higher level must not be assumed to be available in every browser or situation.

## Dual lifecycle

- **Recovery Vault:** rotating recovery history and snapshots, intended to support interruption or crash recovery.
- **Permanent Vault:** intentionally retained sessions and collections.
- Promotion from recovery to permanent preservation is part of the approved design.

Retention periods, compaction and snapshot scheduling remain subject to later technical decisions.

## Operational sovereignty

Local persistence and independent recovery are intended to avoid dependence on the browser's internal session files. SQLite, JSON, HTML and backups form the planned persistence/recovery ecosystem; precise schemas and recovery contracts are not yet established.

## Initial scope and exclusions

Brave on Windows 11 is the initial target. Expansion is progressive and subject to validation. The approved scope excludes cookies, passwords, form contents, unsent text and complete page copies. DTTV is not a browser credential manager or a full web-page archival tool.

No feature described here is represented as functional today.
