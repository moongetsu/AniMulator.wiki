# Frequently Asked Questions

### Does AniMulator come with console ROMs?
No. You supply your own legally owned ROM files (`.gba`, `.nes`, `.iso`, etc.). If you want to play immediately with zero setup, open the **FLASH** tab and click **Browse Flash Archive** to play thousands of classic Flash games directly from the public Internet Archive.

### Will this slow down After Effects or my renders?
No. When you are on the Library screen or the panel is closed, no emulator is running and resource usage is near zero. While you play, **Render Queue Watcher** monitors your active render and automatically pauses your game (with an optional 8-bit alert chime) the moment your render finishes.

<p align="center">
  <img src="https://raw.githubusercontent.com/moongetsu/AniMulator/main/assets/workflow-editors.svg" width="680" alt="Render Watcher Workflow"/>
</p>

### Why do I only see GBA and NES on After Effects 2020?
After Effects 2020 uses an older built-in browser engine, so AniMulator automatically uses fast offline engines for GBA and NES. You can also enable **60fps PSP** and **Flash** on AE 2020 inside **Settings > System** with 1-click portable setup. After Effects 2022 - 2026+ supports all 13 systems out of the box.

### How do I enable 60fps PSP or Native Flash?
Open **Settings (gear icon) > System**, toggle on **Enable PSP Support** (or **Enable Flash Support** on AE 2020), and click the 1-click **Install** button. AniMulator downloads the portable runtime into your user AppData folder automatically with no system-wide install required.

### Where are my saves and downloaded Flash games stored?
Everything is stored in your user AppData folder (`%APPDATA%\AniMulator\`), completely separate from After Effects' cache. Clearing your AE disk cache will never wipe your saves. You can also view, open, or delete downloaded Flash games anytime in **Settings > Downloads**.

### Why are keys triggering After Effects instead of the game (or vice versa)?
Click once inside the game viewport to send keyboard input to the game. Click anywhere in After Effects (like your timeline or comp) to return focus to AE. If **Auto-Pause** is enabled, AniMulator will automatically pause your game the moment you click back into AE.

### Does it work with Xbox, PlayStation, or Switch controllers?
Yes. Plug in or pair any USB or Bluetooth gamepad and press a button. A **Pad** badge will appear in the bottom status bar and your controller will work automatically.
