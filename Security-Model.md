# Security Model

This page summarizes the intended security posture of the project.

Some specifics about the security architecture:

- Local encrypted vault SQLite database with AES-256-GCM encryption.
- Zero-knowledge authentication model.
- Memory-only active encryption key handling with session revoke lock behavior.
- Canary-based unlock validation.
- Account CRUD with encrypted fields.
- Password generator with configurable policy defaults.

## Local-First Design

The project is intended to run locally.

Current intended behavior:

- Bind to localhost by default
- Avoid LAN exposure unless explicitly enabled
- Store vault data locally
- Keep active key material in memory only where possible
- Avoid unnecessary remote services

## Authentication and Sessions

The app uses session-based access control.

Important distinction:

- Full sessions: trusted desktop/admin-level access
- Mobile sessions: limited/scoped access

## Recovery Security

Recovery flows are treated as high-risk.

Recovery import should require:

- Full authentication
- Explicit confirmation
- Snapshot validation
- Session revocation after success

## Network Security

The server should default to:

- `127.0.0.1`
- Restricted CORS
- Trusted origins only

LAN/mobile behavior should require explicit opt-in.

## Input Validation

The project includes validation for:

- CSV imports
- Logo/theme uploads
- Recovery blobs
- Stored navigation URLs
- Automation target URLs

## Recently Fixed

- Unauthenticated recovery import vulnerability
- Unsafe default LAN exposure
- Overly permissive CORS policy
- Mobile QR token over-privilege
- Recovery reset session persistence vulnerability
- Unsafe URL validation and automation target risks
- Automation job exposure and secret persistence risks
- Raw internal error leakage
- Weak CSV/logo/theme/recovery input limits
- Missing security headers and CSP protections
- Recovery PDF file handling and persistence risks
- better-sqlite3 / Electron runtime compatibility issues
- Node runtime and contributor build inconsistency

## Not Yet Audited

SeaViperCascade has not received a formal independent security audit.

Security-sensitive areas still needing review:

- Cryptographic implementation
- Recovery flows
- Mobile sync
- Desktop/Electron boundaries
- Automation engine
- Vault persistence
- Import/export handling