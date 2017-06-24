File Loader plug-ins read a circuit description from a file and
initialize the internal graph representation. Each input file format can
be supported by a different plug-in. For example, the existing BLIF
loader plug-in allows reading circuits from BLIF files

# Usage
To use a loader plugin you must first ensure that it's shared library (.so,.dll,.dynlib...) is located in

    <elve_root>/plugins/loaders

you then can just go to File->Import menu and choose the plugin. You could also use the command line and type

    load_<plugin_cli_name> <filepath>

both are fully equivalent because the GUI will just type the command for you

# Development

## Basics
The only method you must override yourself to wrote your loader plugin is
```c++
Elve::SharedGraph load(const QString &filepath) override;
```
whose prototype is self-explanatory: you are given a path to a file and must return a new graph.

If you followed the instructions to derive your plugin from the provided template (see [[Writting Plugins]]) you should end up with the following:

```c++
SharedGraph LoaderName::load(const QString &filepath) {
    GraphData::Builder b;

    //YOUR CODE HERE
    //See GEFXLoader for a concrete example, avoid peeking in Blifloader as it is legacy code of pretty much bad quality

    SharedData sdata = b.build(filepath); //Build the graph data
    return make_shared<Graph>(sdata);
}
```

You most certainly want to keep existing code, you are provided a builder to create graph data without worrying about definition order or node existence. For standard file parsing, the builder will assign unique ids to your node by itself. You only want to provide the various properties of your node, calling it by its name.

For example, to just create a empty Node you could just do:

```c++
b.setType("myNodeName",NodeType::NODE);
```

Of course, this line is often just unnecessary as the default node type is NODE. So if you just set any property of your node it gets created and assigned default values.

Properties you might want to set are:
* type, if the node is an input/output/cluster or combination of these
* IOIndex, if the node is an input/output, it gives inputs/output an order
* dependencies, that's the way nodes are connected, adding a node A to dependencies of a node B will make an edge from A to B, dependencies are, for short, the fan-in of a node. Adding dependencies with choose of the input and output the edge comes from/goes to is a bit more involved. See overloadings of the setDependencies method in the [documentation](https://stdgregwar.github.io/elve/html/classElve_1_1GraphData_1_1Builder.html)
* properties, this seems redundant but these are arbitrary properties you can attach to the node, some of them are taken into account by other plugin's if provided. For example: 'level'.
* [input/output]Names allow setting the name of inputs and output of the node

The following sample code gives examples for the above properties:
```c++
auto name = "sampleOutputNode";
b.setType(name,NodeType::OUTPUT); //Node is an output
b.setIOIndex(name,2); //Node is third output
b.setDependencies(name,{"ancestor1","ancestor2"}); //Setup ancestors of the node
b.addProperty(name,"color","0xF00"); //Set the color property of the node to red
b.setInputNames(name,{"fromAncestor1", "fromAncestor2"}); //Setting the inputs names, order is preserved, this modify the inputCount accordingly.
```

## How do I load unfoldable hierarchies?

To directly load a graph with ungroupable-groups, you must first build the whole flatten graph (without any groups) and then use either the Graph::group or Graph::fastGroup methods to group the nodes. This will create a new SharedGraph with the groups set up. To make multiple depths of grouping you just must to ensure you group things in the right order but it may appear that, for the moment, this could be done only with calls to Graph::group. So stick with this version if you want to do multiple levels of groups although it will be much slower than fastGroup.

## Build the graph with particular configurations

Calls to Graph::group allow you to create groups of nodes... but what if you want to hide parts of the graph? Or route some edges (or, as you will see, Pins)  differently?

The response is: Aliases and Exclusion

By using an overloaded constructor for the Graph. You can provide theses information and the Graph will be created with holes and redirections. This is how groups are done under-the-hood.
Aliases and Excluded type are pretty easy to construct by looking at the Graph [documentation](https://stdgregwar.github.io/elve/html/classElve_1_1Graph.html).

Keep in mind that Aliases are separated for inputs and outputs and that they are evaluated recursively. Meaning that if A is aliased to B and B aliased to C. And edge from D to A will be changed to be an edge from D to C.