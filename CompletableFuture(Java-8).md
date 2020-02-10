https://www.callicoder.com/java-8-completablefuture-tutorial/
https://www.javatpoint.com/completablefuture-in-java

It's extension of Future Object introduced in Java 8

supplyAsync(): It complete its job asynchronously. The result of supplier is run by a task from ForkJoinPool.commonPool() as default. The supplyAsync() method returns CompletableFuture on which we can apply other methods.

thenApply(): The method accepts function as an arguments. It returns a new CompletableStage when this stage completes normally. The new stage use as the argument to the supplied function.

join(): the method returns the result value when complete. It also throws a CompletionException (unchecked exception) if completed exceptionally.

thenApply() : callback method : 

CompletableFuture<String> welcomeText = CompletableFuture.supplyAsync(() -> {
    try {
        TimeUnit.SECONDS.sleep(1);
    } catch (InterruptedException e) {
       throw new IllegalStateException(e);
    }
    return "Rajeev";
}).thenApply(name -> {
    return "Hello " + name;
}).thenApply(greeting -> {
    return greeting + ", Welcome to the CalliCoder Blog";
});

System.out.println(welcomeText.get());

// Create a CompletableFuture
CompletableFuture<String> whatsYourNameFuture = CompletableFuture.supplyAsync(() -> {
   try {
       TimeUnit.SECONDS.sleep(1);
   } catch (InterruptedException e) {
       throw new IllegalStateException(e);
   }
   return "Rajeev";
});

// Attach a callback to the Future using thenApply()
CompletableFuture<String> greetingFuture = whatsYourNameFuture.thenApply(name -> {
   return "Hello " + name;
});

// Block and get the result of the future.
System.out.println(greetingFuture.get()); // Hello Rajeev

--> Used to write a callback function where result of one async operation can be applied to another async operation and gt result finally .
--> Here CompletableFuture.get() is blocked until u get result finally to do some operation on final result.

thenAccept() and thenRun() : These 2 callBack methds are used if u done expect any final result 

// thenRun() example
CompletableFuture.supplyAsync(() -> {
    // Run some computation  
}).thenRun(() -> {
    // Computation Finished.
});

// thenRun() example
CompletableFuture.supplyAsync(() -> {
    // Run some computation  
}).thenAccept()(() -> {
    // Computation Finished.
});

In above example thenAccept will have access to CompletableFuture result on which it is attached whereas theRun() will not have any access .

We can use thenApplyAsync instead of thenApply if we want the callback method to be run in seperate thread taking from ForkJoinPool or Executor thread if mentioned



