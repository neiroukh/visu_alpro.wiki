**Note**: When referring to `nodes` i mean _Godot_ nodes, not the vertices of the graph!

The program is made entirely in Godot 4.2 using GDScript. This allows me to create a stable yet complex multi-platform graphical experience fast and *somewhat* easily. I chose Godot because its open-source and light weight. Basic knowledge of Godot is required to follow this page.

The basic architecture of the program is shown in this sketchy UML diagram:

![Basic architecture](https://raw.githubusercontent.com/cppcake/graphendemonstrator/main/docs/basic_architecture.png)

The UMl does not show most of the member variables / methods on purpose, as these are not necessary for understanding the architecture.

To explain the architecture lets go through every component:
- **vertex and edge**: These are simple nodes used to draw vertices/edges and store some information like the vertex id or if a vertex has been visited. They offer an API to change their visuals. Vertices can change their sprite and their labels data and edges can be colored. If necessary, these API's can be expanded in the future.

- **global stuff**:
  * **Groups**: In Godot [Groups](https://docs.godotengine.org/en/stable/tutorials/scripting/groups.html) are globally accessible by design. The vertices and edges are stored using Godot Groups and thus are globally accessible by every node in Godot. This makes access easy and it also allows to call a method on / send a notification to all of them. To easily turn off/on certain Buttons when needed, the buttons are also stored in Groups.
  * **constants.gd**: A script that does nothing else but store constant values statically, like the uni-bonn colors or the UI margins.
  * **misc.gd**: A script that contains useful methods that other scripts may use, like converting an array into a string.
  * **local/*.cvs**: These csv files contain the tables needed for localization. [Here](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html#doc-importing-translations) is a quick guide to localization using csv files in Godot. Every piece of text that needs localization must be in one of these tables including all translations.

- **graph_manager**: The graph_manager provides an interface to add and remove vertices and edges, to select vertices and to move vertices. By itself the graph manager does nothing, as it does not receive any signals and does not own a process loop. 

THIS PART MIGHT DRASTICALLY CHANGED, AS I WANT TO GENERALIZE IT
- **algorithms**: This is the parent node of every algorithm and is there just as an abstraction. An algorithm should divide its execution into meaningful steps, calculate and store these steps, and finally visualize the steps on command. To visualize a step the algorithm may manipulate the appearance of the graph (for example by changing the sprite or the labels of a vertex) and/or use its own GUI elements as long as these do not interfere with the upper_gui. To empower the controller to command the current algorithm to do stuff, every algorithm must implement these three methods:
    * `init() -> int`: Calculate the meaningful steps mentioned above and return the amount of steps calculated. The return value is important for the controller to display the current progress.
    * `stop()`: Stop the algorithm and do a clean-up (for example by deactivating own GUI)
    * `visualize_step(step: int)`: Visualize the state of the algorithm at the step `step`

  Just like the graph manager, an algorithm does nothing by itself.

- **upper_gui**: The upper_gui contains every button that the user can interact with. When a button is pressed, a signal is sent to the controller, activating a method connected with that signal.

- **controller**: The controller implements a flowchart that changes the state of the demonstrator based on the current mode and the user input. This flowchart runs inside a process loop. Based on the mode and user input the controller might use the graph manager to manipulate the graph in various ways and start an algorithm. The current mode, current local and the progress of the current algorithm (if its running) are changed on receiving certain signals from the upper_gui. For example on pressing the `stop button`, the `stop_algorithm` method of the controller is called, which commands the current algorithm to stop (using its `stop` method, which every algorithm must implement) and resets the graphendemonstrator back to the vertices mode. The controller also has its own GUI, which it can use to display information to the user.

To sum it up the architecture is based on a controller. No node/script, expect for the upper_gui, know about the controller. But the controller has full control of all of them. Based on the current user input (eg. mouse button pressed), the current mode and the signals received by the upper_gui upon pressing a button, the controller uses its "minions" to change the state of the graphendemonstrator in a reasonable way. This architecture proved sufficient to me, because it enabled me to divide the programs logic into different incoherent parts, simplifying the program and allowing me to easily add new algorithms in the process. However i have noticed that its becoming increasingly difficult to keep the controller small and manageable,  as it needs to be able to react to every button pressed.



