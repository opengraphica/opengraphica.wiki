[Three.js](https://threejs.org/) is used as the primary renderer due to its flexibility and performance. There is a backup canvas 2D renderer which is used in scenarios like picking layers based on their pixel colors and generating layer thumbnails, but it is not intended to be used for the general image preview due to its color rendering limitations.

## 3D Scene Projection

Three.js is set up so that the Orthographic 3D camera's X and Y projection matches with the 2D coordinate system OpenGraphica presents to the end user. E.g. -X is left, +X is right, -Y is up, +Y is down. The camera always sits at Z position +1 and projects in the negative Z direction.

The image canvas is positioned so that (0,0,0) is its top-left corner and its bottom right sits at (+X,+Y,0). The working file layers sit at Z position 0, and use the "order" property to control layer draw order. 

In this diagram,

    CW = The width of the preview canvas (browser window width)
    CH = The height of the preview canvas (browser window height)
    IW = The width of the image the user has opened
    IH = The height of the image the user has opened

The white plane represents the dimensions of image the user has opened (current image canvas dimensions).

![threejs camera diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/threejs-editor-camera-projection.png?raw=true)

## Render Buffers and Passes

Layers are rendered in the order the user has organized them in the editor. When layer textures are sent to the GPU, they are converted from perceptual sRGB color space to linear sRGB color space. At the very end of the compositing, the final image is converted back to perceptual sRGB.

The Three.js renderer is set up to draw to two texture buffers (render targets), which it switches between whenever the screen colors need to be read by a shader. Layers with "normal" blending mode are composited on top of each other in a single draw pass, however, whenever a different blending mode is used it usually requires knowing the color values of the pixels it is drawing on top of. So in this case, the drawing buffer swaps, and the shader for layer with the custom blending mode is passed the texture from the inactive buffer. 

![render pass diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/threejs-renderer-buffers-and-passes.png?raw=true)