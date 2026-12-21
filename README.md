# OpenRB-338 – macOS 13 Ventura Intel Kompatibilitätskorrektur (`2026.1204.1105-ventura-gui-test.2`)

**Stand:** 2026-12-21  
**Aktuelle Testfassung:** `2026.1204.1105-ventura-gui-test.2` (Tag `v2026.1204.1105-ventura-gui-test.2`)  
**Basis:** `pingw33n/OpenRB-338` Release **`v2026.1204.1105`** (Commit `40b0006df69fa5781adbf5bfe12fb424223a01d4`)  
**Hinweis:** Eigenständige Kompatibilitätskorrektur und Plugin-Erweiterung, getrennt vom `RB-AI-Studio`-Entwicklungsstand. Es werden keine GitHub Actions verwendet.

## Download & Schnellstart (macOS Intel Terminal, ohne GitHub Actions)

- **Aktueller Builder (`.2`, 216 KB):** [OpenRB-338-2026.1204.1105-ventura-gui-test.2-macos-intel-builder.tar.gz](https://github.com/wibem1/OpenRB-338-ventura-test/raw/refs/tags/v2026.1204.1105-ventura-gui-test.2/OpenRB-338-2026.1204.1105-ventura-gui-test.2-macos-intel-builder.tar.gz)
- **SHA-256:** `f6bdbd205a6686f2404c9d4942b3decec1fdb4450d7369d90be4eb958055c775` (siehe auch `SHA256SUMS.txt`)

Einzelner Befehl für das **macOS-Terminal** auf dem Intel-Mac (lädt herunter, prüft SHA-256, entpackt, klont `v2026.1204.1105`, wendet den Patch an, baut und prüft das VST3-Bundle, erstellt das `.pkg` und installiert es):

```bash
curl -fsSL https://github.com/wibem1/OpenRB-338-ventura-test/raw/refs/tags/v2026.1204.1105-ventura-gui-test.2/OpenRB-338-2026.1204.1105-ventura-gui-test.2-macos-intel-builder.tar.gz -o /tmp/orb-v2.tar.gz && \
echo "f6bdbd205a6686f2404c9d4942b3decec1fdb4450d7369d90be4eb958055c775  /tmp/orb-v2.tar.gz" | shasum -a 256 -c - && \
mkdir -p ~/orb-ventura-build && tar -xzf /tmp/orb-v2.tar.gz -C ~/orb-ventura-build && \
~/orb-ventura-build/OpenRB-338-2026.1204.1105-ventura-gui-test.2-macos-intel-builder/build-and-install.sh --fast
```

*(Ohne `--fast` wird mit vollem Fat-LTO gebaut; dauert auf älteren Intel-Macs deutlich länger. Mit `--no-install` wird nur gebaut und das `.pkg` erzeugt.)*

### Verfügbare Testfassungen

| Version / Tag | Inhalt | Datei |
| --- | --- | --- |
| **`v2026.1204.1105-ventura-gui-test.2`** *(aktuell)* | Alle macOS-13-Fixes aus `.1` + Song-Modus, `.rbs` Laden/Speichern, Song-MIDI Drag & Drop / Export, durchgehende VST3-Automationsgesten | `OpenRB-338-2026.1204.1105-ventura-gui-test.2-macos-intel-builder.tar.gz` |
| `v2026.1204.1105-ventura-gui-test.1` | Erste macOS-13-Kompatibilitätsfassung (`cpal`-Entfernung, `CADisplayLink`→`NSTimer`, automatisches `wgpu`→OpenGL/`glow`-Fallback) | `OpenRB-338-2026.1204.1105-ventura-gui-test.1-macos-intel-builder.tar.gz` |

## Verifizierungsstand (2026-12-21)

**Auf der Linux-Devbox tatsächlich geprüft und bestanden:**
- `cargo test --locked -p orb-plugin`: alle 26 Test-Binaries bestanden (0 Fehler), inkl. der neuen Tests für Song-Modus / `.rbs`-Roundtrip, SMF-Type-1-Export, VST3-Logo-Drag, Menüeinträge und durchgehende VST3-Automationsgesten.
- `cargo test --locked -p orb-ui`: alle 38 Test-Binaries bestanden (0 Fehler).
- `cargo test --locked -p orb-player --no-default-features --lib`: 41 passed, 0 failed.
- `cargo clippy --locked --workspace --all-targets -- -D warnings`: 0 Warnungen / 0 Fehler.
- `cargo check --locked --target x86_64-apple-darwin -p nice-plug-egui`: bestanden.
- `cargo tree --locked -p orb-plugin -i cpal`: keine `cpal`-Abhängigkeit.
- `git apply --check` gegen Basiscommit `40b0006df69fa5781adbf5bfe12fb424223a01d4` und SHA-256-Prüfung des Raw-Tag-Downloads: exakt übereinstimmend.

**Noch offen (erfordert nativen Test auf macOS 13.7.8 Ventura Intel + REAPER 7.86):**
- Alle Punkte der Abnahme-Checkliste unten (nativer Build/Install, Laden ohne Binärpatch, Original-GUI inkl. Skalierung & Effektplugins, Song-Modus, `.rbs`-Speichern/Wiederladen, nativer `NSDraggingSession`-Drop, DAW-Automationsaufzeichnung).

## Änderungen in `2026.1204.1105-ventura-gui-test.2` (ohne Änderung der Panel-Optik)

1. **Song-Modus im VST3-Plugin + Laden & Speichern offizieller `.rbs`-Dateien:**
   - Neuer Modus `Mode::Song` / `PluginMode::Song` (rückwärtskompatibel zu bestehenden Plugin-States `"latch"`, `"gate"`, `"note"`).
   - Aktivierung über **`Options > Song Mode`** (Checkbox). Die Panel-Grafik (`bg_transport_plugin`, Layout, Größe) bleibt pixelgenau unverändert; im Song-Modus zeigt der Modus-Wahlschalter neutral nach oben (alle drei LEDs/Labels aus). Ein Klick auf Latch/Gate/Note oder Drehen des Wahlschalters wechselt zurück.
   - Bei aktiver Host-Wiedergabe folgt der Song-Modus der DAW-Timeline (inkl. `Locate`-Chasing aller 9 Tracks) und deaktiviert den internen `.rbs`-Loop, damit REAPERs eigene Loop-/Timeline-Grenzen gelten. Im Panel-Preview-Modus bleibt `loop_on` der geladenen `.rbs`-Datei erhalten.
   - **`File > Save`** und **`File > Save As...`** sind im Plugin freigeschaltet und speichern gültige ReBirth-`.rbs`-4.2.0-Dateien inklusive aller 9 `TRAK`-Chunks, Patterns, Controller-Werte und `song_mode`.

2. **Drag & Drop & Export des gesamten Songs als Multi-Track-MIDI (`.mid`):**
   - Neuer **SMF-Type-1**-Writer (`clip::song_smf`, 192 PPQ): Track 0 enthält Tempo-Meta-Event und 4/4-Taktart; Tracks 1–4 enthalten `303-1`, `303-2`, `808` und `909` auf MIDI-Kanälen 1–4 (passend zum Note-Modus des Plugins), inklusive Pattern-Wechseln, Mutes und 808-Switches. Bei leeren Tracks wird 1 Takt der aktuell gewählten Patterns exportiert.
   - **Drag & Drop direkt vom bestehenden `VST3`-Logo** im Transport-Bereich (keine optische Änderung; Mauszeiger `Grab`/`Grabbing` + Tooltip) zieht die generierte `.mid`-Datei per nativem OS-Drag in die DAW.
   - Zusätzlich steht **`File > Export Song as MIDI...`** im Menü bereit.

3. **Kontinuierliche DAW-Automationsgesten (VST3 `beginEdit` / `performEdit` / `endEdit`):**
   - Zuvor sendeten Instrument- (`editor.rs`) und Effekt-Plugins (`fx_editor.rs`) bei jedem einzelnen Frame einer Drehbewegung sofort `begin` + `set` + `end`, wodurch DAWs im Touch-Modus den Regler zwischen Frames sofort losließen.
   - Über `Port::set_held` / `Link::set_held` (Instrument) und `FxView::held` (Effekte) wird eine komplette Mausbewegung jetzt als **eine** zusammenhängende VST3-Geste geklammert (`1× beginEdit`, `N× performEdit`, `1× endEdit` beim Loslassen oder Schließen des Editor-Fensters).
   - **Hinweis:** Im Panel-**Preview**-Modus (Play-Taste auf dem OpenRB-338-Panel) sind Reglerbewegungen bewusst von der DAW isoliert. Für Automationsaufzeichnungen in REAPER die Plugin-Preview deaktiviert lassen und den **REAPER-Transport** (Touch/Latch/Write) verwenden.

## Zielumgebung

- **System:** macOS 13.7.8 Ventura, MacBookPro9,1 (Intel `x86_64`)
- **GPUs:** Intel HD Graphics 4000 / NVIDIA GeForce GT 650M
- **Host / Format:** REAPER 7.86, VST3 `x86_64` (`OpenRB-338.vst3`: Instrument + 4 Effektplugins)

## Identifizierte Ursachen (macOS 13 / Intel, unverändert aus `.1`)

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

- DSP-Engine (`crates/orb-engine`), Klangerzeugung, Preset-/Projektformat (`crates/rbs`, `crates/rbm`) und Panel-Grafik (`bg_transport_plugin`, Layout, Größe) bleiben unverändert.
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
`dist/x86_64-apple-darwin/OpenRB-338-Plugins-2026.1204.1105-ventura-gui-test.2-x86_64-apple-darwin.pkg`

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
| 11 | Song-Modus (`Options > Song Mode`) + `.rbs` Laden/Speichern inkl. aller 9 Tracks | Linux-Tests bestanden; nativer REAPER-Test offen |
| 12 | Full-Song-MIDI-Drag-and-Drop (vom `VST3`-Logo) + `File > Export Song as MIDI...` | Linux-Tests bestanden (SMF Type-1); nativer `NSDraggingSession`-Drop in REAPER offen |
| 13 | DAW-Automationsaufzeichnung (Touch/Latch/Write) als durchgehende Geste | Linux-Tests bestanden (`1× begin`, `N× set`, `1× end`); nativer REAPER-Test offen |
