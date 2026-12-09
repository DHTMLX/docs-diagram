---
sidebar_label: Editbar
title: Editor-Anleitungen - Editbar
description: Erfahren Sie in der Dokumentation der DHTMLX-JavaScript-Diagram-Bibliothek mehr über die Editbar des Editors. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, testen Sie Codebeispiele und Live-Demos und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# Editbar

Die Editbar ist ein Teil des Editors, der Steuerelemente zum Bearbeiten der Eigenschaften von Diagram-Elementen bereitstellt. Wählen Sie ein Element aus, um dessen Eigenschaften in der Editbar zu bearbeiten.

## Editbar initialisieren {#initializing-editbar}

Um die Editbar zu initialisieren und zu konfigurieren, verwenden Sie die Eigenschaft `editbar` der Konfigurationsoption [`view`](api/diagram_editor/editor/config/view_property.md).

Sie können die Editbar auf zwei Arten initialisieren:

- die Standard-Editbar mit der Einstellung `editbar: true` erstellen:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: true // displaying the default Editbar
    }
});
~~~

- die Editbar konfigurieren, indem Sie sie als Objekt mit [einer Reihe von Eigenschaften](/category/editbar-properties/) angeben:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        // configuring Editbar via an object
        editbar: {
            css: "custom_css",
            show: true,
            width: 300,
            controls: {...},
            properties: {...}
        }
    }
});
~~~

Das Objekt `editbar` enthält die folgenden Eigenschaften:

- `show` - (boolean) optional, [legt fest, ob die Editbar bei der Initialisierung angezeigt wird](#showinghiding-the-editbar)
- `css` - (string) optional, [wendet eine benutzerdefinierte CSS-Klasse auf die Editbar an](#editbar-appearance)
- `width` - (number) optional, [legt die Breite der Editbar fest](#setting-the-width-of-the-editbar)
- `controls` - (object) optional, eine Reihe von Konfigurationen, die [ein oder mehrere benutzerdefinierte Steuerelemente definieren](#creating-custom-editbar-controls)
- `properties` - (object) optional, eine Reihe von Konfigurationen, die [Steuerelemente für Diagram-Elemente anpassen](#configuring-controls-for-diagram-elements)

## Editbar-Steuerelemente {#editbar-controls}

Es gibt zwei Arten von Editbar-Steuerelementen:

- **Basissteuerelement** - ein Element aus einem Basissatz von Steuerelementen. Es ermöglicht das Anzeigen und/oder Ändern des Werts einer der Eigenschaften des ausgewählten [Diagram-Elements](guides/items_index.md). Dieser Steuerelementtyp basiert auf [DHTMLX Form](https://docs.dhtmlx.com/suite/category/list-of-form-controls/).

Die Liste der [**Basissteuerelemente**](api/diagram_editor/editbar/basic_controls_overview.md) umfasst: Avatar, Button, Checkbox, CheckboxGroup, Colorpicker, Combo, Container, Datepicker, Fieldset, Input, RadioGroup, Select, Slider, Spacer, Textarea, Timepicker, Toggle, ToggleGroup.

- **Komplexes Steuerelement** - ein Element, das mehr als ein Basissteuerelement oder komplexes Steuerelement enthält.

Die Liste der [**komplexen Steuerelemente**](api/diagram_editor/editbar/complex_controls_overview.md) umfasst: Anordnen, Rahmen, Rasterschritt, Kopfzeile, Allgemeine Kopfzeile, Kopfzeilenposition, Linienform, Zeigeransicht, Position, Größe, Textausrichtung, Textstil.

Sie können die [Standard-Editbar-Steuerelemente konfigurieren](#configuring-controls-for-diagram-elements) oder [benutzerdefinierte Steuerelemente erstellen](#creating-custom-editbar-controls), die auf Basissteuerelementen und/oder komplexen Steuerelementen beruhen.

## Steuerelemente für Diagram-Elemente konfigurieren {#configuring-controls-for-diagram-elements}

Um Editbar-Steuerelemente für ein bestimmtes Diagram-Element oder eine [Gruppe von Elementen](guides/items_index.md) zu konfigurieren, verwenden Sie die Editbar-Konfiguration [`properties`](api/diagram_editor/editbar/config/properties_property.md).

Die Konfiguration `properties` ist ein Objekt, dessen Schlüssel der Typ eines Diagram-Elements oder die Gruppe ist, zu der es gehört, und dessen Wert ein Array mit den Konfigurationen der Steuerelemente ist. Wenn Sie diese Konfigurationsoption neu definieren, geben Sie den **Typ** (`type`) eines Editbar-Steuerelements an. Das Neudefinieren aller anderen Eigenschaften ist optional.

Sie können Editbar-Steuerelemente auf zwei Arten definieren:

- nach dem [**Typ der ausgewählten Form**](/shapes/default_shapes/), zum Beispiel: `rectangle`, `circle`, `card` usw. Geben Sie den Formtyp als Schlüssel der Konfiguration `properties` an:

~~~jsx {5-10} title="Konfiguration des Formtyps rectangle"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                rectangle: [
                    { type: "input", label: "Shape name" },
                    { type: "arrange" },
                ]
            },
        }
    }
});
~~~

- nach der [logischen Gruppe, zu der ein Diagram-Element gehört](guides/items_index.md). Die folgenden Gruppen stehen zur Verfügung:

    - [`$default`](#configuring-editbar-for-the-grid-area) - gilt, wenn keine Elemente oder mehr als ein Element ausgewählt sind oder das Diagramm keine Daten enthält
    - [`$shape`](#configuring-editbar-for-shapes) - gilt für [alle Formen, einschließlich benutzerdefinierter Formen](/category/shapes)
    - [`$group`](#configuring-editbar-for-group-elements) - gilt für alle Elemente vom Typ [`group`](/groups/)
    - [`$swimlane`](#configuring-editbar-for-swimlanes) - gilt für alle Elemente vom Typ [`swimlane`](/swimlanes/)
    - [`$line`](#configuring-editbar-for-lines) - gilt für alle Elemente vom Typ [`line`](/lines/)
    - [`$lineTitle`](#configuring-editbar-for-line-titles) - gilt für alle Elemente vom Typ [`lineTitle`](/line_titles/)

Die Namen der Gruppen beginnen mit `$`. Wenn Sie eine Gruppe neu definieren, gilt die neue Konfiguration für alle Elementtypen, die zu dieser Gruppe gehören.

Wenn Sie sowohl einen Formtyp als auch dessen Gruppe konfigurieren, hat die Konfiguration des Formtyps Vorrang. Die Editbar verwendet sie für Formen dieses Typs und ignoriert dafür die Gruppenkonfiguration. Die beiden Konfigurationen werden nicht zusammengeführt:

~~~jsx {3,5}
properties: {
    // applied to all shapes, except the rectangle ones
    $shape: [{ type: "arrange" }, { type: "border" }],
    // applied to the rectangle shapes only
    rectangle: [{ type: "input", label: "Shape name" }],
}
~~~

:::tip Hinweis
Die Konfiguration, die Sie für eine Eigenschaft angeben, ersetzt die Standardkonfiguration dieser Eigenschaft vollständig. Die Standardkonfigurationen der übrigen Eigenschaften bleiben unverändert.
:::

**Zugehöriges Beispiel:** [Diagram Editor. Default mode. Customization of editbar. Added shape count](https://snippet.dhtmlx.com/ealq0m4l?mode=js)

### Eigenschaften von Steuerelementen neu definieren {#redefining-properties-of-controls}

Die Steuerelemente übernehmen die Konfigurationen der DHTMLX-Form-Steuerelemente, auf denen sie basieren. Die folgende Tabelle zeigt, welche allgemeinen Konfigurationen jeder Steuerelementtyp unterstützt:

| Konfiguration | Basissteuerelemente | Komplexe Steuerelemente |
| ---- | :----: | :----: |
| `hidden` | ✓ | ✓ |
| `disabled` | ✓ | ✓ |
| `readOnly` | ✓ | nur [**Rasterschritt**](api/diagram_editor/editbar/complex_controls/gridstep.md), basierend auf dem Basissteuerelement **Input** |

Die vollständige Liste der Konfigurationen der einzelnen Steuerelemente finden Sie in der API zu [Basissteuerelementen](api/diagram_editor/editbar/basic_controls_overview.md) und [komplexen Steuerelementen](api/diagram_editor/editbar/complex_controls_overview.md).

Neben den Konfigurationen der DHTMLX-Form-Steuerelemente können Sie die *Service*-Eigenschaften von Steuerelementen neu definieren, z. B. `$on` zum Festlegen von Event-Listenern. Details finden Sie im Abschnitt [Service-Eigenschaften von Steuerelementen](#service-properties-of-controls).

#### Basissteuerelemente {#basic-controls}

Ein Basissteuerelement adressiert über die Konfiguration `key` eine Eigenschaft des ausgewählten Elements, während die Konfiguration `wrap` das Steuerelement in einem Fieldset mit der angegebenen Beschriftung darstellt. Die Konfiguration `wrap` funktioniert nur, wenn die Konfiguration `label` angegeben ist.

Das folgende Beispiel zeigt, wie Sie die Konfigurationen von Basissteuerelementen für eine Gruppe von Diagram-Elementen über das Konfigurationsobjekt `properties` neu definieren können:

~~~jsx {6-10}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    view: {
        editbar: {
            show: true,
            properties: {
                $shape: [
                    { type: "colorpicker", label: "Header color", key: "headerColor", wrap: true }
                ],
            },
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar das Steuerelement **Colorpicker** in einem Fieldset mit der Beschriftung *Header color* dar. Das Steuerelement ändert die Eigenschaft `headerColor` aller Diagram-Elemente der Gruppe `$shape`.

#### Komplexe Steuerelemente {#complex-controls}

Um die Steuerelemente neu zu definieren, die ein komplexes Steuerelement enthält, verwenden Sie die Service-Eigenschaft `$properties`. Sie ist ein Objekt, dessen Schlüssel der `key` eines enthaltenen Steuerelements ist und dessen Wert die Konfiguration ist, die es neu definiert.

:::warning
Das Neudefinieren der Service-Eigenschaften und -Methoden der [Standardtypen](#editbar-controls) von Steuerelementen wird nicht empfohlen, da dies sie beschädigen kann.
:::

Sehen Sie sich das folgende Beispiel an:

~~~jsx {10-12}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            show: true,
            properties: {
                $group: [
                    {
                        type: "arrange",
                        $properties: {
                            angle: { hidden: true },
                        },
                    },
                ]
            }
        },
    }
});
~~~

Im obigen Beispiel blendet die Service-Eigenschaft `$properties` das Steuerelement `angle` des komplexen Steuerelements **Anordnen** aus.

:::tip Hinweis
Komplexe Steuerelemente können auch [andere *komplexe* Steuerelemente enthalten](#custom-controls-that-include-complex-controls). Solche Steuerelemente können nicht neu definiert werden.
:::

**Zugehöriges Beispiel:** [Diagram Editor. Default mode. PERT chart with the legend](https://snippet.dhtmlx.com/w8mrh3ay?mode=js)

### Editbar für den Rasterbereich konfigurieren {#configuring-editbar-for-the-grid-area}

Die Gruppe `$default` ermöglicht die Konfiguration von Editbar-Steuerelementen, wenn keine Elemente oder mehr als ein Element ausgewählt sind. Die Editbar wendet diese Konfiguration auch an, wenn das Diagramm keine Daten enthält, z. B. nach dem Laden neuer Daten oder dem Entfernen aller Daten.

![Default Editbar for the grid area](/img/editbar-guide/editbar_grid_area.png)

Da es in diesen Fällen kein Element zum Bearbeiten gibt, verwenden Sie `$default` für die Steuerelemente, die die Einstellungen des Editors ändern. Zum Beispiel zeigt das Steuerelement [**Rasterschritt**](api/diagram_editor/editbar/complex_controls/gridstep.md) die Konfiguration [`gridStep`](api/diagram_editor/editor/config/gridstep_property.md) des Editors an und ändert sie. Im folgenden Beispiel wird es im schreibgeschützten Modus dargestellt:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: [
                    {
                        type: "gridStep",
                        readOnly: true
                    }
                ]
            }
        }
    }
});
~~~

:::warning
Die Steuerelemente, die Eigenschaften eines Diagram-Elements adressieren, z. B. **Rahmen** oder **Anordnen**, werden innerhalb von `$default` ohne Werte dargestellt, und Änderungen, die Sie darin vornehmen, haben keine Wirkung.
:::

Um unterschiedliche Sätze von Steuerelementen für den Fall ohne Auswahl und für die Auswahl mehrerer Elemente darzustellen, geben Sie `$default` als [Funktion](#creating-a-dynamic-editbar) an.

**Verwandte komplexe Steuerelemente:** [Rasterschritt](api/diagram_editor/editbar/complex_controls/gridstep.md)

### Editbar für Formen konfigurieren {#configuring-editbar-for-shapes}

Die Gruppe `$shape` ermöglicht die Konfiguration von Editbar-Steuerelementen für [alle Formen, einschließlich benutzerdefinierter Formen](/category/shapes).

![Arrange, Text and Text style controls of the default Editbar for shapes in the default mode](/img/editbar-guide/editbar_shape.png)

Welcher Satz von Steuerelementen zu Formen passt, hängt vom [Modus des Editors](api/diagram_editor/editor/config/type_property.md) ab. Zum Beispiel erfordern die Position und die Größe einer Form unterschiedliche Steuerelemente:

- im Modus `default` legt das Steuerelement [**Anordnen**](api/diagram_editor/editbar/complex_controls/arrange.md) die Koordinaten, die Größe und den Winkel einer Form fest:

~~~jsx {6-9}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "arrange" },
                    { type: "border" }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar die Steuerelemente **Anordnen** und **Rahmen** für alle Formen dar.

- in den Modi `org` und `mindmap`, in denen Formen automatisch angeordnet werden, legt das Steuerelement [**Position**](api/diagram_editor/editbar/complex_controls/position.md) die Abweichungen von der berechneten Position fest, und das Steuerelement [**Größe**](api/diagram_editor/editbar/complex_controls/size.md) legt die Breite und die Höhe einer Form fest:

~~~jsx {6-13}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "mindmap",
    view: {
        editbar: {
            properties: {
                $shape: [
                    {
                        type: "position",
                        $properties: {
                            dx: { disabled: true }
                        }
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar das Steuerelement **Position** für alle Formen dar und deaktiviert die Abweichung auf der x-Achse, sodass Benutzer nur die vertikale Abweichung einer Form ändern können.

**Verwandte komplexe Steuerelemente:** [Rahmen](api/diagram_editor/editbar/complex_controls/border.md), [Anordnen](api/diagram_editor/editbar/complex_controls/arrange.md), [Position](api/diagram_editor/editbar/complex_controls/position.md), [Größe](api/diagram_editor/editbar/complex_controls/size.md), [Textausrichtung](api/diagram_editor/editbar/complex_controls/textalign.md), [Textstil](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Editbar für Gruppenelemente konfigurieren {#configuring-editbar-for-group-elements}

Die Gruppe `$group` ermöglicht die Konfiguration von Editbar-Steuerelementen für alle Elemente vom Typ [`group`](/groups/).

![Arrange and Header controls of the default Editbar for groups](/img/editbar-guide/editbar_group.png)

Eine Gruppe speichert ihre Einstellungen in den verschachtelten Objekten [`style` und `header`](groups/configuration_properties.md). Deshalb adressieren die Steuerelemente solcher Elemente die Eigenschaften einer Gruppe über ein Array von Schlüsseln, z. B.:

- `key: ["style", "fill"]` - für die Hintergrundfarbe einer Gruppe
- `key: ["header", "text"]` - für den Text der Gruppenkopfzeile

Sehen Sie sich das folgende Beispiel an:

~~~jsx {6-18}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $group: [
                    // the background color of a group
                    { type: "colorpicker", key: ["style", "fill"], label: "Fill", wrap: true },
                    // the border settings of a group
                    {
                        type: "border",
                        $properties: {
                            stroke: { key: ["style", "stroke"] },
                            strokeType: { key: ["style", "strokeType"] },
                            strokeWidth: { key: ["style", "strokeWidth"] }
                        }
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel adressiert das Steuerelement **Colorpicker** die Eigenschaft `fill` des Objekts `style`, während die Service-Eigenschaft `$properties` die Schlüssel der im Steuerelement **Rahmen** enthaltenen Steuerelemente neu definiert.

:::warning
Die Steuerelemente, die standardmäßig die flachen Eigenschaften eines Elements adressieren, z. B. **Rahmen**, **Textausrichtung**, **Textstil**, benötigen [neu definierte](#complex-controls) Schlüssel über die Service-Eigenschaft `$properties`, bevor Sie sie auf Gruppen anwenden.
:::

Einige [komplexe Steuerelemente](#editbar-controls) adressieren standardmäßig die verschachtelten Eigenschaften einer Gruppe. Das Steuerelement [**Kopfzeile**](api/diagram_editor/editbar/complex_controls/header.md) gehört dazu, sodass Sie es unverändert auf Gruppen anwenden können:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $group: [
                    {
                        type: "header",
                        label: "Group header style"
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel konfiguriert das Steuerelement **Kopfzeile** die Kopfzeilen aller Gruppen: ihre Sichtbarkeit, Füllung, Höhe, Position, den Textstil und die Ausrichtung. Die Beschriftung *Group header style* erscheint oberhalb dieser Steuerelemente.

**Verwandte komplexe Steuerelemente:** [Rahmen](api/diagram_editor/editbar/complex_controls/border.md), [Anordnen](api/diagram_editor/editbar/complex_controls/arrange.md), [Kopfzeile](api/diagram_editor/editbar/complex_controls/header.md), [Allgemeine Kopfzeile](api/diagram_editor/editbar/complex_controls/headercommon.md), [Kopfzeilenposition](api/diagram_editor/editbar/complex_controls/headerposition.md), [Größe](api/diagram_editor/editbar/complex_controls/size.md), [Textausrichtung](api/diagram_editor/editbar/complex_controls/textalign.md), [Textstil](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Editbar für Swimlanes konfigurieren {#configuring-editbar-for-swimlanes}

Die Gruppe `$swimlane` ermöglicht die Konfiguration von Editbar-Steuerelementen für alle Elemente vom Typ [`swimlane`](/swimlanes/).

![Header and subheader controls of the default Editbar for swimlanes](/img/editbar-guide/editbar_swimlane.png)

Eine Swimlane speichert ihre Einstellungen in den verschachtelten Objekten [`style` und `header`](swimlanes/configuration_properties.md), sodass ihre Steuerelemente sie [auf dieselbe Weise wie die Steuerelemente von Gruppen](#configuring-editbar-for-group-elements) adressieren.

Zusätzlich enthält eine Swimlane die Objekte `subHeaderCols` und `subHeaderRows` mit den Einstellungen ihrer Unterkopfzeilen. Um sie zu konfigurieren, verwenden Sie das Steuerelement [**Allgemeine Kopfzeile**](api/diagram_editor/editbar/complex_controls/headercommon.md) mit neu definierten Schlüsseln:

~~~jsx {6-25}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $swimlane: [
                    {
                        type: "headerCommon",
                        label: "Top and bottom subheaders",
                        $properties: {
                            enable: { key: ["subHeaderCols", "enable"] },
                            fill: { key: ["subHeaderCols", "fill"] },
                            height: { key: ["subHeaderCols", "height"] }
                        }
                    },
                    {
                        type: "headerCommon",
                        label: "Left and right subheaders",
                        $properties: {
                            enable: { key: ["subHeaderRows", "enable"] },
                            fill: { key: ["subHeaderRows", "fill"] },
                            height: { key: ["subHeaderRows", "height"] }
                        }
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel erscheint das Steuerelement **Allgemeine Kopfzeile** zweimal: Es konfiguriert die oberen/unteren Unterkopfzeilen über das Objekt `subHeaderCols` und die linken/rechten Unterkopfzeilen über das Objekt `subHeaderRows`.

Das Steuerelement [**Kopfzeile**](api/diagram_editor/editbar/complex_controls/header.md) adressiert standardmäßig das Objekt `header` einer Swimlane:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $swimlane: [
                    {
                        type: "header",
                        label: "Swimlane header style",
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel konfiguriert das Steuerelement **Kopfzeile** die Kopfzeilen aller Swimlanes auf dieselbe Weise wie bei Gruppen. Die Beschriftung *Swimlane header style* erscheint oberhalb seiner Steuerelemente.

**Verwandte komplexe Steuerelemente:** [Rahmen](api/diagram_editor/editbar/complex_controls/border.md), [Anordnen](api/diagram_editor/editbar/complex_controls/arrange.md), [Kopfzeile](api/diagram_editor/editbar/complex_controls/header.md), [Allgemeine Kopfzeile](api/diagram_editor/editbar/complex_controls/headercommon.md), [Kopfzeilenposition](api/diagram_editor/editbar/complex_controls/headerposition.md), [Größe](api/diagram_editor/editbar/complex_controls/size.md), [Textausrichtung](api/diagram_editor/editbar/complex_controls/textalign.md), [Textstil](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Editbar für Linien konfigurieren {#configuring-editbar-for-lines}

Die Gruppe `$line` ermöglicht die Konfiguration von Editbar-Steuerelementen für alle Elemente vom Typ [`line`](/lines/).

![Default Editbar for lines](/img/editbar-guide/editbar_line.png)

Die folgenden Steuerelemente sind spezifisch für Linien:

- [**Linienform**](api/diagram_editor/editbar/complex_controls/lineshape.md) - legt die Eigenschaft `connectType` einer Linie fest
- [**Zeigeransicht**](api/diagram_editor/editbar/complex_controls/pointerview.md) - legt die Eigenschaften `backArrow` und `forwardArrow` einer Linie fest

Sehen Sie sich das folgende Beispiel an:

~~~jsx {6-15}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $line: [
                    {
                        type: "lineShape",
                        label: "Line connection type"
                    },
                    {
                        type: "pointerView",
                        label: "Line arrows"
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar die Steuerelemente **Linienform** und **Zeigeransicht** für alle Linien dar, sodass Benutzer den Verbindungstyp und die Pfeile einer Linie ändern können.

Eine Linie verbindet zwei Formen und erhält ihre Geometrie aus den Eigenschaften [`from`, `to` und `points`](lines/configuration_properties.md). Deshalb eignen sich die Steuerelemente, die die Position und die Größe eines Elements adressieren, z. B. **Anordnen** oder **Größe**, nicht für Linien.

Das Steuerelement [**Rahmen**](api/diagram_editor/editbar/complex_controls/border.md) legt den Stil einer Linie fest. Die Standardkonfiguration stellt es mit der Beschriftung *Line style* dar:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $line: [
                    {
                        type: "border",
                        label: "Line style"
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar das Steuerelement **Rahmen** mit der Beschriftung *Line style* für alle Linien dar, wie es auch die Standardkonfiguration tut.

:::note
Der Text, den eine Linie anzeigt, gehört zu einem separaten Element, sodass Sie ihn über die Gruppe [`$lineTitle`](#configuring-editbar-for-line-titles) konfigurieren müssen.
:::

**Verwandte komplexe Steuerelemente:** [Rahmen](api/diagram_editor/editbar/complex_controls/border.md), [Linienform](api/diagram_editor/editbar/complex_controls/lineshape.md), [Zeigeransicht](api/diagram_editor/editbar/complex_controls/pointerview.md)

### Editbar für Linientitel konfigurieren {#configuring-editbar-for-line-titles}

Die Gruppe `$lineTitle` ermöglicht die Konfiguration von Editbar-Steuerelementen für alle Elemente vom Typ [`lineTitle`](/line_titles/).

![Default Editbar for line titles](/img/editbar-guide/editbar_line_title.png)

Ein Linientitel ist ein separates Diagram-Element, das einer Linie über die Eigenschaft [`parent`](line_titles/configuration_properties.md) gehört, sodass Sie seine Steuerelemente getrennt von den Steuerelementen der Linie selbst konfigurieren.

:::note
Linientitel sind nur im Standardmodus des Editors verfügbar (type: `"default"`).
:::

Ein Linientitel speichert seine Texteinstellungen in flachen Eigenschaften, z. B. `text`, `fontColor`, `textAlign`, und unterstützt nur die horizontale Ausrichtung des Textes. Deshalb blendet die Standardkonfiguration das Steuerelement `textVerticalAlign` innerhalb des Steuerelements **Textausrichtung** aus. Blenden Sie es auf dieselbe Weise aus, wenn Sie die Steuerelemente von Linientiteln neu definieren:

~~~jsx {6-14}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $lineTitle: [
                    {
                        type: "textAlign",
                        label: "Text align",
                        $properties: {
                            textVerticalAlign: { hidden: true }
                        }
                    }
                ]
            }
        }
    }
});
~~~

Im obigen Beispiel stellt die Editbar das Steuerelement **Textausrichtung** für alle Linientitel dar und blendet die vertikale Ausrichtung aus, die Linientitel nicht unterstützen.

**Verwandte komplexe Steuerelemente:** [Textausrichtung](api/diagram_editor/editbar/complex_controls/textalign.md), [Textstil](api/diagram_editor/editbar/complex_controls/textstyle.md)

## Benutzerdefinierte Editbar-Steuerelemente erstellen {#creating-custom-editbar-controls}

Sie können die Eigenschaft [`controls`](api/diagram_editor/editbar/config/controls_property.md) der Editbar-Ansicht verwenden, um ein benutzerdefiniertes Steuerelement zu erstellen. Die Eigenschaft `controls` ist ein Objekt, das einen neuen Steuerelementtyp als Schlüssel und dessen Konfigurationsobjekt als Wert enthält. Nachdem Sie ein benutzerdefiniertes Steuerelement erstellt haben, wenden Sie es über die Konfiguration [`properties`](api/diagram_editor/editbar/config/properties_property.md) auf Diagram-Elemente an.

:::warning
Wir empfehlen nicht, einen Standard-Steuerelementtyp (siehe [Basissteuerelemente](api/diagram_editor/editbar/basic_controls_overview.md) und/oder [Komplexe Steuerelemente](api/diagram_editor/editbar/complex_controls_overview.md)) als Namen für ein benutzerdefiniertes Steuerelement zu verwenden, da das benutzerdefinierte Steuerelement das Standardsteuerelement überall ersetzt, einschließlich der Standard-Editbar-Konfiguration und der Steuerelemente innerhalb komplexer Steuerelemente. Verwenden Sie für jedes benutzerdefinierte Steuerelement einen eindeutigen Namen.
:::

### Benutzerdefinierte Steuerelemente auf Basis von Basissteuerelementen {#custom-controls-based-on-basic-controls}

Sie können Basissteuerelemente zu einem logischen Block kombinieren, um sie als ein Steuerelement wiederzuverwenden und neu zu definieren. Benutzerdefinierte Steuerelemente verwenden in der Regel das Basissteuerelement [**Fieldset**](api/diagram_editor/editbar/basic_controls/fieldset.md) als Container.

Das folgende Beispiel zeigt, wie Sie benutzerdefinierte Steuerelemente auf Basis von Basissteuerelementen erstellen können:

~~~jsx {11-20}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "estimate" },
                    { type: "name" },
                ]
            },
            controls: {
                estimate: {
                    type: "fieldset",
                    label: "Time estimate",
                    rows: [
                        { type: "datepicker", key: "date_start", label: "Date start" },
                        { type: "datepicker", key: "date_end", label: "Date end" },
                    ],
                },
                name: { type: "input", label: "Name", key: "name" }
            }
        }
    }
});
~~~

Im obigen Beispiel:

- ist das Steuerelement **Estimate** ein benutzerdefiniertes komplexes Steuerelement, das **Fieldset** und zwei **Datepicker**-Steuerelemente kombiniert
- ist das Steuerelement **Name** ein benutzerdefiniertes Steuerelement auf Basis des Basissteuerelements **Input**
- werden beide Steuerelemente auf alle Formen angewendet (die Gruppe `$shape`)

Ein benutzerdefiniertes Steuerelement erbt die Konfiguration des Steuerelements, das in seiner Eigenschaft `type` angegeben ist, einschließlich der Konfiguration `key` und der Service-Eigenschaften. Die Konfigurationen, die Sie für ein benutzerdefiniertes Steuerelement angeben, definieren die geerbten neu.

**Zugehöriges Beispiel:** [Diagram Editor. Default mode. Customization of cards, editbar, toolbar and shapebar](https://snippet.dhtmlx.com/1p0wemnn?mode=js)

### Benutzerdefinierte Steuerelemente mit komplexen Steuerelementen {#custom-controls-that-include-complex-controls}

Beim Erstellen eines benutzerdefinierten Steuerelements können Sie komplexe Steuerelemente auf dieselbe Weise wie Basissteuerelemente verwenden. Sehen Sie sich das folgende Beispiel an:

~~~jsx {8,12-23}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                pert: [
                    { type: "arrange", $properties: { angle: { hidden: true } }},
                    { type: "details"},
                ],
            },
            controls: {
                // creating a custom control
                details: {
                    type: "fieldset",
                    label: "Task details",
                    rows: [
                        // using a complex Size control
                        { type: "size", label: "Task size", align: "center" },
                        { type: "checkbox", text: "Critical", key: "critical" },
                        { type: "input", key: "status", label: "Status" },
                        { type: "textarea", key: "task", label: "Description" },
                    ]
                }
            }
        }
    }
});
~~~

Im obigen Beispiel enthält eine [benutzerdefinierte Form](/shapes/custom_shape/) vom Typ **pert**:

- ein komplexes Steuerelement **Anordnen**, dessen Eigenschaft `angle` über die Konfiguration [`$properties`](#complex-controls) neu definiert wurde
- ein benutzerdefiniertes Steuerelement **Details**, das mit dem Steuerelement **Fieldset** erstellt wurde. Es enthält ein komplexes Steuerelement **Größe** und mehrere Basissteuerelemente. Die Konfiguration des benutzerdefinierten komplexen Steuerelements **Details** kann nicht über die Konfiguration `$properties` neu definiert werden, da es [ein komplexes Steuerelement in seinem Konfigurationsobjekt enthält](#complex-controls).

### Service-Eigenschaften von Steuerelementen {#service-properties-of-controls}

Basissteuerelemente und auf ihnen basierende benutzerdefinierte Steuerelemente können in ihrer Konfiguration *Service*-Eigenschaften und -Methoden haben. Die Namen solcher Eigenschaften beginnen mit `$`. Sie können die Service-Eigenschaften `$on`, `$handler`, `$setValue` und `$properties` direkt innerhalb der Konfiguration [`properties`](api/diagram_editor/editbar/config/properties_property.md) oder in der Konfiguration eines benutzerdefinierten Steuerelements angeben. Die Service-Eigenschaft `$layout` funktioniert nur in der Konfiguration eines benutzerdefinierten Steuerelements.

:::warning
Das Neudefinieren der Service-Eigenschaften und -Methoden der [Standardtypen](#editbar-controls) von Steuerelementen kann diese beschädigen. Sie müssen ein neues Steuerelement auf Basis des Standardtyps erstellen, um die Service-Eigenschaften und -Methoden neu zu definieren.
:::

Welche Service-Eigenschaften und -Methoden die einzelnen Basissteuerelemente verwenden, finden Sie in der [API der Basissteuerelemente](api/diagram_editor/editbar/basic_controls_overview.md).

- `$on` - (object) optional, ermöglicht das Festlegen eines Event-Listeners. Das Objekt hat die folgenden Eigenschaften:
    - `eventName` - der Name eines Events des Form-Steuerelements als Schlüssel und eine Callback-Funktion als Wert. Der Callback wird mit den folgenden Parametern aufgerufen:
        - `object` - ein Objekt mit den folgenden Eigenschaften:
            - `control` - das Form-Steuerelement
            - `editor` - das Objekt des [Diagram Editors](api/diagram_editor/editor/api_overview.md)
            - `id` - die ID eines Diagram-Elements
        - `arguments` - optional, das erste Argument des [ursprünglichen Events](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)
- `$handler` - (function) optional, eine Callback-Funktion, die die Behandlung von Aktionen beim Auslösen des Events `change` des Forms oder des Events `input` des Form-Steuerelements ermöglicht. Wird mit dem folgenden Parameter aufgerufen:
    - `object` - ein Objekt mit den folgenden Eigenschaften:
        - `id` - die ID eines Diagram-Elements
        - `key` - der Name der angegebenen/geänderten Eigenschaft im Objekt eines Diagram-Elements
        - `editor` - das Objekt des [Diagram Editors](api/diagram_editor/editor/api_overview.md)
        - `control` - das Objekt des Form-Steuerelements, auf dem die Komponente basiert
        - `value` - der neue Wert des Form-Steuerelements
- `$setValue` - (function) optional, eine Callback-Funktion, die das Festlegen des Werts des Form-Steuerelements bei der Initialisierung eines Steuerelements und bei der Änderung des Werts in der DataCollection ermöglicht. Wird mit dem folgenden Parameter aufgerufen:
    - `object` - ein Objekt mit den folgenden Eigenschaften:
        - `editor` - das Objekt des [Diagram Editors](api/diagram_editor/editor/api_overview.md)
        - `control` - das Objekt des Form-Steuerelements, auf dem die Komponente basiert
        - `value` - der Wert eines Diagram-Elements
- `$layout` - (function) optional, eine Callback-Funktion, die das Festlegen der Struktur eines Steuerelements ermöglicht. Gibt die Konfiguration des Form-Steuerelements zurück. Wird mit dem folgenden Parameter aufgerufen:
    - `object` - die Konfiguration des Steuerelements, einschließlich seiner `id`. Die Service-Eigenschaften der Steuerelementdefinition sind nicht enthalten.

:::tip Hinweis
Die Editbar ruft die Callbacks `$handler` und `$setValue` nur auf, wenn sich der Wert des Steuerelements und der Wert der zugehörigen Eigenschaft eines Diagram-Elements unterscheiden.
:::

Das folgende Beispiel zeigt, wie Sie die Service-Eigenschaft `$on` verwenden:

~~~jsx {13-15}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "name" },
                ]
            },
            controls: {
                name: {
                    type: "input",
                    $on: {
                        focus: () => console.log("input in focus"),
                    }
                }
            }
        }
    }
});
~~~

Die Service-Eigenschaft `$on` des benutzerdefinierten Steuerelements **Name** auf Basis des Form-Steuerelements [**Input**](https://docs.dhtmlx.com/suite/form/input/) legt einen Listener für das Event [`focus`](https://docs.dhtmlx.com/suite/form/api/input/input_focus_event/) fest.

Das folgende Beispiel zeigt, wie Sie die Service-Eigenschaft `$handler` verwenden:

~~~jsx {13-19}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "name" },
                ]
            },
            controls: {
                name: {
                    type: "input",
                    $handler: ({ id, editor, control, key, value }) => {
                        editor.diagram.data.update(
                            id,
                            { [key]: value, }
                        );
                        control.setValue(value);
                    },
                }
            }
        }
    }
});
~~~

Im obigen Beispiel führt die Service-Eigenschaft `$handler` des benutzerdefinierten Steuerelements **Name** bei den Events `change` und `input` des Form-Steuerelements [**Input**](https://docs.dhtmlx.com/suite/form/input/) Folgendes aus:

- aktualisiert die Eigenschaft `text` eines Diagram-Elements
- setzt den neuen Wert für das Steuerelement

Das Steuerelement **Name** erbt den Schlüssel `text` vom Steuerelement **Input**, auf dem es basiert.

### Benutzerdefinierte Steuerelemente, die Aktionen ausführen {#custom-controls-that-perform-actions}

Steuerelemente, die Aktionen ausführen, benötigen die Service-Eigenschaft [`$on`](#service-properties-of-controls). Zum Beispiel stellt das Basissteuerelement [**Button**](api/diagram_editor/editbar/basic_controls/button.md) eine Schaltfläche dar, die nichts bewirkt, bis Sie dafür einen Listener des Events `click` angeben.

Sie können `$on` direkt innerhalb der Konfiguration `properties` festlegen, wie im Beispiel zu [Button](api/diagram_editor/editbar/basic_controls/button.md#example) gezeigt (beachten Sie, dass das Neudefinieren der Service-Eigenschaften der Standardtypen von Steuerelementen deren Funktionalität beeinträchtigen kann). Sie können auch ein benutzerdefiniertes Steuerelement erstellen, um die Schaltfläche für mehrere Gruppen von Elementen wiederzuverwenden:

~~~jsx {13-21}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    // keeps the Arrange control, since $shape replaces the default controls
                    { type: "arrange" },
                    { type: "resetSize" },
                ]
            },
            controls: {
                resetSize: {
                    type: "button",
                    text: "Reset size",
                    $on: {
                        click: ({ editor, id }) => {
                            editor.diagram.data.update(id, { width: 140, height: 90 });
                        },
                    },
                },
            },
        }
    }
});
~~~

Im obigen Beispiel setzt das benutzerdefinierte Steuerelement **Reset size** auf Basis des Steuerelements **Button** bei einem Klick die Breite und die Höhe der ausgewählten Form auf 140 und 90.

## Benutzerdefiniertes HTML in der Editbar verwenden {#using-custom-html-in-editbar}

Um benutzerdefinierte HTML-Inhalte in der Editbar anzuzeigen, verwenden Sie das Basissteuerelement [**Container**](api/diagram_editor/editbar/basic_controls/container.md) und übergeben Sie den Inhalt über dessen Eigenschaft `html`:

~~~jsx {9-14}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: [
                    {
                        type: "container",
                        html: `
                            <h3 class="editbar_logo__header">DHTMLX Diagram</h3>
                            <p class="editbar_logo__description">This is an example of simple customization of the editing panel using the container control.</p>
                            <p class="editbar_logo__description">You can also use this control to create your own controls.</p>
                            <img class="editbar_logo__image" src='https://snippet.dhtmlx.com/codebase/data/common/img/01/developer-01.svg'>
                        `,
                    },
                ],
            }
        }
    }
});
~~~

Im obigen Beispiel erscheinen ein Text und ein Bild in der Editbar, wenn keine oder mehrere Elemente ausgewählt sind, da das Steuerelement **Container** für die Gruppe `$default` festgelegt ist.

## Dynamische Editbar erstellen {#creating-a-dynamic-editbar}

Sie können eine Editbar erstellen, die ihre Steuerelemente abhängig vom Typ der ausgewählten Form, vom Fehlen einer Auswahl oder von den Eigenschaften des ausgewählten Elements ändert.

Geben Sie dazu innerhalb der Konfiguration [`properties`](api/diagram_editor/editbar/config/properties_property.md) eine Funktion anstelle eines Arrays von Steuerelementen an. Die Standardkonfiguration der Editbar verwendet denselben Ansatz: Die integrierte Eigenschaft `$shape` ist eine Funktion, die abhängig vom Typ eines ausgewählten Elements unterschiedliche Sätze von Steuerelementen zurückgibt, z. B. für die Formen `text` und `img-card`.

Die Standardkonfiguration unterscheidet sich je nach [Modus des Editors](api/diagram_editor/editor/config/type_property.md): Die Modi `default`, `org` und `mindmap` haben jeweils eigene Sätze von Steuerelementen.

Führen Sie die unten beschriebenen Schritte aus, um Ihre eigene dynamische Editbar zu erstellen.

### Schritt 1. Die zu konfigurierende Eigenschaft auswählen {#step-1-choosing-the-property-to-configure}

Sie können eine Funktion als Wert jeder Eigenschaft innerhalb der Konfiguration [`properties`](api/diagram_editor/editbar/config/properties_property.md) festlegen, und zwar für:

- eine [Gruppe von Elementen](#configuring-controls-for-diagram-elements), d. h. `$shape`, `$group`, `$swimlane`, `$line`, `$lineTitle`
- den [Typ einer bestimmten Form](/shapes/default_shapes/), z. B. `rectangle`, `circle`, `card`
- die Eigenschaft `$default`

:::note
In der Funktion `$default` ist der Parameter `item` *undefined*, da kein Element ausgewählt ist. Um das Fehlen einer Auswahl von der Auswahl mehrerer Elemente zu unterscheiden, prüfen Sie den Zustand des Editors über den Parameter `editor`, wie im Beispiel [Zustand des Editors prüfen](#checking-the-state-of-the-editor) gezeigt.
:::

Die [Priorität der Eigenschaften](#configuring-controls-for-diagram-elements) bleibt dieselbe wie bei den Arrays von Steuerelementen: Die Editbar wendet die Konfiguration des Formtyps an und ignoriert die Konfiguration der Gruppe, zu der diese Form gehört.

### Schritt 2. Eine Funktion angeben {#step-2-specifying-a-function}

Die Funktion muss ein Array mit den Konfigurationen der Steuerelemente zurückgeben. Sie wird mit dem folgenden Parameter aufgerufen:

- `object` - ein Objekt mit den folgenden Eigenschaften:
    - `item` - das Objekt des ausgewählten Diagram-Elements
    - `editor` - das Objekt des [Diagram Editors](api/diagram_editor/editor/api_overview.md)

#### Das ausgewählte Element prüfen {#checking-the-selected-item}

Der Parameter `item` ermöglicht es, den Typ und die Eigenschaften des ausgewählten Elements zu prüfen. Im folgenden Beispiel gibt die Funktion `$shape` die Steuerelemente **Position** und **Größe** für alle Formen zurück und fügt abhängig von den Eigenschaften der ausgewählten Form weitere Steuerelemente hinzu:

~~~jsx {7-25}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeType: "img-card",
    view: {
        editbar: {
            show: true,
            properties: {
                // setting the $shape property as a function
                $shape: ({ item }) => {
                    const controls = [
                        { type: "position" },
                        { type: "size" },
                    ];
                    if (item.hasOwnProperty("title")) {
                        controls.push({ type: "input", key: "title", label: "Title", wrap: true });
                    }
                    if (item.hasOwnProperty("text")) {
                        controls.push({ type: "textarea", key: "text", height: 200, label: "Text", wrap: true });
                    }
                    if (item.hasOwnProperty("img")) {
                        controls.push({ type: "avatar", key: "img", label: "Image", wrap: true });
                    }
                    return controls;
                },
            },
        }
    }
});
~~~

Die Methode `hasOwnProperty()` prüft, ob ein Element die angegebene Eigenschaft besitzt. Ist dies der Fall, fügt die Funktion das Steuerelement hinzu, das diese Eigenschaft darstellt und ändert:

- ein Element mit der Eigenschaft `title` erhält das Steuerelement **Input**
- ein Element mit der Eigenschaft `text` erhält das Steuerelement **Textarea**
- ein Element mit der Eigenschaft `img` erhält das Steuerelement **Avatar**

#### Den Zustand des Editors prüfen {#checking-the-state-of-the-editor}

Der Parameter `editor` gewährt Zugriff auf den Zustand des gesamten Editors, z. B. auf die Daten und die Auswahl des Diagramms über `editor.diagram`. Im folgenden Beispiel stellt die Funktion `$default` das Steuerelement **Rasterschritt** im schreibgeschützten Modus dar, wenn mehr als ein Element ausgewählt ist oder das Diagramm keine Daten enthält:

~~~jsx {6-13}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: ({ editor }) => {
                    const selected = editor.diagram.selection.getIds();
                    // more than one element is selected or the diagram contains no data
                    if (selected.length > 1 || !editor.diagram.data.getLength()) {
                        return [{ type: "gridStep", readOnly: true }];
                    }
                    return [{ type: "gridStep" }];
                },
            }
        }
    }
});
~~~

Die Methode [`getIds()`](api/selection/getids_method.md) von Selection und die Methode [`getLength()`](https://docs.dhtmlx.com/suite/data_collection/api/datacollection_getlength_method/) von DataCollection prüfen den Zustand des Editors.

### Schritt 3. Prüfen, wann die Editbar neu aufgebaut wird {#step-3-checking-when-the-editbar-is-rebuilt}

Die Editbar ruft die Funktion jedes Mal auf, wenn sie ihren Satz von Steuerelementen neu aufbaut, und zwar:

- beim Auswählen eines Diagram-Elements
- beim Aufheben der Auswahl eines Elements oder beim Auswählen von mehr als einem Element, wenn die Konfiguration `$default` angewendet wird
- nach dem Laden von Daten in das Diagramm oder dem Entfernen aller Daten

Das Ändern der Eigenschaften des ausgewählten Elements baut die Editbar nicht neu auf. In diesem Fall aktualisieren die bereits dargestellten Steuerelemente nur ihre Werte über die Service-Eigenschaft [`$setValue`](#service-properties-of-controls). Um einen neuen Satz von Steuerelementen zu erhalten, wählen Sie das Element erneut aus, z. B. indem Sie ein anderes Element und anschließend das gewünschte noch einmal auswählen.

## Breite der Editbar festlegen {#setting-the-width-of-the-editbar}

Die Standardbreite der Editbar beträgt 300px. Um sie zu ändern, verwenden Sie die Eigenschaft [`width`](api/diagram_editor/editbar/config/width_property.md):

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            width: 400 // 300 by default
        }
    }
});
~~~

## Editbar ein-/ausblenden {#showinghiding-the-editbar}

Verwenden Sie die Eigenschaft [`show`](api/diagram_editor/editbar/config/show_property.md), um die Editbar bei der Initialisierung des Diagram Editors auszublenden und später einzublenden. Standardmäßig wird die Editbar angezeigt.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            show: false // true by default
        }
    }
});
~~~

## Erscheinungsbild der Editbar {#editbar-appearance}

Um die Editbar zu gestalten, verwenden Sie die Eigenschaft [`css`](api/diagram_editor/editbar/config/css_property.md). Sie wendet eine benutzerdefinierte CSS-Klasse auf den Container der Editbar an.

~~~html
<script>
    const editor = new dhx.DiagramEditor("editor_container", {
        type: "default",
        view: {
            editbar: {
                css: "custom_style"
            }
        }
    });
</script>

<style>
    .custom_style {
        background-color: var(--dhx-background-primary);
        font-size: var(--dhx-font-size-large);
    }
</style>
~~~

Im obigen Beispiel wird die Klasse `custom_style` zum Container der Editbar hinzugefügt. Die Klasse legt fest:

- die Hintergrundfarbe der Editbar über die Variable `--dhx-background-primary`
- die Schriftgröße der Editbar über die Variable `--dhx-font-size-large`

Dies sind CSS-Variablen der DHTMLX-[Themes](guides/themes.md), sodass die Editbar den Farben und Größen des aktuellen Themes folgt.
