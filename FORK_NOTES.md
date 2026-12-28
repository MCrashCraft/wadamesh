# MCrashCraft WadaMesh fork — notes

Fork of [ALLFATHER-BV/wadamesh](https://github.com/ALLFATHER-BV/wadamesh), GPL-3.0.
Target board: LilyGo T-Deck / T-Deck Plus (`LilyGo_TDeck_companion_radio_touch`).

## Changes in this fork

### 1. Boot watchdog crash with an SD card (fixed)
- Symptom: with a microSD card holding many Lua apps, the T-Deck rebooted
  shortly after boot ("Task watchdog: CPU0=tile_fetch CPU1=IDLE1"). No card = fine.
- Decoded beta_112 core dump (`wadamesh-crash.elf`, rebuilt beta_112 ELF):
  `tileFetchTaskFn -> luaStoreScanInstalled(force=true) -> luaStoreScanInstalledFs
  -> fs::FS::open -> f_stat -> dir_find -> sdReadSector -> SPI`, then `task_wdt_isr`.
- Cause: the boot pre-warm of the installed-apps list runs on the core-0
  `tile_fetch` worker and opens every manifest back to back without yielding,
  so IDLE0 never feeds the task watchdog.
- Fix: `vTaskDelay(1)` per directory entry in `luaStoreScanInstalledFs`.

### 2. Battery: deeper Wi-Fi modem sleep with the screen off
- The Pager/M9 already switch Wi-Fi to `WIFI_PS_MAX_MODEM` while the screen is
  dark and no app is connected. The T-Deck now does the same.

## Roadmap (not started)
- Voice messages: Codec2 clips over the mesh (reference: MeshDeck OS, MIT).
- Pictures: small compressed images sent in chunks.
- More battery work: backlight/keyboard-light timeouts, radio duty cycle.

## Builds
GitHub Actions `build-tdeck` builds every push; bins are in the run's artifacts.
Nothing is published or deployed automatically. Flash only with a verified backup.
