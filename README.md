# Retro S3 web installer

Installs Retro S3 (a retro game handheld: Game Boy / Color, NES, Master System, Game Gear and
SG-1000 with a Bluetooth LE pad) on the LCDwiki / Hosyond 2.8" ESP32-S3 Display (ES3C28P) from a
browser over USB: computers with Chrome or Edge (Web Serial), Android phones with Chrome and an OTG
cable (WebUSB).

firmware/boot.bin goes to 0x0, firmware/app.bin to 0xe000 and firmware/cheats.bin (the built-in cheat
pack) to 0x610000, so the settings (NVS 0x9000-0xDFFF) are kept; "erase" wipes the whole chip first.
Games and saves live on the microSD card and are never touched. The page refuses boards that are not
ESP32-S3 or have less than 16MB flash. Installs go through this page only, so each one is counted.
No games are included.

Source: https://github.com/sfttech2000/esp32s3_bb_emulator (GPLv2; emulator cores from retro-go).
Cheat pack: libretro-database, CC BY-SA 4.0. Uses esptool-js 0.6.1 (Apache-2.0), vendored in
mobile/esptool-js/ with its licence. Screenshots: Nova the Squirrel (NovaSquirrel, GPL-3.0) and
µCity (AntonioND, graphics CC BY-SA 4.0). Made by tee & claude.
