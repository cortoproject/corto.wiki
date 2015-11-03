## Overview
Objects in Corto are described by metadata. They have a state, attributes, type, and depending on which attributes are enabled, more parameters that can be inspected. This section describes the functions that will allow you to retrieve the metadata of an object.

### Available for all objects
##### corto_type corto_typeof(corto_object object)
Returns the type of an object.

###### object
The object of which to return the type;

###### Example
```c
if (corto_typeof(o)->kind == CX_PRIMITIVE) {
    printf("object is of a primitive type\n");
}
```

##### corto_int32 corto_countof(corto_object object)
Returns the reference count of an object.

###### object
The object of which to return the reference count.

##### corto_int8 corto_stateof(corto_object object)
Returns the state mask of an object (see [object lifecycle](https://github.com/cortoproject/corto/wiki/Object-Lifecycle))

###### object
The object of which to return the state.

###### Example
```c
if (corto_stateof(o) & (CX_VALID | CX_DEFINED)) {
    printf("object is valid and defined\n");
}
```

##### corto_bool corto_checkState(corto_object object, corto_int8 state)
Checks whether an object is of the specified state.

###### object
The object of which to check the state.

###### Example
```c
if (corto_checkState(o, CX_VALID | CX_DEFINED)) {
    printf("object is valid and defined\n");
}
```

##### corto_bool corto_checkAttr(corto_object object, corto_int8 attr)
Checks whether an object has a specified attribute enabled.

###### object
The object of which to check the attributes.

###### Example
```c
if (corto_checkAttr(o, CX_ATTR_SCOPED)) {
    printf("object is scoped\n");
}
```

##### corto_bool corto_instanceof(corto_type type, corto_object object)
Check whether an object is of a specified type. The function takes into account polymorphism and implemented interfaces.

###### type
The type object against which the object shall be checked.

###### object
The object of which the type will be checked.

###### Result
TRUE if the object is of the specified type, is of a subtype of the specified type, or implements the specified type. Otherwise the function returns FALSE.

###### Example
```c
if (corto_instanceof(corto_int32_o, o)) {
    printf("object is a 32 bit integer\n");
}
```

### Available for SCOPED objects
The following functions should not be called on objects that are not scoped. If unsure, use the `corto_checkAttr` function to check whether the ATTR_SCOPED attribute is enabled.

##### corto_string corto_nameof(corto_object object)
Returns the name of the object. Returned string is managed, so shouldn't be explicitly freed.

###### object
The object of which to return the name.

###### Example
```c
printf("name of object is %s\n", corto_nameof(o));
```

##### corto_object corto_parentof(corto_object object)
Returns the parent of the object. The returned object is not claimed, so no need to call corto_release.

###### object
The object of which to return the parent.

###### Example
```c
printf("parent of object is %s\n", corto_nameof(corto_parentof(o)));
```

##### corto_string corto_fullname(corto_object object, corto_id buffer)
*UNSTABLE* Returns the fully scoped name of an object (for example `::Foo::Bar`).

###### object
The object of which to return the fully scoped name.

###### buffer
A buffer in which the string will be stored.

###### Result
The function returns the string passed on as the buffer argument.

###### Example
```c
corto_id name;
printf("fully scoped name of object is %s\n", corto_fullname(o, name));
```

### Available for PERSISTENT objects
##### corto_time corto_timestampof(corto_object o)
Returns the timestamp of the last update.

###### object
The object of which to return the timestamp.

##### Example
```c
corto_time t = corto_timestampof(o);
printf("The object was last updated at %d.%.9u.\n", t.tv_sec, t.tv_nsec);
```

##### corto_object corto_ownerof(corto_object o)
Returns the owner of the object (see replication and ownership).

###### object
The object of which to return the owner.

###### Result
The owner of the specified object. The returned object is not claimed, so no need to call corto_release.

###### Example
```c
if (corto_instanceof(corto_replicator_o, corto_ownerof(o))) {
    printf("owner of the object is a replicator.\n");
}