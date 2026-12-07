# Reckless Records Studio

Windows desktop control room for Reckless Records.

## Current release preparation
- Electron desktop application
- Vite renderer build
- GitHub Releases auto-update configuration
- Windows NSIS package target
- GitHub Actions workflow at `.github/workflows/release-windows.yml`

## Build locally
```powershell
npm install
npm start
```

## Publish a Windows release
1. Increase `version` in `package.json`.
2. Push a tag matching `v*`.
3. GitHub Actions builds and publishes the Windows installer and update metadata.

The GitHub repository is private. For public, token-free GitHub Releases auto-updates, change repository visibility to Public or use a properly authenticated update feed. Never embed a personal access token in the application.

This initial repository bootstrap does not yet include all local Studio source files. Upload the complete project archive contents to the repository root before creating a release.
