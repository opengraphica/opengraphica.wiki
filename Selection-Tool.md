The selection tool allows the user to specify which areas of the canvas should be modified by the operations of other tools. It also allows cutting out specific parts of an image and pasting to new layers. Each tool needs to be coded to apply the selection mask to their editing process, it is not automatic.

When a selection is made by the user dragging their mouse in the tool, a bitmap image the size of the working document is created called the "selection mask", where the black pixels are selected and transparent pixels are not. There are three selection mask images:
1. Applied mask (appliedSelectionMask) - The selection that has already been applied by the user. It does not include the path the user is currently working on selecting. It is tracked in the edit history.
2. Active mask (activeSelectionMask) - A preview of what appliedSelectionMask will look like when the selection shape is applied. It is not tracked in history.
3. Selected layers mask preview (selectedLayersSelectionMaskPreview) - A preview of the selection mask including all the currently selected layers when the user enters the selection tool, for clarity. It is not tracked in history.

## Selection Flow

1. When the user activates the selection tool, the controller generates the selectedLayersSelectionMaskPreview image. This is also regenerated if the selected layers in the layers list changes.
2. The user clicks and holds down their mouse to start a selection, at this point the previously "active" mask is converted to an "applied" mask, if it exists.
3. The user drags their mouse and releases, completing the selection. The "active" mask is updated with this new data.
4. The user can click the "Apply" button to convert the "active" mask to an "applied" mask, or the "Clear" button to discard both the "active" and "applied" masks (defaults back to displaying selectedLayersSelectionMaskPreview).
5. When selecting another tool, both the "active" and "applied" selection masks are kept. If the user performs an operation in another tool, it is expected that tool should apply the "active" selection mask if it exists before completing the operation.
 
## Rendering

Whichever selection mask is available, in order of "active", "applied", "selected layers preview", is drawn on a separate canvas from the main working file display canvas, that is rendered in front of it, at the screen's resolution. Whenever the viewport display refreshes (panning, zooming, rotating, etc) the selection mask canvas is redrawn.