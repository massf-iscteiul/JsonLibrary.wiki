# Everything you need to know about JsonLibrary!

By using this library, you are capable of converting any object you want to Json!

First of all, we gotta understand how the models work and how the objects are the objects are instantiated.

To begin with, we have an Interface called **JValue** that represent every object that can be converted to Json. This interface only has one method that needs to be implemented in order to get the best out of the Visitor Architecture.

Exteding this interface, we have two separate abstract classes, **JLeaf** and **JComposite**.

### JLeaf
This is the class that represents all the basic types (strings, booleans, ints) and types that can be passed as null. These types are represented with the following classes:
* JString
* JBoolean
* JNumber
* JNull

Each of this classes extends the JLeaf class and each have its own toString() method.

### JComposite
This is the class that represent all objects that can be built with other objects:
* JArray - This object requires a list of JValues. Its toString() method will return a the toString() of each JValue, separated by commas and surrounded with [], f.e `[1,2,3,4]`.
* JObject - This object receives as an argument a list of KeyValuePairs. KeyValuePairs, as its name implies, is a class the represents the pair key-value of a json object, f.e `"key": "value"`. This class is needed because each JValue object can exist without a key to build a valid json alone. Now when we talk about a JObject, if it isn't empty, we always need to have these pairs surrounded with {}, f.e `{"key": "value"}`, to build a valid json.