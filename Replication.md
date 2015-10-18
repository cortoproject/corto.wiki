A key capability of Corto is the seamless replication of data between applications, over any technology. Seamless in Corto means that for an app developer remote objects must indistinguishable from local objects, and there should be no (visible) difference between how the two are handled.

Data replication is a complicated topic, and thus realizing the above requires some "magic" on Corto's behalf. This page describes that magic, and is for anyone who wants to understand what makes Corto tick. The following mechanisms are best practices derived from actual distributed systems, with enhanced, carefully chosen semantics in order to make the above promise (seamless data replication) possible.

## Object graph synchronization
At the heart of Corto is the capability to synchronize any *object graph*. An object graph contains all the objects in the corto store, including all object relationships. Corto assumes that the *state* of the Corto objects represent the state of the application. Thus, replicating this state should replicate the application. Any application state that is not captured by objects cannot be synchronized by Corto. The following sections describe issues that arise while synchronizing object graphs.

### Object cycles
To replicate an application, Corto must exactly reproduce the state, without intermediate states. Thus, if a store contains two objects (A, B) and A depends on B, while B depends on A, this circular reference introduces a problem. In a relational scheme such a problem could be resolved with a transaction, where A and B are inserted simultaneously. However, this solution is hardly scalable, since it requires all objects in a cycle to be locked. Also, due to the heterogeneous nature of Corto (objects partaking in a cycle might be synchronized by different connectors) it would be a weak mechanism to require all data to be available before releasing it. This could easily make a system non-responsive.

In any imperative language, one could create the above cycle like this:
```c
void *a;
void *b = &a;
a = &b;
```
However, attempting to replicate data using such a mechanism would result in an intermediate state for `a` (undefined) whereas this state did not necessarily exist in the original dataset. This can result in undesirable side effects. Since constructors in Corto are called whenever an object is first assigned its value, the constructor for `a` in the above example would be called when `a` has the value `undefined`. A constructor acting upon this value would exhibit undesirable behavior, since this value should not have been there in the first place.

Corto addresses the above with forward declarations. Consider this (pseudo) code:
```
declare a
declare b
define b with initial value &a (constructor for b is called when b is set to a)
define a with initial value &b (constructor for a is called when a is set to b)
```
This eliminates any undesired side effects, since both constructors are called when the object values are no longer in an undefined (or rather, initial) state. 

### Object dependencies
Forward declarations alone do not address the whole problem. In the above example, `b` points to a `DECLARED` object, whereas in the original object graph this might have never happened. The constructor of `b` might have depended on `a` being DEFINED (the constructor could read the value of `a`).

In Corto, this problem is handled by the type system. It allows a user to express whether a reference to another object is allowed to be just `DECLARED` or whether it must be `DEFINED`. Suppose that `b` required its reference to be `DEFINED`, then Corto would have synchronized the above like this:
```
declare a
declare b
define a with initial value &b (construct a first)
define b with initial value &a (b now points to a DEFINED object)
```
Note that when both `a` and `b` would specify `DEFINED` as their required state, this introduces a problem. Currently, this scenario is not yet handled by Corto. **Users must take care to not imperatively create graphs where objects have cyclic `DEFINED` dependencies (they cannot be created declaratively).**

Because of the above issue, future versions of Corto may disallow the use of `DEFINED` references for non-constant objects (objects of whose value can be modified imperatively after they have been defined).

The following class definitions use this mechanism to enforce ordering of dependencies:
```
class Bar // Forward declare B
class Foo::
    m: Bar, state=DECLARED|DEFINED // References may be DECLARED or DEFINED

class Bar::
    m: Foo, state=DEFINED // References must be DEFINED
```

## Feedback prevention
A problem that a naive two-way replicating mechanism could run into is feedback. Take for example a database connector that is replicating table X. Suppose a row in X changes, sending a notification to the connector. The connector synchronizes this change to the Corto store, which triggers an update. The connector would catch its own event, which it would then synchronize back to the database, which then could again trigger the replicator, etc.

This problem is elegantly addressed with a concept called *ownership*. Ownership means that each object gets assigned an owner. Corto interprets this information to decide whether an object is owned by its local process, or whether the object originates from a remote source. Objects from a remote source should not be updated by the local process, and updates on a local object from a remote source shouldn't be accepted. Corto will also not notify the owner when it is responsible for the notification. For example, when the database connector updates object A, that notification won't be delivered to the observable of the database connector.

This solves the feedback problem. When an update from the database triggers an update in Corto, the Corto notification will not be delivered to the database connector because it is the origin of the event. Also, when writing a locally owned object B to the database, the subsequent database trigger will be discarded by the database connector because object B is locally owned, and as such any change coming from another source should be discarded.

## Control and Monitoring
In most distributed systems, monitoring state is not enough. A system also needs to be able to respond to outside triggers. However, this seems to conflict with ownership as described above. When ownership prevents changing a remote object, how can a user influence behavior remotely? There are two mechanisms that enable this; remote method invocation and requested vs. actual values.

### Remote method invocation
Remote method invocation is perhaps the most widely applied mechanism for controlling remote objects. It is a useful pattern for single-shot requests that lose their validity after they have been processed. In order to build robust systems, applications should not assume that remote invocations are executed. For example, the request could have been sent to an receiver that has lost connectivity. After the receiver regains connectivity, the sender must send the request again.

This may seem counterintuitive, but consider the alternative. Systems that attempt to queue requests to non-responsive receivers are inherently not scalable and very prone to denial of service attacks. That is because the system can be easily slowed down/exhaust resources by the weakest link (a non responsive service). Malicious users could attempt to overload a system with requests, which, if the infrastructure guarantees that all requests are handled, would could cause system downtime.

Attempts to fix the above by adding expiry-times to requests (cleanup a request that has been in a queue for longer than x seconds) may solve a practical problem, but is semantically dubious. It adds more layers of complexity to a system without improving predictability (in fact, it reduces it). 

It should therefore be noted that remote method invocation, while being a solid pattern for many use cases, should be applied with restraint. The only valid usecase for RMI is the single-shot one. How and when failure to send a request should be handled is up to the application.

Having said that, Corto fully supports the single-shot usecase, and integrates RMI with ownership to hide the complexities of distributed computing. In essence, Corto will always forward a method invocation to the process that **owns the object**. This is done in a way that is completely transparent for a user. The following code may or may not result in a remote method invocation of the `sell` method, depending on who owns the instance:
```c
LemonadeStore myStore = cx_resolve(NULL, "strawberrycircus");
LemonadeStore_sell(store, 10); // May be executed remotely
```

### Requested vs. actual values
In control scenarios where RMI cannot be applied, the requested vs. actual pattern should be used. With this pattern, a remote application doesn't attempt to change the *actual* value of an object, but will synchronize its *requested* values. The process owning the object is then expected to take the appropriate action that reduces the gap between what is requested, and what is actual.

This pattern again is closely related to ownership. The process that owns the object only owns the actual value. The requested value is owned by the remote process. This means that the requested value can be changed by anyone, whereas the actual value can only be changed by the local process, which is exactly the desired behavior.

An interesting property of requested values is that they can be persisted. This makes them ideal for provisioning configuration data, where the desired state of a system can be stored in a persistent medium, which then upon system startup is synchronized to the processes that own the objects. This makes the actual vs. requested pattern much more robust than RMI. Since this pattern is state-based, it works nicely in eventually consistent systems where a process may miss intermediate (requested) states, but should *eventually* receive to the latest (requested) state.

## Object persistency
Persistency is the capability of storing the value of an object for a prolonged amount of time. This doesn't necessarily have to be on a disk-based system, storing objects in memory is also a form of persistency. There are interesting side-effects when translating from one persistent medium to another, and this is an area where semantics have to be picked very carefully in order to realize behavior that is both seamless and makes sense.

### Object suspending
The first issue to address is object suspension. Suppose I have an application that creates a lemonade store object. This lemonade store contains my administration of inventory and balance. When the store/app shuts down at night, this state needs to be suspended so that I don't lose my administration. This app could look like this:
```c
void main() {
    Lemonade_Store myStore = Lemonade_StoreCreateChild(
        NULL, 
        "myStore", 
        10, // Inventory
        0,  // Balance
        1); // Price

    // Persist state of store
    cxstr_createChild(NULL, "mongox", "mongodb::Connector", "");

    // Expose REST interface to lemonade store for transactions
    cxstr_createChild(NULL, "webx", "web::Connector", "{8000}");

    while (1) {
        cx_sleep(1, 0);
    }
}
```
Suppose the store makes 3 transactions on the first day, which puts the balance at 3, and inventory at 7. This state is synchronized with the database. However, when the next day the store app is restarted, the above code would (with naive semantics) reinsert the initial values, which would reset my balance and inventory! That is obviously not what is required. In order to address this problem, some common sense is needed. Key to realize here is that the CreateChild call in the above code intends to provide an *initial* value. This value loses its validity upon the first time the object is updated.

Therefore, if there is a connector in the system that has a value beyond the provided initial value, it should always be allowed to overwrite the initial value. This alone doesn't solve the issue though. We are now left with a system that temporarily exposes the initial value (until a connector decides to synchronize its latest value), even when there is a newer value available.

To address this, we must leave an object in its `DECLARED` state until a value is provided from disk. Whenever an object is about to be defined, Corto will first check if there are connectors that have this object available. If this is the case, Corto will not define the object, but will leave this to the connector. This way, an object won't go to `DEFINED`, and thus won't expose an intermediate state.

Note that this may not always be a problem. In some systems it may be desirable to show the initial value, as this may increase responsiveness at startup (it's better to show something rather than nothing). However, in our lemonade store example this would be unfortunate, since the store owner might mistakingly think that he has 10 glasses in his inventory, while actually there are only 7.

If the latter is a concern, a developer must take care to create the connector **before** creating the object. Otherwise, Corto has no way of knowing whether there is a connector that contains the object, which will result in the object being defined with the initial value. If this is of no concern, it doesn't matter when the connector is added to the application.

To ensure that a newer state always overwrites an existing state, the timestamp of an initial value will always be 0. The timestamp will be set to a nonzero value upon the first update.

### Object caching
Suspending objects is a mechanism for persisting objects that are locally owned. In some cases however it might be favorable to store remote objects locally for improved performance. This would typically happen whenever an object is owned by a remote intermittent source, like one that requires the internet. In such case, keeping the data in a local cache can significantly improve application availability and usability.

A key concept with caching is "time to live" (TTL), or, how long can I use a value until it goes stale, and it shouldn't be used anymore. What is important to realize is that time to live is determined by the application that does the caching, not by the data provider! Two co-located automation processes in the same factory may highly depend on each others data, and as such require short TTL, whereas a mobile app that is remotely monitoring the state of a factory might use a much higher TTL.

With TTL information, Corto can make intelligent decisions about whether to cache, when to poll and what technology to use. When an object has a TTL of 30 minutes, Corto can decide to poll every 15 minutes (with increasingly shorter intervals when a request fails) and cache the value locally. An ideal protocol to use for this would be REST. Alternatively, when a TTL is 500 milliseconds, Corto should attempt to use a push-based mechanism, which would trade in responsiveness for scalability.

When TTL expires, and there is no connectivity with the owner of an object, remediation should occur. Replicators could for example select a new owner for the object, in case the system supports redundancy. When there is no redundancy, the safest action would be to delete the object, since interpreting its value is dangerous (if it isn't, the TTL shouldn't have expired).

## Summarizing
With the above features and semantics a system can startup, restore state, suspend, resume, cache, disconnect and reconnect from remote sources and continue to function in a scalable and performant way. This set of capabilities should meet the most demanding robustness requirements while not slowing down a system in any way, or require excessive usage of resources. Most importantly, because all of the above behavior is seamlessly integrated into a simple API, any developer should be able to build robust, scalable and responsive distributed systems.