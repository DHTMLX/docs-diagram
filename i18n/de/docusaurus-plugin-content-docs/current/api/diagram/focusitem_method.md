---
sidebar_label: focusItem()-Methode
title: focusItem-Methode
description: Erfahren Sie mehr über die focusItem-Methode in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# focusItem()

### Beschreibung {#description}

@short: Verschiebt den Tastaturfokus auf das angegebene Element

Der Fokus wechselt nach dem nächsten Neuzeichnen, und das Element wird zum Tab-Stopp des Diagramms. Wenn sich der Fokus vor dem Neuzeichnen bereits anderswo befunden hat, bleibt er dort. Die Methode erweitert keine eingeklappten Gruppen, Zweige oder Mindmap-Seiten und löst keine Events aus, sodass ein nicht gezeichnetes Element keinen Fokus erhält.

Im Editor rufen Sie die Methode für `editor.diagram` auf.

### Verwendung {#usage}

~~~jsx
focusItem(id: string | number): void;
~~~

### Parameter {#parameters}

- `id` - (erforderlich) die ID des Elements

### Beispiel {#example}

~~~jsx {7}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default"
});

document.querySelector("#add").addEventListener("click", () => {
    const id = editor.diagram.data.add({ type: "rectangle", text: "New step", x: 100, y: 100 });
    editor.diagram.focusItem(id);
});
~~~

**Changelog:** Hinzugefügt in v6.2

**Verwandter Artikel:** [Ein Element hinzufügen](guides/manipulating_items.md#adding-an-item)
