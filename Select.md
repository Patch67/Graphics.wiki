#####Use Case
Once is Select mode the user can : -

* Click on individual graphics objects [pick](Select#pick) to select a single object.  Note: This will remove all previous items from the selection list.
* Click and Drag to create a [selection box](Select#selection-box) and to select every graphics object within the box.  Note: This will remove all previous items from the selection list.

The Shift key can be used as a modifier on the above operations
* Shift Click will add objects to the selection list.
* Control Click on individual graphics objects to add them to the selection list or to remove them if already present.

#####Pick
This will require each graphics object to have a pick method ...
graph.pick(v, d):

Where v is a vector corresponding to the mouse click and d is the allowable distance.

Note that v and d at present are screen space but when we implement pan and zoom they will both need transforming to world space.

#####Selection Box

This will require each graphics object to have a bounding box and a method to decide if that bounding box is within the selection box.

#####History
Select was first added in [Version 0.2](Version 0.2)
