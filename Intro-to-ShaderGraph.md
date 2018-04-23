# Create your project

1. Open Unity Hub
1. Create a new project
    * Select Unity 2018 beta
    * Select _Lightweight RP (Preview)_ template
    * Disable Unity Analytics
1. Go to Window > Lighting > Settings and disable _Auto Generate_ for the lightmap
1. Go to Window > Package Manager
    * Click on `Render-pipelines.light` and update if an update is available
    * Click the _All_ button and install the `Shadergraph` package
1. If the sample scene is still magenta, you need to update your `Render-pipelines.light` package (above)
1. Go to your _Project_ window and create a new `PBR Graph`
    * Right Click > Create > Shader > PBR Graph
    * If you don't see this option, install the `Shadergraph` package
1. Double-click on your new `Graph`
    * If the sphere in your Graph window is magenta, you're using the wrong render pipeline or your render pipeline package is out of date (see above)
    * You should see a single node called _PBR Master_ and a grey sphere preview

## Shadergraph basics

Unity's official documentation for Shadergraph is currently located on [GitHub](https://github.com/Unity-Technologies/ShaderGraph/wiki/Getting-Started).

If you are looking at this outside of class, this [Unity Forum post](https://forum.unity.com/threads/feedback-wanted-shader-graph.511960/)  has multiple gifs covering basic graph creation.

The documentation covers everything in detail, but we will cover the following in class:

* Basic interface
  * Nodes
    * Node datatypes
  * Dropdowns
  * Preview
  * Blackboard
  * Zoom, Drag
* Connecting nodes
* Adding data to the Blackboard
* Creating common shader properties
  * Color
  * Textures & Normals
* Using multiple nodes to modify output

## Using your Shadergraph shader

Using your Shadergraph shader is easy! Just create a new material and pick your shader from the _graphs_ category.

## Examples

Unity has a bunch of example projects for both 2D and 3D with examples of how to use Shadergraph to create interesting results.

* [Shader Graph Example Library](https://github.com/UnityTechnologies/ShaderGraph_ExampleLibrary)
* [Example project](https://oc.unity3d.com/index.php/s/mWv6mGlHtCHfz7S) (download link)
* [Keijiro's Shader Graph Examples](https://github.com/keijiro/ShaderGraphExamples)