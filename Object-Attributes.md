## Overview
Object attributes specify the capabilities with which an object has been created. Creating an object with more capabilities provides more flexibility, but also consumes more memory per object. Corto automatically optimizes attributes based on object type, but a user can exercise control over the attributed with which objects are created, by using the `corto_setAttr` call.

The following attributes are available in Corto:

### WRITABLE
Enables the object to be write-locked.

### OBSERVABLE
Enables the object to be observed. Observers on an OBSERVABLE object will receive notifications for DECLARE, DEFINE, UPDATE and DELETE events.

### PERSISTENT
Determines whether the value of the object shall be persisted/replicated. Whereas notifications of non-persistent objects should be regarded as just events, notifications of persistent objects communicate a change in state. Corto guarantees that an observer of a persistent object has always seen its most recent state. If an observer is created, and the persistent object already existed, the observer will be immediately notified (aligned) of its current state.

Persistent objects keep track of the timestamp of their latest update. PERSISTENT objects also keep track of who their owner is- see documentation on Ownership & replicators.

### SCOPED
The object is part of the Corto object hierarchy. Scoped objects have a name and a parent, which allows them to be uniquely identified in a system, and to be looked up. Non-scoped objects don't share these properties, and are typically referred to as 'anonymous objects'.

### DEFAULT
When DEFAULT is specified, the core will determine based on the object type what attributes it shall receive. All objects will be created with the OBSERVABLE attribute. All non-void objects will be created with the WRITABLE attribute. When in addition to DEFAULT the SCOPED attribute is enabled, PERSISTENT will be enabled as well (SCOPED is enabled whenever you use the corto_declareChild or corto_createChild calls).

## Rationale
The reason behind having object attributes is memory consumption. While a simple approach might always enable all attributes, this would consume quite a bit of memory, since each attribute adds overhead to an object.