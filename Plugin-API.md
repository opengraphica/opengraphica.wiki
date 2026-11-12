OpenGraphica has a plugin system which should allow you to add pretty much any functionality you want without needing to submit a pull request to add new features to the main OpenGraphica github repository.

## Plugin Anatomy

Plugins are JavaScript code and configuration packaged in a ZIP file. The simplest plugin could look like this:

```
plugin.zip
├── package.json
└── main.js
```

The `package.json` contains metadata about the plugin itself, such as the plugin name and the location of its main entry file. The `main.js` in this case, is the main entry file. It could be named whatever you want.

**Example package.json**:

```
{
    "name": "My Plugin",
    "description": "A description of what this plugin does.",
    "version": "1.0.0",
    "author": "Your Name",
    "license": "MIT",
    "main": "main.js"
}
```

The main entry file should export a function called `install`. OpenGraphica will call this function when the plugin is installed. Plugins are installed every time the OpenGraphica editor loads, not just the first time a user installs them in the UI.

Example main.js:

```
export async function install(pluginApi) {
    // Do stuff with the pluginApi object.
}
```

## Importing Code from OpenGraphica

It would be difficult to write a plugin without being able to read the state of the OpenGraphica editor. Generally, any TypeScript file [in the OpenGraphica source code](https://github.com/opengraphica/opengraphica/tree/master/src) may be imported into your plugin by using the `pluginApi.import()` function.

For example, if you want to read the list of layers:

```
export async function install(pluginApi) {
    const { default: workingFileStore } = await pluginApi.import('@/store/working-file');
    console.log(workingFileStore.state.layers);
}
```

## Adding a New Tool

Tools in OpenGraphica read the touch/mouse/pen input on the image canvas in order to edit the image. An icon to select a tool shows up in the menu bar on the left (by default), and tools may have their own toolbar which shows on the bottom (by default).

You generally need 4 things for a tool:
* **A controller class**, which handles the touch/mouse/pen input
* **A toolbar UI**, which can hold inputs and buttons associated with that tool
* **A overlay UI**, which can draw editor features on top of the image canvas, such as the outline of a brush
* **A store**, which holds tool data that a 3 of the above can reference

Example plugin filesystem:

```
plugin.zip
├── package.json
├── main.js
└── my-tool
    ├── controller.js
    ├── toolbar.js
    ├── overlay.js
    └── store.js
```

In your main.js file:

```
export async function install(pluginApi) {
    const [controll]
    console.log(workingFileStore.state.layers);
}
```