---
sidebar_label: announce()-Methode
title: announce-Methode
description: Erfahren Sie mehr über die announce-Methode in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# announce()

### Beschreibung {#description}

@short: Sendet eine Nachricht an die Live-Region des Diagramms, sodass ein Screenreader sie ansagt

Verwenden Sie die Methode für eine Änderung, die den Fokus nicht verschiebt. Die Live-Region ist ein visuell verborgenes Element mit `role="status"`, `aria-live="polite"` und `aria-atomic="true"`, das nach dem Wurzelelement des Diagramms platziert wird. Sie ist nicht im PDF- und PNG-Export enthalten.

Nachrichten, die innerhalb von 100 ms nacheinander gesendet werden, ersetzen einander, und nur die letzte wird angesagt. Eine Nachricht, die mit der vorherigen identisch ist, wird erneut angesagt. Eine leere Zeichenfolge leert die Region.

Das Diagramm sagt die Befehle der Swimlane-Zeilen- und -Spaltenmenüs an, und der Editor sagt seine eigenen Befehle an. Über die API geänderte Daten werden nicht angesagt.

### Verwendung {#usage}

~~~jsx
announce(message: string): void;
~~~

### Parameter {#parameters}

- `message` - (erforderlich) der anzusagende Text. Eine leere Zeichenfolge leert die Region

### Beispiel {#example}

~~~jsx {6}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default"
});
diagram.data.parse(data);

diagram.announce("Layout updated");
~~~

**Changelog:** Hinzugefügt in v6.2

**Verwandter Artikel:** [Lokalisierung](guides/localization.md#announcements)
