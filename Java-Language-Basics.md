#Collections


## Maps

|Class                            | Synchronized |Null Keys | Notes      
|---------------------------------|--------------|----------| -----
|HashMap                          | NO           | Yes      |
|Hashtable                        | Yes          | No       | Mostly deprecated. Use ConcurrentHashMap instead
|ConcurrentHashMap                | Yes          | No       | Less contention than Hashtable
|Collections.synchronizedMap(map) | Yes          | Depends  | Wraps non thread-safe collection. Synchronizes all methods  