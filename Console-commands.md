# The console
Since version [0.12.0-dev.3](https://github.com/Quozul/Pirikium/commit/ef289968e7fcfe755ff72feda5352c75bcb3d42f), Pirikium include an in-game console which can be openned with the **F1** key, in [0.12.0-dev.4](https://github.com/Quozul/Pirikium/commit/72a38b8b2997392a048405222a3d62de612c2367), the console allow commands, you can find a complete list of them below. In [0.12.0-dev.5](https://github.com/Quozul/Pirikium/commit/0e87cb59c08db4ccda60e6928b29264545ef4977), the console has been redone with a new fancy look with the ability to resize and move the console.

# Shortcuts
* **F1:** Toggles the console
* **Up/down arrows:** Navigate through the history.
* **Left/right arrows:** Move the cursor
* **Right-control:** Paste something
* **Tab:** Go through the list of commands
* **Enter:** Execute command
* **Backspace/delete:** Remove a character backward or forward
* **Mouse wheel:** Take a look at the older logs

# Commands
### lua
* **Description:** Runs a lua script
* **Usage:** lua [lua script]

### print
* **Description:** Prints a value in the console
* **Usage:** print [value]

### loop
* **Description:** Repeat a command every amount of time
* **Usage:** loop [add|rem|list] [name] [time] [lua script]

### give
* **Description:** Give the specified item to the player, only available in the game
* **Usage:** give [item name]