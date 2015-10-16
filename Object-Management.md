## Overview
This section describes the API calls associated with creating and deleting objects.

---
##### cx_object cx_declare(cx_type type)
Declares an object. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall fail.

###### cx_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED object is returned. Otherwise the function returns NULL.

---
##### cx_object cx_declareChild(cx_object parent, cx_string name, cx_type type)
Declares a SCOPED object in the scope of the specified parent, with the specified name. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall return NULL. When an object with specified name already exists, the function will return the existing object. When attempting to create an object with an existing name but a different type, the function will fail and return NULL. Emits the CX_ON_DECLARE event.

###### cx_type parent
The parent of the to be created object. The parent must match the specified parentState and parentType properties of the specified type. If they don't match, the function will fail. If NULL is specified, the object will be created in the root.

###### cx_string name
A string representing the name of the to be created object. 

###### cx_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED object is returned. Otherwise the function returns NULL.

---
##### cx_object cx_create(cx_type type)
Same as cx_declare, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value. Emits the CX_ON_DEFINE event.

###### cx_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED|DEFINED object is returned. Otherwise the function returns either NULL (when the declare failed) or an invalid object (when the constructor failed).

---
##### cx_object cx_createChild(cx_object parent, cx_string name, cx_type type)
Same as cx_declareChild, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value. Emits the CX_ON_DECLARE and CX_ON_DEFINE event.

###### cx_type parent
The parent of the to be created object. The parent must match the specified parentState and parentType properties of the specified type. If they don't match, the function will fail. If NULL is specified, the object will be created in the root.

###### cx_string name
A string representing the name of the to be created object. 

###### cx_type type
The type of the to be created object. The type must be VALID|DECLARED|DEFINED.

###### result
When success, a VALID|DECLARED|DEFINED object is returned. Otherwise the function returns either NULL (when the declare failed) or an invalid object (when the constructor failed).
 
##### cx_int16 cx_define(cx_object object)
Define an object. This will invoke the object constructor. If the constructor succeeds, the function will return 0, otherwise a non-zero value will be returned.

---
##### void cx_delete(cx_object object)
Deletes the object. When the object is SCOPED, it will be removed from the object hierarchy instantaneously. Emits the CX_ON_DESTRUCT event. When Corto exits, it will automatically invoke cx_delete for all SCOPED objects. Therefore, cx_delete only needs to be invoked on scoped objects that have to be deleted before the process exits.

### Example 1 (simple object creation & deletion)
```c
cx_object o = cx_createChild(NULL, "a", cx_int32_o); // Create a 32 bit scoped integer object
cx_object o = cx_createChild(NULL, "a", cx_int32_o); // Will return the same object
cx_delete(o);
cx_delete(o); // Number of deletes must match the number of creates
```

### Example 2 (forward declarations)
This example shows how to create a new Point type using forward declarations. The cx_setref function assignes a references, and updates refcounts accordingly. Note that this code is for demonstration purposes only, there are far better ways to do this (see example 3).
```c
// Forward declare new struct type
cx_struct Point = cx_declareChild(NULL, "Point", cx_struct_o); 
// Forward declare new member
cx_member x = cx_declareChild(Point, "x", cx_member_o); 
// Set the type of the member to int32
cx_setref(&x->type, cx_int32_o); 
// Define x
cx_define(x);
// Forward declare new member
cx_member y = cx_declareChild(Point, "y", cx_member_o); 
// Set the type of the member to int32
cx_setref(&y->type, cx_int32_o);
// Define y
cx_define(y);
cx_define(Point);
```

### Example 3 (The C binding)
The C binding generates convenience functions that wrap around cx_declare* and cx_define*, so you can create the same Point type with:
```c
cx_struct Point = cx_structDeclareChild(NULL, "Point");
cx_member x = cx_memberCreateChild(Point, "x", cx_int32_o);
cx_member y = cx_memberCreateChild(Point, "y", cx_int32_o);
cx_define(Point);
```
For more exhaustive documentation on convenience functions, see the C binding.