## Overview
This section describes the API calls associated with creating, updating and deleting objects.

---
##### cx_object cx_declare(cx_type type)
Declares an object. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall return NULL. When the call is a success, it will return a VALID|DECLARED object.

---
##### cx_object cx_declareChild(cx_object parent, cx_string name, cx_type type)
Declares a SCOPED object in the scope of the specified parent, with the specified name. When the type has an initializer, the initializer is invoked. When the initializer fails, this function shall return NULL. When an object with specified name already exists, the function will return the existing object. When attempting to create an object with an existing name but a different type, the function will fail and return NULL.

---
##### cx_object cx_create(cx_type type)
Same as cx_declare, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value.

---
##### cx_object cx_createChild(cx_object parent, cx_string name, cx_type type)
Same as cx_declareChild, but also invokes the constructor of an object. When successful, the function will return a VALID|DECLARED|DEFINED object. If the constructor fails, the function will return a non-valid object. It is then up to the code that invoked create to retry again with a different object value.