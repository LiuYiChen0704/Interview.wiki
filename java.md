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

