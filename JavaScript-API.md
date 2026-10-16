This document describes OpenGraphica's public JavaScript API, which allows many aspects of the OpenGraphica editor to be changed while it is running. When OpenGraphica loads on a web page, it creates a global `window.OpenGraphica` object which can be used to access the API.

To be clear, this API is only available when you are self-hosting OpenGraphica. You cannot load your own JavaScript on opengraphica.com.

## Modifying editor preferences

Any part of the editor which is configurable as a user preference can be changed, for example, disabling the "welcome screen" that shows when the editor starts.

```js
OpenGraphica.emit('store.setPreference', { key: 'showWelcomeScreenAtStart', value: false });
```

[Check the source code](https://github.com/opengraphica/opengraphica/blob/master/src/store/preferences.ts) to see the list of available preferences which can be modified.

You typically would want to change preferences before you call `OpenGraphica.mount()`, to ensure they take effect immediately on app load.

## Waiting for the editor's canvas to be ready for modification

Before you attempt to do anything which could change the editor's canvas (such as loading an image), you should check to make sure that it is ready for modification. This looks like:

```js
OpenGraphica.theme({
    light: './css/main-light.css',
    dark: './css/main-dark.css',
}).then(() => {
    OpenGraphica.mount('#opengraphica');
    OpenGraphica.on('app.canvas.ready', () => {
        // Put your code here!
    });
});
```

## Loading images into the editor

The best way to load images into the OpenGraphica editor is to pass File objects.

```js
const imageBlob = await (await fetch('/path/to/some/image.png')).blob();

const myFiles = [
    new File([imageBlob], 'image.png', { type: imageBlob.type }),
];

OpenGraphica.emit('app.runModule', {
    action: {
        type: 'function',
        target: 'file/open.openFromFileList',
    },
    props: {
        files: myFiles,
        dialogOptions: {
            insert: true, // Inserts as a new layer if true, completely replaces all layers if false.
        },
    },
    onSuccess: () => console.log('File successfully loaded!'),
    onError: (error) => console.log('Error loading file...', error),
});
```

This example uses the [fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) which abides by [CORS restrictions](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS). It is possible to bypass CORS for display-purposes only, by [drawing an image to a canvas](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image) then converting it to a File blob. This is not recommended, as it will restrict the OpenGraphica editor from being able to save/export an image. If you wish to bypass CORS restrictions, it would be best to write server-side code which can fetch images from other websites, then pass the images to the editor through your own domain.

**Warning**: Make sure the [MIME type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types), such "image/png", "image/jpeg", "image/svg+xml" that you pass into the file constructor matches the actual file data you are trying to load!

## Exporting images from the editor

You can programmatically retrieve an export of the image the user is working on as a Blob object.

```js
OpenGraphica.emit('app.runModule', {
    action: {
        type: 'function',
        target: 'file/export.exportAsImage',
    },
    props: {
        fileType: 'png', // Can be 'png', 'jpg', 'webp', 'gif', 'bmp', 'tiff' depending on browser support.
        toBlob: true,
    },
    onSuccess: ({ blob }) => console.log('File successfully exported!', blob),
    onError: (error) => console.log('Error exporting file...', error),
});
```

After you have the blob, it's easy enough to convert to other formats [such as a data URL](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsDataURL) depending on your use case.

## Implementing your own save function

If you want to have a "Save" button which calls one of your own APIs to upload the image to your server, for example, a user preference exists for this:

```js
OpenGraphica.emit('store.setPreference', {
    key: 'vendorCustomSaveCallback',
    value: () => alert('Hello from save button!'),
});
```

When you set this preference, the "Export" and "Save As" options are removed, and replaced with a "Save" option which calls your custom function.

![save button replacement](https://github.com/opengraphica/opengraphica/blob/master/docs/images/opengraphica-api-vendor-save-example.png?raw=true)

You can combine this with the image export API described above to extract the image from the editor.