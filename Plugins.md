Now that we know EVERYTHING about how the data models work and how to use them we can start developing something cool for the end-user.

In this project you have an example of an Interface where the user can interact by giving its intantiated object, located at the folder apps (JTreeWindow). 

This interface is designed using a library called SWT. If you don't have it yet, just right click on the src swt.jar and add that library to your project.

This interface uses a Composite Widget called Tree, used to gather all the objects you instantiate using your builder to its respective treeItem, using the private method buildTree.
 
With this library you have all kinds of stuff that are used to build an interface, like buttons, text boxes, labels, trees, etc... There are also some functions you gotta know of that are useful to be build a responsive interface, for example:

* For this specific project, it's useful to have a Tree where all your objects will be added. Some useful function to know what treeItem is selected is `tree.selection.first()`
