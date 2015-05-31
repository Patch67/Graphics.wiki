#####Use Case

There will be 2 ways to select objects in this release; either [pick](Select#pick) or [selection box](Select#selection box).

#####Pick
This will require each graphics object to have a pick method ...
graph.pick(v, d):

Where v is a vector corresponding to the mouse click and d is the allowable distance.

Note that v and d at present are screen space but when we implement pan and zoom they will both need transforming to world space.

#####Selection Box

This will require each graphics object to have a bounding box and a method to decide if that bounding box is within the selection box.