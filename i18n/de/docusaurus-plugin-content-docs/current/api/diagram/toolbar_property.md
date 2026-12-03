---
sidebar_label: toolbar
title: toolbar-Eigenschaft
description: Erfahren Sie mehr über die toolbar-Eigenschaft in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# toolbar

### Beschreibung {#description}

@short: Optional. Ein Array von Icon-Objekten, das eine Toolbar mit Schaltflächen für Elemente festlegt

### Verwendung {#usage}

~~~jsx
toolbar?: [
    {
        id: string,
        content: string,
        check?: function,
        css?: function,
        tooltip?: string | function,
        items?: function,
        hotkey?: string | function
    },
    {...} // other icon objects
];
~~~

### Parameter {#parameters}

Das Array `toolbar` enthält eine Reihe von Icon-Objekten. Jedes Icon-Objekt kann die folgenden Parameter enthalten:

- `id` - (erforderlich) die ID des Icons
- `content` - (erforderlich) der Inhalt des Icons. Er kann ein HTML-Element mit dem Namen der Icon-Klasse enthalten
- `check` - (optional) prüft, ob das Icon auf das Element angewendet werden soll. Die Funktion nimmt ein Element-Objekt entgegen und gibt *true* zurück, wenn das Icon für dieses Element gerendert wird
- `css` - (optional) die Funktion, die den/die Namen der CSS-Klasse(n) zurückgibt, die auf das Element angewendet werden soll(en)
- `tooltip` - (optional) ein Tooltip, der beim Überfahren des Icons mit der Maus erscheint. Der Text ist auch der zugängliche Name des Icons und seine Beschriftung im Aktionsmenü des Elements, legen Sie ihn daher für jedes Icon fest. Eine Funktion wird jedes Mal aufgerufen, wenn der Text verwendet wird, und gibt den Text zurück, sodass der Text einem späteren Aufruf von `setLocale()` folgen kann
- `items` - (optional) eine Funktion, die die Befehle zurückgibt, die das Aktionsmenü des Elements als Submenü des Icons anzeigt. Das Menü öffnet sich mit `Shift+F10`, der Kontextmenütaste oder `Alt+Enter` bei einem fokussierten Element. Die Funktion wird bei jedem Öffnen des Menüs für ein Element mit dem Element-Objekt aufgerufen und gibt ein Array von Suite-Menu-Elementobjekten zurück (`id`, `value`, `icon`, `hotkey`, `type: "separator"`). Bei mehreren ausgewählten Elementen oder einem leeren Array ist das Icon ein gewöhnlicher Befehl. Ein gewählter Befehl löst das Ereignis [`shapeIconClick`](api/diagram/shapeiconclick_event.md) mit der ID `"<icon id>/<command id>"` aus, und ein Befehl aus den `items` eines Befehls fügt seine eigene ID auf die gleiche Weise hinzu, in jeder Tiefe. Ein Klick auf das Icon löst das Ereignis mit der Icon-ID aus
- `hotkey` - (optional) der Tastentext, den das Aktionsmenü des Elements neben dem Befehl anzeigt. Eine Funktion wird bei jedem Öffnen des Menüs aufgerufen. Das Diagramm bindet die Taste nicht, binden Sie sie daher in Ihrem Code. Innerhalb des geöffneten Menüs führt der Tastentext eines Befehls auf der ersten Ebene des Menüs, wie z. B. `"Ctrl+D"`, den Befehl ebenfalls aus

### Beispiel {#example}

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "org",
    select: true,
    // Legt eine Toolbar mit Schaltflächen für Elemente fest
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>",
            check: item => !item.assistant && !item.partner,
            tooltip: "Add new shape"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>",
            check: item => item.parent,
            css: () => "dhx_diagram_toolbar__icon--remove",
            tooltip: "Remove"
        }
    ]
});
~~~

~~~jsx title="Hinzufügen eines Submenüs zum Aktionsmenü des Elements"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "status",
            content: "<i class='dxi dxi-flag'></i>",
            tooltip: "Status",
            items: item => [
                { id: "approved", value: "Approved" },
                { id: "rejected", value: "Rejected" }
            ]
        }
    ]
});

diagram.events.on("shapeIconClick", id => {
    if (id === "status/approved") {
        // die ausgewählte Form als genehmigt markieren
    }
});
~~~

~~~jsx title="Anzeigen eines Tastentexts im Aktionsmenü des Elements"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "duplicate",
            content: "<i class='dxi dxi-copy'></i>",
            tooltip: "Duplicate",
            hotkey: "Ctrl+D" // wird neben dem Befehl im Aktionsmenü des Elements angezeigt
        }
    ]
});

const duplicate = () => {
    const item = diagram.selection.getItem();
    if (item) {
        diagram.data.add({ type: item.type, text: item.text, x: item.x + 20, y: item.y + 20 });
    }
};

diagram.events.on("shapeIconClick", id => {
    if (id === "duplicate") duplicate();
});

// das Diagramm bindet die Taste nicht, binden Sie sie daher in Ihrem Code
document.getElementById("diagram_container").addEventListener("keydown", event => {
    if (event.ctrlKey && event.key === "d") {
        event.preventDefault();
        duplicate();
    }
});
~~~

**Changelog:**

- Der Parameter `tooltip` wurde in v5.0 hinzugefügt
- Die Parameter `items` und `hotkey` sowie der Funktionswert von `tooltip` wurden in v6.2 hinzugefügt

**Verwandte Artikel:**

- [Toolbar für Formen festlegen](guides/diagram/configuration.md#setting-toolbar-for-shapes)
- [Standard-Icons](https://docs.dhtmlx.com/suite/helpers/icon/)

**Verwandtes Beispiel:** [Diagram. Konfiguration. Formen-Toolbar](https://snippet.dhtmlx.com/4if395hd)
