---
sidebar_label: shapeToolbar-Eigenschaft
title: shapeToolbar-Eigenschaft des Editors
description: Erfahren Sie mehr über die shapeToolbar-Eigenschaft des Editors in der Dokumentation der DHTMLX JavaScript Diagram-Bibliothek. Durchsuchen Sie Entwickler-Handbücher und die API-Referenz, testen Sie Code-Beispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# shapeToolbar

### Beschreibung {#description}

@short: Optional. Legt fest, welche Steuerelemente in der persönlichen Symbolleiste von Diagrammelementen angezeigt werden sollen

### Verwendung {#usage}

~~~jsx
shapeToolbar?: boolean | array;
~~~

### Parameter {#parameters}

Als Array kann die Eigenschaft `shapeToolbar` Folgendes enthalten:

- einen *boolean*-Wert - zum Ein-/Ausblenden der Standard-Symbolleiste
- String-Werte mit den Namen der Symbolleisten-Steuerelemente. Die Reihenfolge, in der die Werte im Array angeordnet sind, bestimmt die Reihenfolge, in der die Steuerelemente in der Symbolleiste angezeigt werden. Ein Wert, der kein Steuerelement des aktuellen Modus ist, wird übersprungen. Jedes Steuerelement wird nur für die daneben aufgeführten Elemente angezeigt. Die verfügbaren Werte sind:
    - im Standardmodus:
        - `"copy"` - Formen, Gruppen und Swimlanes, außer Elementen innerhalb einer Gruppe oder Swimlane
        - `"connect"` - Formen, wenn [Verbindungspunkte](api/diagram_editor/editor/config/connectionpoints_property.md) aktiviert sind
        - `"remove"` - jedes Element, außer einer Linie mit einem ausgewählten Punkt
        - `"removePoint"` - eine Linie mit einem ausgewählten Punkt
        - `"addLineTitle"` - eine Linie ohne ausgewählten Punkt
        - `"lineTitleAutoPositionEnable"`, `"lineTitleAutoPositionDisable"` - ein Linientitel mit automatischer Positionierung aus oder ein
        - `"addRowLast"`, `"addColumnLast"` - Swimlanes
        - `"alignHorizontalLeft"`, `"alignHorizontalCenter"`, `"alignHorizontalRight"`, `"alignHorizontalDistribute"`, `"alignVerticalTop"`, `"alignVerticalMiddle"`, `"alignVerticalBottom"`, `"alignVerticalDistribute"` - mehrere ausgewählte Elemente
    - im Org-Chart-Modus:
        - `"add"` - Formen, außer Assistenten und Partnern
        - `"menu"` - Formen, außer Assistenten und Partnern. Öffnet das Menü der Form: *„Add partner“*, *„Add assistant“*, *„Align children vertically“* oder *„Align children horizontally“* (für eine Form mit untergeordneten Elementen) und *„Delete“* (für jede Form außer der Wurzelform)
        - `"remove"` - Assistenten, Partner und mehrere ausgewählte Elemente
    - im Mindmap-Modus:
        - `"add"` - Formen, außer der Wurzelform
        - `"addLeft"`, `"addRight"` - die Wurzelform
        - `"remove"` - Formen, außer der Wurzelform, und mehrere ausgewählte Elemente
- eine Reihe von Icon-Objekten. Jedes Icon-Objekt kann die folgenden Eigenschaften haben:
    - `id: string` -  (erforderlich) die ID eines Icons. Beachten Sie, dass die Verwendung der Standardnamen der Symbolleisten-Steuerelemente als IDs neuer Steuerelemente nicht zulässig ist
    - `content: string` - (erforderlich) der Inhalt des Icons. Er kann ein HTML-Element mit dem Namen der Icon-Klasse enthalten
    - `check: function` - (optional) prüft, ob das Icon auf die Form angewendet werden soll. Die Funktion nimmt ein Formobjekt entgegen und gibt *true* zurück, wenn das Icon für diese Form gerendert wird
    - `css: function` - (optional) die Funktion, die den/die Namen der CSS-Klasse(n) zurückgibt, die auf die Form angewendet werden sollen
    - `tooltip: string | function` - (optional) ein Tooltip, der beim Überfahren des Icons mit der Maus erscheint. Der Text ist auch der zugängliche Name des Icons und seine Beschriftung im Aktionsmenü des Elements, legen Sie ihn daher für jedes Icon fest. Eine Funktion wird jedes Mal aufgerufen, wenn der Text verwendet wird, und gibt den Text zurück, sodass der Text einem späteren Aufruf von `setLocale()` folgen kann
    - `items: function` - (optional) eine Funktion, die die Befehle zurückgibt, die das Aktionsmenü des Elements als Submenü des Icons anzeigt. Das Menü öffnet sich mit `Shift+F10`, der Kontextmenütaste oder `Alt+Enter` bei einem fokussierten Element. Die Funktion wird bei jedem Öffnen des Menüs für ein Element mit dem Element-Objekt aufgerufen und gibt ein Array von Suite-Menu-Elementobjekten zurück (`id`, `value`, `icon`, `hotkey`, `type: "separator"`). Bei mehreren ausgewählten Elementen oder einem leeren Array ist das Icon ein gewöhnlicher Befehl. Ein gewählter Befehl löst das Ereignis [`shapeIconClick`](api/diagram/shapeiconclick_event.md) des Diagramms mit der ID `"<icon id>/<command id>"` aus, und ein Befehl aus den `items` eines Befehls fügt seine eigene ID auf die gleiche Weise hinzu, in jeder Tiefe
    - `hotkey: string | function` - (optional) der Tastentext, den das Aktionsmenü des Elements neben dem Befehl anzeigt. Eine Funktion wird bei jedem Öffnen des Menüs aufgerufen. Der Editor bindet die Taste nicht, binden Sie sie daher in Ihrem Code

Im Aktionsmenü des Elements zeigt das integrierte Steuerelement `"connect"` `Alt+Shift+Arrow` als Tastentext an, solange [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) aktiviert sind, und das Menu-Steuerelement des Org-Chart-Modus listet die Befehle des Kartenmenüs als Submenü auf.

### Beispiel {#example}

~~~jsx title="Festlegen der Eigenschaft als boolescher Wert"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: false, // standardmäßig true
});
~~~

~~~jsx title="Festlegen der Eigenschaft als Array von Icon-Namen oder Icon-Objekten"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: [
        "add",
        // Hinzufügen eines benutzerdefinierten "download"-Steuerelements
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

### Neudefinition der Standard-Toolbar für bestimmte Elemente {#redefining-the-default-toolbar-for-certain-items}

Sie müssen möglicherweise einige Elemente mit spezifischen Symbolleisten-Steuerelementen ausstatten, während andere Elemente die Standard-Steuerelemente behalten. In diesem Fall sollten Sie die Standard-Symbolleiste aktivieren, indem Sie den Wert *true* im Array der `shapeToolbar`-Eigenschaft angeben, und das erforderliche Icon-Objekt hinzufügen, das eine Check-Funktion enthält, die festlegt, für welche Form das Icon angewendet wird.

~~~jsx title="Festlegen des Download-Icons für Elemente vom Typ „start""
const editor = new dhx.DiagramEditor("editor_container", {
    shapeToolbar:
    [
        true,
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF",
            check: item => item.type === "start"
        }
    ]
});
~~~

**Changelog:**

- Der Parameter `tooltip` des Icon-Objekts wurde in v5.0 hinzugefügt
- Die Parameter `items` und `hotkey` des Icon-Objekts sowie der Funktionswert von `tooltip` wurden in v6.2 hinzugefügt

**Verwandter Artikel**: [Rasterbereich](guides/diagram_editor/grid_area.md#configuring-the-toolbar-of-an-item)

**Verwandtes Beispiel**: [Diagram Editor. Org-Chart-Modus. Konfiguration der Formen-Symbolleiste](https://snippet.dhtmlx.com/b2agwets)
