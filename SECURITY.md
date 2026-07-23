# Release Notes — 1.6.0 GitHub Repository Edition

## Packaging changes

- Repackaged the corrected static application as a clean GitHub repository root
- Added `.nojekyll` for direct GitHub Pages publishing
- Removed Netlify-specific configuration and redirect/header files
- Added repository documentation, deployment instructions, security guidance, and QA records
- Preserved a separate direct-launch offline testing edition
- Kept the hosted and offline application payloads synchronized

## Application stability carried forward

- Workspace visibility recovery at startup
- Guarded browser-storage initialization
- Temporary in-memory fallback when persistent storage is unavailable
- Self-contained static runtime with no build step
- Desktop and mobile launch verification
