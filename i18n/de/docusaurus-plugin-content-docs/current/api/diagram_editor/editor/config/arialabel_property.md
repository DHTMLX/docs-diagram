---
sidebar_label: ariaLabel-Eigenschaft
title: ariaLabel-Eigenschaft des Editors
description: Erfahren Sie mehr über die ariaLabel-Eigenschaft des Editors in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# ariaLabel

### Beschreibung {#description}

@short: Optional. Legt den zugänglichen Namen des Editors fest

Der Name wird zum Namen des Diagramms im Rasterbereich und wird den Namen der Toolbar, der Shapebar und der Editbar hinzugefügt, zum Beispiel "Editor commands, Order process". Screenreader können dann zwei Editoren auf einer Seite auseinanderhalten.

Ohne die Eigenschaft wird der Rasterbereich nach dem Diagrammtyp benannt ("Flowchart", "Org chart", "Mind map"), und die Toolbar, die Shapebar und die Editbar nach ihren Locale-Namen: "Editor commands", "Shapes" und "Properties".

Der Rasterbereich liest den Namen aus, wenn der Editor erstellt wird. Nach einer Änderung von `editor.config.ariaLabel` rufen Sie [`paint()`](api/diagram_editor/editor/methods/paint_method.md) auf, um die Toolbar und die Shapebar umzubenennen; die Editbar übernimmt den neuen Namen bei der nächsten Auswahl.

### Verwendung {#usage}

~~~jsx
ariaLabel?: string;
~~~

### Beispiel {#example}

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process"
});
~~~

**Changelog:** Hinzugefügt in v6.2

**Verwandter Artikel:** [Lokalisierung](guides/localization.md)
