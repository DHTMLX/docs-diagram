---
sidebar_label: Hotkeys
title: Editor-Anleitungen - Hotkey-Liste
description: Erfahren Sie in der Dokumentation der DHTMLX-JavaScript-Diagram-Bibliothek mehr über die Hotkeys des Editors. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Codebeispiele und Live-Demos und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# Hotkey-Liste

In diesem Abschnitt finden Sie eine Reihe von Standard-Hotkeys, die Sie beim Erstellen eines Diagramms im Editor verwenden können, Beschreibungen der von diesen Hotkeys ausgeführten Aktionen sowie die Parameter-Zeichenfolgen der Hotkeys, die überschrieben werden können. Verwenden Sie die Eigenschaft [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), um Tastenkombinationen innerhalb des Editors zu verwalten.

| Tastenkombination             | Beschreibung                                          | Parameter-Zeichenfolge    |
|--------------------------------|------------------------------------------------------|-------------------------|
| `Alt+1`                        | Zeigt/verbirgt die Formenleiste (nur im Standardmodus)             | `"alt+1"`               |
| `Alt+2`                        | Zeigt/verbirgt die Editbar                                  | `"alt+2"`               |
| `Alt+3`                        | Zeigt/verbirgt den Rasterbereich                                | `"alt+3"`               |
| `Ctrl+Z` (Win), `CMD+Z` (macOS)| Macht die letzte Aktion rückgängig                            | `"ctrl+z"`              |
| `Ctrl+Shift+Z` (Win), `CMD+Shift+Z` (macOS)| Stellt die rückgängig gemachte Aktion wieder her           | `"ctrl+shift+z"`        |
| `Ctrl+D` (Win), `CMD+D` (macOS)| Dupliziert ein ausgewähltes Element (nur im Standardmodus)    | `"ctrl+d"`              |
| `Ctrl+C` (Win), `CMD+C` (macOS)| Kopiert ein ausgewähltes Element (nur im Standardmodus)        | `"ctrl+c"`              |
| `Ctrl+V` (Win), `CMD+V` (macOS)| Fügt ein ausgewähltes Element ein (nur im Standardmodus)        | `"ctrl+v"`              |
| `Ctrl+Alt+C` (Win), `CMD+Alt+C` (macOS)| Kopiert den Stil des ausgewählten Elements (anwendbar auf Elemente derselben Art)| `"alt+ctrl+c"`       |
| `Ctrl+Alt+V` (Win), `CMD+Alt+V` (macOS)| Wendet einen kopierten Stil auf das ausgewählte Element an (anwendbar auf Elemente derselben Art)| `"alt+ctrl+v"` |
| `Ctrl+A` (Win), `CMD+A` (macOS)| Wählt alle Elemente aus                                    | `"ctrl+a"`              |
| `Ctrl+Shift+A` (Win), `CMD+Shift+A` (macOS)| Hebt die Auswahl aller ausgewählten Elemente auf             | `"ctrl+shift+a"`        |
| `Escape`                       | Hebt die Auswahl aller ausgewählten Elemente auf; der Fokus bleibt auf dem Element | `"escape"`              |
| `Shift+Left Click`             | Fügt ein Element der Liste der ausgewählten Elemente hinzu           | (Kein direkter Parameterschlüssel von `hotkeys`) |
| `Alt+Left Click`               | Hebt die Auswahl des ausgewählten Elements auf                          | (Kein direkter Parameterschlüssel von `hotkeys`) |
| `Delete` (`Del`), `Backspace`  | Löscht ein oder mehrere Elemente                                   | `"delete"`, `"backspace"` |
| `Arrow-Left`, `Arrow-Right`, `Arrow-Up`, `Arrow-Down`| Verschiebt die ausgewählten Elemente um einen Rasterschritt. Ist nichts ausgewählt, behält die Taste ihre Browser-Funktion bei | `"arrowLeft"`, `"arrowRight"`, `"arrowUp"`, `"arrowDown"` |
| `Shift+Arrow-Left`, `Shift+Arrow-Right`, `Shift+Arrow-Up`, `Shift+Arrow-Down` | Verschiebt die ausgewählten Elemente um zehn Rasterschritte | `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"` |
| `Alt+Shift+Arrow-Left`, `Alt+Shift+Arrow-Right`, `Alt+Shift+Arrow-Up`, `Alt+Shift+Arrow-Down` | Verbindet die fokussierte Form mit der nächstgelegenen Form in dieser Richtung; Fokus und Auswahl wechseln zu dieser Form (nur im Standardmodus, bei aktivierten [Verbindungspunkten](api/diagram_editor/editor/config/connectionpoints_property.md)) | `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"`, `"alt+shift+arrowDown"` |
| `Ctrl+Mousewheel` (Win), `CMD+Mousewheel` (macOS)| Erhöht/verringert den Skalierungswert | (Kein direkter Parameterschlüssel von `hotkeys`) |

## Navigations- und Auswahltasten {#navigation-and-selection-keys}

Die folgenden Tasten verschieben den Fokus und die Auswahl im Editor. Sie hängen nicht von der Eigenschaft [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) ab und funktionieren auch mit `hotkeys: false`.

`Tab` und `Shift+Tab` verschieben den Fokus zwischen der Toolbar, der Formenleiste, dem Rasterbereich und der Editbar. Die Toolbar, die Formenleiste und der Rasterbereich sind jeweils ein Tab-Stopp; in der Editbar bewegt `Tab` den Fokus durch ihre Felder.

Die Tasten des Diagramms ohne Editor, wie `Home` und `End`, werden im Abschnitt [Tastaturnavigation](accessibility.md#keyboard-navigation) des Leitfadens zur Barrierefreiheit beschrieben.

### Rasterbereich {#grid-area}

Im Rasterbereich folgt die Auswahl dem Tastaturfokus: Das neu fokussierte Element wird zum ausgewählten Element.

| Hotkey | Beschreibung |
|--------|-------------|
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | Verschiebt den Fokus zum nächsten Element in dieser Richtung. Im Standardmodus wandert der Fokus zur nächstgelegenen Form oder Linie innerhalb derselben Gruppe oder Swimlane und verlässt den Container an dessen Rand. Im Organigramm-Modus bewegen `Arrow-Up` und `Arrow-Down` den Fokus zur vorherigen bzw. nächsten sichtbaren Karte; `Arrow-Right` klappt eine Karte aus oder wechselt zu ihrem ersten untergeordneten Element; `Arrow-Left` klappt eine Karte ein oder wechselt zu ihrem übergeordneten Element. Im Mindmap-Modus bewegen `Arrow-Up` und `Arrow-Down` den Fokus zum vorherigen bzw. nächsten Geschwisterthema auf derselben Seite, in der Reihenfolge, in der sie gezeichnet sind; der vom Wurzelelement wegweisende Pfeil klappt ein Thema aus oder wechselt zu dessen erstem untergeordneten Element, und der zum Wurzelelement hinweisende Pfeil klappt ein Thema ein oder wechselt zu dessen übergeordnetem Element |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | Verschiebt den Fokus wie `Ctrl+Arrow` und fügt das neu fokussierte Element der Auswahl hinzu |
| `Enter` | Klappt ein eingeklapptes Element aus. Andernfalls verschiebt es den Fokus in eine Gruppe oder Swimlane oder zum ersten untergeordneten Element einer Karte oder eines Themas |
| `Shift+Enter` | Klappt ein ausgeklapptes Element ein. Andernfalls verschiebt es den Fokus zur Gruppe oder Swimlane, die das Element enthält, oder zur übergeordneten Karte bzw. zum übergeordneten Thema |
| `Space` | Macht das fokussierte Element zum einzigen ausgewählten Element |
| `Shift+Space` | Fügt das fokussierte Element der Auswahl hinzu |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Öffnet den [Inline-Texteditor](guides/inline_editing.md) des fokussierten Elements |
| `Shift+F10`, die Kontextmenütaste, `Alt+Enter` (Win), `Option+Return` (macOS) | Öffnet das Aktionsmenü des fokussierten Elements: die Befehle seiner Toolbar |

### Formenleiste {#shapebar}

| Hotkey | Beschreibung |
|--------|-------------|
| `Arrow-Up`, `Arrow-Down` | Verschiebt den Fokus zur vorherigen oder nächsten Abschnittsüberschrift oder Form |
| `Home`, `End` | Verschiebt den Fokus zur ersten oder letzten Schaltfläche |
| `Enter`, `Space` | Klappt bei einer Abschnittsüberschrift den Abschnitt ein oder aus. Fügt bei einer Form die Form in der Mitte des sichtbaren Rasterbereichs hinzu; die neue Form erhält den Fokus und wird ausgewählt |

### Toolbar {#toolbar}

| Hotkey | Beschreibung |
|--------|-------------|
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | Verschiebt den Fokus zwischen den Toolbar-Elementen, einschließlich der Zoom-Schaltflächen |
| `Enter`, `Space` | Öffnet das Menü eines Elements und verschiebt den Fokus zu dessen erstem Befehl, oder aktiviert eine Schaltfläche |
| `Arrow-Down` | Öffnet das Menü eines Elements und verschiebt den Fokus zu dessen erstem Befehl |
| `Arrow-Up` | Öffnet das Menü eines Elements und verschiebt den Fokus zu dessen letztem Befehl |
| `Escape` | Schließt das Menü und setzt den Fokus wieder auf das zugehörige Element |

## Tastenkombinationen des Inline-Texteditors {#inline-text-editor-shortcuts}

Die folgenden Hotkeys sind verfügbar, wenn der [Inline-Texteditor](guides/inline_editing.md) aktiv ist. Sie können nicht über die Eigenschaft `hotkeys` konfiguriert werden.

| Hotkey | Beschreibung |
|--------|-------------|
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Öffnet den Inline-Texteditor des fokussierten Elements. Dient als Alternative zum Doppelklick. Nur für Elemente mit bearbeitbarem Text anwendbar. |
| `Shift+Enter` | Fügt einen Zeilenumbruch (`\n`) ein, ohne den Editor zu schließen. |
| `Delete` (`Del`), `Backspace` | Löscht das Zeichen an der Cursorposition. Löscht nicht das Element selbst. |
| `Enter` | Bestätigt den aktuellen Text und schließt den Editor. Da der Editor Änderungen dynamisch während der Eingabe übernimmt, markiert das Drücken der Eingabetaste den erfolgreichen Abschluss der Bearbeitung. Der Fokus kehrt zum bearbeiteten Element zurück, bei einem Linientitel zu dessen Linie. |
| `Escape` | Verwirft alle nicht gespeicherten Änderungen und schließt den Editor, wobei der Text des Elements auf den Wert vor Beginn der Bearbeitung zurückgesetzt wird. Der Fokus kehrt zum bearbeiteten Element zurück, bei einem Linientitel zu dessen Linie. |
