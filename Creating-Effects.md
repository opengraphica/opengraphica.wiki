Effects are [GLSL shaders](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) that can change how a layer looks in a wide variety of ways (color adjustment, blurring, etc). [https://www.shadertoy.com/](https://www.shadertoy.com/) is a good resource to see the possibilities of applying a shader to an image. Effects are called "filters" internally in the codebase.

## Configuration

The list of all modules is configured in [src/config/layer-filters.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/layer-filters.json). Every effect must have an associated group that it is categorized into. You should add your new effect here with a camelCase name.

```json
{
    "exampleEffect123": {
        "name": "layerFilter.exampleEffect123.name",
        "group": "color"
    }
}
```

The "name" refers to a key in [src/i18n/en.json](https://github.com/opengraphica/opengraphica/blob/master/src/i18n/en.json) that will be used as the display name for the effect. The group is a camelCase identifier for the effect group, which you invent here. The associated sections for modifying effect naming in en.json look like, as follows:

```json
{
    "layerFilter": {
        "exampleEffect123": {
            "name": "Example Effect 123",
            "param": {
                "param1": "Custom Param 1",
                "param2": "Custom Param 2"
            }
        }
    },
    "layerFilterGroup": {
        "color": {
            "name": "Color"
        }
    }
}
```

## Creating the GLSL Shader and Class

You will need to create a folder inside of [src/canvas/filters](https://github.com/opengraphica/opengraphica/blob/master/src/canvas/filters) that is the name of your effect using the kebab-case naming convention. For example, if your effect is called "exampleEffect123" the folder should be `src/canvas/filters/example-effect123`. Following this naming convention exactly is important, since code is imported automatically based on the effect name.

Create two files in this folder, `example-effect123.frag`:

```frag
vec4 processExampleEffect123(vec4 color) {
    return color;
}
```

And `example-effect123.ts`:

```ts
import fragmentShader from './example-effect123.frag';
import { transfer8BitImageDataToSrgb, transferSrgbTo8BitImageData } from '../color-space';

import type { CanvasFilter, CanvasFilterEditConfig } from '@/types';

interface ExampleEffect123CanvasFilterParams {
    param1?: number;
    param2?: number;
}

export default class BrightnessCanvasFilter implements CanvasFilter<ExampleEffect123CanvasFilterParams> {
    public name = 'exampleEffect123';
    public params: ExampleEffect123CanvasFilterParams = {};

    public getEditConfig() {
        return {
            param1: {
                type: 'percentage',
                default: 0,
                preview: 0.4,
                min: -1,
                max: 1
            },
            param2: {
                type: 'percentageRange',
                default: [0, 1],
                preview: [0, 1],
                min: 0,
                max: 1
            },
        } as CanvasFilterEditConfig;
    }

    public getFragmentShader() {
        return fragmentShader;
    }

    public getVertexShader() {
        return undefined;
    }

    public fragment(sourceImageData: Uint8ClampedArray, targetImageData: Uint8ClampedArray, dataPosition: number) {
        let rgba = transfer8BitImageDataToSrgb(sourceImageData, dataPosition);

        // Do stuff to rgba

        return transferSrgbTo8BitImageData(rgba, targetImageData, dataPosition);
    }
}
```

The `example-effect123.frag` file is a fragment shader which will process the effect in realtime.

The `example-effect123.ts` file exports a class that contains configuration for the parameters that show in the editing dialog (getEditConfig), retrieves the code for the fragment (getFragmentShader) or vertex (getVertexShader) shaders, and also contains a CPU implementation of the effect (fragment) for processing in a background thread.

## Background Processing

You must modify [src/canvas/filters/filter-classes-by-name](https://github.com/opengraphica/opengraphica/blob/master/src/canvas/filters/filter-classes-by-name.ts) to export your `example-effect123.ts` class by its filter name so the web worker that processes the effect in the background has access to it.



