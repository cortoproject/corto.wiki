## Overview
The object lifecycle, or state will tell you how you should interpret the object value, or whether something has gone wrong during creation of the object. The object state is set by a number of different stages in the object lifecycle:

### Creation
During the creation stage, an object receives the DECLARED state. Creation is the first thing that happens to an object, and ensures that it is properly allocated and that functionality of object attributes is properly initialized. During the creation stage, the initializer is invoked.

### Initialization
During initialization, the initializer of the object's type is invoked. An initializer is a function that allows you to provide a default value for an object, before anything else happens with it. When the initializer succeeds, the object will receive the VALID state. If the initializer fails (it returns a non-zero value), the object is immediately deleted, and the function that attempted to create the object will return NULL.

### Construction
During construction, the constructor of the object's type is invoked. Constructors are only available for class and procedure types. For a detailed explanation on why this is, see the documentation on classes & procedures. When the constructor is successfully invoked (it returns a non-zero value), the object receives the DEFINED state. 

A constructor, in contrary to typical OOP frameworks, has no parameter list. Instead, the input for a constructor are the public members of the object. A user can set the initial values of an object by first declaring an object, then setting the value, then defining it (the C-binding generated code automates this process).

### Destruction
During destruction, the destructor of an object is invoked. Destructors are only available for class and procedure types. For a detailed explanation of why this is, see the documentation on classes & procedures. After the destructor is invoked, the object will receive the DESTRUCTED state. During this step, the object will also release its references to other objects. The value of an object in the DESTRUCTED state should not be interpreted. Typically, objects are collected by the memory allocator directly after they are destructed, however, when there are object cycles, references to DESTRUCTED objects can occur.

## Rationale
The reason behind the DECLARED & DEFINED states is twofold. The first reason is that, because Corto is a data-driven framework, behavior has to be data-driven (behavior should be invoked on either a create, update or delete). This includes invoking an object constructor (which is behavior). The result of this is that object data can be synchronized from another source, and constructed without requiring remote method invocation.

This means that before an object constructor is called, its value must be set, which implies that there must be an object state *before* construction. That is the DECLARED state.


The second reason is that it allows for declaratively creating object cycles using forward declarations. Object cycles in an imperative language are typically created like this (C):
```c
void *a;
void *b = &a;
a = &b;
```
Since Corto is a data-driven framework, we have to reduce the above to a CRUD scheme, which would look like this (pseudo code):
```
create a
create b with initial value &a
update a with value &b
```
An observer for updates would see the following notifications for a and b:
```
update a (null)
update b (&a)
update a (&b)
```
Depending on the semantics of the application, `(a = null)` may be a problem. If both a and b would have a NOT_NULL restriction, it would be impossible to create the above objects. Thus, to properly address the above scenario we need to allow for a forward declaration. In full, the above now looks like this:
```
declare a
declare b
define b with initial value &a
define a with initial value &b
```
The same observer would now see the following notifications:
```
update b (&a)
update a (&b)
```
Which is exactly what we want.