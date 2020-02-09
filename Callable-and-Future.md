https://www.callicoder.com/java-callable-and-future-tutorial/

Just like Runnable this interface is used to execute a thread using ExecutorService interface and this uinterface has method call() whih returns Future Object as return

Callable<String> task1 = () -> {
            // Perform some computation
            System.out.println("Entered Callable");
            Thread.sleep(2000);
            return "Hello from Callable";
        };

        Future<String> future = executorService.submit(task1);
String str = future.get();

But here future.get() will wait until its gets the result so Main thread execution will be blocked until submitted thread finishes execution .
 TO check if thread finsished execution we can use future.isDone() feature

future.cancel() -- Cancels current thread execution and isCancelled() will return if threa is cancelled or not

invokeAll() : Used to invoke all threads at a time for a particular executorservice

  List<Callable<String>> taskList = Arrays.asList(task1, task2, task3);

        List<Future<String>> futures = executorService.invokeAll(taskList);

invokeAny() : Used to invoke all hreads at a time and sends result of fastest callable thread 

 // Returns the result of the fastest callable. (task2 in this case)
        String result = executorService.invokeAny(Arrays.asList(task1, task2, task3));
