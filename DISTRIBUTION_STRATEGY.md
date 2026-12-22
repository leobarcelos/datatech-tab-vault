# Distribution strategy

Baseline: DTTV-001-R02-D06 — Sovereign Modular Distribution.  
Status: approved strategy, not implemented.

## Planned distribution packages

| ID | Package |
|---|---|
| PKG001 | Full installer |
| PKG002 | Incremental update |
| PKG003 | Assisted portable package |
| PKG004 | Recovery toolkit |

Distribution through GitHub Releases, voluntary/offline-capable updates, SHA-256 integrity checks and compatibility verification are planned. The app, browser extension, communication protocol and database schema will have independent version identities, with Semantic Versioning as the reference convention.

## Data sovereignty

Application files and user data should remain separate. Reinstallation and default uninstallation are intended to preserve the vault. Removal of the vault must require a verified export or explicit choice; external backups must never be removed automatically.

Per-user installation is preferred. Native host registration and manual authorization of the browser extension must be validated before activation. PyInstaller, PowerShell and JSON are part of the planned toolchain; Inno Setup remains a candidate.

## Proposed update protocol (DTTV-UP)

1. Verify the incoming version, package and compatibility.
2. Suspend writes while preserving pending operations.
3. Create a preventive backup before migrations.
4. Apply the update and required migrations.
5. Verify consistency and operation.
6. Commit or roll back, without losing sessions captured after the backup.

These are design requirements, not guarantees of an existing updater. The twelve distribution/integration tests DT001–DT012 remain pending. No installer, update package, portable package or recovery toolkit is available.
