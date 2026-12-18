# Changelog

## 2.3.1 — 2026-11-25

- Source documentation (Doxygen) with the release in the catalog; the program did not change

## 2.3.0 — 2026-10-13

- No limit of 600 game folders: the games are kept in memory blocks allocated as needed
- Quick start from the `GMENU.IDX` cache without scanning the game folders; Ctrl+F rescans them
- New `GMENU.IDX` version: the first start after the update scans once

## 2.2.2 — 2026-10-13

- The store and the game list call it GMenu Launcher; the folder, `GMENU.BAT` and the programs keep their names

## 2.2.1 — 2026-10-12

- `GMENU.BAT` also works when started with the `.BAT` extension (from Total Commander or Windows 98)

## 2.2.0 — 2026-10-12

- A record pool against DOS memory fragmentation; smaller methods in the code

## 2.1.0 — 2026-10-11

- The code rebuilt in layers (model, repositories, services, controllers, views) on DOSLIB, shared with DOSINST (now WEDOS)
- `GMENU.IDX` and `GMENU.STA` no longer get random bytes after the folder names
- Host unit tests and a layer check in the pipeline

## 2.0.0 — 2026-10-11

- Rewritten in C++ (Open Watcom); the programs are `GMENUPRG.EXE` and `GMEDIT.EXE` (they were `.COM`), the data files are kept

## 1.1.1 — 2026-10-11

- GMENU is in the DOSINST (now WEDOS) program store on `ftp://ftp.teletypegames.org`; the menu did not change

## 1.1.0 — 2026-10-10

- `GMEDIT.COM`: creates or edits a game's `METADATA.INI` with a form (Ctrl+E)
- Shift+F7 lists the games without `METADATA.INI`; F1 shows the keys in a scrolling table
- New `GMENU.SEL` format

## 1.0.0 — 2026-10-09

- Sort by title, year, genre or most played (F9), random game (F10), decade and player-range filters
- `RUN=`, `ARGS=` and `SETUP=` in `METADATA.INI`, play count and last played date, multi-line descriptions
- UTF-8 `METADATA.INI` / `NAME.TXT` converted to code page 437; the `GMENU.IDX` cache; the `GMENU` folder can be anywhere

## 0.3.0 — 2026-09-30

- Favorites (F6, F7), the last 10 played games (F8), mouse wheel, match count in the header

## 0.2.1 — 2026-09-30

- Wrap-around navigation in the game and file lists; the source split into modules

## 0.2.0 — 2026-09-28

- `METADATA.INI` per game (name, genre, year, players, description), the list as a table, a detail page
- Search in titles, folders and descriptions; filters by genre, year and players; the menu remembers its state

## 0.1.0 — 2026-09-28

First release: lists the game folders by their `NAME.TXT` and starts the selected game's program.
