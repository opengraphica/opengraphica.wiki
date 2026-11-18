Tools can be used to manipulate the image canvas with positional mouse/touch/pen input.

This documentation covers modifying the OpenGraphica source code. If you wish to create a plugin that adds a tool to OpenGraphica, also see [Plugin API](../Plugin-API).

## Tool Group Configuration

All tools are organized into groups. Although, some tool groups may only have 1 tool inside them in which case that tool is automatically selected. The first step to creating a tool is deciding both the tool name and tool group name.

Modify [src/config/tool-groups.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/tool-groups.json) to add the basic definition for your tool and tool group.

Example tool-groups.json

```
{
    "exampleGroup": {
        "name": "Example Tool Group",
        "description": "This description will show when the user searches for the tool.",
        "tools": {
            "exampleTool": {
                "name": "Example Tool",
                "description": "This description will show when the user searches for the tool.",
                "controller": "example-tool"
            }
        }
    }
}
```

In this example, "exampleGroup" and "exampleTool" are programmatic identifiers for the tool group and tool respectively, that will be used to select the tool.

The "controller" property is the filename (without extension) of a typescript file in [src/tools/controllers](https://github.com/opengraphica/opengraphica/tree/master/src/tools/controllers) that handles user interaction with the image canvas when the tool is selected. In this example, since the controller is called "example-tool", it will look for the file `src/tools/controllers/example-tool.ts`.

## Tool Canvas Controller

Canvas controllers are used to manipulate the image layers based on user input. Canvas controllers are located at [src/tools/controllers](https://github.com/opengraphica/opengraphica/tree/master/src/tools/controllers). In the previous section, we referenced an example controller called `example-tool.ts`.

Example `example-tool.ts` file:

```
import BaseCanvasController from './base';

export default class ExampleToolController extends BaseCanvasController {
    constructor() {
        super();
    }

    onEnter() {
        super.onEnter();
        // Fires when switching to this tool from another tool.
    }

    onLeave {
        super.onEnter();
        // Fires when leaving this controller (a different tool was selected).
    }

    onPointerDown(e: PointerEvent): void {
        super.onPointerDown(e);
        // Fires when a mouse, touch, or pen is pressed down on the canvas.
    }

    onMultiTouchDown() {
        super.onMultiTouchDown();
        // Fires when the user taps multiple fingers at the same time.
        // The this.touches property will have a list of touches with information on their page position.
    }

    onMultiTouchUp() {
        super.onMultiTouchUp();
        // Fires when the user releases all fingers after onMultiTouchDown() was fired.
    }

    onPointerMove(e: PointerEvent): void {
        super.onPointerMove(e);
        // Fires when a mouse, touch, or pen moves across the canvas.
    }

    onPointerUp(e: PointerEvent): void {
        super.onPointerUp(e);
        // Fires when a mouse, touch, or pen is released from the canvas.
    }

    onWheel(e: WheelEvent): void {
        super.onWheel(e);
        // Fires when the mouse or touchpad wheel is scrolled on the canvas.
    }
}
```

The `BaseCanvasController` class provides a lot of functionality for tracking inputs across the canvas, all you need to do is override the callback methods and make sure to take window.devicePixelRatio into account when determining canvas position.

## Tool Canvas Overlay

If the tool needs to draw a UI on top of the canvas, this is called an overlay. One or more overlays may be specified in the configuration. Tool overlays are optional.

Example snippet of `tool-groups.json` configuration with an overlay:

```
"exampleTool": {
    "name": "Example Tool",
    "description": "This description will show when the user searches for the tool.",
    "controller": "example-tool",
    "overlays": [
        "example-tool"
    ]
}
```

With this configuration, the application looks for a Vue component with the name 'example-tool' which should be stored at `src/ui/overlay/overlay-example-tool.vue`. That Vue component is placed on top of the canvas when the tool is active. It automatically rotates and scales with the canvas viewport.

You must also modify `src/ui/overlay/overlay.vue` to add the overlay to the components list. Such as:

```
components: {
    'example-tool': defineAsyncComponent(() => import(/* webpackChunkName: 'canvas-overlay-example-tool' */ `@/ui/overlay/overlay-example-tool.vue`))
},
```

Usually overlays are drawn with DOM elements as that is more performance efficient when compared to creating a second large canvas image. In general the Vue component that displays as the overlay can do anything you want, though.

In order to communicate between the overlay and controller, it is useful to have a separate file under `src/tools/store/` that exports some shared variables as [Vue refs](https://v3.vuejs.org/api/refs-api.html). This way variable manipulation inside of the controller will automatically update the overlay UI.

## Tool Settings Toolbar

If the tool is complex enough to require additional settings to display while it is active, a toolbar may be used. Toolbars are optional.

Example snippet of `tool-groups.json` configuration with a toolbar:

```
"exampleTool": {
    "name": "Example Tool",
    "description": "This description will show when the user searches for the tool.",
    "controller": "example-tool",
    "toolbar": {
        "exclusive": false,
        "position": "bottom",
        "target": "example-tool"
    }
}
```

* **exclusive** - If this is true, only this toolbar will display while the tool is active, hiding all other UI. This is useful for tools such as Crop & Resize where it makes sense to focus only on the tool while it is active, with "Done" & "Cancel" buttons when the user is finished using the tool.
* **position** - "top" or "bottom", placement of the toolbar on screen.
* **target** - Partial name of the toolbar vue file in the `src/ui/toolbar` folder that will be used as the toolbar's UI. "toolbar-" is automatically prefixed to the file name. In this example, the file `src/ui/toolbar/toolbar-example-tool.vue` will be loaded.

**There's one more step.**

After modifying the configuration, you must take an additional step in modifying the file `src/ui/toolbar/toolbar.vue` to add the toolbar to the list of required components.

```
    // ...

    components: {
        // ... other components will be listed here ...
        
        'example-tool': defineAsyncComponent(() => import(/* webpackChunkName: 'toolbar-example-tool' */ `@/ui/toolbar/toolbar-example-tool.vue`))
    }

    // ...
```

In order to communicate between the toolbar and controller, it is useful to have a separate file under `src/tools/store/` that exports some shared variables as [Vue refs](https://v3.vuejs.org/api/refs-api.html). This way variable manipulation inside of the controller will automatically be shared with the toolbar.

## Adding a UI Shortcut to Select the Tool

So far everything that has been done has programmatically defined the tool functionality. You may want to add an icon that the user can click to select the tool. This is done in [src/config/layout-shortcut-groups.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/layout-shortcut-groups.json) and [src/config/default-dnd-layout.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/default-dnd-layout.json).

Create the definition of the button that selects the tool when clicked inside of [src/config/layout-shortcut-groups.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/layout-shortcut-groups.json).

```
{
    "exampleTool": {
        "name": "Example Tool",
        "controls": [
            {
                "type": "button",
                "icon": "bi bi-wrench",
                "label": "Example Tool",
                "action": {
                    "type": "toolGroup",
                    "target": "exampleGroup"
                }
            }
        ],
        "draggable": true
    }
}
```

This creates a button that displays the bootstrap wrench icon inside of it. When the user hovers their mouse over the button, the label "Example Tool" will display.

The "action" object defines what happens when the button is clicked. In this case, we assign it to the "exampleGroup" that we created earlier  in `src/config/tool-groups.json`. When the user clicks the icon, the first tool in that group will be selected. Other tools may be selected by right clicking on the icon or clicking it again after the group is already selected.

Finally, this shortcut group defined above needs to be added to the overall application layout in [src/config/default-dnd-layout.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/default-dnd-layout.json).

```
{
    "dndLayout": {
        "menuBar": {
            "layout": {
                "tools": [
                    "exampleTool",
                ]
            }
        }
    }
}
```

I won't cover the specifics of this file here, but add the tool to the "tools" array. "exampleTool" in this case is the name of the shortcut defined in [src/config/layout-shortcut-groups.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/layout-shortcut-groups.json).