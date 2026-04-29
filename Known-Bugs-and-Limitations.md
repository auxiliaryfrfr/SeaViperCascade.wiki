# Known Bugs and Limitations

This page tracks known issues, incomplete behavior, and areas that still need testing.

## Known Issues

- Mobile QR sync / LAN networking behavior needs further testing.
- Vite currently emits deprecated `esbuild` / `optimizeDeps.esbuildOptions` warnings during build.
- The app still uses the default Electron icon.
- UI/UX is incomplete and needs visual redesign.
- Some features may exist in code but are not fully verified end-to-end.

## Current Limitations

- The app is not ready for general password storage use.
- Most user-facing flows need additional manual QA.
- Local/private URLs may be rejected by stricter security validation.

## Needs Verification

- Recovery PDF export/import behavior
- CSV import behavior
- Vault persistence across restarts
- Automation job behavior
- Mobile session permission boundaries
- App data cleanup and reinstall behavior