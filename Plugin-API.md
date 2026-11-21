OpenGraphica has a plugin system which should allow you to add pretty much any functionality you want without needing to submit a pull request to add new features to the main OpenGraphica github repository.

## Plugin Anatomy

Plugins are JavaScript code and configuration packaged in a ZIP file. The simplest ZIP filesystem for a plugin could look like this:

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

The main entry file should export a function called `install`. OpenGraphica will call this function when the plugin is installed. Plugins are installed every time the OpenGraphica editor loads after initial install, not just the first time a user installs them in the UI.

Example `main.js`:

```js
export async function install(pluginApi) {
    // Do stuff with the pluginApi object.
}
```

## Importing Code from OpenGraphica

It would be difficult to write a plugin without being able to read the state of the OpenGraphica editor. Generally, any TypeScript file [in the OpenGraphica source code](https://github.com/opengraphica/opengraphica/tree/master/src) may be imported into your plugin by using the `pluginApi.import()` function.

For example, if you want to read the list of layers:

```js
export async function install(pluginApi) {
    const { default: workingFileStore } = await pluginApi.import('@/store/working-file');
    console.log(workingFileStore.state.layers);
}
```

Use the `@/` prefix the same as OpenGraphica's codebase uses it internally, to import files from the `src` folder.  
Use the `#/` prefix to import files from your plugin.

## Adding Internationalization (i18n) Text

OpenGraphica uses the [vue-i18n](https://github.com/intlify/vue-i18n) library to display text in different languages. For your plugin, you'll need to provide your own i18n files containing all the strings you display to the user.

Example plugin filesystem:

```
plugin.zip
├── package.json
├── main.js
└── i18n
    ├── en.json
    └── jp.json
```

In your `main.js` file, import your i18n/*.json files and merge them with OpenGraphica's i18n definitions.

```js
export async function install(pluginApi) {
    const [i18n, en, jp] = await Promise.all([
        pluginApi.import('@/i18n/index'),
        pluginApi.import('#/i18n/en.json'),
        pluginApi.import('#/i18n/jp.json'),
    ]);
    const { mergeMessages } = i18n;
    mergeMessages('en', en.default);
    mergeMessages('jp', jp.default);
}
```

## Adding a New Tool

Tools in OpenGraphica read the touch/mouse/pen input on the image canvas in order to edit the image. An icon to select a tool shows up in the menu bar on the left (by default), and tools may have their own toolbar which shows on the bottom (by default).

For more details, see [Creating Tools](Creating-Tools). The following section will cover how to add them from a plugin.

You generally need 4 things for a tool:
* **A controller class**, which handles the touch/mouse/pen input
* **A toolbar UI**, which can hold inputs and buttons associated with that tool
* **A overlay UI**, which can draw editor features on top of the image canvas, such as the outline of a brush
* **A store**, which holds tool data that all 3 of the above can reference

Example plugin filesystem:

```
plugin.zip
├── package.json
├── main.js
├── i18n
|   └── en.json
└── my-tool
    ├── controller.js
    ├── overlay.js
    ├── store.js
    └── toolbar.js
```

In each of your i18n language files, create some definitions for text that shows in the GUI:

```json
{
    "menuBarToolGroup": {
        "myGroup": {
            "name": "My Group",
            "tools": {
                "myTool": {
                    "title": "My Tool",
                    "description": "Short description of what it does"
                }
            }
        }
    },
    "toolbar": {
        "myTool": {
            "title": "My Tool"
        }
    }
}
```

In your `main.js` file:

```js
export async function install(pluginApi) {
    // Install my-tool
    {
        const { createStore } = await pluginApi.import('#/my-tool/store.js');
        const myToolStore = await createStore(pluginApi);

        // Create the tool so any piece of code can activate it.
        pluginApi.createTool({
            name: 'myTool',
            group: 'myGroup', // New or existing tool group
            controller: async () => {
                const { createController } = await pluginApi.import('#/my-tool/controller.js');
                return createController(pluginApi, myToolStore);
            },
            overlay: async () => {
                const { createOverlay } = await pluginApi.import('#/my-tool/overlay.js');
                return createOverlay(pluginApi, myToolStore);
            },
            toolbar: async () => {
                const { createToolbar } = await pluginApi.import('#/my-tool/toolbar.js');
                return createToolbar(pluginApi, myToolStore);
            },
        });

        // Add an icon in the left menu bar to activate the tool
        pluginApi.createMenuBarToolGroup({
            definition: {
                icon: 'bi bi-plugin', // Bootstrap icon class name
                action: {
                    type: 'toolGroup',
                    target: 'myGroup',
                },
                controls: [
                    {
                        icon: 'bi bi-plugin', // Bootstrap icon class name
                        action: {
                            type: 'tool',
                            target: 'myTool',
                        },
                    },
                ],
            },
        });
    }
}
```

The `store.js` file is, by convention, a place to store shared state between your controller and the toolbar/overlay UI components. In OpenGraphica, tool state mostly contains reactive Vue refs. But it is up to you how you want to manage your shared state.

```js
export async function createStore(pluginApi) {
    const { ref } = await pluginApi.import('vue');
    return {
        someState: ref('someValue'),
    };
}
```

The `controller.js` file should define the controller that listens to mouse/touch/pen input. See [the base controller](https://github.com/opengraphica/opengraphica/blob/master/src/tools/controllers/base.ts) for the types of input event callback functions that exist.

```js
export async function createController(pluginApi, store) {
    const { default: BaseMovementController } = await pluginApi.import('@/tools/controllers/base-movement');
    return class MyToolController extends BaseCanvasMovementController {
        onEnter() {
            super.onEnter();
            // Runs when this tool is selected.
        }
        onLeave() {
            super.onLeave();
            // Runs when exiting this tool; another tool is selected.
        }
        onPointerMove(e) {
            super.onPointerMove(e);
            console.log(this.lastCursorX, this.lastCursorY);
        }
    }
}
```

The `toolbar.js` file defines a Vue component that is mounted at the bottom of the screen when the tool is selected. It can have various UI controls for your tool.

```js
const template = `
<div class="flex container items-center justify-center mx-auto">
    <div class="og-toolbar-overlay">
        <div class="og-toolbar-tool-selector">
            <span class="bi bi-plugin my-1" aria-hidden="true"></span>
            <span class="og-toolbar-tool-selector__description">
                {{ t('toolbar.general.settings') }}
            </span>
        </div>
        <div class="flex items-center px-4">
            {{ message }}
        </div>
    </div>
</div>
`;

export async function createToolbar(pluginApi, store) {
    const { defineComponent, ref } = await pluginApi.import('vue');
    const { useI18n } = await pluginApi.import('vue-i18n');
    return defineComponent({
        template,
        setup() {
            const { t } = useI18n();
            const message = ref('Hello from toolbar!');
            return { t, message };
        },
    });
}
```

The `overlay.js` file defines a Vue component that overlays the entire image canvas, allowing you to draw UI on top of the canvas.

```js
const template = `
<div class="og-canvas-overlay is-full-canvas-area">
    <div
        class="absolute"
        :style="{
            transform: cssViewTransform,
            transformOrigin: '0 0',
            color: '#000000',
        }"
    >
        {{ message }}
    </div>
</div>
>
`;

export async function createOverlay(pluginApi, store) {
    const { defineComponent, ref } = await pluginApi.import('vue');
    return defineComponent({
        template,
        props: {
            cssViewTransform: {
                type: String,
                default: 'matrix(1, 0, 0, 1, 0, 0)',
            },
        },
        setup() {
            const message = ref('Hello from overlay!');
            return { message };
        },
    });
}
```

## Adding a New Module

Modules are functions or UI dialogs that run once and disappear. They don't rely on mouse input over the image canvas, just a small form to fill out and do pretty much anything.

For more details, see [Creating Modules](Creating-Modules). The following section will cover how to add them from a plugin.

Example plugin filesystem:

```
plugin.zip
├── package.json
├── main.js
├── i18n
|   └── en.json
└── my-module
    └── dialog.js
```

In each of your i18n language files, create some definitions for text that shows in the GUI:

```json
{
    "dock": {
        "settings": {
            "file": {
                "menu": {
                    "myModule": "Run My Module"
                }
            }
        }
    },
    "module": {
        "myModule": {
            "title": "My Module"
        }
    },
    "moduleGroup": {
        "myGroup": {
            "name": "My Group",
            "description": "Short description of what the group is for",
            "modules": {
                "myModule": {
                    "name": "My Module",
                    "description": "Short description of what it does"
                }
            }
        }
    }
}
```

In your `main.js` file:

```js
export async function install(pluginApi) {
    // Install my-module
    {
        // Create the module so any piece of code can run it.
        pluginApi.createModule({
            name: 'myModule',
            group: 'myGroup', // New or existing module group
            dialog: async () => {
                const { createDialog } = await pluginApi.import('#/my-module/dialog.js');
                return createDialog(pluginApi);
            },
        });

        // Add a menu option in the settings dock to run the module
        // Based on this confguration, i18n text is pulled from t('dock.settings.file.menu.myModule')
        pluginApi.createSettingsDockMenuItem({
            tab: 'file',
            item: {
                icon: 'bi bi-plugin',
                name: 'myModule',
            },
            action: {
                type: 'runModule',
                target: 'myGroup/myModule',
            },
        });
    }
}
```

Your `dialog.js` file is a Vue component which contains the dialog content, and does whatever you want.

```js
const template = `
<form action="#" @submit.prevent="onApply">
    <p>{{ message }}</p>
    <div class="mt-4 text-right">
        <og-button type="button" outline solid @click="onCancel">{{ t('button.cancel') }}</og-button>
        <og-button solid primary class="ml-3!">{{ t('button.apply') }}</og-button>
    </div>
</form>
`;

export async function createDialog(pluginApi) {
    const { defineComponent, ref } = await pluginApi.import('vue');
    const { useI18n } = await pluginApi.import('vue-i18n');
    const { default: OgButton } = await pluginApi.import('@/ui/element/button.vue');
    return defineComponent({
        components: { OgButton },
        template,
        emits: ['update:title', 'close'],
        setup(props, { emit }) {
            emit('update:title', 'module.myModule.title');
            const { t } = useI18n();
            const message = ref('Hello from module!');

            function onCancel() {
                emit('close');
            }

            function onApply() {
                emit('close');
            }

            return { t, message, onCancel, onApply };
        },
    });
}
```

## Adding a New Effect

Effects are [GLSL Shaders](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) that can change how a layer looks in a wide variety of ways (color adjustment, blurring, etc). https://www.shadertoy.com/ is a good resource to see the possibilities of applying a shader to an image. Effects are called "filters" internally in the codebase.

For more details, see [Creating Effects](Creating-Effects). The following section will cover how to add them from a plugin.

Example plugin filesystem:

```
plugin.zip
├── package.json
├── main.js
├── i18n
|   └── en.json
└── my-effect
    ├── my-effect.frag
    ├── my-effect.js
    └── preview.png
```

In each of your i18n language files, create some definitions for text that shows in the GUI:

```json
{
    "layerFilter": {
        "myEffect": {
            "name": "My Effect",
            "param": {
                "param1": "Param 1",
                "param2": "Param 2"
            }
        }
    },
    "layerFilterGroup": {
        "myEffectGroup": {
            "name": "My Effect Group"
        }
    }
}
```

In your `main.js` file:

```js
export async function install(pluginApi) {
    // Install my-effect
    {
        // Create the effect (filter) so any piece of code can run it.
        pluginApi.createFilter({
            name: 'myEffect',
            group: 'myEffectGroup', // New or existing effect group
            previewThumbnail: async () => {
                return await pluginApi.import('#/my-effect/preview.png');
            },
            schemaClass: async () => {
                const { createEffectSchema } = await pluginApi.import('#/my-effect/my-effect.js');
                return createEffectSchema(pluginApi);
            },
            fragmentShader: async () => {
                return await pluginApi.import('#/my-effect/my-effect.frag');
            },
        });
    }
}
```

In your `my-effect.js` file, define the parameters / inputs that the user can change to configure how the effect looks.

```js
export function createEffectSchema(pluginApi) {
    return class MyEffectCanvasFilter {
        constructor() {
            this.name = 'myEffect';
            this.params = {};
        }

        getEditConfig() {
            return {
                param1: {
                    type: 'percentageRange',
                    default: [0, 1],
                    preview: [0, 1],
                    min: 0,
                    max: 1,
                },
                param2: {
                    type: 'percentage',
                    default: 0,
                    preview: 0.5,
                    min: -1,
                    max: 1,
                }
            }
        }
    }
}
```

In your `my-effect.frag` file, define the GLSL shader for the effect. OpenGraphica relies on specific naming conventions for this shader to be applied correctly.

* The name of your shader function should be 'process' + your effect's name in PascalCase.
* The name of the shader uniforms should be 'p' + the uniform's name in PascalCase.
* The name of constants should be prefixed with your effect's name in PascalCase.
* Do not create other functions inside of the shader. This can cause errors when layering the effect multiple times.

```frag
uniform vec2 pParam1;
uniform float pParam2;

vec4 processBrightness(vec4 color, vec2 uv) {
    return vec4(1.0, color.gba);
}
```

The `preview.png` should be a thumbnail image that represents how the effect will look. Use the file at [/src/assets/images/module/layer/layer-effect-browser/thumbnail/effect-thumbnail-base.ora](https://github.com/opengraphica/opengraphica/blob/master/src/assets/images/module/layer/layer-effect-browser/thumbnail/effect-thumbnail-base.ora) as a template to generate the png.
