Main aim of ELVE is to provide basic visualization and layouting **engine** so it comes with few elemtary features and can then be extended to fit your needs.

This is done trough plugins and there exist a plugin type for each of the stages of the engine 👍 
* [[Loader Plugin]]
* [[Layout Plugin]]
* [[Look Plugin]]
* [[Transform Plugin]]
* [[Export Plugin]]
* [[MicroState Plugin]] (still not implemented)

The first thing you want to do when writing a plugin is following the steps in [PluginsTemplates/Readme.md](https://github.com/stdgregwar/elve/blob/master/PluginsTemplates/README.md) file to create your plugin's skeleton
from a template. Then just open .h and .cpp file in your plugin and follow the comments to configure the blank plugin.

Specialized instructions for each plugin type is available on its plugin page.