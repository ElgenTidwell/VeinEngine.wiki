Behaviour creation is pretty simple.
For creating a behaviour, create a new .cs file and call it whatever you want, just so long as your class inherits from Behaviour.
Every base function needs an override, but if they aren't in use in your behaviour you can give them an empty body.

For adding your behaviour to an object, create a local variable with your new behaviour, set your variables, add it to the object by calling the AddBehaviour function and supply your local variable. Then just call the object's Start method after every behaviour has been added.