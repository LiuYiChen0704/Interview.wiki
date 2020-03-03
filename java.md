1.线程状态：
WATING,无限期等待另一个线程执行特定操作。等待某个condition或monitor发生，一般停留在park(), wait(), sleep(),join() 等语句里。
TIMED_WATING,有时限的等待另一个线程的特定操作。和WAITING的区别是wait() 等语句加上了时间限制 wait(timeout)。

https://blog.csdn.net/liwenxia626/article/details/80791704

进入区(Entrt Set):表示线程通过synchronized要求获取对象的锁。如果对象未被锁住,则进入拥有者;否则则在进入区等待。一旦对象锁被其他线程释放,立即参与竞争。

拥有者(The Owner):表示某一线程成功竞争到对象锁。

等待区(Wait Set):表示线程通过对象的wait方法,释放对象的锁,并在等待区等待被唤醒。

从图中可以看出，一个 Monitor在某个时刻，只能被一个线程拥有，该线程就是 “Active Thread”，而其它线程都是 “Waiting Thread”，分别在两个队列 “ Entry Set”和 “Wait Set”里面等候。在 “Entry Set”中等待的线程状态是 “Waiting for monitor entry”，而在“Wait Set”中等待的线程状态是 “in Object.wait()”。 先看 “Entry Set”里面的线程。我们称被 synchronized保护起来的代码段为临界区。当一个线程申请进入临界区时，它就进入了 “Entry Set”队列。


locked <地址> 目标：使用synchronized申请对象锁成功,监视器的拥有者。

waiting to lock <地址> 目标：使用synchronized申请对象锁未成功,在进入区等待。

waiting on <地址> 目标：使用synchronized申请对象锁成功后,释放锁并在等待区等待。

线程的执行中，先获得了这个对象的 Monitor。当执行到 obj.wait(), 线程即放弃了 Monitor的所有权，进入 “wait set”队列。

线程状态BLOCKED,线程动作wait on monitor entry,调用修饰waiting to lock总是一起出现。此时表示未获取到锁，正在进入区等待。






2.ThreadLocal
ThreadLcoal必须复写初始化值的函数（initialValue默认返回null值）。初始化时必须使用new 类()才能保证。

每个线程有个自己的ThreadLocalMap。
ThreadLocal实例一般是private static 修饰。

Thread类:
ThreadLocal.ThreadLocalMap threadLocals = null;
使用ThreadLocal能不能实现线程独立的变量，是需要看具体实现的，初始化时必须使用new Object()才能保证。

ThreadLocal实现了两层level的隔离：
纵向隔离： 线程与线程之间的隔离，这个靠每个Thread线程实例有自己的ThreadLocalMap。因为每个线程（Thread）在进行对象访问时，访问的都是各自线程自己的ThreadLocalMap。
横向隔离： 同个线程不同ThreadLocal实例的隔离，靠本线程的ThreadLocalMap，这个map key是ThreadLocal实例，value是存储的具体的业务值。
这一点由ThreadLocalMap在存储时，采用当前ThreadLocal的实例作为key来保证。
    void createMap(Thread t, T firstValue) {
        t.inheritableThreadLocals = new ThreadLocalMap(this, firstValue);
    }


很多开源框架大量使用了ThreadLocal，如spring、hibernate，常见的有事务管理，会话连接，数据库连接，如Connection  Session。




3.公平锁、非公平锁
在公平的锁上，线程按照他们发出请求的顺序获取锁，但在非公平锁上，则允许‘插队’：当一个线程请求非公平锁时，如果在发出请求的同时该锁变成可用状态，那么这个线程会跳过队列中所有的等待线程而获得锁。     非公平的ReentrantLock 并不提倡 插队行为，但是无法防止某个线程在合适的时候进行插队。

在公平的锁中，如果有另一个线程持有锁或者有其他线程在等待队列中等待这个所，那么新发出的请求的线程将被放入到队列中。而非公平锁上，只有当锁被某个线程持有时，新发出请求的线程才会被放入队列中。

非公平锁性能高于公平锁性能的原因：

在恢复一个被挂起的线程与该线程真正运行之间存在着严重的延迟。

假设线程A持有一个锁，并且线程B请求这个锁。由于锁被A持有，因此B将被挂起。当A释放锁时，B将被唤醒，因此B会再次尝试获取这个锁。与此同时，如果线程C也请求这个锁，那么C很可能会在B被完全唤醒之前获得、使用以及释放这个锁。这样就是一种双赢的局面：B获得锁的时刻并没有推迟，C更早的获得了锁，并且吞吐量也提高了。

当持有锁的时间相对较长或者请求锁的平均时间间隔较长，应该使用公平锁。在这些情况下，插队带来的吞吐量提升（当锁处于可用状态时，线程却还处于被唤醒的过程中）可能不会出现。




4.线程池的各个参数（阻塞队列、拒绝策略）
5.ThreadLocal内存泄漏问题
(1)使用完线程共享变量后，显示调用ThreadLocalMap.remove方法清除线程共享变量；
(2)JDK建议ThreadLocal定义为private static，这样ThreadLocal的弱引用问题则不存在了。