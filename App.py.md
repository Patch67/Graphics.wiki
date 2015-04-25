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

