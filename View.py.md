View has a reference to [Controller](Controller.py) so it can send events to it.
View contains all of the [tkinter](tkinter) code.

[tkiner](tkinter) is responsible for setting up te GUI and then starting the GUI.
Various commands and events are registered and bound.  Command buttons and menus are directly bound to [Controller](Controller.py) cmd Methods but bound events are bound to View callback methods which then call the [Controller](Controller.py) cmd methods.

View may initiate communications with [Controller](Controller.py) in response to user generated events such as menu presses, button presses, or mouse click or keyboard events.

View can never communicate with Model directly it must initiate communications with [Model](Model.py) first which may then access the [Model](Model.py).



