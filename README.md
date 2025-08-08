# Dolphin Menace — 3D (Electron Desktop App)

## Prereqs
- Node.js 18+

## Dev (hot reload)
```bash
npm install
npm run electron:dev
```
This runs Vite and launches Electron pointed at http://localhost:5173.

## Build installers (fast production app)
```bash
npm run electron:build
```
Outputs:
- Windows: `dist/win-unpacked` and an NSIS installer in `dist/`
- macOS: `.app` (signing/notarization not configured here)
- Linux: AppImage

## Notes
- The game is rendered with react-three-fiber (Three.js) and uses toon materials for a cartoonish-real look.
- If you want me to add code signing, app icons, or auto-updates (electron-updater), say the word.
