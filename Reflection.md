## Overview
Objects in Corto are described by metadata. They have a state, attributes, type, and depending on which attributes are enabled, more parameters that can be inspected. This section describes the functions that will allow you to retrieve the metadata of an object.

### Available for all objects
##### cx_type cx_typeof(cx_object object)
Returns the type of an object.

###### object
The object of which to return the type;

###### Example
```c
if (cx_typeof(o)->kind == CX_PRIMITIVE) {
    printf("object is of a primitive type\n");
}
```

##### cx_int32 cx_countof(cx_object object)
Returns the reference count of an object.

###### object
The object of which to return the reference count.

##### cx_int8 cx_stateof(cx_object object)
Returns the state mask of an object (see [object lifecycle](https://github.com/cortoproject/corto/wiki/Object-Lifecycle))

###### object
The object of which to return the state.

###### Example
```c
if (cx_stateof(o) & (CX_VALID | CX_DEFINED)) {
    printf("object is valid and defined\n");
}
```

##### cx_bool cx_checkState(cx_object object, cx_int8 state)
Checks whether an object is of the specified state.

###### object
The object of which to check the state.

###### Example
```c
if (cx_checkState(o, CX_VALID | CX_DEFINED)) {
    printf("object is valid and defined\n");
}
```

##### cx_bool cx_checkAttr(cx_object object, cx_int8 attr)
Checks whether an object has a specified attribute enabled.

###### object
The object of which to check the attributes.

###### Example
```c
if (cx_checkAttr(o, CX_ATTR_SCOPED)) {
    printf("object is scoped\n");
}
```

##### cx_bool cx_instanceof(cx_type type, cx_object object)
Check whether an object is of a specified type. The function takes into account polymorphism and implemented interfaces.

###### type
The type object against which the object shall be checked.

###### object
The object of which the type will be checked.

###### Result
TRUE if the object is of the specified type, is of a subtype of the specified type, or implements the specified type. Otherwise the function returns FALSE.

###### Example
```c
if (cx_instanceof(cx_int32_o, o)) {
    printf("object is a 32 bit integer\n");
}
```

### Available for SCOPED objects
The following functions should not be called on objects that are not scoped. If unsure, use the `cx_checkAttr` function to check whether the ATTR_SCOPED attribute is enabled.

##### cx_string cx_nameof(cx_object object)
Returns the name of the object. Returned string is managed, so shouldn't be explicitly freed.

###### object
The object of which to return the name.

###### Example
```c
printf("name of object is %s\n", cx_nameof(o));
```

##### cx_object cx_parentof(cx_object object)
Returns the parent of the object. The returned object is not claimed, so no need to call cx_release.

###### object
The object of which to return the parent.

###### Example
```c
printf("parent of object is %s\n", cx_nameof(cx_parentof(o)));
```

##### cx_string cx_fullname(cx_object object, cx_id buffer)
*UNSTABLE* Returns the fully scoped name of an object (for example `::Foo::Bar`).

###### object
The object of which to return the fully scoped name.

###### buffer
A buffer in which the string will be stored.

###### Result
The function returns the string passed on as the buffer argument.

###### Example
```c
cx_id name;
printf("fully scoped name of object is %s\n", cx_fullname(o, name));
```

### Available for PERSISTENT objects
##### cx_time cx_timestampof(cx_object o)
Returns the timestamp of the last update.

###### object
The object of which to return the timestamp.

##### Example
```c
cx_time t = cx_timestampof(o);
printf("The object was last updated at %d.%.9u.\n", t.tv_sec, t.tv_nsec);
```

##### cx_object cx_ownerof(cx_object o)
Returns the owner of the object (see replication and ownership).

###### object
The object of which to return the owner.

###### Result
The owner of the specified object. The returned object is not claimed, so no need to call cx_release.

###### Example
```c
if (cx_instanceof(cx_replicator_o, cx_ownerof(o))) {
    printf("owner of the object is a replicator.\n");
}