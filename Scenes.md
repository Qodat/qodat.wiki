## Scenes

Qodat has three type of scenes.

1. `main-scene`
This scene is linked to the `Main` view,
2. `viewer-scene`
This scene is linked to the `Viewer` view.
3. `editor-scene`
This scene is linked to the `Editor` view.

Each scene is tied to a specific view of the application, when you select a renderable node in a view, it will add it to its associated scene.


### Scene selection
<img width="225" alt="Scene selection drop-down menu" src="https://user-images.githubusercontent.com/10871975/186024520-5363d8fc-6702-46b8-8c00-fd09e3e9f935.png"></br>

> You can select the currently displayed scene by using the drop-down menu shown above.

When you select a view, Qodat will automatically switch to the scene associated with that view. 
> If you don't want this automatic switching, you can lock the scene being shown by pressing the black lock button next to the scene selection drop down menu.

### Scene providers

Nodes can implement scene providers that define an (interactable) element for the type of view it is providing for. There are currently tree types of providers implemented.

* [TreeItemProvider](https://github.com/Qodat/qodat/blob/ba866867a7ee56f34c2c1edd54db084592ba9128/src/main/kotlin/stan/qodat/scene/provider/TreeItemProvider.kt)
Nodes implementing this provider will be added to the scene tree view.

* [SceneNodeProvider](https://github.com/Qodat/qodat/blob/ba866867a7ee56f34c2c1edd54db084592ba9128/src/main/kotlin/stan/qodat/scene/provider/SceneNodeProvider.kt)
Nodes implementing this provider will be added to the scene canvas.

* [ViewNodeProvider](https://github.com/Qodat/qodat/blob/ba866867a7ee56f34c2c1edd54db084592ba9128/src/main/kotlin/stan/qodat/scene/provider/ViewNodeProvider.kt)
Nodes implementing this provider can be added to a [ViewNodeListView](https://github.com/Qodat/qodat/blob/ba866867a7ee56f34c2c1edd54db084592ba9128/src/main/kotlin/stan/qodat/scene/control/ViewNodeListView.kt).

### Scene `Nodes` tree view
<img width="264" alt="Scene `Nodes` tree view" src="https://user-images.githubusercontent.com/10871975/186027436-5ca81c95-2154-49de-b030-7d52341acff3.png">

Every node added to a scene that implements a [TreeItemProvider](https://github.com/Qodat/qodat/blob/ba866867a7ee56f34c2c1edd54db084592ba9128/src/main/kotlin/stan/qodat/scene/provider/TreeItemProvider.kt) is added to the tree view. 



