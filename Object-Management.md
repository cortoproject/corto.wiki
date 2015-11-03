## Overview
This section describes the API calls associated with creating and deleting objects.

---
##### corto_object corto_declare(corto_type type)
Declares an object. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall fail.

###### corto_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED object is returned. Otherwise the function returns NULL.

---
##### corto_object corto_declareChild(corto_object parent, corto_string name, corto_type type)
Declares a SCOPED object in the scope of the specified parent, with the specified name. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall return NULL. When an object with specified name already exists, the function will return the existing object. When attempting to create an object with an existing name but a different type, the function will fail and return NULL. Emits the CX_ON_DECLARE event.

###### corto_type parent
The parent of the to be created object. The parent must match the specified parentState and parentType properties of the specified type. If they don't match, the function will fail. If NULL is specified, the object will be created in the root.

###### corto_string name
A string representing the name of the to be created object. 

###### corto_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED object is returned. Otherwise the function returns NULL.

---
##### corto_object corto_create(corto_type type)
Same as corto_declare, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value. Emits the CX_ON_DEFINE event.

###### corto_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED|DEFINED object is returned. Otherwise the function returns either NULL (when the declare failed) or an invalid object (when the constructor failed).

---
##### corto_object corto_createChild(corto_object parent, corto_string name, corto_type type)
Same as corto_declareChild, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value. Emits the CX_ON_DECLARE and CX_ON_DEFINE event.

###### corto_type parent
The parent of the to be created object. The parent must match the specified parentState and parentType properties of the specified type. If they don't match, the function will fail. If NULL is specified, the object will be created in the root.

###### corto_string name
A string representing the name of the to be created object. 

###### corto_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED|DEFINED object is returned. Otherwise the function returns either NULL (when the declare failed) or an invalid object (when the constructor failed).
 
##### corto_int16 corto_define(corto_object object)
Define an object. This will invoke the object constructor. If the constructor succeeds, the function will return 0, otherwise a non-zero value will be returned.

---
##### void corto_delete(corto_object object)
Deletes the object. When the object is SCOPED, it will be removed from the object hierarchy instantaneously. Emits the CX_ON_DESTRUCT event. When Corto exits, it will automatically invoke corto_delete for all SCOPED objects. Therefore, corto_delete only needs to be invoked on scoped objects that have to be deleted before the process exits.

### Example 1 (simple object creation & deletion)
```c
corto_object o = corto_createChild(NULL, "a", corto_int32_o); // Create a 32 bit scoped integer object
corto_object o = corto_createChild(NULL, "a", corto_int32_o); // Will return the same object
corto_delete(o);
corto_delete(o); // Number of deletes must match the number of creates
```

### Example 2 (forward declarations)
This example shows how to create a new Point type using forward declarations. The corto_setref function assignes a references, and updates refcounts accordingly. Note that this code is for demonstration purposes only, there are far better ways to do this (see example 3).
```c
// Forward declare new struct type
corto_struct Point = corto_declareChild(NULL, "Point", corto_struct_o); 
// Forward declare new member
corto_member x = corto_declareChild(Point, "x", corto_member_o); 
// Set the type of the member to int32
corto_setref(&x->type, corto_int32_o); 
// Define x
corto_define(x);
// Forward declare new member
corto_member y = corto_declareChild(Point, "y", corto_member_o); 
// Set the type of the member to int32
corto_setref(&y->type, corto_int32_o);
// Define y
corto_define(y);
corto_define(Point);
```

### Example 3 (The C binding)
The C binding generates convenience functions that wrap around corto_declare* and corto_define*, so you can create the same Point type with:
```c
corto_struct Point = corto_structDeclareChild(NULL, "Point");
corto_member x = corto_memberCreateChild(Point, "x", corto_int32_o);
corto_member y = corto_memberCreateChild(Point, "y", corto_int32_o);
corto_define(Point);
```
For more exhaustive documentation on convenience functions, see the C binding.