# ARCHITECTURE — AmigaHorse_Core

> Platform-onafhankelijke emulator-core. Eén codebase, 4 bindings.

## Laagjes

```
┌──────────────────────────────────────────────────┐
│         Platform-Bindings (4 stuks)              │
│  bindings/wasm/   (Web)                          │
│  bindings/sdl/    (X86 + SteamDeck)              │
│  bindings/jni/    (Android)                      │
└────────────────────┬─────────────────────────────┘
                     │ C-Public API
                     ▼
┌──────────────────────────────────────────────────┐
│         Public API (include/amigahorse/)         │
│  core.h / kickstart.h / disk.h / input.h         │
│  frame.h / state.h                               │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────┐
│         Abstractie-laag (src/abstract/)          │
│  - Storage (file vs buffer)                      │
│  - Audio (sample-rate-converter)                 │
│  - Threading (std::thread vs PTHREAD-WASM)       │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────┐
│   Upstream (external/winuae of external/fs-uae)  │
│   — submodule, tag-pinned                        │
└──────────────────────────────────────────────────┘
```

## Build (vanaf v0.0.2)

CMake ≥3.20 met presets:

- `core-linux-x64` → libamigahorse.a + SDL2-binding
- `core-windows-x64` → idem (MSVC)
- `core-macos-arm64` → idem (Clang)
- `core-wasm` → amigahorse.wasm + JS-binding (Emscripten)
- `core-android-arm64` → libamigahorse.so + JNI-binding (NDK)

## Save-state-formaat (P-AMH-04 contract)

Versioned binary blob: `[magic 'AMHS'][version u32][component-tlv...]`. Backwards-compat-policy: minor version = veld-toevoeging-ok; major version = breaking.

## Open vragen v0.0.2

1. **Upstream-keuze:** WinUAE-direct vs FS-UAE-fork vs hybride
2. **JIT?** WinUAE heeft optionele JIT (alleen x86-host). Op WASM/Android = nee. Voor X86: ja in v0.x?
3. **Per-file-license-audit:** Eerste 50 source-files reviewen, baseline opstellen
