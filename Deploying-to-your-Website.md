If you want to host your own instance of OpenGraphica, it is fairly easy. This project is set up as your typical Webpack 5 / Vue 3 application.

## Building OpenGraphica

Prerequesites:
- Download the [latest LTS version of Node.js](https://nodejs.org/en/download) for your operating system and install it, if you do not already have Node.js installed.
- Download the [latest version of GIT](https://git-scm.com/downloads) for your operating system and install it, if you do not already have it installed.

Build steps:

Open a terminal / command prompt and use GIT to clone this repository to whichever folder you want to work inside of.

```
git clone git@github.com:opengraphica/opengraphica.git
cd opengraphica
```

Now, inside the "opengraphica" folder that you cloned, you can run these following commands to update the node dependencies and build the application:

```
npm install
npm run build:website
```

If these commands are successful you will see a "www" folder generated inside of the "opengraphica" folder. You can copy the contents of this folder to any web server which hosts static web content (.html, .css, .js files) and OpenGraphica will run normally.

Some features of OpenGraphica require a [secure web context](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts) in order to work, which basically means your website needs to be running over https.

## Customizing Your Build

There is a "index.ejs" file inside of the "opengraphica" folder which looks something like this:

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <link rel="icon" href="/favicon.ico" />
        <meta name="viewport" content="width=device-width, user-scalable=no, initial-scale=1, maximum-scale=1" />
        <title><%= htmlWebpackPlugin.options.title %></title>
        <meta name="description" content="OpenGraphica is a free and open source image editor that runs inside your web browser!">
        <meta http-equiv="cache-control" content="max-age=0" />
        <meta http-equiv="cache-control" content="no-cache" />
        <meta http-equiv="expires" content="0" />
        <meta http-equiv="expires" content="Tue, 01 Jan 1980 1:00:00 GMT" />
        <meta http-equiv="pragma" content="no-cache" />
    </head>
    <body class="ogr-full-page">
        <noscript>This application does not work without Javascript. Please enable it to continue.</noscript>
        <div id="opengraphica">
            <style>
                .ogr-app-spinner-mask { position: absolute; z-index: 2000; background-color: rgba(255, 255, 255, 0.9); margin: 0; top: 0; right: 0; bottom: 0; left: 0; }
                .ogr-app-spinner { top: 50%; margin-top: -1.3125rem; width: 100%; text-align: center; position: absolute; }
                .ogr-app-spinner svg { height: 2.625rem; width: 2.625rem; animation: ogr-app-spinner 2s linear infinite; }
                .ogr-app-spinner svg circle { animation: ogr-app-spinner-dash 1.5s ease-in-out infinite; stroke-dasharray: 90, 150; stroke-dashoffset: 0; stroke-width: 2; stroke: #409EFF; stroke-linecap: round; }
                @keyframes ogr-app-spinner { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
                @keyframes ogr-app-spinner-dash { 0% { stroke-dasharray: 1, 200; stroke-dashoffset: 0; } 50% { stroke-dasharray: 90, 150; stroke-dashoffset: -2.5rem; } 100% { stroke-dasharray: 90, 150; stroke-dashoffset: -7.5rem; } }
            </style>
            <div class="ogr-app-spinner-mask"><div class="ogr-app-spinner"><svg viewBox="25 25 50 50"><circle class="path" cx="50" cy="50" r="20" fill="none"></circle></svg></svg></div></div>
        </div>
        <script>
            OpenGraphica.theme({
                light: './css/main-light.css',
                dark: './css/main-dark.css'
            }).then(() => {
                OpenGraphica.mount('#opengraphica');
            });
        </script>
    </body>
</html>
```

This is the template for the index.html file that is generated inside of the "www" build folder, which you can modify as needed. For example, you can probably already see here that the CSS themes that control how the application looks are declared here, and you can swap them out for your own.

## OpenGraphica API

### Loading images into the editor

The best way to load images into the OpenGraphica editor is to pass File objects.

```
const imageBlob = await (await fetch('/path/to/some/image.png')).blob();

const myFiles = [
    new File([imageBlob], 'image.png', { type: 'image/png' }),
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

### Exporting images from the editor

You can programmatically retrieve an export of the image the user is working on as a Blob object.

```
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