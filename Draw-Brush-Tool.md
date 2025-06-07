We've been through several iterations on how to get an actual well-performing raster drawing brush running in the web browser. This documents the implementation details.

## Brush Properties

The brush stroke has a **shape**, which is in image (such as a circle or a square) that is drawn multiple times along a path to create a brush stroke. The shape is drawn in "stamps", one at a time, along the path.

### Spacing

The **spacing** determines how often a "stamp" of the brush **shape** is drawn along the path. It is defined as a ratio based on the brush's width. For example, a value of `1` generates a line where the brush shape is drawn side-by-side.

![brush spacing 1 diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-spacing-1.png?raw=true)

A value of `0.5` draws the brush shape 2 times more often, every half-shape-width traveled down the line receives a "stamp" of the brush shape.

![brush spacing 0.5 diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-spacing-0.5.png?raw=true)

Obviously a small spacing value is desirable for most cases to create a smooth line. These higher values are used for demonstration purposes.

### Size

The **size** of each "stamp" of the brush can vary along the path, such as when using a drawing tablet with a pen that supports pressure detection. Since the **spacing** is proportional to the size, you will not see a break in the line when the size changes.

![brush size diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-size.png?raw=true)

### Color

The **color** of each "stamp" of the brush shape can vary; creating a gradient along the line. This is used in conjunction with the color blending properties to create effects like watercolor brushes.

![brush color diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-color.png?raw=true)

### Density

The **density** is the opacity of each "stamp" of the brush stroke, which can simulate thinner paint mediums that visibly build up with longer strokes. **Spacing** and **density** are visually tied together. Changing spacing will visually impact the effect of density.

A brush with low density:

![brush low density diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-density-low.png?raw=true)

A brush with high density:

![brush low density diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-density-high.png?raw=true)

### Angle

The brush shape can rotate with each "stamp" along the path, usually used when the drawing pen supports "twist" detection.

![brush angle diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/draw-brush-tool-angle.png?raw=true)

### Color Blending Strength

This is a value from 0 to 1 of proportionally how much of the color on the existing layer the user is drawing on will be blended with the current brush color. This simulates a paint brush changing color as it picks up wet paint already on the canvas.

### Color Blending Persistence

This delays how long it takes for the **color blending strength** value to take full effect. It can be thought of as how stubborn the paint medium is to resist blending.

A value of 0 (nearly) instantaneously uses the underlying image color, and a value of 1 takes a very long time to transition colors. The value range was tuned based on usefulness. Lower spacing values will impact the transition speed.

### Concentration (FUTURE WORK)

This is a value from 0 to 1 of how much the alpha of the underlying image impacts the alpha of the brush stroke. At a value of 0, the underlying canvas alpha is fully blended with the brush stroke, and a value of 1 the brush uses normal overlay transparency.

### Blending Mode (FUTURE WORK)

A brush stroke can use any of the layer blending modes when it is applied to an image (Screen, Dodge, Multiply, etc).

## Rendering Pipeline

There are many ways to generate image data in Javascript, and most of them are very slow, or create lag spikes. The general concerns are:

- Manipulating per-pixel data on the CPU is extremely slow, but generating an image on the GPU and pulling it back to the CPU also takes an unreasonably long time (half a second or more)
- The Javascript garbage collector is the single largest contributor to lag spikes, which greatly impacts drawing. So object creation should be as limited as possible, and references held or reused as much as possible.

The overall strategy for rendering the draw brush is to make modifications to the layer's texture fully in the GPU, bouncing between render targets. These texture updates are transferred from the GPU to CPU for the undo history at the end of a brush stroke. This process still has some main thread jank especially at higher resolutions, and needs more work.

On the GPU, a brush stroke is composited into tiles, so we don't have to waste time updating the whole layer image every frame. The process of compositing a single tile is as follows:

1. If a tile has not been rendered yet in the current brush stroke, save the current texture at that tile to a render target (destinationTextureRenderTarget).
2. Read the average color in an arc in the direction of the brush stroke, and save it to a 1px by 1px render target (brushColorRenderTarget1 or brushColorRenderTarget2). This is blended with the selected brush color based on brush settings, and that render target is passed as a texture to the brush stroke shader to determine brush color.
3. Draw the current brush stamp to one or more tiled render targets (brushBlendRenderTarget) then copy the output to one or more tiled render targets which store the entire brush stroke on a transparent background (brushRenderTarget). This step is necessary to have global alpha compositing for the entire stroke.
4. Right before drawing an image to the screen, take each brushRenderTarget tile and composite it on top of the corresponding destinationTextureRenderTarget tile, to a new render target (outputRenderTarget). Copy the texture from outputRenderTarget to the current layer's texture, for display.

This is a lot of steps, but unfortunately all are necessary to support the brush's feature set. Ultimately, we actively modify the texture we're working on while drawing the brush stroke, and store the previous texture in many tiled render targets so the CPU can copy those tile textures back to the GPU if the user wants to undo the change.