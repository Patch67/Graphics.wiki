OK So we've specified our GUI now we need to start responding to it's commands.

So when a user selects Save from the menu what do we do?

There is a problem here.

```
controller = Controller()
gui = ...
model = Model()


controller.mainloop()
```