---
sidebar_label: ariaLabel-Eigenschaft
title: ariaLabel-Eigenschaft
description: Erfahren Sie mehr über die ariaLabel-Eigenschaft in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# ariaLabel

### Beschreibung {#description}

@short: Optional. Legt den zugänglichen Namen des Diagramms fest

Screenreader sagen den Namen an, sobald der Fokus in das Diagramm wechselt, sodass sich zwei Diagramme auf einer Seite unterscheiden lassen. Ohne die Eigenschaft stammt der Name aus der Locale und hängt vom Diagrammtyp ab: "Flowchart", "Org chart", "Mind map" oder "PERT chart" (die Schlüssel `aria_flowchart`, `aria_orgChart`, `aria_mindMap` und `aria_pertChart`).

### Verwendung {#usage}

~~~jsx
ariaLabel?: string;
~~~

### Beispiel {#example}

~~~jsx {3}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Sales process"
});
~~~

**Changelog:** Hinzugefügt in v6.2

**Verwandter Artikel:** [Lokalisierung](guides/localization.md)
