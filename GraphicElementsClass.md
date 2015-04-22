### Graphic Elements Class

###Abstract Base Class
Graphic

###Concreate Classes
Line(Graphic)
Circle(Graphic)
Rectangle(Graphic)
Arc(Graphic)
Group(Graphic)
Instance(Graphic)

##Decorators (Wrappers)
###Gcode, DXF, SVG, Text, PDF, etc.
Each decorator wraps a Concrete class and provides a output (show) method.

##Application Objects
###Model, Selection and Clipboard
model = GraphicGroup()

selection = GraphicGroup()

clipboard = graphicGroup()
