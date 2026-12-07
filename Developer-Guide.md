## Architecture

```mermaid
flowchart LR
  AE["After Effects Panel (CEP 9-12)"] --> UI["AniMulator UI & Library"]
  UI -->|"AE 2020"| LEG["Offline gbajs2 / jsnes"]
  UI -->|"AE 2022+"| WASM["EmulatorJS & Ruffle Web (WASM)"]
  UI -->|"Optional Native"| WIN["Win32 Docked PPSSPP / Ruffle Desktop"]
  UI -->|"Flash Archive"| IA["Internet Archive API + Local Cache"]
  AE <-->|"Render Watcher"| JSX["ExtendScript (main.jsx)"]
```

- **CEP Compatibility:** Targets `AEFT [17.0,99.9]` (CEP 9 - CEP 12). All panel JS/CSS is compatible with AE 2020 (Chromium 61 / Node 8.6.0) as well as AE 2022 - 2026+ (Chromium 88 - 99).
- **Emulation Engines:**
  - **AE 2020:** Transpiled offline `gbajs2` (GBA) and `jsnes` (NES), plus optional native Win32 borderless overlays for portable **PPSSPP** (PSP) and **Ruffle Desktop** (Flash).
  - **AE 2022+:** Local HTTP-served **EmulatorJS** (WASM) cores and **Ruffle Web** (WASM) for `.swf` files, plus optional native PPSSPP / Ruffle Desktop.
- **Flash Archive:** Queries Internet Archive's public `softwarelibrary_flash` JSON API, extracts per-game controls from metadata or decompressed `.swf` bytecode (`CWS`/`FWS`), and caches `.swf` + `.meta.json` locally.

## Local Storage Paths

- Library &amp; preferences: `%APPDATA%\AniMulator\library.json`
- Save states &amp; boxart cache: `%APPDATA%\AniMulator\saves\` and `%APPDATA%\AniMulator\boxart-cache\`
- Downloaded Flash games: `%APPDATA%\AniMulator\flash-cache\`
- Optional portable runtimes: `%APPDATA%\AniMulator\bin\ppsspp\` and `%APPDATA%\AniMulator\bin\ruffle\`

## Building from Source

```bash
npm install
npm run package
```

Outputs signed `dist/AniMulator-vX.Y.Z.zxp` and `dist/AniMulator-vX.Y.Z-manual.zip`.

## Local Dev Install (Windows)

```powershell
& ".\scripts\install.ps1"
```

Copies the extension into `%APPDATA%\Adobe\CEP\extensions\AniMulator` and enables CEP debug mode (`PlayerDebugMode`).
