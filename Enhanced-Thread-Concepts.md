Every main class that is running will be part of a ThreadGroup i.e., main ThreadGroup which is child of System Group .

ThreadGroup t = new ThreadGroup(String name);   Include sub threadsgroups inside a threadgroup and also collection of threads .
ThreadGroup is used to do operations collectively on all threads belong to ThreadGroup like set maxpriority or minpriroity

Thread t = new Thread(ThredGroup ref,String name); -- now thred is part of new ref .ThreadGroup is part of java.lang package