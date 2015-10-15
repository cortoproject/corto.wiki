## Overview
The Corto notifications framework lets an application subscribe for lifecycle events (when are objects created, updated and deleted). This page describes the core functions that empower the notifications framework. Note that these functions are embedded in the functionality of the `observer` procedure and `class` class, which are described under the Corto type system.

##### cx_object cx_setOwner(cx_object owner);
Set the owner for all objects defined in the current thread.

###### owner
The object that will be used as owner.

###### Returns
The previous object that was set as owner for this thread.

##### cx_object cx_getOwner(void);
Get the owner for the current thread.

###### Returns
The object that is set as owner for this thread.

##### cx_int32 cx_listen(cx_object _this, cx_observer observer, cx_eventMask mask, cx_object observable, cx_dispatcher dispatcher);
Subscribe to an observable. This function is typically invoked by constructors of `observer` objects, and thus doesn't need to be called in user code.

###### _this
The object that will be passed on to the observer as `this`. Typically used for instance observers (observers that are associated with a  class). When `_this` is equal to the current owner, the observer will not be triggered. (rationale: this prevents objects getting notified of its own events). When no owner is set, and this parameter is NULL, the notification will be passed to the observer. May be NULL.

###### observer
An `observer` object that will be invoked when a notification matches its interest. Observers are procedure objects (objects that contain code). Observers are created with the `cx_observerCreate*` functions. Cannot be NULL.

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

The scope modifier specifies whether to trigger just on the observable, the children of the observable or recursively on all descendants of an observable. When no scope modifier is specified, `cx_listen` will automatically add `CX_ON_SELF`.

`CX_ON_VALUE` and `CX_ON_METAVALUE` are used by Corto to optimize locking mechanisms, and in the future will also be used to allow for notifications of remote objects. `CX_ON_VALUE` means that an observer might access the object value, which means that the object must be locked for as long as observers are being notified. When `CX_ON_METAVALUE` is specified, an observer indicates it is just interested in the objects metavalue, and no locking on object value is required. Additionally, future APIs will leverage the `CX_ON_METAVALUE` flag to notify observers of events that take place in another corto store, without having to synchronize the object to the local store. When neither `CX_ON_VALUE` or `CX_ON_METAVALUE` is specified, `cx_listen` will automatically add `CX_ON_VALUE`.

###### observable
The object that is subscribed for. Cannot be NULL.

###### dispatcher
An object that is of a type that implements the dispatcher interface. Dispatchers are useful when notifications need to be handled by a specific thread. Without specifying a dispatcher, notifications are delivered to the thread that triggers the event. When a dispatcher is specified, corto creates a `cx_observableEvent` object, which is then passed to the `post` method of the specified dispatcher object. The implementation of this method can then decide to store the event in an event queue, which can then be consumed by another thread.

###### Returns
Zero if success, nonzero if failed. In case of an error, use `cx_lasterr` to get a detailed error description.

###### Example #1 - simple observer
```c
// Implement an observer callback. All observers have a `this` (pointing 
// to the object passed as `this` to cx_listen) and an `observable` parameter 
// (the object that triggered the notification).
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", cx_nameof(observable));
}

// Create an observer that listens to updates of children of the root object.
// The constructor of `observer` invokes cx_listen.
void main() {
    cx_observer onUpdate = cx_observerCreate(
        root_o, CX_ON_UPDATE | CX_ON_SCOPE, on_update);
}
```

###### Example #2 - using cx_listen
```c
// Implement an observer callback. All observers have a `this` (pointing 
// to the object passed as `this` to cx_listen) and an `observable` parameter 
// (the object that triggered the notification).
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", cx_nameof(observable));
}

// Create an observer that listens to nothing, then invoke cx_listen to 
// subscribe for updates of children of the root object (same as above).
void main() {
    cx_observer onUpdate = cx_observerCreate(0, NULL, on_update);
    cx_listen(NULL, onUpdate, CX_ON_UPDATE|CX_ON_SCOPE, root_o, NULL);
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
void myDispatcher_post(cx_object this, cx_event event) {
    cx_observableEvent e = cx_observableEvent(event);
    printf("dispatcher invoked for '%s'\n", cx_nameof(e->observable));
    cx_release(event);
}

// A bit of manual labor to unpack the args buffer into proper
// arguments (this is typically done by a code generator, don't
// do this in production code).
void _myDispatcher_post(cx_function f, void *result, void *args) {
    myDispatcher_post(*args, ((cx_object*)args)[1]);
}

// Create the myDispatcher class & instance
cx_object createDispatcher() {
    // Create a class that implements the dispatcher interface
    cx_class c = cx_classDeclareChild(NULL, "myDispatcher");
    // Create the method object for the post method
    cx_methodCreateChild(
        c, "post(event e)", cx_void_o, FALSE, FALSE, _myDispatcher_post);
    // Let the class implement the dispatcher interface
    cx_interfaceseqAppend(c->implements, cx_dispatcher_o);
    // Define the class
    cx_define(c);
    // Create an instance of the class that we just created
    return cx_create(NULL, c);
}

// Implement an observer callback.
CX_OBSERVER(on_update) {
    printf("update received for object '%s'\n", cx_nameof(observable));
}

// Create an observer that listens to nothing, then invoke cx_listen to 
// subscribe for updates of children of the root object.
void main() {
    cx_observer onUpdate = cx_observerCreate(0, NULL, on_update);
    cx_object dispatcher = createDispatcher();
    cx_listen(NULL, onUpdate, CX_ON_UPDATE|CX_ON_SCOPE, root_o, dispatcher);
}
```

##### cx_int32 cx_silence(cx_object _this, cx_observer observer, cx_eventMask mask, cx_object observable);
Unsubscribe for an object. The provided parameters must be equal to the ones provided to a `cx_listen` call.

##### cx_bool cx_listening(cx_object observable, cx_observer, cx_object _this);
*UNSTABLE* Check whether the observer is listening for the observable.

##### cx_int32 cx_update(cx_object observable)
Update a `VOID` object. `VOID` objects have no value, and thus can be updated with a single call (they don't need to be locked). Objects that are owned by a replicator can only be updated by the thread that has the owner set to that replicator. Attempting to update from a thread that has a different owner will result in a failure.

Attempting to call this function on a non `VOID` object will fail. Use `cx_updateBegin` for that.

###### Result
Zero if success, nonzero if failed.

##### cx_int32 cx_updateBegin(cx_object observable)
Begin updating a non `VOID` object. This function, when successful, write-locks the object, so the value can be safely modified. This function, when successful, should be followed by a `cx_updateEnd`. No notification will be sent until `cx_updateEnd` is called. Objects that are owned by a replicator can only be updated by the thread that has the owner set to that replicator. Attempting to update from a thread that has a different owner will result in a failure.

Attempting to call this function on a `VOID` object will fail. Use `cx_update` for that.

###### Example
```c
cx_int32 *i = cx_int32CreateChild(NULL, "i", 10);
if (cx_updateBegin(i)) {
    *i = 20;
    cx_updateEnd(i);
} else {
    cx_error("update of i failed: %s", cx_lasterr());
}
```

##### cx_int32 cx_updateTry(cx_object observable)
*UNSTABLE* Same as `cx_updateBegin`, but won't attempt to lock the object when it is already locked.

##### cx_int32 cx_updateEnd(cx_object observable)
Send an UPDATE notification for the provided observable. `cx_updateBegin` must be called on the observable before calling `cx_updateEnd`.

##### cx_int32 cx_updateCancel(cx_object observable)
*UNSTABLE* Unlock the observable without sending a notification.

##### cx_int32 cx_readBegin(cx_object object)
Begin reading an object. This will take a readlock on the object. Many threads can obtain a readlock at the same time.

##### cx_int32 cx_readEnd(cx_object object)
Release the object for writing. All threads holding a readlock must release the lock in order for a write lock to be obtained.

##### cx_int32 cx_lock(cx_object object)
Obtain a write lock to an object without the intention of triggering an update.

##### cx_int32 cx_unlock(cx_object object)
Unlock an object without triggering an update.