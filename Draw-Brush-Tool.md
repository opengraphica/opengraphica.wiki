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

### Color Blending Factor

This is a value from 0 to 1 of proportionally how much of the color on the existing layer the user is drawing on will be blended with the current brush color. This can be equated to the "wetness" of paint.

### Color Blending Persistence

This delays how long it takes for the **color blending factor** value to take full effect. It can be thought of as how stubborn the paint medium is to resist blending.

A value of 0 instantaneously uses the underlying image color, and higher values are distances proportional to the brush's size. For example, a persistence value of 1 for a brush with 16 pixel width will use and average of all the colors on the underlying image encountered within 16 pixels for the blending factor.

### Alpha Blending Factor

This is a value from 0 to 1 of how much the alpha of the underlying image impacts the alpha of the brush stroke. A value of 0 is no effect, and a value of 1 is full effect. 

### Blending Mode

A brush stroke can use any of the layer blending modes when it is applied to an image (Screen, Dodge, Multiply, etc).

## Rendering Pipeline

There are many ways to generate image data in Javascript, and most of them are very slow, or create lag spikes. The general concerns are:

- Manipulating per-pixel data on the CPU is extremely slow, but generating an image on the GPU and pulling it back to the CPU also takes an unreasonably long time (half a second or more)
- The Javascript garbage collector is the single largest contributor to lag spikes, which greatly impacts drawing. So object creation should be as limited as possible, and references held or reused as much as possible.

The overall strategy for rendering the draw brush is to make use of [geometry instancing](https://threejs.org/docs/#api/en/objects/InstancedMesh) in order to render the brush shapes while the user is drawing. And, delay applying changes to the image data of a layer until absolutely necessary. Examples of situations that would require converting the instanced geometry to raster image data include:

- History Undo/Redo
- Swapping tools
- Copying the layer
- Changing certain tool settings, like blending mode

Since the user can draw lines in quick succession, and each line creates a history event, we can't pause to pull image data from the GPU to the CPU at the end of each history event (it's slow!). We must manage the GPU geometry instancing as part of the history state.

### Rendering Lifecycle

**1. The draw brush tool is selected**

Generate buffers necessary to pass geometry data to the GPU. Create reasonably large and many buffers so it is unlikely that more buffers will need to be created while drawing.

**2. User places pen on canvas**

Create a placeholder history action.

Prepare draft objects on the currently selected layers that are ready to receive GPU buffer data.

Choose from a list of unused, pre-existing buffers, and fill the buffers with data for the 1st shape in the line & pass to the GPU.

**3. User moves pen on canvas**

Continue to fill buffers with shape data & pass to the GPU.

Sample the image data along the drawing path at regular intervals to generate information for the color blending factor.

If we run out of buffers, create more.

**4. User lifts pen off the canvas**

Finalize the history action and commit it to the history.

**5. Identify when the user isn't drawing**

When we can reasonably assume that the user isn't drawing or isn't about to start drawing (such as the user clicks a button on the toolbar), replenish list of buffers.

**6. Generate image data as required**

Before an action occurs that requires operating on the combined image pixel data, run an action that converts the draft buffers with geometry data to pixel image data.