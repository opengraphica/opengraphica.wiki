The erase brush is basically almost exactly the same implementation as the [Draw Brush](Draw-Brush-Tool), except it subtracts from the target layer's alpha channel. Read up on the [Draw Brush](Draw-Brush-Tool) for most of the details.

The main differences are:
- Color, Color Blending Strength, Color Blending Persistence, Concentration, Blending Mode properties are not supported.
- The user defines an "opacity" value instead of picking from a color palette.