# CLAUDE.md — AmigaHorse_Core

> Gedeelde emulator-core voor alle 4 platform-varianten. Verwijst naar `Meta_AmigaHorse/CLAUDE.md` voor codenaam-pool + per-file-license-audit en `Meta_Master/CLAUDE.md` voor globale regels.

## Rol

Een C/C++ emulator-core met platform-onafhankelijke Public API. Submodule in elke platform-repo.

## Codenaam

v0.0.1 = **Another World**. Volgende uit pool in `Meta_AmigaHorse/CLAUDE.md`.

## Feature & Bugfix Protocol (Color-Coded)

**Nieuwe Feature:**
- **Groen** — Interne refactor, geen Public API-wijziging → +0.0.1
- **Oranje** — Nieuwe Public API-export of nieuwe optionele param → +0.1.0
- **Rood** — Breaking change in Public API, save-state-formaat-bump (P-AMH-04) → +1.0.0

**Bugfix:**
- **Groen** — Build-systeem, README
- **Geel** — Subtiele emulatie-bug binnen één subsysteem
- **Rood** — Cycle-accuracy-regressie (P-AMH-03)

**Root Cause Analysis:** Functioneel / Technisch / Architectonisch.

## Per-file-license-audit (verplicht)

Bij elke upstream-WinUAE/FS-UAE-merge: per-file check op licentie-header. Resultaten in `docs/UPSTREAM_AUDIT.md` (aanmaken bij eerste merge). Zie `Meta_AmigaHorse/CLAUDE.md` voor het 4-stappen-proces.

## Public API (draft, finetune v0.0.2)

C-headers in `include/amigahorse/`:

- `core.h` — `ah_init/ah_shutdown`
- `kickstart.h` — `ah_load_kickstart(buf, len)` / `ah_use_aros()`
- `disk.h` — `ah_insert_adf(drive, buf, len)` / `ah_eject(drive)`
- `input.h` — `ah_set_joystick(port, dx, dy, fire)` / `ah_set_key(code, down)`
- `frame.h` — `ah_run_frame() -> framebuffer + audio_samples`
- `state.h` — `ah_save_state() / ah_load_state(buf, len)`

Bindings in subdirs: `bindings/wasm/`, `bindings/jni/`, `bindings/sdl/`.

## WhatIf Protocol

Zie `Meta_Master/CLAUDE.md`. Hier specifiek: elke wijziging in `include/amigahorse/*.h` raakt 4 platform-repos; impact per binding-laag benoemen voor commit.
