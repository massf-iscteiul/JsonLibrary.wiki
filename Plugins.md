Now that you know EVERYTHING about how the data models work and how to use them we can start developing something cool for the end-user.

### Visualizer
In this project you have an example of an UI where the user can interact by giving its intantiated object, located at the folder apps (JTreeWindow). 

This ui is designed using a library called SWT. If you don't have it yet, just right click on the src swt.jar and add that library to your project.

This class uses a Composite Widget called Tree, used to gather all the objects you instantiate using your builder to its respective treeItem, using the private method buildTree recursively.
 
With this library you have all kinds of stuff that are used to build an ui, like buttons, text boxes, labels, etc... There are also some functions you gotta know of that are useful to be build a responsive interface, for example:

* For this specific project, it's useful to have a Tree where all your objects will be added. Some useful function to know what treeItem is selected is `tree.selection.first()`
* Still regarding the tree, in utils file, you have the auxiliary function traverse that can be used to run through the entire tree. An Example on how to use it is the function Tree.expandAll. Basically you can use the traverse method to run through the tree and do certain actions according to your will.
* You can also use listeners in order to know, for example, when a button was clicked. All this is used in this project so feel free to explore every possible use.

Now that we know a little about the ui, lets jump to the core business of this page: Developing new plugins for your visualizer.

### Developing Plugins

A plugin is something you add to your project that will make your visualiser behave differently or have additional features. For example, the way the project is built right now, there is a plugin for presentation that change how the tree is shown in the visualizer and plugins that can perform certain actions, like editing part of your json or just write your json to a file.

Building new plugins becomes pretty easy when using this project architecture. If you wanna add a new action to your visualiser, just make your new class extending the ActionsPlugin interface. This action can be automatically used in the visualiser then be used if you edit the `di.properties` with that specific new action. The same goes if you wanna add another presentation plugin. Even though you can only use one presentation plugin at a time (at the moment at least) you just have to build your new class exteding the PresentationPlugin interface.

I know this might all seem like magic at first because it's so easy to add new actions and presentation plugins but the magic behind all of this happens due to the Injector class. Without this, we wouldn't be able to inject these plugins into their respective variables in the Visualizer. The injector will use reflexion to go through every visualizer property and check if it has either `Inject` or `Injectadd` annotation in order to instantiate the plugins in presentation and actions properties respectively. If you wanna add a different plugin than these 2, just add a new annotation, create a new property in the visualizer and inject its class using all the knowledge you have learnt so far.