Welcome to the Java-Concurrency wiki!

# JVM Architecture
[Java Virtual Machine Wikipedia Link](https://en.wikipedia.org/wiki/Java_virtual_machine)
  ![](https://upload.wikimedia.org/wikipedia/commons/d/dd/JvmSpec7.png)

# 1 ThreadLocal 

# 2 Executor API
   [![Thread Pool API](https://media.geeksforgeeks.org/wp-content/uploads/pool2.png)

  ### summary
      Type           Name                         Description
      Interface      Executor                     Top level <i>, defined execute() method
      Interface      ExecutorService              inherited Executor <i>, extended Callable, Future and close 
      Interface      ScheduledExecutorService     inherited ExecutorService, added timed task
                       schedule(Callable<V> callable, long delay, TimeUnit unit)    |  create and exec a one time task
                       schedule(Runnable command, long delay, TimeUnit unit)        |
                       scheduleAtFixRate(Runnable command, long initialDelay, long period, TimeUnit unit)
                       scheduleWithFixedDelay(Runnable command, long initialDelay, long delay, TimeUnit unit)
      Class          ThreadPoolExecutor           The base, standard implementation 
      Class          ScheduledThreadPoolExecutor  extends ThreadPoolExecutor, implemented ScheduledExecutorService 
                                                  timed methods
# 3 Thread safety visibility
  ## 3.1 Java Language Specification --
       [Java Memory Model](https://docs.oracle.com/javase/specs/jls/se8/html/jls-17.html#jls-17.4)
    
  ### 3.1.1.  shared variables
  ### 3.1.2 actions
  ### 3.1.3 happens-before orders
  ### 3.1.4 volatile keyword: JMM happen before and sync. 1. forbid cache 2. on volatile variable, no instruction reordering
  ### 3.1.5 final keyword:
# 4 CAS
# 5 java.util.concurrent 
  ##  AtomicBoolean                  AtomicInteger           AtomicLong                    
  ##  AtomicIntegerArray             AtomicLongArray         AtomicReferenceArray            
  ##  AtomicIntegerFieldUpdater      AtomicLongFieldUpdater  AtomicReferenceFiledUpdater   
  ##  AtomicReference                AtomicStampedReference  AtomicMarkableReference
  ## JDK 8    DoubleAccumulator, LongAccumulator;   
  ##          DoubleAdder, LongAdder
# 6 Synchronization and locks
  ## spinlock,   optimistic lock,  perssimistic lock
  ## exclusive lock vs shared lock
  
  ## synchronized: characteristics: re-entry, exclusive, perssimistic 
                   scope: class, object, lock coarsening, lock elimination
  ## java.util.concurrent.locks; Lock <I>: lock(), lockInterruptibly(), tryLock(), unlock()
     ReentrantLock extends Object implements Lock, Serializable
     ReentrantReadWriteLock
# 7 AQS (AbstractQueuedSynchronizer)
    acquire(), acquireShared(); tryAcquire(), tryAcquireShared(); release(), releaseShared(); 
    tryRelease(), tryReleaseShared()
# 8 semaphore: new Semaphore(5); acquire(), release(), availablePermits()
# 9 CountDownLatch: await() - wait for counter to be 0, countdow() - counter minus one till 0     
# 10 CyclicBarrier: await(), barrierAction()
# 11 ForkJoinPool: 
# 12 FutureTask:  Submit();   Callable vs Runnable