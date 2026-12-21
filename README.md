# TurboStrike Assets

Public static asset library for TurboStrike, hosted with GitHub Pages.

## Live asset portal
https://hunnsecc10000.github.io/Turbotrike-Assets-/

## Asset manifest
https://hunnsecc10000.github.io/Turbotrike-Assets-/TurboStrike%20Assets/manifest.json

## Current vehicle models
All current models are stored in `TurboStrike Assets/`:

- car10.glb
- car2.glb
- car3.glb
- car4.glb
- car5.glb
- car6.glb
- car8.glb
- car9.glb
- carcar.glb
- lambocar.glb

## URL pattern
`https://hunnsecc10000.github.io/Turbotrike-Assets-/TurboStrike%20Assets/FILE_NAME`

Example:
`https://hunnsecc10000.github.io/Turbotrike-Assets-/TurboStrike%20Assets/car10.glb`

Keep file names and capitalization exactly as listed. When adding new assets, update `TurboStrike Assets/manifest.json` and the portal's vehicle list.

Note: GitHub Pages hosts the files; it is static hosting, not a game server or database. For Godot, download remote GLB bytes and save them locally before attempting runtime loading, rather than assuming a remote URL can be passed directly to ResourceLoader.
