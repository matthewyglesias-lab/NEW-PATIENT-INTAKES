# Static Release QA Report

**Product:** IPMG Sanctuary Editorial Care  
**Release:** 1.6.0  
**Packaging target:** GitHub repository and GitHub Pages  
**QA date:** 2026-07-23

## Passed checks

- Application payload preserved from the validated V1.6.0 static release
- Direct `file://` desktop launch in the validated source build
- Local hosted desktop launch in the validated source build
- 390 px mobile launch and guided intake rendering in the validated source build
- Today → New Intake → Intake Studio interaction path
- Application shell visibility and startup recovery guard
- Embedded clinic reference data and insurance directory rendering
- No page or browser-console errors during the validated launch paths
- Self-contained HTML verification with no external scripts or stylesheets
- JavaScript syntax checks across application sources
- Static project validator: 216 checks passed, 0 failed
- Core, workflow, services, API client, and security tests
- Temporary in-memory repository fallback when persistent browser storage is unavailable
- GitHub-style nested project-path HTTP retrieval returned `200 OK`
- No root-relative script, stylesheet, image, or fetch dependencies detected
- Hosted and offline HTML files verified as byte-identical

## Release boundary

This remains a synthetic-testing build and is not approved for live patient data.
