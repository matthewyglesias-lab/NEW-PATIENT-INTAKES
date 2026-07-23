# IPMG Sanctuary Editorial Care

**Release:** 1.6.0  
**Distribution:** GitHub repository / GitHub Pages-ready static application  
**Status:** Testing edition

IPMG Sanctuary Editorial Care is packaged as a self-contained static browser application. The hosted entry point is `index.html`; no build command, package manager, server framework, or external asset pipeline is required.

> **Testing only:** Use synthetic information. Browser storage and public static hosting are not approved for live patient data or protected health information.

## Repository layout

```text
.
├── index.html                         # Hosted application entry point
├── offline/                           # Direct-launch Windows testing edition
├── docs/                              # Deployment, security, QA, and release notes
├── .nojekyll                          # Prevents Jekyll processing on GitHub Pages
├── .gitattributes
└── .gitignore
```

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload the **contents of this folder** to the repository root and commit them to `main`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch **main**, folder **/(root)**, then save.
6. After GitHub finishes publishing, open the Pages address shown in the same settings panel.

The app is compatible with GitHub project subpaths because its runtime is self-contained and does not depend on root-relative assets.

## Local testing

Open `offline/Open IPMG Sanctuary - Offline.bat`, or open `offline/IPMG_Sanctuary_Offline_Standalone.html` directly in a supported desktop browser.

For hosted-behavior testing, serve the repository root with any local static server and open `index.html` through `http://localhost`.

## Documentation

- [Deployment guide](docs/DEPLOYMENT.md)
- [Security and data-use notice](docs/SECURITY.md)
- [QA report](docs/QA_REPORT.md)
- [Release notes](docs/RELEASE_NOTES.md)

## License and use

Internal IPMG project. No open-source license is granted. All rights reserved.
