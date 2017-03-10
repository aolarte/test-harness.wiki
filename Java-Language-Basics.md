#Collections


## Maps

|Class                            | Synchronized |Null Keys | Notes      
|---------------------------------|--------------|----------| -----
|HashMap                          | NO           | Yes      |
|Hashtable                        | Yes          | No       | Mostly deprecated. Use ConcurrentHashMap instead
|ConcurrentHashMap                | Yes          | No       | Less contention than Hashtable
|Collections.synchronizedMap(map) | Yes          | Depends  | Wraps non thread-safe collection. Synchronizes all methods  

## References

* Strong reference: Normal reference between objects.
* Soft Reference: Cleared at the discretion of the GC in response to memory demands. Used to implement memory sensitive caches. Not eagerly collected.
* Weak Reference: Do not prevent their referents from being made finalizable. Used for canonicalized mappings. Can be eagerly collected.
* Phantom Reference: Often used for scheduling pre-mortem cleanup actions in a more flexible way than is possible with the Java finalization mechanism. Not for public consumption.

## GC roots

1. Local variables are kept alive by the stack of a thread.
2. Active Java threads. This is especially important for thread local variables.
3. Static field of the loaded classes.
4. JNI References (the JVM does not know if it is being referenced by the native code or not).