The main rendering backend of OpenGraphica is a WebGL2 canvas renderer using the [three.js](https://threejs.org/) library.

Source Code:  
https://github.com/opengraphica/opengraphica/tree/master/src/renderers/webgl2

## Frontend

The renderer frontend is a class that all of the main thread UI code has access to. It has the following jobs:
* Exposes public functions which allow the application to ask the renderer to render things
* Listens to [app emitter](https://github.com/opengraphica/opengraphica/blob/master/src/lib/emitter.ts) events and uses them to update renderer state
* Uses Vue watchers to listen to the state of various stores, such as the [Working File Store](https://github.com/opengraphica/opengraphica/blob/master/src/store/working-file.ts), to update renderer state

Source Code:  
https://github.com/opengraphica/opengraphica/blob/master/src/renderers/webgl2/frontend/renderer.ts

## Backend

The renderer backend is designed to either run in the main UI thread or a web worker as needed. It runs the actual WebGL commands to update the main canvas.

Source Code:  
https://github.com/opengraphica/opengraphica/tree/master/src/renderers/webgl2/backend

### Backend Compositor

The compositor "creates" new images, such as brush strokes and bucket fills, and composites (merges) them on existing layer textures.

Source Code:  
https://github.com/opengraphica/opengraphica/tree/master/src/renderers/webgl2/backend/compositor

### Backend Message Bus

The renderer backend talks to the frontend through a [message bus](https://github.com/opengraphica/opengraphica/blob/master/src/renderers/webgl2/backend/message-bus.ts). This is to allow it to run in a web worker. Do not add anything to the backend that calls frontend code directly.

## Layer Controllers

Each layer type (gradient, group, raster, rasterSequence, text, vector, video) has its own controller class which creates the necessary assets for the renderer to draw it, such as meshes, textures, and shaders.

Each layer controller has these Typescript classes:  
* **watcher.ts** - Runs in the main UI thread and uses Vue watchers to react to changes to each layer of its type, and notifies the backend.
* **mesh-controller.ts** - Runs in the backend, creates meshes, textures, and shaders and adds them to the three.js scene for drawing the layer.

Source Code:  
https://github.com/opengraphica/opengraphica/tree/master/src/renderers/webgl2/layers