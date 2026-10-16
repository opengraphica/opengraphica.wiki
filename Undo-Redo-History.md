Every action that the user can take should create an entry in the editor's history so the user can undo the action. This document details how this is done in OpenGraphica.

## Working File

When an image is loaded into the editor, its layers and metadata is stored in memory in the [Working File Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/working-file.ts). The **Working File Store** stores the structure of the document that the user is working on, including the image dimensions, layer list, transforms for each layer, etc. The only thing it doesn't store is the actual image pixel data.

The **Working File Store** represents the **current state** of the image that the user is working on.

Depending on the layer type, image binaries are stored in one of these stores:  
[Image Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/image.ts) - Stores pixel data for raster layers.  
[SVG Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/svg.ts) - Stores XML SVG documents for vector layers.  
[Video Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/video.ts) - Stores video files for video layers.  

These additional data stores contain both the **current state** and **history state** of images that the user has worked on.

## Actions

Each step in the editor history is an "action". Actions are Typescript classes that have a unique ID, a display name, and contain the code to both "do" and "undo" changes to the [Working File Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/working-file.ts), [Image Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/image.ts), [SVG Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/svg.ts), and [Video Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/video.ts).

When the user sees the list of history steps, each step is an action.

<img width="300" height="337" alt="image" src="https://github.com/user-attachments/assets/7afb5ab6-05cf-4fed-90b4-62f56faf9b74" />

**See the current list of actions:**  
https://github.com/opengraphica/opengraphica/tree/master/src/actions

Actions store the actual history data inside of them. But only the specific pieces of each store that they touch. Actions don't store a "snapshot" of the entire working file.

## History Store

Actions are created wherever they are needed throughout the codebase. In order to actually make them show up in the editor history, actions must be added to the [History Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/history.ts).

Here is a simple example to update the display name of the first layer in the working file:

```ts
import historyStore from '@/store/history';
import workingFileStore from '@/store/working-file';
import { UpdateLayerAction } from '@/actions/update-layer';

async function renameFirstLayer() {

    const firstLayer = workingFileStore.state.layers[0];

    await historyStore.dispatch('runAction', {
        action: new UpdateLayerAction({
            id: firstLayer.id,
            name: 'New Layer Name!',
        }),
    });

}
```

This change should show up in the layers dock:

<img width="300" height="230" alt="image" src="https://github.com/user-attachments/assets/15c35afa-dcd7-4a5b-9ae0-1f4a8c3a2de8" />

And the "UpdateLayerAction" will show in the history:

<img width="300" height="257" alt="image" src="https://github.com/user-attachments/assets/d754c741-48a9-4b91-9df9-cfef3676e246" />

### History Reserve Tokens

Some actions make take a long time to run, or have asynchronous setup code. We need to ensure actions happen in order one at a time, so in order to prevent actions from executing out of order, or capturing state too soon before the previous action is completed, the **History Store** has a reserve queue pattern for this scenario.

```ts
import historyStore, { createHistoryReserveToken, historyReserveQueueFree } from '@/store/history';
import { createStoredImage } from '@/store/image';
import { UpdateLayerAction } from '@/actions/update-layer';

async function safeHistoryReserve() {
   
    // Wait for all other long-running actions to finish.
    await historyReserveQueueFree();

    // Reserve a spot in the history queue.
    const updateLayerReserveToken = createHistoryReserveToken();
    await historyStore.dispatch('reserve', { token: updateLayerReserveToken });

    try {
        // If the image doesn't load, it could reject the promise and throw an error.
        const image = new Image();
        await new Promise((resolve, reject) => {
            image.onload = resolve;
            image.onerror = reject;
            image.src = 'https://example.com/image.png';
        });
        
        // Run the action after the image successfully loads.
        await historyStore.dispatch('runAction', {
            action: new UpdateLayerAction({
                id: 0, // Replace with actual layer ID
                data: {
                    sourceUuid: await createStoredImage(image),
                },
            }),
            reserveToken: updateLayerReserveToken,
        });
    } catch (error) {
        // We caught an error, so unreserve our spot in the history queue.
        await historyStore.dispatch('unreserve', { token: updateLayerReserveToken });
    }

}
```

This pattern protects any other actions from running between the `historyStore.dispatch('reserve')` call and the `historyStore.dispatch('runAction')` call.

**DANGER**: If the reserve token is never released to the **History Store**, the editor will be in a forever locked state where no further actions can run. You must be extremely careful to ensure no errors can be thrown in the code between reserving a spot in the history and releasing the reserved spot.

After `historyStore.dispatch('reserve')` is called, it MUST be followed up with `await historyStore.dispatch('runAction', { reserveToken: ... })` or `historyStore.dispatch('unreserve', { token: ... })`, no matter what!

## Merging Actions Together into One Action

A common pattern is to use the [Bundle Action](https://github.com/opengraphica/opengraphica/blob/master/src/actions/bundle.ts) to run multiple actions together as if they were a single action, or to give an action a custom display name in the history.

For example:

```ts
import historyStore from '@/store/history';
import { BundleAction } from '@/actions/bundle;
import { ClearSelectionAction } from '@/actions/clear-selection;
import { UpdateFileAction } from '@/actions/update-file;

async function doSomething() {

    await historyStore.dispatch('runAction', {
        action: new BundleAction(
            'myCustomActionId',
            'actions.myCustomActionId', // Action display name: vue-i18n ID in src/i18n/en.json
            [
                new ClearSelectionAction(),
                new UpdateFileAction({
                    colorSpace: 'sRGB',
                }),
            ],
        ),
    });

}
```

New actions can also merge with the previous action retroactively, by using the `mergeWithHistory` property to specify the IDs of actions it will merge with. This is useful when you don't immediately know if you'll want to bundle additional actions into one history step or not.

```ts
import historyStore from '@/store/history';
import { InsertLayerAction } from '@/actions/insert-layer;
import { UpdateLayerAction } from '@/actions/update-layer;

async function mergeActions() {

    await historyStore.dispatch('runAction', {
        action: new InsertLayerAction({
            type: 'empty',
            name: 'Empty Layer',
        }),
    });

    await historyStore.dispatch('runAction', {
        action: new UpdateLayerAction({
            type: 'raster',
            name: 'Raster Layer',
        }),
        mergeWithHistory: ['insertLayer'], // List of action IDs
    });

}
```

In this example above, the **UpdateLayerAction** will only merge with the previous action if it is the **InsertLayerAction** specifically. It won't merge with other action types. The user will only see the **InsertLayerAction** in the history. If they undo, both actions are undone.