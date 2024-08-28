**Please read the [wiki page](https://github.com/cppcake/graphendemonstrator/wiki/Architecture) about the programs architecture before proceeding any further**

Before implementing your own algorithm you should make sure that the current abilities of the graphendemonstrator will suffice. Currently it is only possible to color and label edges, resprite and label vertices and to include extra information on right side of the screen. However it is not possible to manipulate the graph dynamically. Algorithms that do so thus cannot be visualized. There is also no infrastructure to add extra data to the graph, like for example a weight or capacity function. It is also only possible to visualize deterministic algorithms. If the current abilities of the graphendemonstrator do not suffice, you will need to expand its abilities. Please open an issue about your ideas and how you wish to implement them in this case.

Assuming the graphendemonstrator is already capable of visualizing your algorithm, this is how you can your algorithm:
1. First of all: Make a new branch! The brain branch is protected and that for good reasons.
2. Node creation: Inside the main scnne create a new node as the child of the node `algorithms` and attach a script with the same name to it. The script should be located inside the scripts/algorithms folder. If you need any extra GUI elements, you can add them as a child node. Make sure they do not overlap with the upper-gui or the grey area.
3. Implement the following methods inside your script:
    * `algorithm() -> int`: Calculate the meaningful steps mentioned on [Architecture page](https://github.com/cppcake/graphendemonstrator/wiki/Architecture) and return the amount of steps calculated. The return value is important for the controller to display the current progress.
    * `stop()`: Stop the algorithm and do a clean-up (for example by deactivating its GUI)
    * `forward()`: Visualizes the next step, if available
    * `backward()`: Visualizes the last step, if available

    This is the difficult part. Check out the scripts/algorithms/bfs.gd script if you need a well documented example.

4. Expand the controller: Inside the controllers script (The script can be found inside the scripts/control/controller.gd script) add a new mode for your algorithm to the modes enum and expand the `set_mode` method and the `process` loop to integrate the new mode. This can be done easily by copy-pasting the bfs handlers. I might come up with a cleaner way to do this in the future.
5. Thats it. Now its time to test, test and test... Make sure everything works!
6. When you are happy with the results: Make a merge request! :)



