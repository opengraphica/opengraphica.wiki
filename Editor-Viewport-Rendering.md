[Three.js](https://threejs.org/) is used as the primary renderer due to its flexibility and performance. There is a backup canvas 2D renderer which is used in scenarios like picking layers based on their position and alpha channel and generating layer thumbnails, but it is not intended to be used for the general image preview due to its color rendering limitations.

## 3D Scene Projection

Three.js is set up so that the Orthographic 3D camera's x and y projection matches with the 2D coordinate system OpenGraphica presents to the end user. E.g. -X is left, +X is right, -Y is up, +Y is down. The camera always sits at Z position +1 and projects in the negative Z direction.

The image canvas is positioned so that (0,0,0) is its top-left corner and its bottom right sits at (+X,+Y,0). The working file layers sit at Z position 0, and use the "order" property to control layer display order. 

In this diagram,

    CW = The width of the preview canvas (browser window width)
    CH = The height of the preview canvas (browser window height)
    IW = The width of the image the user has opened
    IH = The height of the image the user has opened

The white plane represents the dimensions of image the user has opened (current image canvas dimensions).

![threejs camera diagram](https://github.com/opengraphica/opengraphica/blob/master/docs/images/threejs-editor-camera-projection.png?raw=true)