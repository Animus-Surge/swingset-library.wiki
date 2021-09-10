Scenes are one of the most important things you'll need for the engine. Why? Scenes are what the game will be rendering. Every scene contains all the resources and all of the nodes that will be rendered at that time. You can have multiple scenes in your project, but only one can be loaded at a time. Below is an example of what a scene file would look like.

```xml
<?xml version="1.0"?>
<scene name="SomeSceneName" version="1.0">
  <resources>
    <resource id="res1" type="texture" resourcepath="res/textures/texture1.png">
    <reosurce id="res2" type="texture" resourcepath="res/textures/texture2.png">
  </resources>
  <node class="Node">
    <node class="Sprite" texture="r/res1" x="30" y="30" scalex="1" scaley="1">
      <node class="Collider" x="0" y="0" sizex="100" sizey="100" enabled="true" />
    </node>
    <node class="Sprite" texture="r/res2" x="100" y="100" scalex="1" scaley="1" />
  </node>
</scene>
```

There are a lot of elements here, so here's the breakdown:

- The `scene` tag defines a scene and is required for the game to load the file properly.
- The `resources` tag defines the cached resources that is required for the scene. This tag is also required, however it does not have to have anything in it. (See resources (Link does not exist) for more information on this tag)
- The first `node` tag defines the scene's root node, and is required for scenes to be rendered correctly (or it will error). Child elements are not required to be present, however it is ***STRONGLY*** advised to have them because otherwise the scene will be blank and render nothing.

Nodes inside the root node can also contain child nodes, which can contain child nodes, which can contain child nodes... etc. TL;DR: Child nodes are possible in *all* of the different types of nodes.

Scenes can be manually made using a basic text editor or made using the scene creation tool, which is currently unavailable (not developed yet).

### Extra Links

