# Everything you need to know about JsonLibrary!

By using this library, you are capable of converting any object you want to Json!

First of all, we gotta understand how the models work and how the objects are the objects are instantiated.

To begin with, we have an Interface called JValues that represent every object that can be converted to Json. This interface only has one method that needs to be implemented in order to get the best out of the Visitor Architecture.

Exteding this interface, we have to 