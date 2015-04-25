tkinter turns your app into an event driven system which it governs.

Once you've chose tkinter you simply react to its commands.

tkinter's main class is Tk(), which you should consume to create your own custom application.

```
class Application(Tk):
```

Your main program the becomes simple. Instantiate the class Application and call the mainloop() method

```
#Main program
application = Application()
application.mainloop()
```

Much of the work in setting up the GUI is done in the Application.__init__ constructor.
Set up your: -
* Window
* Menus
* Toolbars
* Keyboard short cuts

Menus and Toolbars take a command=... parameter which specifies a method to be called when the command is called.
Keyboard shorts are slightly different in they bind a method to an event (say <Control-o>).  Event _callbacks_ take an extra parameter which is an event.  This means that you must have two methods for a save; one which the menu Save calls and another one which keyboard event <Control-s> calls.  The only difference is that the keybaord event handler must receive the event parameter, which it doesn't have to use, it can simply call the same routine that the menu would call.

```
def keySave(self,e):
   mnuSave()

def mnuSave(self):
   #Do save stuff here
```
It is tempting to put a load of logic in here. For example if the application doesn't have a filename (it's not yet been saved) first open the save as dialog then do the save.
This should be avoided if we are to stick to the Model View Controller principle.  In the MVC principle The GUI is part of the View and is not responsible for any program logic, all program logic should be in a Controller.




