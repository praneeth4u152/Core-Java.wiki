https://www.callicoder.com/java-executor-service-and-thread-pool-tutorial/

It has 3 interfaces
Executor : This interface has execute method which is used to start a task.
ExecutorService : This interface is sub interface of Executor and manages lifecycle of Thread .It has submit() method hich accept Runnabe or callable object
ScheduledExecutrService : Sub interface of ExecutorService and used to schedule the threads started .

ExecutorService needs to be shutdown explicitly else it keeps listening for new tasks to submi to threadpool.

ExecutorService framework uses Threadpool to maintain threads and assigns thread which is free to submitted task. If when task is submitted and no thread is free then it gets addedd to BlockingQueue and gets assigned once freed up.