Drawables are a pattern used to automatically offload drawing work from the main thread to an offscreen canvas, if offscreen drawing is available. 

Drawables are created by using the [src/canvas/renderers/drawable/canvas.ts](https://github.com/opengraphica/opengraphica/blob/master/src/canvas/renderers/drawable/canvas.ts) class. This class will automatically initialize the [drawable-canvas worker](https://github.com/opengraphica/opengraphica/blob/master/src/workers/drawable-canvas.interface.ts) as needed. And each drawing operation is contained as a separate file in the [src/canvas/drawables](https://github.com/opengraphica/opengraphica/tree/master/src/canvas/drawables) folder, which can be called either from the main thread of within a web worker.

## Asynchronous DrawableCanvas Usage

[DrawableCanvas](https://github.com/opengraphica/opengraphica/blob/master/src/canvas/renderers/drawable/canvas.ts) has APIs designed with asynchronous operation in mind, since it must interact with a separate thread. Typical usage looks like:

```js
import DrawableCanvas from '@/canvas/renderers/drawable/canvas';
import type { BrushStrokeData } from '@/canvas/drawables/brush-stroke';

// Create the canvas
const drawableCanvas = new DrawableCanvas({ scale: 1 });

// Wait for the canvas to be initialized (mainly for creating a worker / retrieving drawables list)
await drawableCanvas.initialized();

// Register a callback to handle when the canvas is drawn to
this.drawablePreviewCanvas.onDrawn(({ canvas, sourceX, sourceY }) => {
    // `canvas` is an HTMLCanvasElement or OffscreenCanvas which contains the portion of the image that was drawn on
    // `sourceX` and `sourceY` are the x and y positions that should be the origin used to draw `canvas` relative to the document's origin
});

// Add a specific drawable to the canvas, by name, and collect its uuid for reference later.
const brushStrokeUuid = await drawableCanvas.add<BrushStrokeData>('brushStroke', { smoothing: 1 });

// Call `draw` as many times as needed to make live update the canvas 
drawableCanvas.draw({
    updates: [
        {
            uuid: brushStrokeUuid,
            data: {
                color: '#000000',
                points: [{ x: 20, y: 30, size: 5 }],
            },
        },
    ],
});

// Dispose the canvas when you are done, to free up resources (mainly for WebGL implementation)
drawableCanvas.dispose();
```

## Synchronous DrawableCanvas Usage

If synchronous operation is needed (only available on the main thread), the API differs slightly.

```js
import DrawableCanvas from '@/canvas/renderers/drawable/canvas';
import BrushStrokeDrawable, { type BrushStrokeData } from '@/canvas/drawables/brush-stroke';

// Create the canvas
const drawableCanvas = new DrawableCanvas({
    scale: 1,
    forceDrawOnMainThread: true,
    sync: true,
});

// You need to manually import and register the classes used for drawables, since the canvas can't fetch them for you.
drawableCanvas.registerDrawableClass('brushStroke', BrushStrokeDrawable);

// Add a specific drawable to the canvas, by name, and collect its uuid for reference later.
const brushStrokeUuid = drawableCanvas.addSync<BrushStrokeData>('brushStroke', { smoothing: 1 });

// Call `draw` as many times as needed to make live update the canvas 
drawableCanvas.draw({
    updates: [
        {
            uuid: brushStrokeUuid,
            data: {
                color: '#000000',
                points: [{ x: 20, y: 30, size: 5 }],
            },
        },
    ],
});

// Retrieve the HTMLCanvasElement that was drawn to, and the positions on which to draw it.
const { canvas, offsetX, offsetY } = this.drawableCanvas.drawCompleteSync();

// Dispose the canvas when you are done, to free up resources (mainly for WebGL implementation)
drawableCanvas.dispose();
```