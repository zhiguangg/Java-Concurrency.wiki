Welcome to the Java-Concurrency wiki!

# JVM Architecture
[Java Virtual Machine Wikipedia Link](https://en.wikipedia.org/wiki/Java_virtual_machine)
  ![](https://upload.wikimedia.org/wikipedia/commons/d/dd/JvmSpec7.png)

# 1 ThreadLocal 

# 2 Thread pool - Executor API
   [![Thread Pool API](https://media.geeksforgeeks.org/wp-content/uploads/pool2.png)

  ### summary
      _**Type           Name                         Description**_
      Interface      Executor                     Top level <i>, defined execute() method
      Interface      ExecutorService              inherited Executor <i>, extended Callable, Future and close 
      Interface      ScheduledExecutorService     inherited ExecutorService, added timed task
      Class          ThreadPoolExecutor           The base, standard implementation 
      Class          ScheduledThreadPoolExecutor  extends ThreadPoolExecutor, implemented ScheduledExecutorService 
                                                  timed methods
# 3 Thread safety visibility
  ## 3.1 Java Language Specification --
       [Java Memory Model](https://docs.oracle.com/javase/specs/jls/se8/html/jls-17.html#jls-17.4)
    
  ### 3.1.1.  shared variables
  ### 3.1.2 actions
  ### 3.1.3 happens-before orders
