Effects are [GLSL shaders](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) that can change how a layer looks in a wide variety of ways (color adjustment, blurring, etc). [https://www.shadertoy.com/](https://www.shadertoy.com/) is a good resource to see the possibilities of applying a shader to an image. Effects are called "filters" internally in the codebase.

This documentation covers modifying the OpenGraphica source code. If you wish to create a plugin that adds an effect to OpenGraphica, also see [Plugin API](Plugin-API).

## Configuration

The list of all effects is configured in [src/config/layer-filters.json](https://github.com/opengraphica/opengraphica/blob/master/src/config/layer-filters.json). Every effect must have an associated group that it is categorized into. You should add your new effect here with a camelCase name.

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

You will need to create a typescript file inside of [src/renderers/common/filters](https://github.com/opengraphica/opengraphica/blob/master/src/renderers/common/filters) that is the name of your effect using the kebab-case naming convention. For example, if your effect is called "exampleEffect123" the file should be `src/renderers/common/filters/example-effect123.ts`. Following this naming convention exactly is important, since code is imported automatically based on the effect name.

The purpose of this file is to define the editing parameters of the effect. Here is boilerplate code for `example-effect123.ts`:

```ts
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
}
```

Inside the [src/renderers/webgl2/backend/filters](https://github.com/opengraphica/opengraphica/blob/master/src/renderers/webgl2/backend/filters) folder, create a fragment shader file with the same name, e.g. `example-effect123.frag`. This fragment shader will process the effect in realtime on the GPU.

This is a basic fragment shader that defines the parameters in the `example-effect123.ts` file above as uniforms, and uses them to modify the red, green, and blue channels of the image.

```glsl
float pParam1;
vec2 pParam2;

vec4 processExampleEffect123(vec4 color, vec2 uv) {
    return vec4(color.r * param1, color.g * param2.x, color.b * param2.y, color.a);
}
```

OpenGraphica relies on naming conventions inside the fragment shader in order to stack effects on top of each other.
* The name of your shader function should be 'process' + your effect's name in PascalCase.
* The name of the shader uniforms should be 'p' + the uniform's name in PascalCase.
* The name of constants should be prefixed with your effect's name in PascalCase.
* Do not create other functions inside of the shader. This can cause errors when layering the effect multiple times.

In addition, a special function called `sampleBackbuffer()` can sample the layer's texture at a different uv coordinate. If you use this function, then the `vec4 color` parameter will no longer contain the layer's color (for efficiency). Here is an example of sampling the original image texture upside down:

```glsl
vec4 processExampleEffect123(vec4 color, vec2 uv) {
    return sampleBackbuffer(vec2(uv.x, 1.0 - uv.y));
}
```

### Shader Params

If a config field has `constant: true`, it will be passed to the shader as a `#DEFINE` statement. If your constant param is named "param1", in the shader you can reference it as "cParam1".

Otherwise, if `constant` is omitted or false, the param will be passed as a uniform to the shader. If your param is named "param1", it will be passed as "pParam1" in the shader. You must also write the line to define the uniform in this case, like:

`uniform float pParam1;`

Specific data types are supported for the shader params. Here is an example of how all of the different param types are displayed in the effect editing dialog:

![threejs camera diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/create-effect-edit-params-dialog-example.png?raw=true)

This is the edit config which results in the dialog above:

```ts
public getEditConfig() {
    return {
        boolean: {
            type: 'boolean',
            constant: true,
            default: true,
        },
        integer: {
            type: 'integer',
            constant: true,
            default: 0,
            options: [
                { key: 'option1', value: 0 },
                { key: 'option2', value: 1 },
                { key: 'option3', value: 2 },
            ],
        },
        percentage: {
            type: 'percentage',
            default: 0,
            preview: 0.4,
            min: -1,
            max: 1,
        },
        percentageRange: {
            type: 'percentageRange',
            default: [0, 1],
            preview: [0, 1],
            min: 0,
            max: 1,
        },
        gradient: {
            type: 'gradient',
            colorSpaceFieldName: 'colorSpace',
            default: [
                {
                    offset: 0,
                    color: { is: 'color', r: 0, g: 0, b: 0, alpha: 1, style: '#000000' },                        
                },
                {
                    offset: 1,
                    color: { is: 'color', r: 1, g: 1, b: 1, alpha: 1, style: '#ffffff' },
                },
            ],
        },
        colorSpace: {
            type: 'integer',
            constant: true,
            default: 0,
            options: [
                { key: 'oklab', value: 0 },
                { key: 'srgb', value: 1 },
                { key: 'linearSrgb', value: 2 },
            ]
        },
    };
}
```

In the `en.json` file you must define the names of each param like so:

```json
{
    "layerFilter": {
        "exampleEffect123": {
            "name": "Example Effect 123",
            "param": {
                "boolean": "Boolean",
                "integer": "Integer",
                "integerOption": {
                    "option1": "Option 1",
                    "option2": "Option 2",
                    "option3": "Option 3"
                },
                "percentage": "Percentage",
                "percentageRange": "Percentage Range",
                "gradient": "Gradient",
                "colorSpace": "Color Space",
                "colorSpaceOption": {
                    "oklab": "Oklab",
                    "srgb": "Perceptual RGB",
                    "linearSrgb": "Linear RGB"
                }
            }
        }
    }
}
```

## Background Processing

You must modify [src/renderers/common/filters/filter-classes-by-name](https://github.com/opengraphica/opengraphica/blob/master/src/renderers/common/filters/filter-classes-by-name.ts) to export your `example-effect123.ts` class by its filter name so the web worker that processes the effect in the background has access to it.



