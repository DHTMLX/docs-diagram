---
sidebar_label: png()
title: png Method
description: You can learn about the png method in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# png()

### Description

@short: Exports a diagram to a PNG file

:::note
To avoid problems during export, all images for Diagram shapes must be set either in the base64 format or via an absolute URL.
:::

### Usage

~~~jsx
png(config?: object): Promise<Blob>;
~~~

### Returns

A promise that resolves with the exported PNG image as a [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob). The file is also saved, unless the `download` setting is `false`

### Parameters

- `config` - (optional) an object with export settings. You can specify the following settings for export to PNG:
  - `url?: string` - (optional) the url of the service that executes export and returns an exported file. This setting is optional, you should use it only if you need to specify the path to your local export service. The default value is `https://export.dhtmlx.com/diagram/png/6.2.0`
  - `name?: string` - (optional) the name of the exported file
  - `header?: string` - (optional) an HTML template for the header in the exported file
  - `footer?: string` - (optional) an HTML template for the footer in the exported file
  - `download?: boolean` - (optional) defines whether to save the exported file, `true` by default. If set to `false`, the file isn't saved, and you get it only as the Blob that the method returns

### Example

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    // config options
});
diagram.data.parse(data);

// default export
diagram.export.png()
    .then(() => console.log("success"))
    .catch(() => console.log("failure"))
    .finally(() => console.log("finished"));

// export with config settings
diagram.export.png({
    name: "result_png"
})
    .then(() => console.log("success"))
    .catch(() => console.log("failure"))
    .finally(() => console.log("finished"));

// get the PNG image without saving it
diagram.export.png({ download: false })
    .then(blob => {
        document.querySelector("img").src = URL.createObjectURL(blob);
    });
~~~

**Change log**: The `download` parameter was added in v6.2. The method returns the exported file as a Blob since v6.2

**Related article**:  [Exporting Diagram](guides/data_export.md)

**Related samples**:

- [Diagram. Export. Export diagram](https://snippet.dhtmlx.com/ybpmz0zk)
- [Diagram. Export. Bottom-left watermark](https://snippet.dhtmlx.com/d56spdsc)
- [Diagram. Export. Repeating watermark](https://snippet.dhtmlx.com/emkea55j)
