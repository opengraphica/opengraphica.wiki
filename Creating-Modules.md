Modules are functions or small UI dialogs that are meant to execute once then disappear. An example of this would be the file open dialog or file export dialogs.

This documentation covers modifying the OpenGraphica source code. If you wish to create a plugin that adds a module to OpenGraphica, also see [Plugin API](Plugin-API).

## Configuration

The list of all modules is configured in [src/config/module-groups.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/module-groups.json). Every module must be categorized into a group. Groups cannot be nested.

Example `module-groups.json`:

```
{
    "exampleGroup": {
        "name": "Example Group",
        "description": "This description displays when the user searches for the module.",
        "modules": {
            "exampleFunctionModule": {
                "name": "Example Function Call",
                "description": "This description displays when the user searches for the module.",
                "action": {
                    "type": "function",
                    "target": "example-group/example-function-module.doExampleWork"
                }
            },
            "exampleUiModule": {
                "name": "Example UI Modal Dialog",
                "description": "This description displays when the user searches for the module.",
                "action": {
                    "type": "ui",
                    "target": "example"
                }
            }
        }
    }
}
```

This example shows a single module group with 2 modules inside. "exampleGroup", "exampleFunctionModule", and "exampleUiModule" are all programmatic identifiers that are used in other code to run the modules.

**Function Module**

In "exampleFunctionModule", the "target" is a combination of filesystem path to a typescript module, and a function name to call in that module. Modules are stored inside [src/modules](https://github.com/opengraphica/opengraphica/tree/master/src/modules). In this case, "example-group" is a folder name, "example-function-module" is a file name (without the .ts extension added), and "doExampleWork" is the name of a function inside of the example-function-module.ts file to call.

**UI Module**

In "exampleUiModule", the "target" is the name of a Vue component inside of the [src/ui/module](https://github.com/opengraphica/opengraphica/tree/master/src/ui/module) folder, except "module-" is automatically prepended to this name and the ".vue" extension is excluded in the configuration. Thus, when "example" is specified as the target, it looks for a file called "module-example.vue". When this module runs, that Vue component will be opened inside of a modal dialog.

## Running Modules

Any module defined in `module-groups.json` can be run by calling the `runModule` function exported from [src/modules/index.ts](https://github.com/opengraphica/opengraphica/blob/master/src/modules/index.ts).

Example Typescript:

```
import { runModule } from '@/modules';

// Run our function module defined above
runModule('exampleGroup', 'exampleFunctionModule');

// Run our UI module defined above
runModule('exampleGroup', 'exampleUiModule');
```

You should use this command instead of importing the module directly because it splits the Webpack build and imports the module at runtime. This drastically speeds up how fast the OpenGraphica initially loads.

## Creating Function Modules

Inside of the [src/modules](https://github.com/opengraphica/opengraphica/tree/master/src/modules) folder, create a folder (or reuse an existing folder) for your module group. In our `module-groups.json` example above, we would name this folder `example-group`.

Inside of that `example-group` folder, create a Typescript file called `example-function-module.ts`. That typescript file would export a function with the name that was specified, `doExampleWork`.

Example `example-function-module.ts` file:

```
export async function doExampleWork(): Promise<void> {
    // Do some work here!
}
```

## Creating UI Modules

Inside of the [src/ui/module](https://github.com/opengraphica/opengraphica/tree/master/src/ui/module) folder, create a file called `module-[NAME-OF-TARGET].vue`. In our `module-groups.json` example above, this file name would be `module-example.vue`.

Example `module-example.vue` file:

```
<template>
    <el-form action="javascript:void(0)" @submit="onSubmit">
        <p>Hello World!</p>
        <el-button native-type="submit">Done</el-button>
    </el-form>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import ElButton from 'element-plus/lib/el-button';
import ElForm from 'element-plus/lib/el-form';

export default defineComponent({
    name: 'ModuleExample',
    components: {
        ElButton,
        ElForm
    },
    emits: [
        'update:title',
        'close'
    ],
    setup(props, { emit }) {
        // Set the modal title
        emit('update:title', 'Example Module Title');

        function onSubmit() {
            emit('close'); // Closes the modal when the form is submitted.
        }

        return { onSubmit };
    }
});
</script>
```

This is a Vue 3 component that uses the Composition API. [See the Vue 3 documentation on how to write Vue components](https://v3.vuejs.org/guide/composition-api-introduction.html).

The UI module example above is fairly barebones. It will open inside of a modal dialog, when the component is created it first updates the title of the modal by emitting the 'update:title' event. When the "Done" button in the template is pressed, it emits the 'close' event which tells the modal to close.

**There's one more step.**

After you create the UI, it needs to be imported by [src/ui/module/module.vue](https://github.com/opengraphica/opengraphica/blob/master/src/ui/module/module.vue) in order for the application to recognize it in the build.

In the components section of [src/ui/module/module.vue](https://github.com/opengraphica/opengraphica/blob/master/src/ui/module/module.vue), add the import for `module-example.vue`. It will look something like this:

```
    // ...

    components: {
        // ... other components will be listed here ...
        
        'example': defineAsyncComponent(() => import(/* webpackChunkName: 'module-ui-example' */ `@/ui/module/module-example.vue`))
    }

    // ...
```