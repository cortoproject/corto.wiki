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
The object that will be passed on to the observer as `this`. Typically used for instance observers (observers that are associated with a  class). When `_this` is equal to the current owner, the observer will not be triggered. (rationale: this prevents objects getting notified of its own events). When no owner is set, and this parameter is NULL, the notification will be passed to the observer.

###### observer
An `observer` object that will be invoked when a notification matches its interest. Observers are procedure objects (objects that contain code). Observers are created with the `cx_observerCreate*` functions.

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

##### cx_int32 cx_silence(cx_object _this, cx_observer observer, cx_eventMask mask, cx_object observable);
##### cx_bool cx_listening(cx_object observable, cx_observer, cx_object _this);
##### cx_int32 cx_update(cx_object observable);
##### cx_int32 cx_updateBegin(cx_object observable);
##### cx_int32 cx_updateTry(cx_object observable);
##### cx_int32 cx_updateEnd(cx_object observable);
##### cx_int32 cx_updateCancel(cx_object observable);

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