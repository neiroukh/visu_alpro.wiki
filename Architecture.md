The program is made entirely in Godot 4.2 using GDScript. This allows me to create stable yet complex multi-platform graphical programs fast and *somewhat* easily. I chose Godot because its open-source and light weight.

The basic architecture of the program is shown in this sketchy UML diagram:

![Basic architecture](https://raw.githubusercontent.com/cppcake/graphendemonstrator/main/docs/basic_architecture.png)

The UMl does not show most of the member variables / methods, as these are not necessary to understanding the architecture.

To explain the architecture in detail lets go through every component:
- graph_manager: The graph_manager provides an interface to add and remove vertices and edges, to select vertices and to move vertices. The vertices and edges are stored using [Godot Groups](https://docs.godotengine.org/en/stable/tutorials/scripting/groups.html). This makes it very easy to access them from everywhere and to call a method on / send notifications to all of them. By itself the graph manager does nothing, as it does not receive any signals and does not own a process loop. 
- algorithms: This is the parent node of every algorithm and is there just as an abstraction. An algorithm should divide its execution into meaningful steps, calculate and store these steps, and finally visualize the steps on command. To visualize a step the algorithm may manipulate the appearance of the graph (for example by changing the sprite or the meta info of a vertex) and/or use its own GUI elements as long as these do not interfere with the upper_ui. To enable the controller to command an algorithm to visualize the next/last step and to stop the algorithm with a proper clean-up, every algorithm must provide the following methods:
  * `forward()`: Visualizes the next step, if available
  * `backward()`: Visualizes the last step, if available
  * `stop()`: Clean up the algorithm (for example by deactivating its UI)

  Just like the graph manager, the algorithms do nothing themselves. The controller, together with the signals from the interactive UI, will use the methods above to navigate the algorithm based on the user's input. I will go into more detail on this on another page.


