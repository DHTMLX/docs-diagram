---
sidebar_label: Barrierefreiheit
title: Barrierefreiheit
description: Erfahren Sie in der Dokumentation der DHTMLX-JavaScript-Diagram-Bibliothek mehr über die Barrierefreiheit. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Codebeispiele und Live-Demos, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# Barrierefreiheit in DHTMLX Diagram

DHTMLX Diagram und Diagram Editor funktionieren mit Tastatur, Screenreader, Bildschirmvergrößerung und kontrastreichen Themes. Das Diagramm stellt seine Formen als Liste oder Baum dar, mit Namen, Formtypen, Verbindungen und Zuständen. Ein wandernder Fokus (roving focus) bewegt sich mit den Pfeiltasten über die Elemente. Der Editor fügt benannte Bereiche, Tastatur- und Einzelzeiger-Alternativen zum Ziehen sowie Ansagen von Änderungen hinzu, die der Fokus nicht zeigt. Die WAI-ARIA-Ausgabe ist Teil des gerenderten Markups und erfordert keine Option.

:::info Zielkonformität
DHTMLX Diagram wurde entwickelt, um **WCAG 2.2 Stufe AA**, **Section 508** des U.S. Rehabilitation Act und **EN 301 549** (die technische Grundlage des European Accessibility Act) zu erfüllen. Da WCAG 2.2 AA auch die Anforderungen von ADA und Section 508 erfüllt, deckt ein einziges Konformitätsziel die wichtigsten regulatorischen Vorgaben ab.

Die Konformität wird Kriterium für Kriterium berichtet. Der detaillierte **Konformitätsbericht zur Barrierefreiheit (VPAT® 2.5)** ist verfügbar: [Konformitätsbericht zur Barrierefreiheit](accessibility_conformance_report.md).
:::

## Auf einen Blick {#at-a-glance}

| Bereich | Unterstützung |
| ---- | ------- |
| Tastaturbedienung | Diagramm: die Pfeiltasten, `Home` / `End`, `Enter` / `Shift+Enter` und `F2`, sowie bei aktivierter Auswahl `Space` und das Aktionsmenü des Elements. Editor: Fokus und Auswahl mit `Ctrl`+Pfeiltasten, Verschieben mit den Pfeiltasten, Verbinden mit `Alt+Shift`+Pfeiltasten, Hinzufügen von Formen aus der Shapebar mit `Enter`, sowie die Toolbar, die Shapebar und die Editbar über die Tastatur |
| WAI-ARIA-Semantik | Eine `listbox` aus `option`-Formen im Standard- und PERT-Modus, ein `tree` aus `treeitem`-Formen in den Modi Organigramm und Mindmap, benannte `group`s für Gruppen, Projekte und Swimlanes, sowie benannte Editor-Bereiche; immer gerendert |
| Fokusmodell | Das Diagramm ist ein Tab-Stopp mit einem wandernden Fokus über seine Elemente. Im Editor sind die Toolbar, die Shapebar und der Rasterbereich je ein Tab-Stopp, und `Tab` bewegt sich durch die Felder der Editbar |
| Screenreader | Getestet mit NVDA und Firefox unter Windows |
| Statusansagen | Eine höfliche (polite) Live-Region pro Diagramm (`role="status"`) und die öffentliche Methode [`announce()`](api/diagram/announce_method.md) |
| Visuelle Barrierefreiheit | Die Themes `contrast-light` und `contrast-dark` erfüllen den AA-Kontrast für Text und Nicht-Text-Teile; ein 2 px breiter Fokusindikator in jedem Theme |
| Zoom und Textgröße | Text skaliert mit dem Browser-Zoom bis 200 %, das Diagramm scrollt in beide Richtungen, und die WCAG-Textabstandsüberschreibungen halten den Text lesbar |
| Lokalisierung | Jeder Name und jede Meldung, die ein Screenreader hört, stammt aus den `aria_*`-Locale-Schlüsseln |
| Standards | WCAG 2.2 AA, Section 508, EN 301 549 |

Verwenden Sie diese Seite, um die Komponente anhand Ihrer eigenen Checkliste zur Barrierefreiheit zu prüfen und zu erfahren, wie Sie das Diagramm und den Editor für eine barrierefreie Bereitstellung konfigurieren.

<!-- TODO: link to the live Accessibility sample here, in the form:
     To try it hands-on, see the live [Accessibility sample](<snippet url>). -->

## Umfang {#scope}

Dieser Leitfaden behandelt:

- das **Diagramm** in jedem Modus: Standard (Flussdiagramm), PERT, Organigramm und Mindmap, mit seinen Formen, Linien und Linientiteln, Gruppen, PERT-Projekten und Swimlanes
- die **Toolbar eines Elements** und das Aktionsmenü des Elements, das sie über die Tastatur öffnet
- **Diagram Editor**: die Toolbar, die Shapebar, der Rasterbereich, die Editbar und der Inline-Texteditor
- das Tastaturmodell, das diese Teile verbindet.

Wie bei jeder einbettbaren Komponente hängt die Barrierefreiheit der fertigen Seite auch von der Anwendung des Integrators ab (siehe [Verantwortlichkeiten der Seite des Integrators](#host-page-responsibilities)).

## Ein barrierefreies Diagramm einrichten {#recommendedconfiguration}

Das Diagramm ist standardmäßig barrierefrei: Die WAI-ARIA-Ausgabe und die Tastaturnavigation sind immer aktiviert, und im Editor sind die Eigenschaft [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), die [Verbindungspunkte](api/diagram_editor/editor/config/connectionpoints_property.md) und die Editbar standardmäßig aktiviert. Für eine Bereitstellung, die WCAG 2.2 AA erfüllt, wählen Sie ein AA-konformes Theme. Die empfohlene Konfiguration lautet:

~~~jsx
// 1. WAI-ARIA-Ausgabe und Tastaturnavigation sind immer aktiviert - keine Aktion erforderlich
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Order process", // standardmäßig der Name des Diagrammtyps ("Flowchart")
    select: true // Space wählt die fokussierte Form aus; die Auswahl wird als aria-selected offengelegt
});
diagram.data.parse(data);

// 2. Wählen Sie ein AA-konformes Theme
dhx.setTheme("contrast-light"); // oder "contrast-dark"
~~~

Das Gleiche gilt für den Editor. Seine Eigenschaft [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) benennt den Rasterbereich und wird den Namen der Toolbar, der Shapebar und der Editbar hinzugefügt, sodass sich zwei Editoren auf einer Seite unterscheiden lassen:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process" // Toolbar: "Editor commands, Order process"
});
editor.parse(data);

dhx.setTheme("contrast-light"); // oder "contrast-dark"
~~~

Sie können das Theme auch über das Attribut `data-dhx-theme` des Containers oder des Wurzelelements anwenden. Benutzer des Editors können es unter **View → Theme** der Editor-Toolbar wechseln. Alle Optionen finden Sie unter [Integrierte Themes](guides/themes/themes.md).

Lassen Sie die Editbar sichtbar (`view.editbar`, standardmäßig *true*, siehe [`view`](api/diagram_editor/editor/config/view_property.md)). Ihre Felder legen die Position, Größe und den Winkel eines Elements fest. Das ist die Einzelzeiger- und Tastaturalternative zu den Resize-Griffen und dem Rotationsgriff.

### Eigene Inhalte benennen {#namingcontent}

Die eingebauten Teile werden aus der Locale benannt. Die Teile, die Sie hinzufügen, werden nach dem benannt, was Sie ihnen geben:

- **Symbole der Toolbar eines Elements.** Setzen Sie `tooltip` an jedem Symbol der Diagramm-Eigenschaft [`toolbar`](api/diagram/toolbar_property.md) und der Editor-Eigenschaft [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md): Der Text ist der zugängliche Name der Symbolschaltfläche und ihre Beschriftung im Aktionsmenü des Elements. `items` gibt einem Symbol ein Untermenü in diesem Menü, und `hotkey` zeigt den Tastentext, den Sie in Ihrem eigenen Code binden.
- **Benutzerdefinierte Formen.** Eine [benutzerdefinierte Form](shapes/custom_shape.md) mit `text` wird danach benannt; andernfalls wird sie nach dem Text benannt, den ihre Vorlage zeichnet. Bilder und Farben in einer Vorlage sind Ihr Inhalt (siehe [Verantwortlichkeiten der Seite des Integrators](#host-page-responsibilities)).
- **Benutzerdefinierte Editbar-Felder.** Ein Steuerelement mit einem sichtbaren `label` wird danach benannt; setzen Sie `ariaLabel` für ein Steuerelement ohne eines, zum Beispiel ein Toggle mit nur einem Symbol. Siehe die Basissteuerelemente der Editbar, wie [Input](api/diagram_editor/editbar/basic_controls/input.md), [Toggle](api/diagram_editor/editbar/basic_controls/toggle.md) und [ToggleGroup](api/diagram_editor/editbar/basic_controls/togglegroup.md), sowie die Eigenschaft [`ariaLabel`](https://docs.dhtmlx.com/suite/form/api/form_arialabel_config/) von Suite Form.
- **Benutzerdefinierte Toggles der Editor-Toolbar.** Geben Sie dem Element `isChecked` (siehe [`items`](api/diagram_editor/toolbar/config/items_property.md)): In einem Menü legt das Element `aria-checked` offen, auf der obersten Ebene der Toolbar `aria-pressed`.
- **Elemente, die Ihr Code hinzufügt.** Rufen Sie [`focusItem()`](api/diagram/focusitem_method.md) auf, um den Tastaturfokus auf das neue Element zu bewegen, so wie es die Shapebar tut.
- **Änderungen, die Ihr Code vornimmt.** Melden Sie sie mit [`announce()`](api/diagram/announce_method.md) (siehe [Dynamische Änderungen ansagen](#announcing-dynamic-changes)).

<!-- TODO: live demo iframe for the accessible diagram setup, as:
     <iframe src="https://snippet.dhtmlx.com/<id>?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe> -->

Die folgenden Abschnitte beschreiben jede Fähigkeit im Detail.

## WAI-ARIA-Attribute {#wai-aria-attributes}

Das Diagramm und der Editor fügen ihrem Markup automatisch WAI-ARIA-Rollen und -Attribute hinzu. Sie werden **immer gerendert** und können nicht deaktiviert werden. Der Standard- und der PERT-Modus stellen das Diagramm als Liste von Formen dar, die Modi Organigramm und Mindmap als Baum. Jeder Teil erhält seine eigene Rolle, seinen eigenen Namen und Zustand, sodass ein Screenreader ihn korrekt ansagt.

### Diagrammcontainer {#diagram-container}

Die folgende Tabelle listet die Attribute der Elementebene auf, die jedes Element des Diagramms enthält, sowie der beiden Elemente, die das Diagramm daneben hinzufügt:

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `.dhx_diagram__shape-container` | `role="listbox"` + `aria-roledescription="diagram"` | Standard- und PERT-Modus |
| `.dhx_diagram__shape-container` | `role="tree"` | Modi Organigramm und Mindmap |
| `.dhx_diagram__shape-container` | `aria-label` | Zugänglicher Name, festgelegt über die Eigenschaft [`ariaLabel`](api/diagram/arialabel_property.md); ohne sie der Name des Diagrammtyps: "Flowchart", "Org chart", "Mind map" oder "PERT chart". Im Editor die Eigenschaft [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) des Editors |
| `.dhx_diagram__shape-container` | `aria-multiselectable="true"` | Auswahl ist aktiviert: die Eigenschaft [`select`](api/diagram/select_property.md), im Editor immer |
| `.dhx_diagram__shape-container` | `aria-owns` | Im Standardmodus des Editors: die Linien, die Screenreader nach den Formen auflisten |
| `.dhx_diagram__shape-container` | `tabindex="0"` | Nur wenn das Diagramm keine Elemente enthält, damit der Fokus trotzdem hineingelangen kann |
| `.dhx_diagram__live-region` | `role="status"` + `aria-live="polite"` + `aria-atomic="true"` | Die visuell verborgene Live-Region, ein Geschwisterelement der Diagramm-Wurzel (siehe [Dynamische Änderungen ansagen](#announcing-dynamic-changes)); sie wird bei exportierten Bildern und PDF-Dateien ausgelassen |
| Letztes Kind von `.dhx_diagram` | `hidden` + `id` | Die Verbindungsbeschreibung der fokussierten Form, referenziert über `aria-describedby` |

### Formen {#shapes}

Die folgende Tabelle listet die Attribute einer Form im Standard- und PERT-Modus auf. Formen in den Modi Organigramm und Mindmap sind Baumelemente (siehe [Hierarchie von Organigramm und Mindmap](#org-chart-and-mindmap-hierarchy)):

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="option"` | Eine Form des Diagramms |
| `.dhx_diagram_shape` | `aria-label` | Der Text der Form; eine Form ohne Text wird nach ihrem Typ benannt |
| `.dhx_diagram_shape` | `aria-roledescription` | Der Formtyp, zum Beispiel "Decision", "Process" oder "Card" |
| `.dhx_diagram_shape` | `aria-describedby` | Bei der fokussierten Form mit Linien: ihre Verbindungen mit deren Linientiteln |
| `.dhx_diagram_shape` | `aria-selected` | Auswahlzustand, wenn die Auswahl aktiviert ist |
| `.dhx_diagram_shape` | `tabindex` | `"0"` bei dem einen Element, das der Tab-Stopp ist, `"-1"` bei den übrigen (roving tabindex) |
| PERT-Aufgabe | `aria-label` | Der Aufgabentext, gefolgt von den Werten, die die Aufgabe anzeigt: "Research, start 05-01-2026, duration 3, end 08-01-2026" |
| `img.dhx_diagram_item__image` | `alt=""` | Das Bild einer Bildkarte ist dekorativ; der Kartentext benennt es |

Eine Form, die über eine [benutzerdefinierte Vorlage](shapes/custom_shape.md) gezeichnet wird, erhält dieselbe Rolle. Sie hat nur dann ein `aria-label`, wenn das Element `text` besitzt; andernfalls benennt sie der von der Vorlage gezeichnete Text.

### Linien und Verbindungen {#lines-and-connections}

Im Diagramm sowie in den Editoren für Organigramm und Mindmap sind Linien vor assistiven Technologien verborgen, und die Verbindungen werden an den Formen ausgedrückt:

- Im Standard- und im PERT-Modus wird die fokussierte Form, Gruppe, das Projekt oder die Swimlane durch ihre Verbindungen beschrieben: zuerst die Linien, die von ihr ausgehen, dann die Linien, die bei ihr enden, jeweils mit dem Text ihrer Linientitel (`Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.`).
- In den Modi Organigramm und Mindmap ist die Hierarchie die Beziehung: `aria-level`, `aria-setsize`, `aria-posinset` und `aria-expanded` an jeder Form.

Im Standardmodus des Editors können Linien fokussiert und bearbeitet werden, sodass jede Linie ein Element der Liste ist:

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `g.dhx_diagram_line` | `role="option"` + `aria-roledescription="line"` | Eine Linie des Standard-Editors |
| `g.dhx_diagram_line` | `aria-label` | `Line from {from} to {to}`, mit dem Linientitel, wenn die Linie einen hat |
| `g.dhx_diagram_line` | `aria-selected` | Auswahlzustand |
| `g.dhx_diagram_line` | `tabindex` | `"0"` bei der Linie, die der Tab-Stopp ist, `"-1"` bei den übrigen |
| `div.dhx_diagram_line_title` | `aria-hidden="true"` | Der Titeltext ist Teil des Linien-Namens und der Verbindungsbeschreibung; das Attribut wird entfernt, während der Titel bearbeitet wird |

### Gruppen und Swimlanes {#groups-and-swimlanes}

Die folgende Tabelle listet die Attribute von Gruppen, PERT-Projekten und Swimlanes auf, die benannte Container ihrer Elemente sind:

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| Gruppe, PERT-Projekt, Swimlane | `role="group"` | Ein Container; seine Mitglieder bleiben seine Nachkommen |
| Gruppe, PERT-Projekt, Swimlane | `aria-labelledby` | Der Kopfzeilentext; ohne Kopfzeilentext `aria-label` "Group" oder "Swimlane" |
| Gruppe, PERT-Projekt, Swimlane | `aria-expanded` | Offener oder geschlossener Zustand, wenn `header.closable` aktiviert ist |
| Gruppe, PERT-Projekt, Swimlane | `tabindex` | Teil des wandernden Tabindex des Diagramms |
| Swimlane-Zelle | `role="group"` + `aria-labelledby` | Benannt nach ihren Zeilen- und Spalten-Unterkopfzeilen, zuerst die Zeilen; eine Zelle erhält keinen Fokus |
| `div.dhx_diagram_swimlane__subheader_container` | `role="option"` + `aria-roledescription` | Eine Zeilen- oder Spalten-Unterkopfzeile, "row header" oder "column header", benannt nach ihrem Text; sie erhält den Fokus und öffnet die Zeilen- oder Spaltenbefehle |

### Hierarchie von Organigramm und Mindmap {#org-chart-and-mindmap-hierarchy}

Die folgende Tabelle listet die Attribute der Baumelemente auf, die die Tiefe, die Position unter den Geschwisterelementen und den offenen oder geschlossenen Zustand eines Zweigs vermitteln:

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="treeitem"` + `aria-label` | Eine Karte oder ein Thema, benannt nach ihrem bzw. seinem Text |
| `.dhx_diagram_shape` | `aria-level` | Tiefe in der Hierarchie |
| `.dhx_diagram_shape` | `aria-setsize` + `aria-posinset` | Anzahl der Geschwisterelemente und die Position unter ihnen; im Mindmap-Modus werden die Kinder der Wurzel pro Seite gezählt, von oben nach unten |
| `.dhx_diagram_shape` | `aria-expanded` | Offener oder geschlossener Zustand eines Elements mit Kindern |
| `.dhx_diagram_shape` | `aria-selected` | Auswahlzustand, wenn die Auswahl aktiviert ist |
| `.dhx_diagram_shape` | `tabindex` | Wandernder Tabindex |

### Toolbar eines Elements {#toolbar-of-an-item}

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `div.dhx_diagram_toolbar` | `role="toolbar"` + `aria-label="Item actions"` | Die Toolbar, die neben dem ausgewählten Element angezeigt wird |
| `div.dhx_diagram_toolbar__icon` | `role="button"` + `aria-label` | Ein Symbol, benannt nach seinem `tooltip`-Text |
| Aktionsmenü des Elements | `role="menu"` + `aria-label="Item actions"` | Die Befehle der Toolbar des fokussierten Elements, über die Tastatur geöffnet (siehe [Tastaturnavigation](#keyboard-navigation)) |
| Menü der Swimlane-Unterkopfzeile | `role="menu"` + `aria-label="Swimlane actions"` | Die Zeilen- oder Spaltenbefehle einer Unterkopfzeile |

### Toolbar und Shapebar des Editors {#editor-toolbar-and-shapebar}

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| Toolbar des Editors | `role="toolbar"` + `aria-label` | "Editor commands"; mit `ariaLabel` wird der Name ergänzt: "Editor commands, Order process" |
| Toolbar-Element mit einem Menü | `aria-haspopup="menu"` + `aria-expanded` | Öffnet ein Menü mit Befehlen |
| Ansicht-Umschalter (Shapebar, Editbar, Raster, Verbindungspunkte, …) | `role="menuitemcheckbox"` + `aria-checked` | Ein- oder Ausgeschaltet-Zustand |
| Elemente von Theme und Placement mode | `role="menuitemradio"` + `aria-checked` | Die aktuelle Auswahl der Gruppe |
| Zoom-Schaltflächen | `aria-label="Zoom out"` / `aria-label="Zoom in"` | Symbolschaltflächen, benannt aus der Locale |
| `div.dhx_editor_shapebar__wrapper` | `role="toolbar"` + `aria-orientation="vertical"` + `aria-label` | Die Shapebar, "Shapes" |
| `button.dhx_editor_shapebar__label` | `aria-expanded` | Eine Abschnittsüberschrift, die ihren Abschnitt ein- oder ausklappt |
| `div.dhx_editor_shapebar__preview` | `role="button"` + `aria-label` | "Add" mit dem, was die Vorschau zeigt: ihr Text oder der Name des Formtyps, zum Beispiel "Add Decision" |

Die Zeichnung innerhalb einer Vorschau ist mit `aria-hidden="true"` verborgen, sodass die Schaltfläche nur anhand ihres Namens vorgelesen wird.

### Editbar {#editbar}

Die Editbar ist ein Formular mit dem Namen "Properties" (mit `ariaLabel` "Properties, Order process"), daher ist sie auch ein Landmark. Jedes Feld wird nach seiner sichtbaren Beschriftung benannt. Zahlen-, Farb- und Combo-Felder innerhalb einer Gruppe, wie X, Y, Width, Height, Angle oder Stroke color, werden aus der Locale benannt. Toggles wie Bold und Italic geben `aria-pressed` aus. Die Gruppen der Optionen für Ausrichtung, Position und Linienform sind benannt, ebenso jede einzelne Option. Der Umschalter für die Sichtbarkeit der Kopfzeile behält in beiden Zuständen den Text "Visible" bei, und `aria-pressed` trägt den Zustand. Validierung, die Sie einem Feld hinzufügen, wird über `aria-invalid` offengelegt, und ihr Fehlertext ist die Beschreibung des Feldes.

### Inline-Texteditor {#inline-text-editor}

| Selektor | Rolle/Attribut | Zweck |
| -------- | ---------------- | ------- |
| `.dhx_diagram_inline_editor` | `role="textbox"` + `aria-multiline="true"` | Der Inline-Texteditor |
| `.dhx_diagram_inline_editor` | `aria-label` | "Text of" mit dem Namen des Elements, zum Beispiel "Text of Approve" |

### Versteckte und dekorative Elemente {#hidden-and-decorative-elements}

Das Diagramm verbirgt seine dekorativen Teile mit `aria-hidden="true"`: das SVG-`defs`-Element, das Umriss-`svg` von Flussformen, die Kopfleiste von Karten, die Erweitern- und Reduzieren-Symbole (ihr Zustand ist `aria-expanded` am Element), die Menüsymbole der Swimlane-Unterkopfzeilen, und die Linienebene außerhalb des Standard-Editors. Der Editor verbirgt außerdem die Resize- und Rotationsgriffe, die Verbindungspunkte, die Magnethilfslinien, das Auswahlrechteck und den Zieh-Schatten. Screenreader lesen kein Markup vor, das für sich allein keine Bedeutung hat.

## Screenreader-Unterstützung {#screen-reader-support}

DHTMLX Diagram wird mit folgender assistiver Technologie getestet:

| Screenreader | Browser | Plattform |
| ------------- | ------- | -------- |
| NVDA | Firefox | Windows |

Die Elementebene ist eine `listbox` oder ein `tree`, sodass ein Screenreader in den Fokusmodus wechselt, sobald der Fokus auf einem Element landet, und die Pfeiltasten das Diagramm erreichen. Eine Form wird mit ihrem Namen und ihrem Formtyp vorgelesen, zusammen mit ihrem Auswahlzustand, und im Standard- und PERT-Modus mit ihren Verbindungen. Ein Baumelement wird mit seiner Ebene, seiner Position unter seinen Geschwisterelementen und seinem Erweiterungszustand vorgelesen.

Der übrige Zustand wird auf demselben Weg übermittelt, an dem Element, zu dem er gehört:

| Zustand | Offengelegt über | Vorgelesen bei |
| ----- | --------------- | ------- |
| Formtyp | `aria-roledescription` | Formen des Standard- und PERT-Modus, Linien des Standard-Editors, Swimlane-Unterkopfzeilen |
| Verbindungen | `aria-describedby` | Die fokussierte Form, Gruppe, das Projekt oder die Swimlane des Standard- und PERT-Modus |
| Auswahl | `aria-selected` | Formen, Baumelemente und Linien des Standard-Editors, wenn die Auswahl aktiviert ist |
| Mehrfachauswahl-Fähigkeit | `aria-multiselectable` | Die Elementebene |
| Hierarchie | `aria-level`, `aria-setsize`, `aria-posinset`, `aria-expanded` | Baumelemente der Modi Organigramm und Mindmap |
| Offener oder geschlossener Container | `aria-expanded` | Gruppen, Projekte und Swimlanes mit `header.closable` |
| Gedrückt und aktiviert | `aria-pressed`, `aria-checked` | Toggles der Editbar, Toggles der Editor-Toolbar und Menüelemente |

Das fokussierte Element selbst vermittelt Auswahl, Erweitern und Reduzieren sowie eine aus der Shapebar hinzugefügte Form. Das Diagramm sagt diese nicht gesondert an.

### Dynamische Änderungen ansagen {#announcing-dynamic-changes}

Für Änderungen, die der Fokus nicht zeigt, schreibt das Diagramm Text in eine visuell verborgene Live-Region (`role="status"`, `aria-live="polite"`, `aria-atomic="true"`), die der Screenreader vorliest, ohne den Fokus zu bewegen. Jedes Diagramm hat eine Region, und der Editor verwendet die Region seines Diagramms. Die Region steht Ihrem eigenen Code über die Methode [`announce()`](api/diagram/announce_method.md) zur Verfügung:

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

Rufen Sie sie im Editor über `editor.diagram` auf. Die Nachricht ist immer **höflich** (polite): Der Screenreader beendet zuerst seinen aktuellen Satz. Nachrichten, die innerhalb von 100 ms nacheinander gesendet werden, ersetzen sich gegenseitig, eine wiederholte Nachricht wird erneut angesagt, und ein leerer String leert die Region.

Das Diagramm und der Editor sagen die folgenden Ereignisse bereits standardmäßig an:

| Ereignis | Angesagter Text |
| ----- | -------------- |
| Löschen eines Elements / mehrerer Elemente | `{name} deleted` / `{count} items deleted` |
| Verbinden zweier Formen mit `Alt+Shift`+Pfeiltaste oder dem Steuerelement Connect | `{from} connected to {to}` |
| `Alt+Shift`+Pfeiltaste ohne Form in dieser Richtung | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` |
| Arrange → Auto layout → Orthogonal or Radial | `Auto layout applied` |
| Zoomen des Editors | `Zoom {percent}%` |
| Korrigieren eines Rasterschritts unterhalb seines Minimums | `Grid step set to the minimum, {step}` |
| Hinzufügen einer Swimlane-Zeile oder -Spalte | `Row added above`, `Row added below`, `Column added to the left`, `Column added to the right` |
| Verschieben einer Swimlane-Zeile oder -Spalte | `{name} row moved up`, `{name} column moved right`, und die übrigen Richtungen |
| Löschen einer Swimlane-Zeile oder -Spalte | `{name} row deleted`, `{name} column deleted` |

Das Diagramm sagt Datenänderungen über die API nicht an. Verwenden Sie dafür `announce()`.

### Übersetzbare Namen für Screenreader {#translatable-screen-reader-names}

Alle Oberflächentexte stammen aus der aktiven `diagram`-Locale, die Sie zur Laufzeit wechseln können, und das Widget fügt keinen Text in einer anderen Sprache hinzu. Die Texte, die ein Screenreader hört, werden zusammen mit dem Rest der Oberfläche übersetzt. Sie lassen sich in zwei Gruppen einteilen:

- **Ansagen**: `aria_itemDeleted`, `aria_itemsDeleted`, `aria_shapesConnected`, `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow`, `aria_layoutDone`, `aria_zoom`, `aria_gridStepMinimum`, sowie die Meldungen für Swimlane-Zeilen und -Spalten;
- **Zugängliche Namen**: die Diagrammnamen nach Typ (`aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart`), die Formtypen (`aria_shape*`), die Verbindungsbeschreibungen (`aria_leadsTo`, `aria_comesFrom` und ihre `Via`-Formen), die Namen von Linie, Gruppe, Swimlane und Unterkopfzeile, die Namen der Elementaktionen, des Inline-Texteditors, der Shapebar-Schaltflächen, der Editor-Bereiche und der Editbar-Felder.

Überschreiben Sie sie wie jede andere Locale-Beschriftung:

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_itemDeleted: "{name} gelöscht"
});
~~~

Platzhalter in geschweiften Klammern (`{name}`, `{title}`, `{from}`, `{to}`, `{count}`, `{percent}`, `{step}` und die übrigen) werden zur Laufzeit ersetzt und müssen in der übersetzten Zeichenfolge erhalten bleiben. Jeden Schlüssel und seinen Standardtext finden Sie in den Abschnitten [Ansagen](guides/localization.md#announcements) und [Zugängliche Namen](guides/localization.md#accessible-names) des Artikels zur Lokalisierung.

## Tastaturnavigation {#keyboard-navigation}

Die Tastaturnavigation ist immer aktiviert. Das Diagramm ist ein Tab-Stopp: `Tab` von der Seite aus landet auf dem fokussierten Element oder, bevor ein Element den Fokus hatte, auf dem ersten ausgewählten Element, andernfalls auf dem ersten Element in Lesereihenfolge. Innerhalb des Diagramms bewegt sich ein wandernder Fokus mit den Pfeiltasten über die Elemente, und `Tab` verlässt das Diagramm. Die Lesereihenfolge ist die Baumreihenfolge in den Modi Organigramm und Mindmap und die Reihenfolge der Daten im Standard- und PERT-Modus; die Mitglieder einer Gruppe oder Swimlane folgen ihrem Container.

Der Editor hat einen Tab-Stopp pro Bereich, in Layout-Reihenfolge: die Toolbar, die Shapebar (Standardmodus), der Rasterbereich und die Editbar. `Tab` und `Shift+Tab` bewegen sich zwischen ihnen, und innerhalb der Editbar bewegt sich `Tab` durch ihre Felder.

Jeder Shortcut verwendet `Ctrl` (`CMD` unter macOS), `Alt` oder `Shift` zusammen mit einer Taste, oder eine Nicht-Zeichentaste wie einen Pfeil, `Delete`, `Enter`, `Escape` oder `F2`. Shortcuts wirken nur, während das Diagramm oder der Editor den Fokus hat.

Ein fokussiertes Element zeigt einen 2 px breiten Fokusindikator außerhalb seines Randes. Eine fokussierte Linie des Standard-Editors zeigt den Indikator entlang der Linie. Im Editor zeigt ein Element, das das einzige ausgewählte Element ist, den Fokus durch seinen gestrichelten Auswahlrahmen.

<!-- TODO: screenshot - a focused shape with the focus ring in the default theme, with a descriptive alt text -->

### Diagramm {#diagram}

Die folgenden Tasten wirken, während ein Element des Diagramms den Fokus hat. Im Editor verwenden dieselben Bewegungen `Ctrl` (`CMD` unter macOS) mit den Pfeiltasten (siehe [Editor](#editor)).

| Tasten | Aktion |
| ---- | ------ |
| `Tab`, `Shift+Tab` | Bewegt den Fokus in das Diagramm hinein und wieder heraus |
| Pfeiltasten (Standard- und PERT-Modus) | Bewegt den Fokus zum nächstgelegenen Element in dieser Richtung unter den Elementen derselben Gruppe, desselben Projekts oder derselben Swimlane, oder unter den Elementen oberster Ebene. Gibt es in dieser Richtung innerhalb eines Containers kein Element, verlässt der Fokus den Container zum nächstgelegenen Element außerhalb |
| `Arrow-Up`, `Arrow-Down` (Organigramm-Modus) | Bewegt den Fokus zur vorherigen oder nächsten sichtbaren Karte |
| `Arrow-Right`, `Arrow-Left` (Organigramm-Modus) | `Arrow-Right` erweitert eine eingeklappte Karte oder bewegt sich zu ihrem ersten Kind; `Arrow-Left` reduziert eine erweiterte Karte oder bewegt sich zu ihrem übergeordneten Element |
| `Arrow-Up`, `Arrow-Down` (Mindmap-Modus) | Bewegt den Fokus zum vorherigen oder nächsten Geschwisterthema auf derselben Seite, in der Reihenfolge, in der sie von oben nach unten gezeichnet werden |
| `Arrow-Right`, `Arrow-Left` (Mindmap-Modus) | Der von der Wurzel weg zeigende Pfeil erweitert ein eingeklapptes Thema oder bewegt sich zu seinem obersten Kind; der zur Wurzel hin zeigende Pfeil reduziert ein erweitertes Thema oder bewegt sich zu seinem übergeordneten Element. Bei der Wurzel öffnet jeder Pfeil seine Seite oder bewegt sich zum obersten Thema dieser Seite |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | Dasselbe wie die Pfeiltaste |
| `Home`, `End` | Bewegt den Fokus zum ersten oder letzten sichtbaren Element in Lesereihenfolge. Im Mindmap-Modus bewegt `Home` zur Wurzel und `End` zum untersten Thema der rechten Seite, oder der linken Seite, wenn die rechte Seite keines zeigt |
| `Enter` | Erweitert eine eingeklappte Gruppe, ein Projekt, eine Swimlane, Karte oder ein Thema (bei der Mindmap-Wurzel jede geschlossene Seite). Andernfalls bewegt sich der Fokus in eine Gruppe, ein Projekt oder eine Swimlane, oder zum ersten Kind einer Karte oder eines Themas |
| `Shift+Enter` | Reduziert ein erweitertes Element (bei der Mindmap-Wurzel jede offene Seite). Andernfalls bewegt sich der Fokus zur Gruppe, zum Projekt oder zur Swimlane, die das Element enthält, oder zur übergeordneten Karte oder zum übergeordneten Thema |
| `Space` | Wählt das fokussierte Element aus, wie ein Klick (erfordert [`select`](api/diagram/select_property.md)) |
| `Shift+Space` | Fügt das fokussierte Element der Auswahl hinzu, wie `Shift`+Klick (erfordert `select`) |
| `F2` | Öffnet den [Inline-Texteditor](guides/inline_editing.md) des fokussierten Elements: den Formtext, den Titel der Bildkarte oder die Kopfzeile einer Gruppe oder Swimlane |
| `Shift+F10`, die Kontextmenütaste, `Alt+Enter` (Win), `Option+Return` (macOS) | Öffnet das Aktionsmenü des Elements: die Befehle der Toolbar des fokussierten Elements (erfordert `select`). Bei einer Swimlane-Unterkopfzeile öffnet es deren Zeilen- oder Spaltenbefehle |

Innerhalb einer Swimlane bewegen sich die Pfeiltasten über die Spalten- und Zeilen-Unterkopfzeilen und die Elemente aller ihrer Zellen. `Enter` bewegt bei einer geöffneten Swimlane den Fokus zu ihrer ersten Spalten-Unterkopfzeile.

Erweitern und Reduzieren über die Tastatur lösen dieselben Events `beforeExpand`, `afterExpand`, `beforeCollapse` und `afterCollapse` aus wie ein Klick auf das Toggle. Die Tastaturauswahl löst dieselben Auswahl-Events aus wie ein Klick.

### Editor {#editor}

Im Rasterbereich des Editors folgt die Auswahl dem Tastaturfokus: Das neu fokussierte Element wird zum ausgewählten Element, und die Editbar zeigt dessen Felder, ohne den Fokus zu übernehmen. Die Tasten, die den Fokus bewegen und auswählen, `Enter`, `Shift+Enter`, `F2`, `Ctrl+Enter` und die Tasten des Aktionsmenüs des Elements, gehören zum Diagramm: Sie funktionieren bei `hotkeys: false` und werden dadurch nicht verändert. Die Tasten, die Elemente bewegen, verbinden und löschen, `Escape`, Rückgängig und Wiederholen sowie `Ctrl+A`, sind [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), sodass Sie sie überschreiben können.

#### Rasterbereich {#grid-area}

| Tasten | Aktion |
| ---- | ------ |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | Bewegt den Fokus und die Auswahl zum nächsten Element in dieser Richtung, wie es die Pfeiltasten des [Diagramms](#diagram) tun. Im Standardmodus werden auch Linien erreicht |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | Bewegt den Fokus auf dieselbe Weise und fügt das neu fokussierte Element der Auswahl hinzu |
| `Enter`, `Shift+Enter` | Erweitert oder reduziert das fokussierte Element, oder bewegt sich in eine Gruppe, Swimlane oder einen Zweig hinein oder aus ihr/ihm heraus, wie im [Diagramm](#diagram) |
| `Space`, `Shift+Space` | Macht das fokussierte Element zum einzigen ausgewählten Element oder fügt es der Auswahl hinzu |
| Pfeiltasten | Bewegt die ausgewählten Elemente um einen Rasterschritt |
| `Shift+Arrow` | Bewegt die ausgewählten Elemente um zehn Rasterschritte |
| `Alt+Shift+Arrow` | Verbindet die fokussierte Form mit der nächstgelegenen Form in dieser Richtung; Fokus und Auswahl bewegen sich zu dieser Form, sodass der nächste Tastendruck die Kette fortsetzt (Standardmodus, bei aktivierten Verbindungspunkten) |
| `Delete` (`Del`), `Backspace` | Löscht die ausgewählten Elemente; der Fokus bewegt sich zum nächstgelegenen verbleibenden Element |
| `Escape` | Hebt die Auswahl auf; der Fokus bleibt auf dem Element |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Öffnet den Inline-Texteditor des fokussierten Elements; bei einer Linie des Standardmodus deren ersten Titel |
| `Shift+F10`, die Kontextmenütaste, `Alt+Enter` (Win), `Option+Return` (macOS) | Öffnet das Aktionsmenü des Elements oder der Linie, die fokussiert ist |
| `Ctrl+Z` / `Ctrl+Shift+Z` (Win), `CMD+Z` / `CMD+Shift+Z` (macOS) | Rückgängig / Wiederholen |
| `Ctrl+A` (Win), `CMD+A` (macOS) | Wählt alle Elemente aus |

#### Shapebar {#shapebar}

| Tasten | Aktion |
| ---- | ------ |
| `Arrow-Up`, `Arrow-Down` | Bewegt den Fokus zur vorherigen oder nächsten Abschnittsüberschrift oder Form; die Formen eines eingeklappten Abschnitts werden übersprungen |
| `Home`, `End` | Bewegt den Fokus zur ersten oder letzten Schaltfläche |
| `Enter`, `Space` | Bei einer Abschnittsüberschrift reduziert oder erweitert sie den Abschnitt. Bei einer Form fügt sie die Form in die Mitte des sichtbaren Rasterbereichs ein; die neue Form erhält den Fokus und wird ausgewählt |

#### Toolbar {#toolbar}

| Tasten | Aktion |
| ---- | ------ |
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | Bewegt den Fokus zwischen den Toolbar-Elementen, einschließlich der Zoom-Schaltflächen |
| `Enter`, `Space` | Öffnet das Menü eines Elements und bewegt den Fokus zu dessen erstem Befehl, oder aktiviert eine Schaltfläche; eine Zoom-Schaltfläche zoomt um eine Stufe und sagt den neuen Zoomwert an |
| `Arrow-Down` | Öffnet das Menü eines Elements und bewegt den Fokus zu dessen erstem Befehl |
| `Arrow-Up` | Öffnet das Menü eines Elements und bewegt den Fokus zu dessen letztem Befehl |
| `Escape` | Schließt das Menü und bewegt den Fokus zurück zu seinem Element |

#### Editbar {#editbar-1}

`Tab` und `Shift+Tab` bewegen sich durch die Felder. Das Ändern eines Feldes aktualisiert das Diagramm direkt, ohne den Fokus zu bewegen oder ein Fenster zu öffnen.

Löschen und Bearbeiten können mit `Ctrl+Z` rückgängig gemacht und mit `Ctrl+Shift+Z` wiederhergestellt werden. Um ein Hinzufügen oder ein Entfernen zu bestätigen oder abzubrechen, behandeln Sie die Events [`beforeAdd`](api/data_collection/beforeadd_event.md) und [`beforeRemove`](api/data_collection/beforeremove_event.md) der Diagrammdaten.

Die vollständige Liste der Editor-Tasten, mit den Tastenzeichenfolgen der Eigenschaft `hotkeys`, finden Sie in der [Hotkey-Liste](guides/diagram_editor/hot_keys.md).

### Dialoge und Popups {#dialogs-and-popups}

| Teil | Tasten |
| ---- | ---- |
| Aktionsmenü des Elements, Menü der Swimlane-Unterkopfzeile, Toolbar-Menüs | `Arrow-Up` und `Arrow-Down` bewegen sich zwischen den Befehlen; `Enter` oder `Space` führt einen Befehl aus oder öffnet sein Untermenü; `Escape` schließt das Menü und bewegt den Fokus zurück zum Element oder Steuerelement, das es geöffnet hat |
| Inline-Texteditor | `Enter` speichert den Text, `Shift+Enter` fügt einen Zeilenumbruch ein, `Escape` verwirft die Änderungen; beide schließen den Editor und bewegen den Fokus zurück zum bearbeiteten Element, und von einem Linientitel zu seiner Linie |
| Farb-, Datums- und Zeitfelder der Editbar | `Escape` schließt das Popup und bewegt den Fokus zurück zum Feld |
| Combo-Boxen der Editbar | Die aktive Option wird über `aria-activedescendant` offengelegt; `Escape` schließt die Liste |

Die Farbpalette ist ein Raster benannter Farben. Der Fokus wird nie gefangen: `Tab` und `Shift+Tab` verlassen das Diagramm und jeden Editor-Bereich.

## Alternativen zum Zeiger {#pointer-alternatives}

Jede Operation, die Ziehen verwendet, hat eine Einzelzeiger- oder Tastaturalternative:

| Zeiger-Operation | Alternative |
| ----------------- | ----------- |
| Ziehen einer Form aus der Shapebar | Ein Klick auf die Vorschau, oder `Enter` oder `Space` auf der fokussierten Vorschau: Die Form wird in die Mitte des sichtbaren Rasterbereichs eingefügt, fokussiert und ausgewählt. Eine gezogene Form wird nur hinzugefügt, wenn sie über dem Rasterbereich losgelassen wird |
| Ziehen einer Linie von einem Verbindungspunkt | `Alt+Shift`+Pfeiltaste auf der fokussierten Form; oder das Steuerelement Connect der Toolbar eines Elements, gefolgt von einem Klick auf eine andere Form, wobei `Escape` oder ein Klick auf eine leere Fläche abbricht |
| Verschieben einer Form | Die Pfeiltasten bewegen die ausgewählten Elemente um einen Rasterschritt, `Shift`+Pfeiltasten um zehn; die Felder X und Y der Editbar |
| Größenänderung und Drehen einer Form | Die Felder Width, Height und Angle der Editbar |
| Ändern der Form einer Linie | Die Optionen Straight und Elbow der Editbar |
| Auswählen mehrerer Elemente mit einem Auswahlrechteck | `Shift+Space`, `Ctrl+Shift`+Pfeiltasten, `Ctrl+A` |

Das Verschieben eines Elements in eine andere Gruppe oder unter ein anderes übergeordnetes Element sowie das Platzieren von Linienpunkten und des Linientitels sind Zeiger-Funktionen. Als Alternative ohne Ziehen binden Sie die öffentliche Daten-API an Ihre eigenen Steuerelemente oder Shortcuts: [`data.update()`](api/data_collection/update_method.md) mit `parent` (Formen von Organigramm und Mindmap, PERT-Aufgaben und -Projekte), `groupChildren` (Gruppen und Swimlane-Zellen), `points` (Linien) oder `distance` (Linientitel). Das erfordert eine kleine Anpassung:

~~~jsx
// verschiebt die ausgewählte Organigramm-Karte unter eine andere Karte, von Ihrem eigenen Steuerelement aus;
// targetId ist die ID der neuen übergeordneten Karte
document.querySelector("#move_under").addEventListener("click", () => {
    const [id] = editor.diagram.selection.getIds();
    editor.diagram.data.update(id, { parent: targetId });
    editor.diagram.focusItem(id);
});
~~~

Zeiger-Aktionen werden beim Loslassen abgeschlossen, und jede hinzugefügte Form oder Linie kann mit `Ctrl+Z` entfernt werden.

## Sehbehinderung und Farbe {#low-vision-and-color}

### Kontrastreiche Themes {#highcontrastthemes}

Helle und dunkle kontrastreiche Themes werden mit der Bibliothek ausgeliefert, `contrast-light` und `contrast-dark`. Aktivieren Sie sie mit `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")`, indem Sie `data-dhx-theme="contrast-light"` / `data-dhx-theme="contrast-dark"` am Container oder am Wurzelelement setzen, oder im Editor über **View → Theme**. Siehe die Abschnitte [Light-High-Contrast-Theme](guides/themes/themes.md#light-high-contrast-theme) und [Dark-High-Contrast-Theme](guides/themes/themes.md#dark-high-contrast-theme) des Artikels Integrierte Themes.

In diesen Themes:

- misst der gesamte Produkttext mindestens 4,5:1 gegenüber seinem Hintergrund;
- messen die Umrisse von Formen, Gruppen und Swimlanes, die Linien, die Kartenrahmen, die Erweitern-Symbole, die Shapebar-Vorschauen und die Feldgrenzen der Editbar mindestens 3:1 gegenüber dem, was daneben liegt;
- hat ein gedrücktes Editbar-Toggle zusätzlich einen eingelassenen Rahmen, und ein Drop-Ziel, das das gezogene Element ablehnt, zusätzlich zu seinen Farben einen gestrichelten Umriss.

Die Themes färben Elemente, die mit den Standardfarben gezeichnet sind, beim Rendern um. Diagramme, die mit den Standardfarben gespeichert wurden, erhalten ebenfalls die Kontrastfarben, und die Daten ändern sich dabei nicht. Eine Farbe, die Sie über die Daten festlegen und die vom Standard abweicht, bleibt unverändert. Die Variablen hinter diesen Farben sind unter [Anpassen der Farben von Diagrammelementen](guides/themes/base_themes_configuration.md#adjusting-the-colors-of-diagram-items) aufgeführt.

<!-- TODO: screenshot - the default editor in the contrast-light theme, with a descriptive alt text -->

<!-- TODO: screenshot - a focused shape in the contrast-dark theme, with a descriptive alt text -->

### Weitere Unterstützung bei Sehbehinderung {#other-low-vision-support}

- **Farbe ist nie das einzige Signal.** Die Auswahl wird durch einen gestrichelten Umriss angezeigt und als `aria-selected` offengelegt, der Tastaturfokus durch einen Indikatorring, und der Erweiterungszustand durch das Erweitern-Symbol und `aria-expanded`.
- **Sichtbarer Fokus in jedem Theme.** Der Fokusindikator ist 2 px breit. Er wird in der Fokusfarbe des Themes außerhalb des Randes einer fokussierten Form, Gruppe oder Swimlane gezeichnet, und innerhalb des Randes einer fokussierten Zeilen- oder Spaltenkopfzeile, und misst mindestens 4,9:1 gegenüber dem Diagrammhintergrund. Der Auswahlumriss misst mindestens 3,3:1, und die Symbole der Zoom-Schaltflächen mindestens 3,9:1. Toolbar-Schaltflächen, Shapebar-Schaltflächen, Felder und Menüelemente zeigen den Fokusindikator der Suite-Steuerelemente.
- **Textkontrast in jedem Theme.** Der Text von Flussformen, Karten, Mindmap-Themen, Linien, Gruppen, Swimlanes und PERT-Projekten, die Datumsangaben der PERT-Aufgaben, der Inline-Texteditor sowie der Text von Toolbar, Shapebar, Editbar und Menüs messen mindestens 5,8:1.
- **Der Fokus wird nicht verdeckt.** Nach jeder Tastaturbewegung wird das fokussierte Element in die sichtbare Ansicht gescrollt und nicht von den Editor-Panels, der Toolbar eines Elements oder einem Menü verdeckt.
- **Zoom und Reflow.** Text ist HTML-Text, der in CSS-Einheiten bemessen ist und mit dem Browser-Zoom skaliert; bei 200 % geht kein Inhalt und keine Funktion verloren, und das Diagramm scrollt in beide Richtungen. Der Editor-Zoom skaliert auch das Diagramm, und der Editor hält seine Toolbar, Shapebar und Editbar sichtbar, während das Diagramm bearbeitet wird.
- **Textabstand.** Mit angewendeten WCAG-Textabstandsüberschreibungen bleiben die Editor-Panels, Menüs und der Text von Flussformen, Gruppen, Swimlanes und Linien lesbar.
- **Zielgröße.** Steuerelemente sind mindestens 24 mal 24 CSS-Pixel groß oder stehen auf Abstand. Die Erweitern-Symbole und das Menüsymbol der Swimlane-Unterkopfzeile haben eine Trefferfläche von 24 mal 24 Pixeln, ebenso die End- und Punktgriffe einer ausgewählten Linie, und die Toolbar einer Linie wird frei von ihren Griffen platziert.
- **Tooltips.** Tooltips bleiben sichtbar, solange sich der Zeiger über ihnen befindet, laufen nicht ab und schließen sich mit `Escape`.
- **Bewegung.** Zwei kurze Animationen von 0,2 s und 0,5 s laufen einmalig ab. Nichts bewegt, blinkt oder scrollt automatisch.

## Verantwortlichkeiten der Seite des Integrators {#host-page-responsibilities}

Einige Anforderungen an die Barrierefreiheit liegen auf Seitenebene, nicht innerhalb der Komponente. Stellen Sie sicher, dass das Host-Dokument:

- eine Dokumentsprache festlegt, z. B. `<html lang="en">`;
- einen Seitentitel und ein `<h1>` bereitstellt, das Diagramm in ein passendes Landmark einbettet (z. B. `<main>`), und eine Möglichkeit bietet, es zu überspringen, wo die Seite eine benötigt;
- jedem Diagramm und Editor einen zugänglichen Namen über die Eigenschaft [`ariaLabel`](api/diagram/arialabel_property.md) gibt, wenn sich mehrere Widgets eine Seite teilen;
- den Inhalt, den Sie in das Diagramm einfügen, barrierefrei hält: Text in benutzerdefinierten Form-Vorlagen, über die Daten festgelegte Text- und Linienfarben, in Vorlagen platzierte Links, sowie Bilder, die in Ihrer Vorlage eine Textalternative benötigen.

## Tests und Methodik {#testing-and-methodology}

Die Barrierefreiheit wird anhand des Komponenten-Quellcodes validiert statt anhand einer einzelnen Demoseite, sodass die Ergebnisse für jeden Modus des Diagramms und des Editors gelten:

1. **Automatisiertes Testen** mit [axe-core](https://github.com/dequelabs/axe-core) und skriptgesteuerten Prüfungen für Tastatur, Fokus, Kontrast, Zielgröße, Zoom, Reflow und Textabstand im Browser, auf repräsentativen Seiten jedes Modus und in den Themes light, dark, `contrast-light` und `contrast-dark`.
2. **Manuelle Überprüfung** des Quellcodes: der Rollen, Zustände und zugänglichen Namen, die von jedem Teil des Diagramms und des Editors ausgegeben werden; der Tastaturbehandlung und des Fokusmodells; sowie der Theme-Tokens, mit für jedes Theme berechneten Kontrastverhältnissen.
3. **Manuelles Testen**: reine Tastatur-Durchläufe, Screenreader-Durchgänge mit NVDA und Firefox unter Windows, sowie Prüfungen bei 200 % Zoom, mit Reflow bei 320 CSS-Pixeln, im Modus für erzwungene Farben, mit reduzierter Bewegung und unter Emulation von Farbsehschwäche.
4. **Konformitätsberichterstattung**: Die Ergebnisse werden offen, Kriterium für Kriterium, im [Konformitätsbericht zur Barrierefreiheit](accessibility_conformance_report.md) veröffentlicht.

## Ressourcen {#resources}

- [Konformitätsbericht zur Barrierefreiheit (VPAT 2.5)](accessibility_conformance_report.md)
- [Hotkey-Liste](guides/diagram_editor/hot_keys.md)
- [Inline-Bearbeitung](guides/inline_editing.md)
- [`ariaLabel` von Diagram](api/diagram/arialabel_property.md)
- [`ariaLabel` von Diagram Editor](api/diagram_editor/editor/config/arialabel_property.md)
- [`announce()`](api/diagram/announce_method.md)
- [`focusItem()`](api/diagram/focusitem_method.md)
- [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)
- [`toolbar`](api/diagram/toolbar_property.md)
- [Lokalisierung](guides/localization.md)
- [Integrierte Themes](guides/themes/themes.md)
- [Konfigurieren integrierter Themes](guides/themes/base_themes_configuration.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
