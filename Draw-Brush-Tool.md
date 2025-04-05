We've been through several iterations on how to get an actual well-performing raster drawing brush running in the web browser. This documents the implementation details.

## Rendering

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