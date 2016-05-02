##### Assemblies in ARnActorModel
I have dispatched code in the following assemblies :

**Actor.Base**
This holds all the basic feature : Actor, Behavior and Messaging. I hope it can become a PCL assembly in the near future.
Of interest are :
IActor : interface for actors
IBehavior : interface for behavior

**Actor.Server**
This holds common patterns for remote messaging : Directory, Shards, HostDirectory and remote feature. Console is here too as it needs Directory to work.
It also holds the basic serialize and listener services.

**Actor.Util**
This one holds utilities and actors not available in Base or Server. Among those utilities, one can find some very common behaviors(ForEachBehavior), some helpers(AdminActor) for Server and some specialized actors (Collection, Queue, etc..)