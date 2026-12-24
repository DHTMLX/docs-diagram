---
sidebar_label: Exporting Diagram
title: Exporting Diagram
description: You can learn about exporting Diagram in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Exporting Diagram

You can export a diagram into the PDF or PNG format via the related [pdf()](api/export/pdf_method.md)/[png()](api/export/png_method.md) methods of the Export object:

<iframe src="https://snippet.dhtmlx.com/ybpmz0zk?mode=html" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe>

To adjust the export settings, pass an object with configuration options to the necessary method.

Check the list of available settings:

- for the [pdf()](api/export/pdf_method.md) method
- for the [png()](api/export/png_method.md) method

## Getting the exported file without saving it

The [pdf()](api/export/pdf_method.md) and [png()](api/export/png_method.md) methods return a promise that resolves with the exported file as a [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob). By default, the file is also saved. To get the file without saving it, set the `download` setting to `false`. This way, you can show a preview of the file before the download or send the file to your server.

The example below shows the exported PDF file in a modal dialog with the **Cancel** and **Download** buttons:

~~~html
<button type="button" id="preview">Preview PDF</button>

<dialog id="pdf_preview">
    <iframe title="PDF preview" width="800" height="600"></iframe>
    <button type="button" id="cancel">Cancel</button>
    <button type="button" id="download">Download</button>
</dialog>
~~~

~~~jsx
const dialog = document.getElementById("pdf_preview");
const frame = dialog.querySelector("iframe");
let pdfUrl = null;

function showPreview(blob) {
    if (pdfUrl) URL.revokeObjectURL(pdfUrl); // releases the previous file
    pdfUrl = URL.createObjectURL(blob);
    frame.src = pdfUrl;
    dialog.showModal();
}

function downloadPdf() {
    const link = document.createElement("a");
    link.href = pdfUrl;
    link.download = "diagram.pdf";
    link.click();
    dialog.close();
}

document.getElementById("preview").addEventListener("click", () => {
    diagram.export.pdf({ download: false }).then(showPreview);
});
document.getElementById("cancel").addEventListener("click", () => dialog.close());
document.getElementById("download").addEventListener("click", downloadPdf);
~~~

:::note
Some browsers can't show a PDF file on the page, for example, Chrome on Android. If the [`navigator.pdfViewerEnabled`](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/pdfViewerEnabled) property is `false`, offer to download the file instead of showing it.
:::

**Related sample**: [Diagram. Export. PDF preview before download](https://snippet.dhtmlx.com/5mswl4sx?mode=wide)

### Preview in Diagram Editor

In Diagram Editor, you can add the preview to the **Export** menu of the Toolbar. Configure the `file` item [via an object](api/diagram_editor/toolbar/config/items_property.md#configuring-items-via-objects) and add a custom item to its `export` group. List the other items as strings to keep them:

~~~jsx {16-21}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        toolbar: {
            items: [
                {
                    type: "file",
                    items: [
                        "importJson",
                        {
                            type: "export",
                            items: [
                                "exportJson",
                                "exportPdf",
                                "exportPng",
                                {
                                    id: "pdf_preview",
                                    type: "menuItem",
                                    value: "PDF with preview",
                                    handler: editor => editor.diagram.export.pdf({ download: false }).then(showPreview)
                                }
                            ]
                        }
                    ]
                },
                "edit",
                "view",
                "arrange",
                "spacer",
                "scale"
            ]
        }
    }
});
~~~

The dialog, its buttons and the `showPreview()` function are the same as in the example above.

**Related sample**: [Diagram Editor. Export. PDF preview before download](https://snippet.dhtmlx.com/hzc74oaw?mode=wide)

## Exporting styles

By default, all CSS styles included on the Diagram page are sent to the export service. As a result, the request size increases, which can cause it to fail.

The library allows you:

- to prevent all styles from being sent to the export service by setting
the [`exportStyles`](api/diagram/exportstyles_property.md) configuration property of the Diagram object to *false*:

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    exportStyles: false
});
~~~

- to define a set of styles that you want to be exported by setting absolute paths to the desired styles in the [`exportStyles`](api/diagram/exportstyles_property.md) array:

<iframe src="https://snippet.dhtmlx.com/jm8if6nh?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>

:::note
You must use only absolute paths, not relative ones.
:::
