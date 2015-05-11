Controller has an instance of both [View](View.py) and [Model](Model.py).

Controller sets up the application within it's constructor and calls View.Run to start the GUI.

Controller then sits back and waits for the View to call it's various commands such as cmdOpen, cmdSave, etc.

Controller reacts to events by calling cmd methods.  These commands might may amend the data by calling [Model](Model.py) methods or it might interrogate the data by calling the [Model](Model.py) methods.

Controller controls what is displayed by calling routines in the [View](View.py) class.