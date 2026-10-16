If you want to host your own instance of OpenGraphica, it is fairly easy. This project is set up as your typical Webpack 5 / Vue 3 application.

## Building OpenGraphica

Prerequesites:
- Download the [latest version of GIT](https://git-scm.com/downloads) for your operating system and install it, if you do not already have GIT installed.
- Download the [latest LTS version of Node.js](https://nodejs.org/en/download) for your operating system and install it, if you do not already have Node.js installed.
- Download the [latest version of Rust development tools](https://rust-lang.org/learn/get-started/) for your operating system and install it, if you do not already have Rust installed.

Build steps:

Open a terminal / command prompt and use GIT to clone this repository to whichever folder you want to work inside of.

```
git clone git@github.com:opengraphica/opengraphica.git
cd opengraphica
```

Now, inside the "opengraphica" folder that you cloned, you can run these following commands to update the node dependencies and build the application:

```
npm install
npm run build:wasm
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
        <div id="opengraphica"></div>
        <script>
            OpenGraphica.mount('#opengraphica');
            OpenGraphica.theme({
                light: './css/main-light.css',
                dark: './css/main-dark.css'
            });
        </script>
    </body>
</html>
```

This is the template for the index.html file that is generated inside of the "www" build folder, which you can modify as needed. For example, you can probably already see here that the CSS themes that control how the application looks are declared here, and you can swap them out for your own.

## OpenGraphica API

Please visit the [OpenGraphica API](OpenGraphica-API) page to see examples of how to programmatically load images, export images, etc. without having to modify the source code of the OpenGraphica image editor.