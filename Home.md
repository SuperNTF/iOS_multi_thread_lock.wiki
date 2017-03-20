## iOS多线程同步工具-锁



#### 多线程同步的方式有很多种，其中锁是很重要的也是最常用的一种方式。
>[多线程的同步与互斥](http://blog.csdn.net/xp275500976/article/details/7227400)
>线程间的同步方法大体可分为两类：用户模式和内核模式。顾名思义，内核模式就是指利用系统内核对象的单一性来进行同步，使用时需要切换内核态与用户态，而用户模式就是不需要切换到内核态，只在用户态完成操作。
用户模式下的方法有：原子操作（例如一个单一的全局变量），临界区。内核模式下的方法有：事件，信号量，互斥量。
>

#### 常用的锁的类型（[资料](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/Multithreading/ThreadSafety/ThreadSafety.html)）：

| Lock | Description | 
| ------ |-------|
|Mutex [互斥锁] | A mutually exclusive (or mutex) lock acts as a protective barrier around a resource. A mutex is a type of semaphore that grants access to only one thread at a time. If a mutex is in use and another thread tries to acquire it, that thread blocks until the mutex is released by its original holder. If multiple threads compete for the same mutex, only one at a time is allowed access to it. | 
| Recursive lock[递归锁] | A recursive lock is a variant on the mutex lock. A recursive lock allows a single thread to acquire the lock multiple times before releasing it. Other threads remain blocked until the owner of the lock releases the lock the same number of times it acquired it. Recursive locks are used during recursive iterations primarily but may also be used in cases where multiple methods each need to acquire the lock separately. | 
| Read-write lock[读写锁] | A read-write lock is also referred to as a shared-exclusive lock. This type of lock is typically used in larger-scale operations and can significantly improve performance if the protected data structure is read frequently and modified only occasionally. During normal operation, multiple readers can access the data structure simultaneously. When a thread wants to write to the structure, though, it blocks until all readers release the lock, at which point it acquires the lock and can update the structure. While a writing thread is waiting for the lock, new reader threads block until the writing thread is finished. The system supports read-write locks using POSIX threads only. For more information on how to use these locks, see the pthread man page. | 
| Distributed lock[分布锁] | A distributed lock provides mutually exclusive access at the process level. Unlike a true mutex, a distributed lock does not block a process or prevent it from running. It simply reports when the lock is busy and lets the process decide how to proceed. | 
| Spin lock[自旋锁] | A spin lock polls its lock condition repeatedly until that condition becomes true. Spin locks are most often used on multiprocessor systems where the expected wait time for a lock is small. In these situations, it is often more efficient to poll than to block the thread, which involves a context switch and the updating of thread data structures. The system does not provide any implementations of spin locks because of their polling nature, but you can easily implement them in specific situations. For information on implementing spin locks in the kernel, see Kernel Programming Guide. | 
| Double-checked lock[双重检查锁] |A double-checked lock is an attempt to reduce the overhead of taking a lock by testing the locking criteria prior to taking the lock. Because double-checked locks are potentially unsafe, the system does not provide explicit support for them and their use is discouraged.[注意系统不显式支持该锁类型] | 

### 简介
| 类型 | 锁 | 
| ------ |-------|
|互斥锁| NSLock、pthread_mutex、@synchronized、NSConditionLock |
|递归锁|pthread_mutex(设置pthread_mutexattr_settype())、NSRecursiceLock|
|自旋锁|OSSpinLock|
|条件|pthread_cond_t(Posix)、NSCondition|
|信号量|sem_t(Posix)、dispatch_semaphore|

#### 加解锁对比：
![](https://github.com/SuperNTF/iOS_multi_thread_lock/blob/master/imgs/img.png)

#### 互斥锁
简介：
互斥锁：一种比较简单的、用于实现线程间对资源互斥访问的机制。
开销：时间和空间开销都较低。
使用场景：适合于高频度使用的关键共享数据和程序段。

1、NSLock：
面向对象的锁，即同步锁类，遵循Objective-C的NSLocking协议接口，不支持递归。

2、 pthread_mutex：
POSIX标准的unix多线程库(pthread)中使用的互斥量，支持递归，需要用 pthread_mutexattr_settype()方法设置成可递归。

3、@synchronized
Objective-C同步语法能够实现对block内的代码片段加锁， 可以指定任意一个Objective-C对象(id指针)作为锁“标记”。（可重入）

>总结：
>
>1、用于保证在任何时刻，都只能有一个线程访问互斥量。
>
>2、多线程抢占互斥锁的时候，没有获得锁的线程会进入睡眠。，过程中有上下文的切换，cpu的抢占，信号的发送等开销。
>
>3、NSLock、pthread_mutex性能上相差不大，可根据个人习惯选择。
>
>4、@synchronized性能较低适用于低频操作。优点是代码块清晰整洁。


#### 递归锁
NSRecursiveLock、pthread_mutex（设置pthread_mutexattr_settype()）

特性：可以在同一线程多次获得，而不会造成死锁。

与互斥锁的区别：一个递归锁会跟踪它被多少次成功获得了。每次成功的获得该锁都必须平衡调用加锁和解锁的操作。只有所有的加锁和解锁操作都平衡的时候，锁才真正被释放给其他线程获得。

>小结：
>
>1、因为一个递归锁不会被释放直到所有锁的调用平衡使用了解锁操作，所以使用递归锁对性能可能会有潜在影响。
>
>2、非递归锁如果重入可能会造成死锁。
>
>3、NSRecursiveLock、pthread_mutex性能上稍有差距，推荐使用后者。

#### 自旋锁
简介：不休眠的互斥锁。

特性：互斥体和信号量都是阻塞等待的对象，阻塞等待就是，如果所对象被其他线程持有，那么请求访问的线程就被加入等待队列中，因而被阻塞。被阻塞的线程就会放弃时间片，把处理器让给调度器认为可执行的下一个线程。当锁可用时，调度器会得到通知然后根据自己的判断从等待队列中取出并重新调度线程。这种方式会严重的影响性能。如果线程占有锁的时间只有短短的几个周期的时间，却还要经过两次或者更多的上下文切换，是很不值得的。自旋锁就是不会放弃处理器，而是继续重复的尝试方位所对象是否可用，这种方式称为忙等（busy-wait）。

适用场景：任务执行时间较短。

	- (IBAction)spinLock:(id)sender {	    
	    __block CFTimeInterval timeBefore;
	    __block CFTimeInterval timeAfter;
	    
	    __block OSSpinLock theLock = OS_SPINLOCK_INIT;
	    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
	        timeBefore = CFAbsoluteTimeGetCurrent();
	        OSSpinLockLock(&theLock);
	        NSLog(@"线程1");
	        sleep(10);
	        OSSpinLockUnlock(&theLock);
	        NSLog(@"线程1解锁成功");
	    });
	    
	    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
	        sleep(1);//线程1先运行
	        //此时线程2在自旋，直到线程2获得锁，此时可以注意CPU的使用情况。
	        OSSpinLockLock(&theLock);
	        NSLog(@"线程2");
	        sleep(3);
	        NSLog(@"线程2解锁成功");
	        OSSpinLockUnlock(&theLock);
	        timeAfter = CFAbsoluteTimeGetCurrent();
	        NSLog(@"spinlock used : %f\n\n\n\n", timeAfter-timeBefore);
	
	    });
	}


>小结：
>1、长时间没有成功获取锁会大量耗费CPU。
>2、不安全。系统维护了不同的线程优先级。高优先级线程始终会在低优先级线程前执行，一个线程不会受到比它更低优先级线程的干扰。这种线程调度算法会产生潜在的优先级反转问题，从而破坏了 spin lock。
>3、不推荐使用

>关于spin lock不安全的详细介绍在[这里](http://blog.ibireme.com/2016/01/16/spinlock_is_unsafe_in_ios/)

#### 条件变量
简介:
条件是信号量的另外一个形式。当某线程获取了锁对象，但因为某些条件没有满足，需要在这个条件上等待，直到条件满足才能够往下继续执行时，就需要用到条件锁。

适用场景：任务需要满足某种条件或者需要确保任务以特定的顺序执行。

	pthread_mutex_t p_lock;
	pthread_cond_t p_cond;
	
	- (IBAction)posix_condition:(id)sender {
	    count = 0;
	    pthread_t tid1[MAX_COUNT], tid2[MAX_COUNT];
	    
	    pthread_mutex_init(&p_lock, NULL);
	    pthread_cond_init(&p_cond, NULL);
	    
	    for (int i = 0 ; i < MAX_COUNT; i++) {
	        pthread_create(&tid1[i], NULL, decrement_count, NULL);
	        pthread_create(&tid2[i], NULL, increment_count, NULL);
	        
	        pthread_join(tid1[i],NULL);
	        pthread_join(tid2[i],NULL);
	    }
	    pthread_mutex_destroy(&p_lock);
	    pthread_cond_destroy(&p_cond);
	    
	}
	void *decrement_count(void *arg)
	{
	    
	    pthread_mutex_lock(&p_lock);
	    NSLog(@" ---- 线程1");
	    while(!count)
	    {
	        pthread_cond_wait(&p_cond, &p_lock);
	    }
	    NSLog(@"-----线程1 index -- : %d",count);
	    
	    sleep(1);
	    count --;
	    NSLog(@"-----线程1 index -- over : %d",count+1);
	    
	    pthread_mutex_unlock(&p_lock);
	    return 0;
	}
	
	void *increment_count(void *arg)
	{
	    pthread_mutex_lock(&p_lock);
	    NSLog(@" **** 线程2");
	    NSLog(@"***** 线程2 index --: %d",count+1);
	    sleep(1);
	    count++;
	    NSLog(@"-----线程2 index -- over : %d",count);
	    
	    pthread_cond_signal(&p_cond);
	    pthread_mutex_unlock(&p_lock);
	    return 0;
	}



>小结：
>1、NSConditionLock对象定义了一个互斥锁，可以使用特定值来锁住和解锁。不要把该类型的锁和条件混淆了。它的行为和条件有点类似，但是它们的实现非常不同。
>
>2、pthread_cond_t通常和pthread_mutex配套使用。
>
>3.条件锁进入阻塞(pthread_cond_wait)时自动解开对应互斥锁，而一旦跳出阻塞立即再次取得互斥锁，而这两个操作都是原子操作。
>
>4、NSCondition是在pthread_cond_t的基础上做的面相对象的封装。
>
>5、不建议使用NSConditionLock。

#### 信号量：
计数信号量与互斥不同，信号量不知道谁是资源的拥有者，所以在一个线程需要获得资源，而另一个线程需要释放该资源的情况下，这种情况可以使用信号量，每个信号量都关联一个整数值。递增操作始终可以成功，但是递减操作只能在信号量的结果值>=0的时候完成。

注：互斥和条件变量能够满足的情况下尽量不使用信号量。信号量是比互斥和条件变量更复杂的一种同步机制，而且效率没有二者高。

适用场景：同步访问一组资源的情况。

dispatch_semaphore：
GCD用于控制多线程并发的信号量，允许通过wait/signal的信号事件控制并发执行的最大线程数，当最大线程数降级为1的时候则可当作同步锁使用，注意该信号量并不支持递归；

	- (IBAction)dispatch_semaphore:(id)sender {	
	    dispatch_semaphore_t signal = dispatch_semaphore_create(2);
	    dispatch_time_t overTime = dispatch_time(DISPATCH_TIME_NOW, 3 * NSEC_PER_SEC);
		    
	
	dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
		        dispatch_semaphore_wait(signal, overTime);
		        NSLog(@"线程1");
		        sleep(2);
		        NSLog(@"线程 1 over");
		        dispatch_semaphore_signal(signal);
		    });
		    
	dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
		        dispatch_semaphore_wait(signal, overTime);
		        NSLog(@"线程2");
		        sleep(2);
		        NSLog(@"线程 2 over");
		        dispatch_semaphore_signal(signal);
		    });
		 
		}

>小结：
>1、dispatch_semaphore 和POSIX信号量不同（见源码）。
>dispatch_semaphore使用的是Mach提供的api。
>2、在互斥锁和条件锁能满足需求的情况下尽量不使用信号量。信号量是比互斥和条件更复杂的一种同步机制，而且效率也没有前者高。
>3、不支持递归


***

总结：

##### 类型的性能比较(性能从高到低)：

自旋锁>互斥>递归>条件>信号量

(ps:满足条件的情况下，尽量按照以上顺序选择锁类型)

##### 互斥情况下：

pthread_mutex>NSLock>dispatch_semaphore>NSConditionLock>
@synchronized

##### 重入情况下：
pthread_mutex>NSRecursiveLock>@synchronized

##### 任务有序执行：
NSCondition>pthread_cond_t

(ps:前者是后者的封装，性能上略低但是使用方便，可依据习惯选择)

#### 多线程访问一组资源：
dispatch_semaphore >sem_t(Posix标准) 

(前者使用简单方便，且前者使用的是MACH内核的API,实际使用中性能很好)


***

以上是个人理解，如果有不同意见欢迎探讨（^_^）。


参考资料：

1、http://www.jianshu.com/p/ddbe44064ca4
2、http://www.cocoachina.com/ios/20160129/15170.html
3、https://bestswifter.com/ios-lock/
4、https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/Multithreading/ThreadSafety/ThreadSafety.html
5、http://blog.ibireme.com/2016/01/16/spinlock_is_unsafe_in_ios/
6、http://www.360doc.com/content/12/0723/00/9298584_225900606.shtml