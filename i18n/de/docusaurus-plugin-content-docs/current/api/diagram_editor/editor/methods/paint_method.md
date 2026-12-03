---
sidebar_label: paint()
title: paint-Methode des Editors
description: Erfahren Sie mehr über die paint-Methode des Editors in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Codebeispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# paint()

### Beschreibung {#description}

@short: Zeichnet den Editor neu

Die Methode liest außerdem die Texte der Toolbar und der Shapebar aus der aktuellen Locale, sodass der Editor einem nach seiner Erstellung aufgerufenen `setLocale()` folgt.

### Verwendung {#usage}

~~~jsx
paint(): void;
~~~

### Beispiel {#example}

~~~jsx {4}
const editor = new dhx.DiagramEditor("editor_container");
editor.parse(data);

editor.paint();
~~~

**Changelog**: Lesen der aktuellen Locale wurde in v6.2 hinzugefügt

**Verwandter Artikel**: [Lokalisierung](guides/localization.md)
