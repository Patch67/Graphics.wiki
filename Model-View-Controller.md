I intended this application to be MCV based and all was going well until I came across tkinter canvas.
Canvas stores it's own copy of the drawing elements in permanent not transient storage.
This breaks MVC as canvas belongs to View and therefore should have no knowledge of Model data.

Canvas supplies many routines for picking, snaping and selecting objects but I have opted to use my own pick routines within the Model Graph package as this holds the master copy ofthe data and does not rely upon canvas to do the work for it.

MVC might be better suited for web type applications where I can keep the data structure in model then simply generate a HTML, SVG structure to display the model.  Web based application have a transient View model, i.e. the page needs recreating every time the model changes.

[View](View.py)
[Model](Model.py)
[Controller](Controller.py)
