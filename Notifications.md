## Overview
The Corto notifications framework lets an application subscribe for lifecycle events (when are objects created, updated and deleted). This page describes the core functions that empower the notifications framework. Note that these functions are embedded in the functionality of the `observer` procedure and `class` class, which are described under the Corto type system.

##### corto_object corto_setOwner(corto_object owner);
Set the owner for all objects defined in the current thread.

###### owner
The object that will be used as owner.

###### Returns
The previous object that was set as owner for this thread.

##### corto_object corto_getOwner(void);
Get the owner for the current thread.

###### Returns
The object that is set as owner for this thread.

##### corto_int32 corto_listen(corto_object _this, corto_observer observer, corto_eventMask mask, corto_object observable, corto_dispatcher dispatcher);
Subscribe to an observable. This function is typically invoked by constructors of `observer` objects, and thus doesn't need to be called in user code.

###### _this
The object that will be passed on to the observer as `this`. Typically used for instance observers (observers that are associated with a  class). When `_this` is equal to the current owner, the observer will not be triggered. (rationale: this prevents objects getting notified of its own events). When no owner is set, and this parameter is NULL, the notification will be passed to the observer. May be NULL.

###### observer
An `observer` object that will be invoked when a notification matches its interest. Observers are procedure objects (objects that contain code). Observers are created with the `corto_observerCreate*` functions. Cannot be NULL.

###### mask
A mask that specifies the interest of the observer. The mask can be a combination of the following flags:
```c
CX_ON_DECLARE  // Catch declare events
CX_ON_DEFINE   // Catch define events
CX_ON_UPDATE   // Catch update events
CX_ON_DELETE   // Catch delete events
CX_ON_INVALIDATE // Catch invalidate events
CX_ON_SELF     // Catch events of the observable
CX_ON_SCOPE    // Catch events of the observable's children
CX_ON_TREE     // Catch events of all observable's descendants
CX_ON_VALUE     // Indicate interest in the object value
CX_ON_METAVALUE // Indicate interest in the object metavalue
```
The mask is made up of three components, (1) the event kind, (2) the event scope and (3) whether the observer is interested in the value of an object, or just in the metavalue.

The event kind specifies the kind of lifecycle event an observer should be notified off. At least one event kind must be specified.

The scope modifier specifies whether to trigger just on the observable, the children of the observable or recursively on all descendants of an observable. When no scope modifier is specified, `corto_listen` will automatically add `CX_ON_SELF`.

`CX_ON_VALUE` and `CX_ON_METAVALUE` are used by Corto to optimize locking mechanisms, and in the future will also be used to allow for notifications of remote objects. `CX_ON_VALUE` means that an observer might access the object value, which means that the object must be locked for as long as observers are being notified. When `CX_ON_METAVALUE` is specified, an observer indicates it is just interested in the objects metavalue, and no locking on object value is required. Additionally, future APIs will leverage the `CX_ON_METAVALUE` flag to notify observers of events that take place in another corto store, without having to synchronize the object to the local store. When neither `CX_ON_VALUE` or `CX_ON_METAVALUE` is specified, `corto_listen` will automatically add `CX_ON_VALUE`.

###### observable
The object that is subscribed for. Cannot be NULL.

###### dispatcher
An object that is of a type that implements the dispatcher interface. Dispatchers are useful when notifications need to be handled by a specific thread. Without specifying a dispatcher, notifications are delivered to the thread that triggers the event. When a dispatcher is specified, corto creates a `corto_observableEvent` object, which is then passed to the `post` method of the specified dispatcher object. The implementation of this method can then decide to store the event in an event queue, which can then be consumed by another thread.

###### Returns
Zero if success, nonzero if failed. In case of an error, use `corto_lasterr` to get a detailed error description.

###### Example #1 - simple observer
```c
// Implement an observer callback. All observers have a `this` (pointing 
// to the object passed as `this` to corto_listen) and an `observable` parameter 
// (the object that triggered the notification).
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", corto_nameof(observable));
}

// Create an observer that listens to updates of children of the root object.
// The constructor of `observer` invokes corto_listen.
void main() {
    corto_observer onUpdate = corto_observerCreate(
        root_o, CX_ON_UPDATE | CX_ON_SCOPE, on_update);
}
```

###### Example #2 - using corto_listen
```c
// Implement an observer callback. All observers have a `this` (pointing 
// to the object passed as `this` to corto_listen) and an `observable` parameter 
// (the object that triggered the notification).
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", corto_nameof(observable));
}

// Create an observer that listens to nothing, then invoke corto_listen to 
// subscribe for updates of children of the root object (same as above).
void main() {
    corto_observer onUpdate = corto_observerCreate(0, NULL, on_update);
    corto_listen(NULL, onUpdate, CX_ON_UPDATE|CX_ON_SCOPE, root_o, NULL);
}
```

###### Example #3 - using a dispatcher
```c
// Create a dispatcher from scratch. This is *much* easier 
// when using code generation. The following code creates
// and implements the following class:
//
// class myDispatcher: implements={dispatcher}::
//     void post(event e)

// Implementation of the post method
void myDispatcher_post(corto_object this, corto_event event) {
    corto_observableEvent e = corto_observableEvent(event);
    printf("dispatcher invoked for '%s'\n", corto_nameof(e->observable));
    corto_release(event);
}

// A bit of manual labor to unpack the args buffer into proper
// arguments (this is typically done by a code generator, don't
// do this in production code).
void _myDispatcher_post(corto_function f, void *result, void *args) {
    myDispatcher_post(*args, ((corto_object*)args)[1]);
}

// Create the myDispatcher class & instance
corto_object createDispatcher() {
    // Create a class that implements the dispatcher interface
    corto_class c = corto_classDeclareChild(NULL, "myDispatcher");
    // Create the method object for the post method
    corto_methodCreateChild(
        c, "post(event e)", corto_void_o, FALSE, FALSE, _myDispatcher_post);
    // Let the class implement the dispatcher interface
    corto_interfaceseqAppend(c->implements, corto_dispatcher_o);
    // Define the class
    corto_define(c);
    // Create an instance of the class that we just created
    return corto_create(NULL, c);
}

// Implement an observer callback.
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", corto_nameof(observable));
}

// Create an observer that listens to nothing, then invoke corto_listen to 
// subscribe for updates of children of the root object.
void main() {
    corto_observer onUpdate = corto_observerCreate(0, NULL, on_update);
    corto_object dispatcher = createDispatcher();
    corto_listen(NULL, onUpdate, CX_ON_UPDATE|CX_ON_SCOPE, root_o, dispatcher);
}
```

##### corto_int32 corto_silence(corto_object _this, corto_observer observer, corto_eventMask mask, corto_object observable);
Unsubscribe for an object. The provided parameters must be equal to the ones provided to a `corto_listen` call.

##### corto_bool corto_listening(corto_object observable, corto_observer, corto_object _this);
*UNSTABLE* Check whether the observer is listening for the observable.

##### corto_int32 corto_update(corto_object observable)
Update a `VOID` object. `VOID` objects have no value, and thus can be updated with a single call (they don't need to be locked). Objects that are owned by a replicator can only be updated by the thread that has the owner set to that replicator. Attempting to update from a thread that has a different owner will result in a failure.

Attempting to call this function on a non `VOID` object will fail. Use `corto_updateBegin` for that.

###### Result
Zero if success, nonzero if failed.

##### corto_int32 corto_updateBegin(corto_object observable)
Begin updating a non `VOID` object. This function, when successful, write-locks the object, so the value can be safely modified. This function, when successful, should be followed by a `corto_updateEnd`. No notification will be sent until `corto_updateEnd` is called. Objects that are owned by a replicator can only be updated by the thread that has the owner set to that replicator. Attempting to update from a thread that has a different owner will result in a failure.

Attempting to call this function on a `VOID` object will fail. Use `corto_update` for that.

###### Example
```c
corto_int32 *i = corto_int32CreateChild(NULL, "i", 10);
if (corto_updateBegin(i)) {
    *i = 20;
    corto_updateEnd(i);
} else {
    corto_error("update of i failed: %s", corto_lasterr());
}
```

##### corto_int32 corto_updateTry(corto_object observable)
*UNSTABLE* Same as `corto_updateBegin`, but won't attempt to lock the object when it is already locked.

##### corto_int32 corto_updateEnd(corto_object observable)
Send an UPDATE notification for the provided observable. `corto_updateBegin` must be called on the observable before calling `corto_updateEnd`.

##### corto_int32 corto_updateCancel(corto_object observable)
*UNSTABLE* Unlock the observable without sending a notification.

##### corto_int32 corto_readBegin(corto_object object)
Begin reading an object. This will take a readlock on the object. Many threads can obtain a readlock at the same time.

##### corto_int32 corto_readEnd(corto_object object)
Release the object for writing. All threads holding a readlock must release the lock in order for a write lock to be obtained.

##### corto_int32 corto_lock(corto_object object)
Obtain a write lock to an object without the intention of triggering an update.

##### corto_int32 corto_unlock(corto_object object)
Unlock an object without triggering an update.