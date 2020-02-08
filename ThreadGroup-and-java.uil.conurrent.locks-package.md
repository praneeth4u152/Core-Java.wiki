Every main class that is running will be part of a ThreadGroup i.e., main ThreadGroup which is child of System Group .

ThreadGroup t = new ThreadGroup(String name);   Include sub threadsgroups inside a threadgroup and also collection of threads .
ThreadGroup is used to do operations collectively on all threads belong to ThreadGroup like set maxpriority or minpriroity

Thread t = new Thread(ThredGroup ref,String name); -- now thred is part of new ref .ThreadGroup is part of java.lang package

JAVA.util.concurrent.locks package introduced to overcome synchronized method/block problems .

Disadvantages of Synchronized keyword
-------------------------------------
A thread has to wait infinite amount of time to aquire a lock on synchronized method or block . This situation leads to deadlock .This concept can be applied only inside a method for specific block or on method but not collectively into multiple methods .This has performance issue since wait is indefinite . In Synchronized block we no longer get number of threads waiting for lock on that block .

To replace this we have java.util.concurrent.locks package .
In this if there is lock we get lock for a thread else it will wait specified amount of time and goes with alternate implementation

Lock is a interface and ReentrantLock is implementation of interface having below methods

-->boolean tryLock(): Using this we can avoid deadlock because Thread never enters to waiting state because we have alternate operations if no lock exist .
-->boolean tryLock(long time, TimeUnit);
TimeUnit exist in java.util.concurrent package .
if(l.tryLock()){l.lock() and //do safe operations}else{do alternate operations}

-->void lockInterrutably() :Acquires lock if available and not interrupted by any other thread
-->void unlock() : it release the lock . I t raises IllegalMonitorStateException if current thread has no lock