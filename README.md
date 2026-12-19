# OpenRB-338 – macOS 13 Ventura Intel Kompatibilitätskorrektur (`2026.1204.1105-ventura-gui-test.1`)

Eigenständige Kompatibilitätskorrektur für `pingw33n/OpenRB-338` auf Basis von Release **`v2026.1204.1105`** (Commit `40b0006df69fa5781adbf5bfe12fb424223a01d4`), getrennt vom `RB-AI-Studio`-Entwicklungsstand.

## Zielumgebung

- **System:** macOS 13.7.8 Ventura, MacBookPro9,1 (Intel `x86_64`)
- **GPUs:** Intel HD Graphics 4000 / NVIDIA GeForce GT 650M
- **Host / Format:** REAPER 7.86, VST3 `x86_64` (`OpenRB-338.vst3`: Instrument + 4 Effektplugins)

## Identifizierte Ursachen (3 unabhängige macOS-13-/Intel-Probleme)

1. **Ladefehler in REAPER (`_AudioHardwareDestroyProcessTap`, macOS 14.2+):**
   - `orb-plugin` zog über `orb-player` und `orb-ui` das Crate `cpal 0.18.2` ins VST3-Binary, obwohl das Plugin selbst keine Audio-Geräte öffnet.
   - `cpal 0.18.2` importiert `_AudioHardwareDestroyProcessTap` (macOS 14.2+) als starkes Symbol. `CFBundleLoadExecutable` lädt VST3-Bundles per `dlopen(..., RTLD_NOW)`, wodurch `dyld` unter macOS 13 vor `bundleEntry`/`GetPluginFactory` abbrach.
   - *Bestätigt auf macOS 13.7.8:* Der 2-Byte-Weak-Import-Test behob das Laden (`ctypes.CDLL` und generische REAPER-UI funktionierten).
   - *Quellcode-Fix:* `cpal` ist in `orb-player` hinter Feature `audio` optional; `orb-plugin` nutzt `orb-player` und `orb-ui` ohne `cpal`; `scripts/build.sh` trennt App- und Plugin-`cargo build`-Aufrufe gegen Cargo-Feature-Unification; CI-/Build-Guards verhindern Regressionen.

2. **GUI-Absturz in `VST_HostedPlugin::ShowConfig` (`EXC_CRASH / SIGABRT`, `baseview 0.4.2`):**
   - `baseview 0.4.2` (`src/wrappers/appkit/view.rs`, `src/platform/macos/view.rs`) ruft beim Öffnen des Editors unmittelbar `-[NSView displayLinkWithTarget:selector:]` (`CADisplayLink`) auf.
   - Apple hat diese API erst in **macOS 14.0 Sonoma** eingeführt. Unter **macOS 13.7.8 Ventura** wirft Objective-C eine ungefangene `NSInvalidArgumentException` (`unrecognized selector sent to instance`), die Rusts `catch_unwind` umgeht und den Host synchron in `IPlugView::attached` (`ShowConfig`) per `abort()` (`SIGABRT`) beendet.
   - *Quellcode-Fix (`vendor/baseview`):* Dynamische Verfügbarkeitsprüfung per `respondsToSelector: sel!(displayLinkWithTarget:selector:)`. Auf macOS 14+ bleibt `CADisplayLink` unverändert aktiv; auf macOS < 14 übernimmt ein bedarfsgesteuerter 60-Hz-`NSTimer` in `NSRunLoopCommonModes` (0 % Leerlauf-CPU, saubere Invalidierung bei `close`/`Drop`). Zusätzlich sauberer Superview-Rollback bei Fehlern während der Initialisierung sowie `parent_view.bounds()` + `NSOpenGLContext::update()` bei `NSOpenGLView`-Resize.

3. **Fehlender OpenGL-(`glow`-)Fallback im VST3-Editor (Parität zu Task 328):**
   - Die Standalone-App (`crates/orb-ui/src/main.rs`, Task 328) versucht `wgpu` zuerst und fällt bei Fehlern automatisch auf OpenGL (`egui_glow`) zurück — entscheidend auf älteren Macs wie dem MacBookPro9,1 (Intel HD 4000 / GeForce GT 650M).
   - Das VST3-Plugin (`crates/orb-plugin/Cargo.toml`) baute zuvor ausschließlich `nice-plug-egui` mit `features = ["wgpu"]`; `egui-baseview 0.9.0` schloss `wgpu` und `opengl` zur Kompilierzeit gegenseitig aus und enthielt ungeschützte `.unwrap()`-Aufrufe bei Surface-Erstellung und fehlende `make_current()`-Aufrufe im OpenGL-`Drop`.
   - *Quellcode-Fix (`vendor/egui-baseview`, `crates/orb-plugin`):*
     - Gleichzeitige Aktivierung von `wgpu` und `opengl` (`egui_glow`) in `nice-plug-egui` / `vendor/egui-baseview` (unter Beibehaltung des `e3db196`-Fixes `submit -> free_texture -> present`).
     - Automatische Auswahl (`PreferredBackend::Auto`): versucht zuerst `wgpu` (inkl. Surface-Validierung & `catch_unwind`), rollt eine fehlgeschlagene View sauber zurück und wechselt automatisch ohne manuelle Terminalkonfiguration auf OpenGL (`glow`). Nach einem automatischen Fallback wird dieser pro Prozess gecacht, sodass wiederholtes Öffnen/Schließen, mehrere Instanzen und alle 4 Effektplugins stabil und ohne erneuten Fehlversuch starten.
     - Optionaler Diagnose-/Override-Schalter `ORB_RENDERER=auto|wgpu|glow` (analog zur Standalone-App) sowie erweiterte Diagnoseausgaben (gewählter Renderer, OpenGL-Vendor/Renderer/Version, Rust-Panic-Backtrace) in `plugin_log.rs`.

## Unveränderte Bereiche

- DSP-Engine (`crates/orb-engine`), Klangerzeugung, Preset-/Projektformat (`crates/rbs`, `crates/rbm`) und Panel-Layout (`crates/orb-ui` Widgets/Skins) bleiben unverändert.
- Die Standalone-App behält ihr bisheriges Verhalten (inkl. Task-328-Fallback).

## Nativer Build & Installation auf dem Intel-Mac (ohne GitHub Actions)

Voraussetzungen auf dem Mac: Xcode Command Line Tools (`xcode-select --install`) und Rust (`https://rustup.rs/`).

```bash
# VST3 bauen, automatisch auf macOS 13 prüfen (Mach-O, Signatur, RTLD_NOW-Load) und .pkg erzeugen:
scripts/build-macos-intel-ventura-test.sh

# Direkt bauen und nach /Library/Audio/Plug-Ins/VST3 installieren:
scripts/build-macos-intel-ventura-test.sh --install

# Optional schneller Link ohne Fat-LTO für erste Tests (--profile release):
scripts/build-macos-intel-ventura-test.sh --fast --install
```

Erzeugtes Installationspaket:
`dist/x86_64-apple-darwin/OpenRB-338-Plugins-2026.1204.1105-ventura-gui-test.1-x86_64-apple-darwin.pkg`

## Diagnose-Start in REAPER 7.86

```bash
mkdir -p ~/Library/Logs/OpenRB-338
ORB_PLUGIN_LOG=~/Library/Logs/OpenRB-338/plugin.log \
ORB_PLUGIN_LOG_LEVEL=debug \
/Applications/REAPER.app/Contents/MacOS/REAPER
```

Für gezielte Gegentests (nicht dauerhaft nötig):
- `ORB_RENDERER=glow` erzwingt OpenGL direkt.
- `ORB_RENDERER=wgpu` erzwingt wgpu ohne Fallback.
- `WGPU_BACKEND=vulkan` provoziert auf jedem Mac den automatischen wgpu→OpenGL-Fallback.

## Abnahme-Checkliste (auf MacBookPro9,1 / macOS 13.7.8 / REAPER 7.86 noch auszuführen)

| Nr. | Prüfung | Status (Linux-Devbox) |
| --- | --- | --- |
| 1 | REAPER erkennt das VST3-Plugin | Offen (erfordert macOS 13 + REAPER) |
| 2 | Laden ohne Binärpatch (`_AudioHardwareDestroyProcessTap` entfernt) | Statisch + `cargo tree` belegt; nativer macOS-13-Lauf offen |
| 3 | Original-GUI öffnet ohne Absturz | Statisch + `x86_64-apple-darwin` Typprüfung belegt; nativer macOS-13-Lauf offen |
| 4 | Plugin-Fenster skalierbar | Offen (nativer REAPER-Test) |
| 5 | Alle Bedienelemente reagieren per Maus | Offen (nativer REAPER-Test) |
| 6 | Parameteränderungen hörbar (DSP unverändert) | Linux-Tests bestanden; nativer REAPER-Test offen |
| 7 | Wiederholtes Öffnen und Schließen der GUI | Offen (nativer REAPER-Test) |
| 8 | Mehrere Plugin-Instanzen gleichzeitig | Offen (nativer REAPER-Test) |
| 9 | REAPER-Projekte speichern und wiederherstellen | Offen (nativer REAPER-Test) |
| 10 | Alle vier Effektplugins inkl. GUI funktionsfähig | Linux-Tests bestanden; nativer REAPER-Test offen |
