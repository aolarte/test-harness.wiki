#Collections


## Maps

|Class                            | Synchronized |Null Keys | Notes      
|---------------------------------|--------------|----------| -----
|HashMap                          | NO           | Yes      |
|Hashtable                        | Yes          | No       | Mostly deprecated. Use ConcurrentHashMap instead
|ConcurrentHashMap                | Yes          | No       | Less contention than Hashtable
|Collections.synchronizedMap(map) | Yes          | Depends  | Wraps non thread-safe collection. Synchronizes all methods  

# Garbage Collection

## References

* Strong reference: Normal reference between objects.
* Soft Reference: Cleared at the discretion of the GC in response to memory demands. Used to implement memory sensitive caches. Not eagerly collected.
* Weak Reference: Do not prevent their referents from being made finalizable. Used for canonicalized mappings. Can be eagerly collected.
* Phantom Reference: Often used for scheduling pre-mortem cleanup actions in a more flexible way than is possible with the Java finalization mechanism. Not for public consumption.

## GC roots

1. Classes loaded by system class loader. 
2. Local variables are kept alive by the stack of a thread.
3. Active Java threads. This is especially important for thread local variables.
4. Static field of the loaded classes.
5. JNI References (the JVM does not know if it is being referenced by the native code or not).
6. Monitors used for synchronization.
7. Internal object held by JVM (implementation dependent).