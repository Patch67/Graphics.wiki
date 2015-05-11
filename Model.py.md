Model holds a reference to [Controller](Controller.py) so it can tell the controller when the data has changed.

Model also has a dirty property with a setter and getter which indicates if the data has changed.

Controller.title depends upon Model.dirty to tell it when the data has changed and there fore a save is required.

Model holds a single [Graph](Graph.py).Group class which is a group containing all graphics objects of all types.

Model can never talk directly to [View](View.py) model never initiates communications with [Controller](Controller.py).  It is simply told by [Controller](Controller.py)what to change something or is told to fetch some data.