# Conway's Game of Life — RLE Neon Edition

## English

### Overview

An interactive, neon-styled Conway's Game of Life built with HTML Canvas and Tailwind via CDN. It supports classic presets, custom RLE import, and local storage for your own patterns.

### Features

- Play/pause simulation with adjustable speed (1–60 FPS) and live generation/population counters.
- Drawing: click/drag to toggle cells; clear or randomize the board for new seeds.
- Pattern Library: categorized presets (Classics, Spaceships, Complex Systems, Guns & Factories, Methuselahs, Monsters).
- Custom RLE import: paste RLE (auto-detects `#N` name header), save, select, and delete your own patterns.
- Storage: user patterns persist in browser Local Storage.
- UI: neon glassmorphism look, info overlay explaining rules and controls.
- Responsive canvas that resizes with the viewport while preserving the current pattern.

### Controls

- Play/Pause button toggles simulation.
- Speed slider sets FPS; label shows the current value.
- Random fills the grid with a sparse random state; Clear wipes it.
- Pattern dropdown loads presets or your saved patterns; Delete removes a selected custom pattern.
- "+" opens the Add Pattern modal; paste RLE and name, then Save.

### Running locally

- No build step required: open `index.html` in a modern browser.
- Tailwind is loaded from the CDN; offline use requires bundling Tailwind yourself.

### Tech stack

- HTML5 Canvas rendering with a lightweight JS engine for the Life rules.
- Tailwind CSS via CDN for styling.

### Notes

- Grid resolution is fixed to 8px cells; rendering uses a subtle grid and glow for live cells.
- Pointer interactions rely on mouse events; touch devices may need pointer-event support for full drawing control.

### License

- License: Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).
- Private/non-commercial use allowed; attribution required.
- For commercial use, obtain permission first.
- This is a brief summary, not legal advice; full text: https://creativecommons.org/licenses/by-nc/4.0/.

---

## Deutsch

### Überblick

Ein interaktives, neon-stilisiertes Conway's Game of Life mit HTML Canvas und Tailwind über CDN. Unterstützt klassische Presets, eigenen RLE-Import und lokale Speicherung deiner Muster.

### Funktionen

- Simulation starten/pausieren, einstellbare Geschwindigkeit (1–60 FPS) mit laufender Anzeige für Generation und Population.
- Zeichnen: Klicken/ziehen zum Umschalten von Zellen; Clear oder Random für neue Startzustände.
- Pattern Library: kategorisierte Presets (Classics, Spaceships, Complex Systems, Guns & Factories, Methuselahs, Monsters).
- Eigener RLE-Import: RLE einfügen (erkennt `#N`-Name automatisch), speichern, auswählen und löschen.
- Speicherung: eigene Muster bleiben im Local Storage des Browsers erhalten.
- UI: neon/glassmorphism-Look, Info-Overlay mit Regeln und Steuerung.
- Responsives Canvas passt sich der Viewport-Größe an und erhält das aktuelle Muster.

### Steuerung

- Play/Pause schaltet die Simulation.
- Speed-Slider setzt die FPS; Anzeige zeigt den aktuellen Wert.
- Random füllt das Grid zufällig dünn; Clear leert es.
- Pattern-Dropdown lädt Presets oder gespeicherte Muster; Delete entfernt ein ausgewähltes eigenes Muster.
- "+" öffnet das Add-Pattern-Modal; RLE und Name einfügen, dann speichern.

### Lokal starten

- Kein Build-Schritt nötig: `index.html` im modernen Browser öffnen.
- Tailwind kommt aus dem CDN; für Offline-Nutzung Tailwind lokal bündeln.

### Technischer Stack

- HTML5-Canvas-Rendering mit schlankem JS-Engine für die Life-Regeln.
- Tailwind CSS per CDN für das Styling.

### Hinweise

- Grid-Auflösung ist auf 8px-Zellen gesetzt; Rendering nutzt dezentes Grid und Glow für lebende Zellen.
- Pointer-Interaktionen basieren auf Maus-Events; Touch-Geräte benötigen ggf. Pointer-Event-Support für vollständiges Zeichnen.

### Lizenz

- Lizenz: Creative Commons Namensnennung-Nicht kommerziell 4.0 International (CC BY-NC 4.0).
- Private/nicht-kommerzielle Nutzung erlaubt; Namensnennung erforderlich.
- Für kommerzielle Nutzung bitte vorab eine Erlaubnis einholen.
- Dies ist eine Kurzinfo, keine Rechtsberatung; vollständiger Text: https://creativecommons.org/licenses/by-nc/4.0/.
