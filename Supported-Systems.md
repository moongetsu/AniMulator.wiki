# Supported Systems

AniMulator supports **13 retro consoles plus Adobe Flash (`.swf`)**. After Effects 2022 through 2026+ supports all systems out of the box, while After Effects 2020 includes built-in offline GBA and NES engines plus 1-click portable setup for 60fps PSP and Flash.

| System | File Types | AE 2020 | AE 2022 - 2026+ | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Game%20Boy%20Advance.png" width="24" align="absmiddle" alt="GBA"/> **Game Boy Advance (GBA)** | `.gba` | Built-in | Built-in | Auto-saves progress |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Nintendo%20Entertainment%20System.png" width="24" align="absmiddle" alt="NES"/> **Nintendo (NES)** | `.nes` | Built-in | Built-in | Offline ready |
| <img src="https://raw.githubusercontent.com/moongetsu/AniMulator/main/assets/flash-icon.svg" width="22" align="absmiddle" alt="Flash"/> **Adobe Flash** | `.swf` | Optional (1-click) | Built-in | Includes built-in Flash Archive browser |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Sony%20-%20PlayStation%20Portable.png" width="24" align="absmiddle" alt="PSP"/> **PlayStation Portable (PSP)** | `.iso`, `.cso` | Optional (1-click) | Optional (1-click) | Full 60fps docked via portable PPSSPP |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System.png" width="24" align="absmiddle" alt="SNES"/> **Super Nintendo (SNES)** | `.sfc`, `.smc` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Game%20Boy%20Color.png" width="24" align="absmiddle" alt="GB/GBC"/> **Game Boy / GBC** | `.gb`, `.gbc` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Nintendo%2064.png" width="24" align="absmiddle" alt="N64"/> **Nintendo 64 (N64)** | `.n64`, `.z64`, `.v64` | - | Built-in | Controller recommended |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Nintendo%20-%20Nintendo%20DS.png" width="24" align="absmiddle" alt="NDS"/> **Nintendo DS (NDS)** | `.nds` | - | Built-in | Mouse works as touch screen |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Sony%20-%20PlayStation.png" width="24" align="absmiddle" alt="PS1"/> **PlayStation 1 (PS1)** | `.chd`, `.bin`, `.cue`, `.pbp` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Sega%20-%20Mega%20Drive%20-%20Genesis.png" width="24" align="absmiddle" alt="Genesis"/> **Sega Genesis / MD** | `.md`, `.gen`, `.smd` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Sega%20-%20Master%20System%20-%20Mark%20III.png" width="24" align="absmiddle" alt="SMS/GG"/> **Sega Master System / GG** | `.sms`, `.gg` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/Atari%20-%202600.png" width="24" align="absmiddle" alt="Atari"/> **Atari 2600 / 7800** | `.a26`, `.a78` | - | Built-in | 3 visual save slots |
| <img src="https://raw.githubusercontent.com/libretro/retroarch-assets/master/xmb/monochrome/png/MAME.png" width="24" align="absmiddle" alt="Arcade"/> **Arcade (MAME / FBNeo)** | `.zip` | - | Built-in | 3 visual save slots |

## Optional 1-Click Portable Engines

- **60fps PSP (PPSSPP):** Open **Settings (gear icon) > System**, toggle on **Enable PSP Support**, and click **Install PPSSPP**. Includes 1x to 4x internal resolution, Vulkan / D3D11 / OpenGL backend selector, 2x fast-forward, and 1-click quick-save.
- **Native Flash on AE 2020 (Ruffle Desktop):** Open **Settings > System**, toggle on **Enable Flash Support (AE 2020 Native)**, and click **Install Ruffle**.
