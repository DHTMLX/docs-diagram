---
sidebar_label: Konformitätsbericht (VPAT)
title: Konformitätsbericht zur Barrierefreiheit
description: Erfahren Sie mehr über den Konformitätsbericht zur Barrierefreiheit in der Dokumentation der JavaScript-Bibliothek DHTMLX Diagram. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, probieren Sie Codebeispiele und Live-Demos aus und laden Sie eine kostenlose 30-tägige Testversion von DHTMLX Diagram herunter.
---

# Konformitätsbericht zur Barrierefreiheit

Dieser Bericht dokumentiert, wie DHTMLX Diagram die wichtigsten Standards zur Barrierefreiheit erfüllt. Er folgt der Struktur des **VPAT® 2.5 (International Edition)**, sodass Sie ihn direkt mit Ihrer eigenen Beschaffungs- oder Compliance-Checkliste abgleichen können. Einen aufgabenorientierten Überblick über die Barrierefreiheitsfunktionen und deren Konfiguration finden Sie im Leitfaden [Barrierefreiheit](accessibility.md).

**Name des Produkts/Version:** DHTMLX Diagram v`<VERSION>`, einschließlich Diagram Editor

**Berichtsdatum:** `<DATE>`

**Produktbeschreibung:** DHTMLX Diagram ist eine interaktive JavaScript-Komponente zum Erstellen von Diagrammen im Webbrowser: Flussdiagramme, Organigramme, Mindmaps, PERT-Diagramme, Gruppen und Swimlanes. Diagram Editor fügt eine Toolbar, eine Shapebar (Formenpalette), eine Editbar (Eigenschaftenfeld) und eine Inline-Textbearbeitung zum Erstellen und Ändern von Diagrammen hinzu. Es wird in die Web-Anwendung des Integrators eingebettet.

**Kontaktinformationen:** [info@dhtmlx.com](mailto:info@dhtmlx.com)

## Hinweise {#notes}

- Dieser Bericht bewertet DHTMLX Diagram in seiner **empfohlenen Konfiguration für Barrierefreiheit**: WAI-ARIA-Ausgabe und Tastaturnavigation (immer aktiv), die Hotkeys des Editors, Verbindungspunkte und die Editbar (standardmäßig aktiviert) sowie ein AA-konformes Farbschema, das über `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")` oder das entsprechende Attribut `data-dhx-theme` ausgewählt wird. Wenn eine Konformitätsstufe von dieser Konfiguration abhängt, geben die Anmerkungen dies an. Hinweise zur Einrichtung finden Sie im Leitfaden [Barrierefreiheit](accessibility.md).
- DHTMLX Diagram ist **Webinhalt**, der von der Anwendung des Integrators gerendert wird. Verantwortlichkeiten auf Seitenebene (der Seitentitel, `<html lang>`, Mechanismen zum Überspringen/Umgehen und die seitenweite Navigation) liegen bei der Anwendung des Integrators und werden als *Nicht anwendbar* mit einer Erläuterung gemeldet.
- Formvorlagen, Farben, Text und Bilder, die vom Integrator als Daten bereitgestellt werden, sind Teil des Inhalts der Anwendung des Integrators und werden nicht als Teil des Produkts bewertet.
- In den WCAG-Tabellen ist nur die Antwort **Web** ausgefüllt. Die Zeilen *Electronic Docs*, *Software*, *Closed* und *Authoring Tool* sind *Nicht anwendbar*: Das Produkt ist keine eigenständige (Nicht-Web-)Software, keine geschlossene Funktionalität, kein Autorenwerkzeug und kein elektronisches Dokumentationsstück.

**Verwendete Bewertungsmethoden:** Die Tests wurden mit einer Kombination aus automatisiertem Testen (axe-core sowie skriptgesteuerte Prüfungen für Tastatur, Fokus, Kontrast, Zielgröße, Zoom, Reflow und Textabstand, ausgeführt im Browser für die Themes Standard, Dunkel, `contrast-light` und `contrast-dark`), manueller Codeüberprüfung der Komponentenquellen und Stylesheets (die Rollen, Zustände und zugänglichen Namen, die für jeden Teil des Diagramms und des Editors ausgegeben werden, die Tastaturbehandlung und das Fokusmodell des Diagramms und jedes Editorbereichs, die Ansagen sowie die Farb-Tokens der Themes, wobei die Kontrastverhältnisse aus diesen Tokens berechnet wurden), Tests mit assistiven Technologien (**NVDA + Firefox** unter Windows) und Browser-Overrides (200 % Zoom, Reflow bei 320 CSS-Pixeln, erzwungene Farben, reduzierte Bewegung und Emulation von Farbsehschwächen) durchgeführt.

## Anwendbare Standards / Richtlinien {#applicable-standards--guidelines}

| Standard / Richtlinie | Im Bericht enthalten |
|---|---|
| Web Content Accessibility Guidelines 2.0 | Stufe A (Nein) · Stufe AA (Nein) · Stufe AAA (Nein) |
| Web Content Accessibility Guidelines 2.1 | Stufe A (Nein) · Stufe AA (Nein) · Stufe AAA (Nein) |
| Web Content Accessibility Guidelines 2.2 | Stufe A (**Ja**) · Stufe AA (**Ja**) · Stufe AAA (Nein) |
| Überarbeitete Section-508-Standards (veröffentlicht am 18. Januar 2017; korrigiert am 22. Januar 2018) | (**Ja**) |
| EN 301 549 - V3.1.1 (2019-11) und V3.2.1 (2021-03) | (**Ja**) |

*WCAG 2.0 und 2.1 werden nicht gesondert aufgeführt. Kriterien, die WCAG als „2.1 und 2.2“ kennzeichnet, werden beantwortet, da sie Teil von WCAG 2.2 sind und von EN 301 549 referenziert werden.*

## Begriffe {#terms}

- **Unterstützt:** Die Funktionalität des Produkts verfügt über mindestens eine Methode, die das Kriterium ohne
  bekannte Mängel erfüllt, oder die es mit gleichwertiger Erleichterung erfüllt.
- **Teilweise unterstützt:** Ein Teil der Funktionalität des Produkts erfüllt das Kriterium nicht.
- **Nicht unterstützt:** Der Großteil der Produktfunktionalität erfüllt das Kriterium nicht.
- **Nicht anwendbar:** Das Kriterium ist für das Produkt nicht relevant.

## WCAG-2.x-Bericht {#wcag-2x-report}

DHTMLX Diagram ist Webinhalt, daher ist im Folgenden nur die Antwort **Web** ausgefüllt. „Erfordert das Theme
`contrast-light` oder `contrast-dark`“ und „erfordert die standardmäßig angezeigte Editbar“ sind Konfigurationsabhängigkeiten, keine Mängel.

### Tabelle 1: Erfolgskriterien, Stufe A {#table-1-success-criteria-level-a}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| **1.1.1** Nicht-Text-Inhalt | Unterstützt | Formen werden nach ihrem Text benannt, und ihr Formtyp wird als Rollenbeschreibung angegeben, zum Beispiel „Entscheidung“. Das Bild einer Bildkarte ist dekorativ (`alt=""`), da der Kartentext sie benennt. Die rein symbolbasierten Steuerelemente (die Zoom-Schaltflächen, die Befehle der Toolbar eines Elements, die Shapebar-Schaltflächen) werden nach lokalisierten Zeichenfolgen benannt, und eine Shapebar-Schaltfläche wird nach dem Text benannt, den ihre Vorschau zeigt. Formumrisse, Kopfleisten, Erweitern-Symbole, Griffe, Hilfslinien und der Auswahlrahmen sind für assistive Technologien verborgen. Linien sind ebenfalls verborgen, außer im Standardmodus des Editors, wo eine Linie fokussiert und bearbeitet werden kann; andernorts werden Verbindungen an den Formen beschrieben. |
| **1.2.1** Nur Audio oder Nur Video (aufgezeichnet) | Nicht anwendbar | Das Produkt enthält keine Audio- oder Videoinhalte. |
| **1.2.2** Untertitel (aufgezeichnet) | Nicht anwendbar | Keine aufgezeichneten Multimediainhalte. |
| **1.2.3** Audiodeskription oder Medienalternative (aufgezeichnet) | Nicht anwendbar | Keine aufgezeichneten Multimediainhalte. |
| **1.3.1** Informationen und Beziehungen | Unterstützt | Organigramme und Mindmaps werden als Baum dargestellt: `tree` und `treeitem` mit `aria-level`, `aria-setsize`, `aria-posinset` sowie, bei Elementen mit untergeordneten Elementen, `aria-expanded`. Standard- und PERT-Diagramme werden als Formenliste dargestellt: `listbox` mit der Rollenbeschreibung „Diagramm“, wobei jede Form eine `option` mit ihrem Formtyp als Rollenbeschreibung ist. Die Beschreibung einer Form listet ihre Verbindungen mit den Linientiteln auf, und eine PERT-Aufgabe ergänzt ihr Startdatum, ihre Dauer und ihr Enddatum. Gruppen, PERT-Projekte und Swimlane-Zellen sind benannte Gruppen; eine Swimlane-Zelle wird nach ihrer Zeile und Spalte benannt. Die Auswahl wird mit `aria-selected` angegeben. Editbar-Felder werden durch ihre sichtbaren Labels beschriftet. |
| **1.3.2** Sinnvolle Reihenfolge | Unterstützt | Die Lesereihenfolge folgt der Tiefensuche-Baumreihenfolge in Organigrammen und Mindmaps sowie der Reihenfolge der Daten in Standard- und PERT-Diagrammen. Mitglieder einer Gruppe oder Swimlane folgen auf ihren Container. |
| **1.3.3** Sensorische Merkmale | Unterstützt | Kein Label und keine Anweisung bezieht sich ausschließlich auf Form, Größe, Position oder Farbe. |
| **1.4.1** Verwendung von Farbe | Unterstützt | Die Auswahl wird durch einen gestrichelten Umriss angezeigt, der Tastaturfokus durch einen Ring und der erweiterte Zustand durch das Erweitern-Symbol. In den Themes `contrast-light` und `contrast-dark` haben der gedrückte Zustand eines Editbar-Umschalters und ein Drop-Ziel, das ein Element ablehnt, zusätzlich einen eingelassenen Rahmen und einen gestrichelten Umriss; um das Kriterium für diese beiden Zustände zu erfüllen, ist eines dieser Themes erforderlich, und eine unterstützte Methode erfüllt es. |
| **1.4.2** Audiosteuerung | Nicht anwendbar | Das Produkt erzeugt keine automatisch abspielende Audioausgabe. |
| **2.1.1** Tastatur | Unterstützt | Das Diagramm ist ein einzelner Tab-Stopp. Die Pfeiltasten bewegen den Fokus in Standard- und PERT-Diagrammen zur nächstgelegenen Form in dieser Richtung und folgen in Organigrammen und Mindmaps dem Baum; `Home` und `End` springen zum ersten und letzten Element; `Enter` und `Shift+Enter` bewegen den Fokus in Gruppen, Projekte und Swimlanes hinein und aus ihnen heraus und erweitern bzw. reduzieren Elemente; `Space` wählt aus und `Shift+Space` erweitert die Auswahl; `F2` bearbeitet den Text; `Shift+F10`, die Kontextmenütaste und `Alt+Enter` (`Option+Enter` auf einem Mac) öffnen die Aktionen des fokussierten Elements. Im Editor bewegen `Ctrl`/`Cmd`+Pfeiltaste den Fokus und die Auswahl, die Pfeiltasten bewegen die ausgewählten Elemente, `Alt+Shift+arrow` verbindet die fokussierte Form mit der nächstgelegenen Form in dieser Richtung, `Delete` löscht, `Escape` hebt die Auswahl auf, und `Ctrl+Z` macht die letzte Aktion rückgängig; die Toolbar und die Shapebar sind je ein Tab-Stopp und funktionieren mit den Pfeiltasten, `Enter` und `Space`, und `Tab` bewegt den Fokus durch die Editbar-Felder. Das Verschieben eines Elements in eine andere Gruppe oder unter ein anderes übergeordnetes Element sowie das Platzieren von Linienpunkten und des Linientitels sind zeigerbasierte Funktionen; Tastaturäquivalente werden vom Integrator über die öffentliche Daten-API (`diagram.data.update()` mit `parent`, `groupChildren`, `points` oder `distance`) bereitgestellt, gebunden an benutzerdefinierte Tastenkombinationen; dies erfordert eine kleine Anpassung. |
| **2.1.2** Keine Tastaturfalle | Unterstützt | `Tab` und `Shift+Tab` verlassen das Diagramm und jeden Editorbereich. Der Inline-Texteditor, Menüs, die Farbpalette und Kombinationsfeld-Listen schließen sich mit `Escape` und geben den Fokus an das Element zurück, das sie geöffnet hat. |
| **2.1.4** Tastaturkurzbefehle mit Zeichen | Unterstützt | Jede Tastenkombination verwendet `Ctrl`/`Cmd`, `Alt` oder `Shift` zusammen mit einer Taste, oder eine Nicht-Zeichen-Taste wie eine Pfeiltaste, `Delete`, `Enter`, `Escape` oder `F2`. Tastenkombinationen wirken nur, solange das Diagramm oder der Editor den Fokus hat. |
| **2.2.1** Zeitlimits | Unterstützt | Das Produkt setzt keine Zeitlimits. |
| **2.2.2** Pausieren, Beenden, Ausblenden | Unterstützt | Zwei kurze Animationen von 0,2 s und 0,5 s laufen einmalig ab. Nichts bewegt sich, blinkt oder scrollt automatisch. |
| **2.3.1** Dreimaliges Blitzen oder unterhalb des Grenzwertes | Unterstützt | Das Produkt enthält keine blinkenden Inhalte. |
| **2.4.1** Bereiche überspringen | Nicht anwendbar | Gilt auf Seitenebene; Mechanismen zum Überspringen liegen bei der Anwendung des Integrators. |
| **2.4.2** Seite hat Titel | Nicht anwendbar | Seitentitel liegen in der Verantwortung der Anwendung des Integrators. |
| **2.4.3** Fokus-Reihenfolge | Unterstützt | Die Editorbereiche folgen der Layout-Reihenfolge: Toolbar, Shapebar, Rasterbereich, Editbar. Innerhalb des Diagramms folgt der Fokus den Pfeiltasten, `Home` und `End`. Beim Schließen eines Menüs, des Inline-Texteditors oder eines Popups kehrt der Fokus zu dem Element zurück, das es geöffnet hat; nach `Delete` bewegt sich der Fokus zum nächstgelegenen verbleibenden Element, und eine aus der Shapebar hinzugefügte oder per Verbindungstaste erstellte Form erhält den Fokus. |
| **2.4.4** Linkzweck (im Kontext) | Nicht anwendbar | Die Oberfläche des Widgets selbst enthält keine Links. Links, die über Vorlagen in Formen platziert werden, werden so gerendert, wie sie erstellt wurden; ihr Zweck liegt daher bei der Anwendung des Integrators. |
| **2.5.1** Zeigergesten | Unterstützt | Keine Operation erfordert eine Mehrpunkt- oder pfadbasierte Geste. |
| **2.5.2** Zeiger-Abbruch | Unterstützt | Zeigeraktionen werden beim Loslassen abgeschlossen. Ein Druck auf eine Form wählt sie aus, was keinen Inhalt ändert und durch einen Klick an anderer Stelle rückgängig gemacht wird; im Editor startet derselbe Druck den Ziehvorgang, der die Form verschiebt. Eine aus der Shapebar gezogene Form wird nur hinzugefügt, wenn sie über dem Diagramm losgelassen wird, und ein Loslassen an anderer Stelle bricht den Vorgang ab. Jede hinzugefügte Form oder Linie kann mit `Ctrl+Z` entfernt werden. |
| **2.5.3** Beschriftung im Namen | Unterstützt | Die sichtbare Beschriftung jedes Steuerelements ist Teil seines zugänglichen Namens: Editbar-Felder, Toolbar-Elemente und Menüpunkte sowie Shapebar-Schaltflächen, die als „Hinzufügen“ mit dem Text benannt werden, den ihre Vorschau zeigt. |
| **2.5.4** Betätigung durch Bewegung | Nicht anwendbar | Keine Funktion wird durch Geräte- oder Nutzerbewegung gesteuert. |
| **3.1.1** Sprache der Seite | Nicht anwendbar | Die Dokumentsprache (`<html lang>`) wird von der Anwendung des Integrators festgelegt. |
| **3.2.1** Bei Fokus | Unterstützt | Das Bewegen des Fokus zu einer Form oder einem Steuerelement öffnet nichts und bewegt nichts. Im Editor folgt die Auswahl dem Tastaturfokus, und die Editbar zeigt das ausgewählte Element, ohne den Fokus zu übernehmen. |
| **3.2.2** Bei Eingabe | Unterstützt | Das Ändern eines Editbar-Felds aktualisiert das Diagramm direkt, ohne den Fokus zu bewegen oder ein Fenster zu öffnen. |
| **3.2.6** Konsistente Hilfe (nur 2.2) | Nicht anwendbar | Das Widget bietet keinen Hilfemechanismus; dies ist eine Angelegenheit auf Seitenebene. |
| **3.3.1** Fehlererkennung | Unterstützt | Die einzige integrierte Begrenzung des Editors, der minimale Rasterschritt, korrigiert einen zu kleinen Wert auf das Minimum und gibt die Korrektur bekannt. Eine vom Integrator zur Editbar hinzugefügte Validierung wird mit `aria-invalid` angegeben, und der Fehlertext ist die Beschreibung des Felds. |
| **3.3.2** Beschriftungen oder Anweisungen | Unterstützt | Jedes Editbar-Feld hat eine sichtbare Beschriftung. Der Inline-Texteditor öffnet sich mit dem Text, den er bearbeitet, und wird als „Text von“ mit dem Namen des Elements benannt. |
| **3.3.7** Redundante Eingabe (nur 2.2) | Nicht anwendbar | Das Produkt enthält keinen mehrstufigen Prozess, der zuvor eingegebene Informationen erneut abfragt. |
| **4.1.1** Verarbeitung | Unterstützt | Gemäß dem Erratum vom September 2023 gilt dieses Kriterium für WCAG 2.0/2.1, EN 301 549 und Revised 508 stets als erfüllt. In WCAG 2.2 ist es veraltet/entfernt. |
| **4.1.2** Name, Rolle, Wert | Unterstützt | Jede Form, jede Linie im Editor, jede Gruppe, jedes Steuerelement und jedes Feld hat eine Rolle und einen Namen. Zustände werden mit `aria-selected`, `aria-expanded`, `aria-pressed` bei Umschaltern und `aria-checked` bei Menü-Umschaltern angegeben. Der Inline-Texteditor ist ein benanntes mehrzeiliges Textfeld; Kombinationsfelder geben die aktive Option mit `aria-activedescendant` an; die Farbpalette ist ein Raster benannter Farben; Menüs und das Aktionsmenü des Elements sind benannt. |

### Tabelle 2: Erfolgskriterien, Stufe AA {#table-2-success-criteria-level-aa}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| **1.2.4** Untertitel (Live) | Nicht anwendbar | Keine Live-Multimediainhalte. |
| **1.2.5** Audiodeskription (aufgezeichnet) | Nicht anwendbar | Kein aufgezeichnetes Video. |
| **1.3.4** Ausrichtung | Unterstützt | Das Produkt schränkt seine Anzeigeausrichtung nicht ein; kein Stil hängt von der Ausrichtung ab. |
| **1.3.5** Eingabezweck bestimmen | Nicht anwendbar | Der Editor erfasst Diagrammdaten, nicht die persönlichen Daten des Nutzers, die von der WCAG-Liste der Eingabezwecke abgedeckt werden. |
| **1.4.3** Kontrast (Minimum) | Unterstützt | Um das Kriterium zu erfüllen, ist das Theme `contrast-light` oder `contrast-dark` erforderlich, und eine unterstützte Methode erfüllt es: In diesen Themes misst der gesamte Produkttext mindestens 4,5:1. In jedem Theme misst der Text von Flussformen, Karten, Mindmap-Themen, Linien, Gruppen, Swimlanes und PERT-Projekten, die Datumsangaben der PERT-Aufgaben, der Inline-Texteditor sowie der gesamte Text von Toolbar, Shapebar, Editbar und Menüs mindestens 5,8:1. Textfarben, die der Integrator über Daten oder Vorlagen festlegt, sind Inhalt des Integrators. |
| **1.4.4** Textgröße ändern | Unterstützt | Text ist HTML-Text, dessen Größe in CSS-Einheiten angegeben ist und mit dem Browser-Zoom skaliert; bei 200 % geht kein Inhalt und keine Funktion verloren, und das Diagramm scrollt in beide Richtungen. Der Editor-Zoom skaliert ebenfalls das Diagramm. |
| **1.4.5** Bilder von Text | Unterstützt | Der gesamte Produkttext ist HTML-Text; es wird kein Bild von Text verwendet. Bilder in Bildkarten sind Inhalt des Integrators. |
| **1.4.10** Textumfluss | Unterstützt | Das Diagramm ist zweidimensionaler Inhalt und scrollt in beide Richtungen. Der Editor hält seine Toolbar, Shapebar und Editbar sichtbar, während das Diagramm bearbeitet wird, was das Kriterium als Inhalt behandelt, der ein zweidimensionales Layout erfordert. |
| **1.4.11** Kontrast von Nicht-Text-Inhalten | Unterstützt | Um das Kriterium zu erfüllen, ist das Theme `contrast-light` oder `contrast-dark` erforderlich, und eine unterstützte Methode erfüllt es: In diesen Themes messen die Umrisse von Formen, Gruppen und Swimlanes, Linien, Kartenrahmen, Erweitern-Symbole, Shapebar-Vorschauen und die Ränder der Editbar-Felder mindestens 3:1 gegenüber dem, was direkt daneben liegt. In jedem Theme misst der Fokusindikator mindestens 4,9:1 und der Auswahlumriss mindestens 3,3:1 gegenüber dem Diagrammhintergrund, und die Zoom-Schaltflächensymbole mindestens 3,9:1. Farben, die der Integrator über Daten oder Vorlagen festlegt, sind Inhalt des Integrators. |
| **1.4.12** Textabstand | Unterstützt | Bei angewendetem WCAG-Textabstand bleiben die Editorbereiche, Menüs und der Text von Flussformen, Gruppen, Swimlanes und Linien lesbar. |
| **1.4.13** Einblendungen bei Hover oder Fokus | Unterstützt | Tooltips bleiben sichtbar, solange sich der Zeiger über ihnen befindet, verschwinden nicht von selbst und schließen sich mit `Escape`. |
| **2.4.5** Mehrere Wege | Nicht anwendbar | Gilt für das Auffinden von Seiten innerhalb einer Gruppe von Webseiten; außerhalb des Geltungsbereichs für eine einzelne eingebettete Komponente (Angelegenheit der Anwendung des Integrators). |
| **2.4.6** Überschriften und Beschriftungen | Unterstützt | Das Diagramm wird nach seiner Option `ariaLabel` benannt, die standardmäßig einem lokalisierten Namen des Diagrammtyps entspricht, zum Beispiel „Flussdiagramm“ oder „Organigramm“. Toolbar, Shapebar, Rasterbereich und Editbar des Editors sind benannte Bereiche; Felder werden nach ihren Beschriftungen benannt und Shapebar-Schaltflächen nach dem, was ihre Vorschau zeigt. |
| **2.4.7** Sichtbarer Fokus | Unterstützt | Eine fokussierte Form, Gruppe oder Swimlane zeigt außerhalb ihres Rands einen 2 px breiten Ring in der Theme-Fokusfarbe, und eine fokussierte Zeilen- oder Spaltenüberschrift zeigt ihn innerhalb ihres Rands. Eine fokussierte Linie im Standardmodus des Editors zeigt den Ring entlang der Linie. Im Editor zeigt ein Element, das als einziges ausgewählt ist, den Fokus durch seinen gestrichelten Auswahlumriss. Toolbar-Schaltflächen, Shapebar-Schaltflächen, Felder und Menüpunkte zeigen den Fokusindikator der Suite-Steuerelemente. |
| **2.4.11** Fokus nicht verdeckt (Minimum) (nur 2.2) | Unterstützt | Nach jeder Tastaturbewegung ist das fokussierte Element sichtbar und wird nicht von den Editorbereichen, der Toolbar eines Elements oder einem Menü verdeckt. |
| **2.5.7** Ziehbewegungen (nur 2.2) | Unterstützt | Alternativen zum Ziehen mit einem einzelnen Zeiger: Ein Klick auf eine Shapebar-Schaltfläche fügt die Form hinzu; der Befehl „Verbinden“ der Toolbar eines Elements, gefolgt von einem Klick auf eine Form, verbindet zwei Formen; Position, Größe und Winkel werden in den Editbar-Feldern festgelegt, wo auch die Form einer Linie gewählt wird; Swimlane-Zeilen und -Spalten werden über ihre Kopfmenüs hinzugefügt, verschoben und gelöscht. Für das Verschieben eines Elements in eine andere Gruppe oder unter ein anderes übergeordnetes Element sowie für das Platzieren von Linienpunkten und des Linientitels werden Alternativen ohne Ziehen vom Integrator über die öffentliche Daten-API (`diagram.data.update()` mit `parent`, `groupChildren`, `points` oder `distance`) bereitgestellt, gebunden an Steuerelemente oder benutzerdefinierte Tastenkombinationen; dies erfordert eine kleine Anpassung. |
| **2.5.8** Zielgröße (Minimum) (nur 2.2) | Unterstützt | Steuerelemente sind mindestens 24 mal 24 CSS-Pixel groß oder stehen ausreichend auseinander. Die End- und Punktgriffe einer ausgewählten Linie haben einen 24 mal 24 Pixel großen Trefferbereich, und die Toolbar einer Linie ist frei von ihnen platziert. Die Größengriffe und der Drehgriff einer Form haben ein Äquivalent in der Editbar, die Position, Größe und Winkel festlegt; um das Kriterium für sie zu erfüllen, ist die Editbar erforderlich, und eine unterstützte Methode erfüllt es: Der Editor zeigt sie standardmäßig an. |
| **3.1.2** Sprache von Teilen | Unterstützt | Alle Oberflächentexte stammen aus der aktiven Locale, die der Integrator festlegt und zur Laufzeit wechseln kann; das Widget fügt keinen Text in einer anderen Sprache hinzu. |
| **3.2.3** Konsistente Navigation | Nicht anwendbar | Gilt für eine Gruppe von Webseiten; Angelegenheit der Anwendung des Integrators. |
| **3.2.4** Konsistente Kennzeichnung | Unterstützt | Ein Befehl hat einen Namen in der Toolbar, seinen Menüs, den Elementaktionen und Tooltips. |
| **3.3.3** Vorschläge bei Fehlern | Unterstützt | Das Rasterschritt-Feld korrigiert einen Wert unterhalb seines Minimums auf das Minimum und gibt die Korrektur bekannt. Ein vom Integrator für ein Editbar-Feld festgelegter Fehlertext wird als Beschreibung des Felds vorgelesen. |
| **3.3.4** Fehlervermeidung (rechtlich, finanziell, Daten) | Unterstützt | Löschen und Bearbeiten können mit `Ctrl+Z` rückgängig gemacht und mit `Ctrl+Shift+Z` wiederhergestellt werden. Integratoren können ein Hinzufügen oder Entfernen über die Ereignisse `beforeAdd` und `beforeRemove` der Diagrammdaten abbrechen. |
| **3.3.8** Barrierefreie Authentifizierung (Minimum) (nur 2.2) | Nicht anwendbar | Das Produkt führt keine Authentifizierung durch. |
| **4.1.3** Statusmeldungen | Unterstützt | Eine höfliche Statusregion pro Diagramm (`role="status"`) gibt bekannt, was der Fokus nicht vermittelt: ein gelöschtes Element, eine hergestellte oder nicht mögliche Verbindung, das Ende eines Auto-Layouts, die Zoomstufe, einen korrigierten Rasterschritt sowie Änderungen an Swimlane-Zeilen und -Spalten. Auswahl, Erweitern und Reduzieren sowie eine hinzugefügte Form werden durch das fokussierte Element selbst vermittelt. |

## Überarbeiteter Section-508-Bericht {#revised-section-508-report}

Auf WCAG abgebildete Vorgaben werden im obigen WCAG-2.x-Bericht beantwortet und hier referenziert. Kapitel 4
(Hardware) ist Nicht anwendbar, da DHTMLX Diagram eine Softwarekomponente ohne Hardware oder physische Steuerelemente ist.

### Kapitel 3: Funktionale Leistungskriterien {#chapter-3-functional-performance-criteria}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| 302.1 Ohne Sehvermögen | Unterstützt | Mit einem Screenreader bedienbar: Das Diagramm wird als Formenliste oder als Baum mit Namen, Formtypen, Verbindungen und Zuständen dargestellt; jeder Editorbereich, jedes Steuerelement und jedes Feld hat eine Rolle und einen Namen; Statusmeldungen werden über eine höfliche Live-Region angesagt; und die Tastatur deckt das Diagramm und jeden Editorbereich ab. Siehe WCAG 1.3.1, 2.1.1, 4.1.2, 4.1.3. |
| 302.2 Mit eingeschränktem Sehvermögen | Unterstützt | Text skaliert mit dem Browser-Zoom bis zu 200 %, das Diagramm scrollt in beide Richtungen, und der AA-Kontrast für Text- und Nicht-Text-Teile wird durch die Themes `contrast-light` und `contrast-dark` erfüllt. Siehe WCAG 1.4.3, 1.4.4, 1.4.10, 1.4.11. |
| 302.3 Ohne Farbwahrnehmung | Unterstützt | Auswahl, Fokus und der erweiterte Zustand werden durch einen Umriss, einen Ring und ein Symbol angezeigt und als `aria-selected` und `aria-expanded` angegeben; in den Themes `contrast-light` und `contrast-dark` tragen ein gedrückter Editbar-Umschalter und ein abgelehntes Drop-Ziel zusätzlich einen Rahmen oder einen Umriss. Siehe WCAG 1.4.1. |
| 302.4 Ohne Hörvermögen | Unterstützt | Es werden keine Informationen durch Ton vermittelt. |
| 302.5 Mit eingeschränktem Hörvermögen | Unterstützt | Es werden keine Informationen durch Ton vermittelt. |
| 302.6 Ohne Sprache | Unterstützt | Zur Bedienung des Produkts ist keine Spracheingabe erforderlich. |
| 302.7 Mit eingeschränkter Handhabung | Unterstützt | Das Diagramm und der Editor sind über die Tastatur bedienbar; es ist keine pfadbasierte oder Mehrpunktgeste erforderlich; für das Ziehen gibt es Alternativen mit einem einzelnen Zeiger; und Steuerelemente sind mindestens 24 mal 24 CSS-Pixel groß oder stehen ausreichend auseinander. Siehe WCAG 2.1.1, 2.5.1, 2.5.7, 2.5.8. |
| 302.8 Mit eingeschränkter Reichweite und Kraft | Unterstützt | Über die Tastatur bedienbar; keine Anforderungen an physische Reichweite, Kraft oder Zeitvorgaben. |
| 302.9 Mit eingeschränkten sprachlichen, kognitiven und Lernfähigkeiten | Unterstützt | Ein Befehl hat einen Namen in der Toolbar, seinen Menüs, den Elementaktionen und Tooltips, und Löschen und Bearbeiten können mit `Ctrl+Z` rückgängig gemacht und mit `Ctrl+Shift+Z` wiederhergestellt werden. Siehe WCAG 3.2.4, 3.3.4. |

### Kapitel 5: Software {#chapter-5-software}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| 501.1 Geltungsbereich – Einbeziehung von WCAG 2.0 AA | Siehe WCAG-2.x-Bericht | Siehe den obigen WCAG-2.x-Bericht. |
| 502 Interoperabilität mit assistiven Technologien | Nicht anwendbar | Gilt für Nicht-Web-(Plattform-)Software. DHTMLX Diagram ist Webinhalt, der dem Accessibility-Tree des Browsers Standard-DOM und ARIA bereitstellt; die Interoperabilität wird durch die WCAG-Ergebnisse abgedeckt (Abschnitt 9 / 501.1). |
| 503 Anwendungen | Nicht anwendbar | Gilt für Nicht-Web-Plattformsoftware; das Produkt ist Webinhalt. |
| 504.2 Erstellen oder Bearbeiten von Inhalten | Nicht anwendbar | DHTMLX Diagram ist kein Autorenwerkzeug für Webinhalte: Der Editor ändert Diagrammdaten, nicht barrierefreiheitsrelevante Webinhalte. |

### Kapitel 6: Unterstützende Dokumentation und Services {#chapter-6-support-documentation-and-services}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| 602.2 Funktionen für Barrierefreiheit und Kompatibilität | Unterstützt | Die Dokumentation beschreibt die Barrierefreiheitsfunktionen des Produkts: Der Leitfaden [Barrierefreiheit](accessibility.md) behandelt das WAI-ARIA-Modell des Diagramms und des Editors, das Tastaturmodell des Diagramms und jedes Editorbereichs, die Zeigeralternativen, die kontrastreichen Themes und die Fokusindikatoren, zusammen mit der zugehörigen Konfiguration, der Methode [`announce()`](api/diagram/announce_method.md) und den [lokalisierbaren `aria_*`-Zeichenfolgen](accessibility.md#translatable-screen-reader-names). |
| 602.3 Elektronische Supportdokumentation | Unterstützt (siehe WCAG-2.x-Bericht) | Die Dokumentationsseite wird als Webinhalt bereitgestellt und so gepflegt, dass sie WCAG 2.2 AA erfüllt. |
| 602.4 Alternative Formate für nicht-elektronische Supportdokumentation | Nicht anwendbar | Die Dokumentation wird ausschließlich elektronisch bereitgestellt; es gibt keine nicht-elektronischen (gedruckten) Supportdokumente. |
| 603.2 Informationen zu Funktionen für Barrierefreiheit und Kompatibilität | Unterstützt | Die Barrierefreiheitsfunktionen des Produkts sind öffentlich im Leitfaden [Barrierefreiheit](accessibility.md) dokumentiert und können auf Anfrage über den Support-Kanal bereitgestellt werden. |
| 603.3 Berücksichtigung von Kommunikationsbedürfnissen | Unterstützt | Der Support wird über einen textbasierten E-Mail-Kanal bereitgestellt; Nutzer interagieren über ihre eigenen assistiven Technologien. |

## EN-301-549-Bericht {#en-301-549-report}

Abschnitt 9 (Web) bildet den obigen WCAG-2.x-Bericht direkt ab und stellt die inhaltliche Bewertung für
dieses Webprodukt dar. Die Abschnitte für Telefonie, Video und Hardware (Abschnitte 6, 7, 8, 13) sind Nicht anwendbar.

### Abschnitt 4: Funktionale Leistungsaussagen {#clause-4-functional-performance-statements}

Diese entsprechen den Ergebnissen aus Kapitel 3 von Section 508 (gleiche Schlussfolgerungen).

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| 4.2.1 Nutzung ohne Sehvermögen | Unterstützt | Siehe 508 302.1 (über das Listen- und Baummodell, Namen, Zustände, Verbindungsbeschreibungen, Statusmeldungen und das Tastaturmodell mit einem Screenreader bedienbar). |
| 4.2.2 Nutzung mit eingeschränktem Sehvermögen | Unterstützt | Siehe 508 302.2 (200 % Zoom und zweidimensionales Scrollen; AA-Kontrast durch die Kontrast-Themes). |
| 4.2.3 Nutzung ohne Farbwahrnehmung | Unterstützt | Siehe 508 302.3 (ein Umriss, ein Ring, ein Symbol und ein ARIA-Zustand begleiten jeden Farbhinweis). |
| 4.2.4 Nutzung ohne Hörvermögen | Unterstützt | Es werden keine Informationen durch Ton vermittelt. |
| 4.2.5 Nutzung mit eingeschränktem Hörvermögen | Unterstützt | Es werden keine Informationen durch Ton vermittelt. |
| 4.2.6 Nutzung ohne oder mit eingeschränkter Sprechfähigkeit | Unterstützt | Keine Spracheingabe erforderlich. |
| 4.2.7 Nutzung mit eingeschränkter Handhabung oder Kraft | Unterstützt | Siehe 508 302.7 (über die Tastatur bedienbar, keine Gesten, Alternativen mit einem einzelnen Zeiger zum Ziehen, Ziele 24 mal 24 CSS-Pixel oder ausreichend auseinanderstehend). |
| 4.2.8 Nutzung mit eingeschränkter Reichweite | Unterstützt | Keine Anforderungen an physische Reichweite (Softwarekomponente). |
| 4.2.9 Minimierung photosensitiver Anfallsauslöser | Unterstützt | Keine blinkenden Inhalte (siehe WCAG 2.3.1). |
| 4.2.10 Nutzung mit eingeschränkter Kognition, Sprache oder Lernfähigkeit | Unterstützt | Siehe 508 302.9 (konsistente Befehlsnamen; Rückgängig machen und Wiederherstellen für Löschen und Bearbeiten). |
| 4.2.11 Privatsphäre | Unterstützt | Barrierefreiheitsfunktionen verwenden dieselbe Oberfläche wie alle anderen; es gibt keinen separaten, weniger privaten Modus. |

### Abschnitt 5: Allgemeine Anforderungen {#clause-5-generic-requirements}

**Größtenteils Nicht anwendbar.** Abschnitt 5 behandelt geschlossene Funktionalität und Anforderungen im Stil
von Hardware. DHTMLX Diagram ist offene Websoftware, die mit der Plattform und den assistiven Technologien
des Browsers zusammenarbeitet, sodass die Unterabschnitte zu geschlossener Funktionalität, Biometrie (5.3),
bedienbaren Teilen (5.5) und dem Status von Verriegelungs-/Umschaltsteuerungen (5.6) Nicht anwendbar sind. Wird
eine allgemeine Anforderung durch die normale Unterstützung assistiver Technologien erfüllt, ist sie durch
Abschnitt 9 (Web) und die WCAG-Ergebnisse abgedeckt.

### Abschnitt 9: Web {#clause-9-web}

**Siehe den WCAG-2.x-Abschnitt.** Die Abschnitte 9.1.1.1–9.4.1.3 bilden die Ergebnisse der WCAG-2.2-Stufen
A/AA aus den obigen Tabellen 1 und 2 ab.

### Abschnitt 11: Software {#clause-11-software}

**Nicht anwendbar (bewertet unter Abschnitt 9).** DHTMLX Diagram ist Webinhalt, der unter Abschnitt 9 (Web)
bewertet wird; es handelt sich nicht um Nicht-Web-Software. Die auf WCAG abgebildeten Software-Vorgaben
(11.1.1.1–11.4.1.3) werden durch die WCAG-2.x-Ergebnisse abgedeckt. 11.8.2 (Barrierefreie Inhaltserstellung)
ist Nicht anwendbar, da das Produkt kein Autorenwerkzeug ist.

### Abschnitt 12: Dokumentation und Support-Services {#clause-12-documentation-and-support-services}

| Kriterien | Konformitätsstufe | Anmerkungen und Erläuterungen |
|---|---|---|
| 12.1.1 Funktionen für Barrierefreiheit und Kompatibilität | Unterstützt | Der Leitfaden [Barrierefreiheit](accessibility.md) dokumentiert die Barrierefreiheitsfunktionen des Produkts: das WAI-ARIA-Modell des Diagramms und des Editors, das Tastaturmodell des Diagramms und jedes Editorbereichs, die Zeigeralternativen, die kontrastreichen Themes, die Fokusindikatoren, die Methode [`announce()`](api/diagram/announce_method.md) und die [lokalisierbaren `aria_*`-Zeichenfolgen](accessibility.md#translatable-screen-reader-names). |
| 12.1.2 Barrierefreie Dokumentation | Unterstützt (siehe WCAG-2.x-Bericht) | Die Dokumentationsseite wird als Webinhalt bereitgestellt und so gepflegt, dass sie WCAG 2.2 AA erfüllt (siehe 508 602.3). |
| 12.2.2 Informationen zu Funktionen für Barrierefreiheit und Kompatibilität | Unterstützt | Barrierefreiheitsfunktionen sind öffentlich dokumentiert und können auf Anfrage vom Support bereitgestellt werden. |
| 12.2.3 Effektive Kommunikation | Unterstützt | Der Support wird über einen textbasierten E-Mail-Kanal bereitgestellt; Nutzer interagieren über ihre eigenen assistiven Technologien. |
| 12.2.4 Barrierefreie Dokumentation | Unterstützt (siehe WCAG-2.x-Bericht) | Gleiche Grundlage wie 12.1.2 – die Dokumentationsseite wird so gepflegt, dass sie WCAG 2.2 AA erfüllt. |

## Rechtlicher Hinweis {#legal-disclaimer}

Dieser Bericht dient ausschließlich Informationszwecken und beschreibt die Barrierefreiheit der genannten
Produktversion zum Berichtsdatum. Er wird „wie besehen“ bereitgestellt, ohne Gewährleistung jeglicher Art,
und stellt keine vertragliche Verpflichtung oder Zusicherung dar. Die Unterstützung der Barrierefreiheit kann
sich in nachfolgenden Versionen ändern, und die Ergebnisse gelten für die bewertete Konfiguration. „VPAT“ und
„Voluntary Product Accessibility Template“ sind eingetragene Dienstleistungsmarken des Information Technology
Industry Council (ITI).
