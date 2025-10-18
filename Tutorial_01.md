Now that you are running Hello World, you have proven to yourself that you have your emulator setup and can get athena running. Well done!

Now, make a new js file for our next program, and have athena.ini point to it.  I am naming it Tutorial_01.js.  Put in these contents:

```
const font = new Font("default");

Screen.display(() => {   

    font.print(0, 0, "Welcome to AthenaEnv");     
});

```

This is essentially Hello World again, but notice this time we are using Screen.display() instead of os.setInterval().  This function sets the function that will be called every screen update, and it will be what we use hereon out.