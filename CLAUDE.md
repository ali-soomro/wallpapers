# wallpapers — Cutefish Wallpaper Collection

## Purpose
System wallpaper collection. Images sourced from Unsplash.

## Build
```bash
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr && sudo cmake --install build
```

## Dependencies
None (install-only, no compilation)

## Structure
- `sources/` — 10 JPEG images:
  - `default.jpg`
  - `wallpaper-1.jpg` through `wallpaper-9.jpg`
  - Source URLs from Unsplash (various photographers)

## Install Targets
- Wallpaper files → system wallpaper directory (via `sources/CMakeLists.txt`)

## Qt5→Qt6 Migration Notes
- `cmake_minimum_version` bumped to 3.16

## Status
✅ Ported, built, installed, pushed (github.com/ali-soomro)
