Your athena.ini file should reference the Tutorial_00.js file in the default_script.  This will be the entrypoint of your game, the "main".  Many projects will just have the default_script as main.js, but not in this guide:

```
boot_logo = false
dark_mode = true
default_script = "Sophia/Tutorial_00.js"

```
<br/>
Then in the js file (Tutorial_00.js) put in this code, for the "Hello World" program.

```
const font = new Font("default");

os.setInterval(() => { // Basically creates an infinite loop, similar to while true(you can use it too).
  Screen.clear(); // Clear screen for the next frame.
  font.print(0, 0, "Hello World!"); // x, y, text
  Screen.flip(); // Updates the screen.
}, 0);
```

Running the athena.elf file in your emulator should result in this:

<img width="1047" height="697" alt="image" src="https://github.com/user-attachments/assets/86f5f22f-2d5e-4b8a-ab54-c2f1860c6faf" />

<br/>
Congratulations.  You got AthenaEnv working.
