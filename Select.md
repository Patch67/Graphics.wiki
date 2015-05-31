#####Use Case
Once is Select mode the user can : -

* Click on individual graphics objects [pick](Select#pick) to select a single object.  Note: This will remove all previous items from the [selection list](Select#selection-list).
* Click and Drag to create a [selection box](Select#selection-box) and to select every graphics object within the box.  Note: This will remove all previous items from the [selection list](Select#selection-list).

The Shift key can be used as a modifier on the above operations
* Shift Click will [pick](Select#pick) objects to add the [selection list](Select#selection-list).
* Control Click will add them to the [selection list](Select#selection-list) or to remove them if already present.
* Shift Click Drag will add the objects within the selection box to the [selection list](Select#selection-list).
* Control Click Drag should add the objects within the selection box to the [selection list](Select#selection-list) and remove any objects already in the [selection list](Select#selection-list).

#####Pick
This will require each graphics object to have a pick method ...
graph.pick(v, d):

Where v is a vector corresponding to the mouse click and d is the allowable distance.

Note that v and d at present are screen space but when we implement pan and zoom they will both need transforming to world space.

#####Selection Box

This will require each graphics object to have a bounding box and a method to decide if that bounding box is within the selection box.


#####Selection List
This will be a list containing references to the selected graphics objects.
Any object in the selection list will be draw in a different way, i.e. dotted line or coloured line to indicate they are selected.

#####History
Select was first added in [Version 0.2](Version 0.2)
