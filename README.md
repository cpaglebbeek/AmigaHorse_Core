# AmigaHorse_Core

**Gedeelde emulator-core** voor alle 4 platform-varianten van [AmigaHorse](https://github.com/cpaglebbeek/Meta_AmigaHorse). Fork van WinUAE (referentie) / FS-UAE (praktische basis — finale keuze v0.0.2) + dunne platform-onafhankelijke Public API.

## Status

- **Fase:** v0.0.1 skeleton — geen code, geen submodule, alleen API-contract-skelet
- **Codenaam:** Another World
- **Volgende stap (v0.0.2):** WinUAE-direct-fork vs FS-UAE-fork-basis-keuze + per-file-license-audit + Public API draft

## Rol

- Eén C/C++ codebase met platform-onafhankelijke Public API
- Bindings: WASM (Web), SDL2 (X86), JNI (Android), via X86-binary (SteamDeck)
- Submodule in elke platform-repo (tag-gebaseerd, geen floating main)

## Bouwkeuze v0.0.2 (open)

| Optie | Voordeel | Nadeel |
|---|---|---|
| WinUAE-direct-fork | Master-source, meest accurate | Windows-centric build-system; veel werk om Linux/WASM te koppelen |
| FS-UAE-fork | Al cross-platform Linux/Mac/Win | WinUAE-fork zelf (1-2 versies achter), CMake al gedaan |
| vAmigaWeb-core voor Web + FS-UAE voor rest | Snelste Web-resultaat | Twee codebases onderhouden = drift-risico |

## Licentie

AGPL-3.0 — zie [LICENSE](LICENSE). Upstream is GPL-2.0-or-later → upgrade toegestaan. Per-file-audit verplicht bij elke upstream-merge (zie [Meta_AmigaHorse/CLAUDE.md](https://github.com/cpaglebbeek/Meta_AmigaHorse/blob/main/CLAUDE.md) en [docs/UPSTREAM_AUDIT.md](docs/UPSTREAM_AUDIT.md) — aanmaken bij eerste merge).
