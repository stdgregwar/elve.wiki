## GUI and CLI

The main aim of Elve in terms of interactivity is to mirror action between Graphical User Interface and Command Line Interface. Meaning that anything can be done from both end equivalently. At the time of this writing, there are still some gaps and the mirror is not perfect. Further improvement of Elve could lead to a better interoperability but this is not in the priorities for the moment. One flagrant example of this is the plugin's options that are only available trough the CLI at the moment. Except for a Proof-Of-Concept GUI for the Level-Layout plugin provided.

Keep in mind that there is a **help** command that list the different available commands. **Including** the different plugins that were loaded at Elve's launch. To obtain further information about the command you can issue **help -d** or **<command_name> -h**.

## Undoing - Redoing

⚠️ There is no such thing for now in Elve so our only advice is to save frequently while manipulating graphs.

## Loading circuits

Elve provides two main way of loading circuits:
* Using dedicated json format, this stores the whole visualization state
* Using an importer plugin to load arbitrary logic data

### JSON Loader

The usage of the json loader is straight forward, either use the **File -> Open** menu or use the **read_graph <path>** command to load a graph in the Store.

### Using an importer

Once you have an [[Loader Plugin]] compiled and setted up in the _<elve_dir>/plugins/loaders/_ folder. Launching Elve will automatically load the plugin if it is valid. Then using the plugin is as simple as using the JSON Loader.

## Store

Once graph is loaded. You may see it in the store panel that is normaly at the left of the window. This is in fact one of the view to the store. You can, as always, access the store from the command line (see **store** command). Double clicking on the graph in the view will show it in the Main Viewport. Please not that depending of the size of the graph this may takes some time, and as we are writing it is known that the window could become unresponsive while showing the graph. Once the graph is pre-simulated you should see it at the right.

## Main Viewport

The graph being shown, you can now interact with it. The main viewport provides intuitive drag and drop way of moving things around and you can see information about the nodes by hovering the cursor on it.

### Viewport must-know keys and tricks

* 'Space bar' pauses the simulation
* 'Q' quick simulate to allow skipping stabilizing state of the graph
* Keys '1' to '9','0' allow to switch Selection Masks
* Maintain left click on a node to grab it
* Maintain 'Ctrl' while grabbing to toggle _Node lock_
* Right click to select a single node
* Selection modifiers:
  * 'Shift' to add to current selection
  * 'Ctrl' to subb from current selection

* 'A' toggle selection, meaning that it either clears or select all
* 'R' enable rectangular selection
* 'G' collapse selected nodes in a group node, nested groups are allowed
* 'U' expand selected cluster nodes, expands only one level

There is currently no way to move several nodes around or to lock a batch of nodes.

## Provided transforms

This section describe behaviour and usage of provided [[Transform Plugin]]s.

### Select fans

The **fanselect** command allow to get fan-in or fan-out cones of the current selection in a selection (the current one by default, overriding current selection). Please note that it only select nodes, coloring of the edges is a side effect and don't reflect actual paths. See **fanselect -h** for more details.

### Extract selection

The **extract** transform takes the selected subset of the logic graph and creates a new graph with fan-in and fan-out as respectively input and outputs.

### **cluster** command

This is here for historical reasons. This don't take selections into account and apply a simple and greedy algorithm on the whole graph. See the paper for more details. Please note that this is still usefull to cut down the node count if your graph is too big to be visualized.

## Layouts

Via the **Layout** menu or with the dedicated commands, you can change the plugin used to layout your graph. The provided layout are two flavours of the same force-based system. One with level constraints and one without. To write your own layout system see [[Writting Plugins]] and [[Layout Plugin]].

## Looks

Via the **Look** menu or with the dedicated commands, you can change the plugin used to draw your graph. The two provided default looks implements a dot-based minimalistic look and a block-based with differentiated inputs/outputs look. ⚠️ Please note that differentiated inputs/outputs are still in developpement in Elve and grouping node could lead to missconnected inputs/outputs. To write your look plugin see [[Writting Plugins]] and  [[Layout Plugin]].