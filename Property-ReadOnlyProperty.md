The property classes allow for behavior that mimics properties in C# and similar languages. They allow for custom get/set functions to be called when access/assignment operations happen. 

## To create a property
Create a pair of get/set methods that match the following signatures (can be public/protected/private)

Get: `T OwnerClass::* (void) const`


Note that this function must be constant

Set: `void OwnerClass::* (const T&)`


Note that this function must accept the new value by constant reference

Once the functions are added, add a public member to your class.

`Property<TYPE, OwnerClass, GetFunc, SetFunc> NAME;`


In the constructor for the class, add it to the initializer list with the instance of the class that it should be associated with (almost always `this`)

`OwnerClass() : NAME(this) {}`


## Using properties
Mostly, properties can be used the same as their base type can. Properties can be implicitly converted to the base type, and assigning to it works as expected. 
There are cases, such as when passing to templated functions or accessing members of non-pod types where you will need to explicitly cast the property back to its base type. (for now, accessing members more cleanly is WIP)