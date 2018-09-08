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
Since version [0.12.0-dev.3](https://github.com/Quozul/Pirikium/commit/ef289968e7fcfe755ff72feda5352c75bcb3d42f), Pirikium include an in-game console which can be openned with the **F1** key, in [0.12.0-dev.4](https://github.com/Quozul/Pirikium/commit/72a38b8b2997392a048405222a3d62de612c2367), the console allow commands, here are a list of them and a small description:

### lua
* **Description:** Runs a lua script
* **Usage:** lua [lua script]

### print
* **Description:** Prints a value in the console
* **Usage:** print [value]

### repeat
* **Description:** Repeats a lua script every [time] seconds
* **Usage:** repeat [time] [name] [lua script]

### stop_repeat
* **Description:** Stops a repeated command
* **Usage:** stop_repeat [name]

### list_repeat
* **Description:** Lists all repeated command's names
* **Usage:** list_repeat