https://www.callicoder.com/java-locks-and-atomic-variables-tutorial/

When we use Synchronzed keyword we get intrinsic lock but we can acquire external locak aswell with

They exist under java.util.concurrent.locks pakage with 2 classess ReentrantLock and ReadWriteLock
1)ReEntrant Lock : Thread that is getting this lock can get it more than once
     class ReentrantLockCounter {
    private final ReentrantLock lock = new ReentrantLock();
    private int count = 0;
    // Thread Safe Increment
    public void increment() {
        lock.lock();
        try {      count = count + 1;        } finally {         lock.unlock();        }
    }
}
  Also we have mthod tryLock which return boolean if lock is acquired(lock.tryLock())
2)ReadWrite Lock : This has 2 locks read lock and write lock. read lock is acquired by multiple threads if no thread is holding write lock . It s gud in condition we have more read than write
lock.writeLock().lock();
lock.readLock().lock();
