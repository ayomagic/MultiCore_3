# MultiCore_3
Implement Lock-based and Lock-Free unbounded
queues of Integers. For the lock based implementation, use different locks for enq and deq
operations. For the variable count use AtomicInteger. For the lock-free implementation, use
Michael and Scott’s algorithm as explained in the class. The deq operation should return null if
the queue is empty.

Implement Lock-Free stack of Integer. You should provide push(Integer x)
and Integer pop(). The pop operation should throw an exception called EmptyStack if the
stack is empty.
For both the data structures use a list based implementation (rather than an array based
implementation).
