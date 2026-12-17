---
sidebar_label: Conformance report (VPAT)
title: Accessibility Conformance Report
description: You can learn about the Accessibility Conformance Report in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Accessibility Conformance Report

This report documents how DHTMLX Diagram conforms to the major accessibility standards. It follows the **VPAT® 2.5 (International Edition)** structure, so you can map it directly against your own procurement or compliance checklist. For a task-oriented overview of the accessibility features and how to configure them, see the [Accessibility](accessibility.md) guide.

**Name of Product/Version:** DHTMLX Diagram v`<VERSION>`, including Diagram Editor

**Report Date:** `<DATE>`

**Product Description:** DHTMLX Diagram is an interactive JavaScript component for building diagrams in a web browser: flowcharts, org charts, mind maps, PERT charts, groups and swimlanes. Diagram Editor adds a toolbar, a shapebar (shape palette), an editbar (property panel) and inline text editing for creating and changing diagrams. It is embedded by a host web application.

**Contact Information:** [info@dhtmlx.com](mailto:info@dhtmlx.com)

## Notes

- This report evaluates DHTMLX Diagram in its **recommended accessibility configuration**: WAI-ARIA output and keyboard navigation (always on), the editor hotkeys, connection points and editbar (on by default), and an AA-conformant color scheme selected through `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")` or the equivalent `data-dhx-theme` attribute. Where a conformance level depends on this configuration, the Remarks say so. See the [Accessibility](accessibility.md) guide for setup instructions.
- DHTMLX Diagram is **web content** rendered by a host application. Page-level responsibilities (the page title, `<html lang>`, skip/bypass mechanisms, and site-wide navigation) belong to the host application and are reported as *Not Applicable* with an explanation.
- Shape templates, colors, text and images supplied by the integrator as data are part of the host application's content and are not evaluated as part of the product.
- In the WCAG tables, only the **Web** response is populated. The *Electronic Docs*, *Software*, *Closed*, and *Authoring Tool* rows are *Not Applicable*: the product is not standalone (non-web) software, closed functionality, an authoring tool, or a piece of electronic documentation.

**Evaluation Methods Used:** Testing was performed using a combination of automated testing (axe-core and scripted keyboard, focus, contrast, target-size, zoom, reflow and text-spacing checks run in the browser, for the default, dark, `contrast-light` and `contrast-dark` themes), manual code review of the component source and stylesheets (the roles, states and accessible names emitted per part of the diagram and the editor, the keyboard handling and focus model of the diagram and each editor region, the announcements, and the theme color tokens, with contrast ratios computed from those tokens), assistive-technology testing (**NVDA + Firefox** on Windows), and browser overrides (200% zoom, reflow at 320 CSS pixels, forced colors, reduced motion, and color-vision-deficiency emulation).

## Applicable standards / guidelines

| Standard / Guideline | Included in report |
|---|---|
| Web Content Accessibility Guidelines 2.0 | Level A (No) · Level AA (No) · Level AAA (No) |
| Web Content Accessibility Guidelines 2.1 | Level A (No) · Level AA (No) · Level AAA (No) |
| Web Content Accessibility Guidelines 2.2 | Level A (**Yes**) · Level AA (**Yes**) · Level AAA (No) |
| Revised Section 508 standards (published Jan 18, 2017; corrected Jan 22, 2018) | (**Yes**) |
| EN 301 549 - V3.1.1 (2019-11) and V3.2.1 (2021-03) | (**Yes**) |

*WCAG 2.0 and 2.1 are not reported separately. Criteria that WCAG marks "2.1 and 2.2" are answered because
they are part of WCAG 2.2 and are referenced by EN 301 549.*

## Terms

- **Supports:** The functionality of the product has at least one method that meets the criterion without
  known defects, or meets with equivalent facilitation.
- **Partially Supports:** Some functionality of the product does not meet the criterion.
- **Does Not Support:** The majority of product functionality does not meet the criterion.
- **Not Applicable:** The criterion is not relevant to the product.

## WCAG 2.x report

DHTMLX Diagram is web content, so only the **Web** response is populated below. "Requires the `contrast-light` or
`contrast-dark` theme" and "requires the editbar, shown by default" are configuration dependencies, not defects.

### Table 1: Success Criteria, Level A

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| **1.1.1** Non-text Content | Supports | Shapes are named from their text, and their shape type is exposed as the role description, for example "Decision". The image of an image card is decorative (`alt=""`), because the card text names it. The icon-only controls (the zoom buttons, the commands of the toolbar of an item, the shapebar buttons) are named from localized strings, and a shapebar button is named from the text its preview shows. Shape outlines, header bars, expand icons, grips, guides and the selection frame are hidden from assistive technology. Lines are hidden as well, except in the default mode of the editor, where a line can be focused and edited; elsewhere connections are described on the shapes. |
| **1.2.1** Audio-only and Video-only (Prerecorded) | Not Applicable | The product contains no audio or video content. |
| **1.2.2** Captions (Prerecorded) | Not Applicable | No prerecorded multimedia. |
| **1.2.3** Audio Description or Media Alternative (Prerecorded) | Not Applicable | No prerecorded multimedia. |
| **1.3.1** Info and Relationships | Supports | Org charts and mind maps are exposed as a tree: `tree`, and `treeitem` with `aria-level`, `aria-setsize`, `aria-posinset` and, on items with children, `aria-expanded`. Default and PERT diagrams are exposed as a list of shapes: `listbox` with the role description "diagram", and each shape an `option` with its shape type as the role description. The description of a shape lists its connections with the line titles, and a PERT task adds its start date, duration and end date. Groups, PERT projects and swimlane cells are named groups; a swimlane cell is named by its row and column. Selection is exposed with `aria-selected`. Editbar fields are labelled by their visible labels. |
| **1.3.2** Meaningful Sequence | Supports | The reading order is depth-first tree order in org charts and mind maps, and the order of the data in default and PERT diagrams. Members of a group or swimlane follow their container. |
| **1.3.3** Sensory Characteristics | Supports | No label or instruction refers to shape, size, position or color alone. |
| **1.4.1** Use of Color | Supports | Selection is shown by a dashed outline, keyboard focus by a ring, and the expanded state by the expand icon. In the `contrast-light` and `contrast-dark` themes, the pressed state of an editbar toggle and a drop target that refuses an item also have an inset frame and a dashed outline; meeting the criterion for these two states requires one of these themes, and one supported method meets it. |
| **1.4.2** Audio Control | Not Applicable | The product produces no auto-playing audio. |
| **2.1.1** Keyboard | Supports | The diagram is one tab stop. The arrow keys move to the nearest shape in that direction in default and PERT diagrams, and follow the tree in org charts and mind maps; <kbd>Home</kbd> and <kbd>End</kbd> move to the first and last item; <kbd>Enter</kbd> and <kbd>Shift</kbd> + <kbd>Enter</kbd> move into and out of groups, projects and swimlanes and expand and collapse items; <kbd>Space</kbd> selects and <kbd>Shift</kbd> + <kbd>Space</kbd> adds to the selection; <kbd>F2</kbd> edits the text; <kbd>Shift</kbd> + <kbd>F10</kbd>, the context-menu key and <kbd>Alt</kbd> + <kbd>Enter</kbd> (<kbd>Option</kbd> + <kbd>Enter</kbd> on a Mac) open the actions of the focused item. In the editor, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + arrow moves focus and the selection, the arrow keys move the selected items, <kbd>Alt</kbd> + <kbd>Shift</kbd> + arrow connects the focused shape to the nearest shape in that direction, <kbd>Delete</kbd> deletes, <kbd>Escape</kbd> clears the selection, and <kbd>Ctrl</kbd> + <kbd>Z</kbd> undoes; the toolbar and the shapebar are one tab stop each and work with the arrow keys, <kbd>Enter</kbd> and <kbd>Space</kbd>, and <kbd>Tab</kbd> moves through the editbar fields. Moving an item into another group or under another parent, and placing line points and the line title, are pointer features; keyboard equivalents are provided by the integrator through the public data API (`diagram.data.update()` with `parent`, `groupChildren`, `points` or `distance`), bound to custom shortcuts; this requires a small customization. |
| **2.1.2** No Keyboard Trap | Supports | <kbd>Tab</kbd> and <kbd>Shift</kbd> + <kbd>Tab</kbd> leave the diagram and each editor region. The inline text editor, menus, the color palette and combo box lists close with <kbd>Escape</kbd> and return focus to the element that opened them. |
| **2.1.4** Character Key Shortcuts | Supports | Every keyboard shortcut uses <kbd>Ctrl</kbd>/<kbd>Cmd</kbd>, <kbd>Alt</kbd> or <kbd>Shift</kbd> with a key, or a non-character key such as an arrow, <kbd>Delete</kbd>, <kbd>Enter</kbd>, <kbd>Escape</kbd> or <kbd>F2</kbd>. Shortcuts act only while the diagram or the editor has focus. |
| **2.2.1** Timing Adjustable | Supports | The product sets no time limits. |
| **2.2.2** Pause, Stop, Hide | Supports | Two short animations, of 0.2 s and 0.5 s, run once. Nothing moves, blinks or scrolls automatically. |
| **2.3.1** Three Flashes or Below Threshold | Supports | The product contains no flashing content. |
| **2.4.1** Bypass Blocks | Not Applicable | Applies at page level; bypass mechanisms belong to the host application. |
| **2.4.2** Page Titled | Not Applicable | Page titles are the host application's responsibility. |
| **2.4.3** Focus Order | Supports | The editor regions are in layout order: toolbar, shapebar, grid area, editbar. Inside the diagram, focus follows the arrow keys, <kbd>Home</kbd> and <kbd>End</kbd>. Closing a menu, the inline text editor or a popup returns focus to the element that opened it; after <kbd>Delete</kbd>, focus moves to the nearest remaining item, and a shape added from the shapebar or by a connect key receives focus. |
| **2.4.4** Link Purpose (In Context) | Not Applicable | The widget's own interface contains no links. Links placed in shapes through templates are rendered as authored, so their purpose belongs to the host application. |
| **2.5.1** Pointer Gestures | Supports | No operation requires a multipoint or path-based gesture. |
| **2.5.2** Pointer Cancellation | Supports | Pointer actions complete on release. A press on a shape selects it, which changes no content and is reversed by a click elsewhere; in the editor, the same press starts the drag that moves the shape. A shape dragged from the shapebar is added only when it is released over the diagram, and a release elsewhere cancels it. Every added shape or line can be removed with <kbd>Ctrl</kbd> + <kbd>Z</kbd>. |
| **2.5.3** Label in Name | Supports | The visible label of each control is part of its accessible name: editbar fields, toolbar items and menu items, and shapebar buttons, which are named "Add" with the text their preview shows. |
| **2.5.4** Motion Actuation | Not Applicable | No functionality is operated by device motion or user motion. |
| **3.1.1** Language of Page | Not Applicable | The document language (`<html lang>`) is set by the host application. |
| **3.2.1** On Focus | Supports | Moving focus to a shape or a control opens nothing and moves nothing. In the editor, the selection follows keyboard focus, and the editbar shows the selected item without taking focus. |
| **3.2.2** On Input | Supports | Changing an editbar field updates the diagram in place, without moving focus or opening a window. |
| **3.2.6** Consistent Help (2.2 only) | Not Applicable | The widget provides no help mechanism; this is a page-level concern. |
| **3.3.1** Error Identification | Supports | The only built-in limit of the editor, the minimum grid step, corrects a smaller value to the minimum and announces the correction. Validation that an integrator adds to the editbar is exposed with `aria-invalid`, and the error text is the field's description. |
| **3.3.2** Labels or Instructions | Supports | Every editbar field has a visible label. The inline text editor opens on the text it edits and is named "Text of" with the item name. |
| **3.3.7** Redundant Entry (2.2 only) | Not Applicable | The product contains no multi-step process that re-requests previously entered information. |
| **4.1.1** Parsing | Supports | Per the September 2023 errata, this criterion is always supported for WCAG 2.0/2.1, EN 301 549 and Revised 508. It is obsolete/removed in WCAG 2.2. |
| **4.1.2** Name, Role, Value | Supports | Every shape, line in the editor, group, control and field has a role and a name. States are exposed with `aria-selected`, `aria-expanded`, `aria-pressed` on toggles and `aria-checked` on menu toggles. The inline text editor is a named multi-line text field; combo boxes expose the active option with `aria-activedescendant`; the color palette is a grid of named colors; menus and the item actions menu are named. |

### Table 2: Success Criteria, Level AA

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| **1.2.4** Captions (Live) | Not Applicable | No live multimedia. |
| **1.2.5** Audio Description (Prerecorded) | Not Applicable | No prerecorded video. |
| **1.3.4** Orientation | Supports | The product does not restrict its display orientation; no style depends on the orientation. |
| **1.3.5** Identify Input Purpose | Not Applicable | The editor collects diagram data, not the user's own personal information covered by the WCAG input-purpose list. |
| **1.4.3** Contrast (Minimum) | Supports | Meeting the criterion requires the `contrast-light` or `contrast-dark` theme, and one supported method meets it: in these themes, all product text measures at least 4.5:1. In every theme, the text of flow shapes, cards, mind map topics, lines, groups, swimlanes and PERT projects, the PERT task dates, the inline text editor, and all toolbar, shapebar, editbar and menu text measure at least 5.8:1. Text colors set by the integrator through data or templates are the integrator's content. |
| **1.4.4** Resize Text | Supports | Text is HTML text sized in CSS units and scales with browser zoom; at 200% no content or function is lost, and the diagram scrolls in both directions. The editor zoom also scales the diagram. |
| **1.4.5** Images of Text | Supports | All product text is HTML text; no image of text is used. Images in image cards are the integrator's content. |
| **1.4.10** Reflow | Supports | The diagram is two-dimensional content and scrolls in both directions. The editor keeps its toolbar, shapebar and editbar in view while the diagram is edited, which the criterion treats as content that requires a two-dimensional layout. |
| **1.4.11** Non-text Contrast | Supports | Meeting the criterion requires the `contrast-light` or `contrast-dark` theme, and one supported method meets it: in these themes, shape, group and swimlane outlines, lines, card frames, expand icons, shapebar previews and editbar field boundaries measure at least 3:1 against what lies next to them. In every theme, the focus ring measures at least 4.9:1 and the selection outline at least 3.3:1 against the diagram background, and the zoom button icons at least 3.9:1. Colors set by the integrator through data or templates are the integrator's content. |
| **1.4.12** Text Spacing | Supports | With WCAG text spacing applied, the editor panels, menus and the text of flow shapes, groups, swimlanes and lines remain readable. |
| **1.4.13** Content on Hover or Focus | Supports | Tooltips stay visible while the pointer is over them, do not time out, and close with <kbd>Escape</kbd>. |
| **2.4.5** Multiple Ways | Not Applicable | Applies to locating pages within a set of web pages; out of scope for a single embedded component (host-application concern). |
| **2.4.6** Headings and Labels | Supports | The diagram is named by its `ariaLabel` option, which defaults to a localized name of the diagram type, such as "Flowchart" or "Org chart". The editor toolbar, shapebar, grid area and editbar are named regions; fields are named by their labels, and shapebar buttons by what their previews show. |
| **2.4.7** Focus Visible | Supports | A focused shape, group or swimlane shows a 2 px ring in the theme focus color outside its edge, and a focused row or column header inside its edge. A focused line in the default mode of the editor shows the ring along the line. In the editor, an item that is the only selected item shows focus by its dashed selection outline. Toolbar buttons, shapebar buttons, fields and menu items show the focus indicator of the Suite controls. |
| **2.4.11** Focus Not Obscured (Minimum) (2.2 only) | Supports | After every keyboard move, the focused item is in view and is not covered by the editor panels, the toolbar of an item or a menu. |
| **2.5.7** Dragging Movements (2.2 only) | Supports | Single-pointer alternatives to dragging: a click on a shapebar button adds the shape; the Connect command of the toolbar of an item followed by a click on a shape connects two shapes; position, size and angle are set in the editbar fields, where the shape of a line is chosen too; swimlane rows and columns are added, moved and deleted from their header menus. For moving an item into another group or under another parent, and for placing line points and the line title, non-drag alternatives are provided by the integrator through the public data API (`diagram.data.update()` with `parent`, `groupChildren`, `points` or `distance`), bound to controls or custom shortcuts; this requires a small customization. |
| **2.5.8** Target Size (Minimum) (2.2 only) | Supports | Controls are at least 24 by 24 CSS pixels or spaced apart. The end and point grips of a selected line have a 24 by 24 pixel hit area, and the toolbar of a line is placed clear of them. The resize grips and the rotate handle of a shape have an equivalent in the editbar, which sets position, size and angle; meeting the criterion for them requires the editbar, and one supported method meets it: the editor shows it by default. |
| **3.1.2** Language of Parts | Supports | All interface strings come from the active locale, which the integrator sets and can switch at runtime; the widget adds no text in another language. |
| **3.2.3** Consistent Navigation | Not Applicable | Applies across a set of web pages; host-application concern. |
| **3.2.4** Consistent Identification | Supports | A command has one name in the toolbar, its menus, the item actions and tooltips. |
| **3.3.3** Error Suggestion | Supports | The grid step field corrects a value below its minimum to the minimum and announces the correction. An error text that the integrator sets for an editbar field is read as the field's description. |
| **3.3.4** Error Prevention (Legal, Financial, Data) | Supports | Deleting and editing can be undone with <kbd>Ctrl</kbd> + <kbd>Z</kbd> and redone with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd>. Integrators can cancel an addition or a removal through the `beforeAdd` and `beforeRemove` events of the diagram data. |
| **3.3.8** Accessible Authentication (Minimum) (2.2 only) | Not Applicable | The product performs no authentication. |
| **4.1.3** Status Messages | Supports | One polite status region per diagram (`role="status"`) announces what focus does not convey: a deleted item, a connection made or not possible, the end of an auto layout, the zoom level, a corrected grid step, and swimlane row and column changes. Selection, expanding and collapsing, and an added shape are conveyed by the focused item itself. |

## Revised Section 508 report

WCAG-mapped provisions are answered in the WCAG 2.x report above and referenced here. Chapter 4 (Hardware)
is Not Applicable, because DHTMLX Diagram is a software component with no hardware or physical controls.

### Chapter 3: Functional Performance Criteria

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| 302.1 Without Vision | Supports | Operable with a screen reader: the diagram is exposed as a list of shapes or as a tree, with names, shape types, connections and states; every editor region, control and field has a role and a name; status messages are announced through a polite live region; and the keyboard covers the diagram and every editor region. See WCAG 1.3.1, 2.1.1, 4.1.2, 4.1.3. |
| 302.2 With Limited Vision | Supports | Text scales with browser zoom to 200%, the diagram scrolls in both directions, and AA contrast for text and non-text parts is met by the `contrast-light` and `contrast-dark` themes. See WCAG 1.4.3, 1.4.4, 1.4.10, 1.4.11. |
| 302.3 Without Perception of Color | Supports | Selection, focus and the expanded state are shown by an outline, a ring and an icon, and exposed as `aria-selected` and `aria-expanded`; in the `contrast-light` and `contrast-dark` themes, a pressed editbar toggle and a refused drop target also carry a frame or an outline. See WCAG 1.4.1. |
| 302.4 Without Hearing | Supports | No information is conveyed by sound. |
| 302.5 With Limited Hearing | Supports | No information is conveyed by sound. |
| 302.6 Without Speech | Supports | No speech input is required to operate the product. |
| 302.7 With Limited Manipulation | Supports | The diagram and the editor are operable from the keyboard; no path-based or multipoint gesture is required; dragging has single-pointer alternatives; and controls are at least 24 by 24 CSS pixels or spaced apart. See WCAG 2.1.1, 2.5.1, 2.5.7, 2.5.8. |
| 302.8 With Limited Reach and Strength | Supports | Operable by keyboard; no physical reach, force or timing requirements. |
| 302.9 With Limited Language, Cognitive, and Learning Abilities | Supports | A command has one name in the toolbar, its menus, the item actions and tooltips, and deleting and editing can be undone with <kbd>Ctrl</kbd> + <kbd>Z</kbd> and redone with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd>. See WCAG 3.2.4, 3.3.4. |

### Chapter 5: Software

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| 501.1 Scope - Incorporation of WCAG 2.0 AA | See WCAG 2.x section | See the WCAG 2.x report above. |
| 502 Interoperability with Assistive Technology | Not Applicable | Applies to non-web (platform) software. DHTMLX Diagram is web content that exposes standard DOM and ARIA to the browser accessibility tree; interoperability is covered by the WCAG results (Clause 9 / 501.1). |
| 503 Applications | Not Applicable | Applies to non-web platform software; the product is web content. |
| 504.2 Content Creation or Editing | Not Applicable | DHTMLX Diagram is not an authoring tool for web content: the editor changes diagram data, not accessibility-relevant web content. |

### Chapter 6: Support Documentation and Services

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| 602.2 Accessibility and Compatibility Features | Supports | The documentation describes the product's accessibility features: the [Accessibility](accessibility.md) guide covers the WAI-ARIA model of the diagram and the editor, the keyboard model of the diagram and each editor region, the pointer alternatives, the high-contrast themes and the focus indicators, together with the related configuration, the [`announce()`](api/diagram/announce_method.md) method and the [localizable `aria_*` strings](accessibility.md#translatable-screen-reader-names). |
| 602.3 Electronic Support Documentation | Supports (see WCAG 2.x section) | The documentation site is delivered as web content and is maintained to meet WCAG 2.2 AA. |
| 602.4 Alternate Formats for Non-Electronic Support Documentation | Not Applicable | Documentation is delivered electronically only; there are no non-electronic (print) support documents. |
| 603.2 Information on Accessibility and Compatibility Features | Supports | The product's accessibility features are documented publicly in the [Accessibility](accessibility.md) guide and can be provided by the support channel on request. |
| 603.3 Accommodation of Communication Needs | Supports | Support is provided over a text-based email channel; users interact through their own assistive technology. |

## EN 301 549 report

Clause 9 (Web) maps directly to the WCAG 2.x report above and is the substantive assessment for this web
product. Telephony, video, and hardware clauses (Clauses 6, 7, 8, 13) are Not Applicable.

### Clause 4: Functional Performance Statements

These mirror the Section 508 Chapter 3 results (same conclusions).

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| 4.2.1 Usage without vision | Supports | See 508 302.1 (screen-reader operable through the list and tree model, names, states, connection descriptions, status messages and the keyboard model). |
| 4.2.2 Usage with limited vision | Supports | See 508 302.2 (200% zoom and two-dimensional scrolling; AA contrast through the contrast themes). |
| 4.2.3 Usage without perception of colour | Supports | See 508 302.3 (an outline, a ring, an icon and ARIA state accompany every color cue). |
| 4.2.4 Usage without hearing | Supports | No information conveyed by sound. |
| 4.2.5 Usage with limited hearing | Supports | No information conveyed by sound. |
| 4.2.6 Usage with no or limited vocal capability | Supports | No speech input required. |
| 4.2.7 Usage with limited manipulation or strength | Supports | See 508 302.7 (keyboard-operable, no gestures, single-pointer alternatives to dragging, targets 24 by 24 CSS pixels or spaced apart). |
| 4.2.8 Usage with limited reach | Supports | No physical reach requirements (software component). |
| 4.2.9 Minimize photosensitive seizure triggers | Supports | No flashing content (see WCAG 2.3.1). |
| 4.2.10 Usage with limited cognition, language or learning | Supports | See 508 302.9 (consistent command names; undo and redo for deleting and editing). |
| 4.2.11 Privacy | Supports | Accessibility features use the same interface as everyone else; there is no separate, less-private mode. |

### Clause 5: Generic Requirements

**Mostly Not Applicable.** Clause 5 addresses closed functionality and hardware-style requirements. DHTMLX
Diagram is open web software that works with the platform and browser assistive technology, so the
closed-functionality sub-clauses, biometrics (5.3), operable parts (5.5), and locking/toggle-control status
(5.6) are Not Applicable. Where a generic requirement is met through normal assistive-technology support, it
is covered by Clause 9 (Web) and the WCAG results.

### Clause 9: Web

**See the WCAG 2.x section.** Clauses 9.1.1.1-9.4.1.3 map to the WCAG 2.2 Level A/AA results in Tables 1
and 2 above.

### Clause 11: Software

**Not Applicable (assessed under Clause 9).** DHTMLX Diagram is web content evaluated under Clause 9 (Web);
it is not non-web software. The WCAG-mapped software provisions (11.1.1.1-11.4.1.3) are covered by the WCAG
2.x results. 11.8.2 (Accessible content creation) is Not Applicable, because the product is not an authoring tool.

### Clause 12: Documentation and Support Services

| Criteria | Conformance level | Remarks and explanations |
|---|---|---|
| 12.1.1 Accessibility and compatibility features | Supports | The [Accessibility](accessibility.md) guide documents the product's accessibility features: the WAI-ARIA model of the diagram and the editor, the keyboard model of the diagram and each editor region, the pointer alternatives, the high-contrast themes, the focus indicators, the [`announce()`](api/diagram/announce_method.md) method and the [localizable `aria_*` strings](accessibility.md#translatable-screen-reader-names). |
| 12.1.2 Accessible documentation | Supports (see WCAG 2.x section) | The documentation site is delivered as web content and is maintained to meet WCAG 2.2 AA (see 508 602.3). |
| 12.2.2 Information on accessibility and compatibility features | Supports | Accessibility features are documented publicly and can be surfaced by support on request. |
| 12.2.3 Effective communication | Supports | Support is provided over a text-based email channel; users interact through their own assistive technology. |
| 12.2.4 Accessible documentation | Supports (see WCAG 2.x section) | Same basis as 12.1.2 - the documentation site is maintained to meet WCAG 2.2 AA. |

## Legal disclaimer

This report is provided for informational purposes only and describes the accessibility of the named
product version as of the report date. It is provided "as is", without warranty of any kind, and does not
constitute a contractual commitment or guarantee. Accessibility support may change in subsequent releases,
and results apply to the evaluated configuration. "VPAT" and "Voluntary Product Accessibility Template" are
registered service marks of the Information Technology Industry Council (ITI).
